---
title: "dbt Analyses — 컴파일되지만 구체화되지 않는 분석용 SQL"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, analyses, sql, data-engineering]
description: "테이블이나 뷰를 생성하지 않고 ref()·매크로를 활용해 버전 관리되는 애드혹·리포트 SQL을 작성하는 dbt Analyses를 정리한다."
---

Models, Tests, Seeds는 모두 데이터 웨어하우스에서 실질적인 작업을 수행합니다(테이블 생성, 데이터 검증, 데이터 적재 등). 반면 Analyses(분석)는 조금 독특한 위치를 차지합니다. dbt 프로젝트 내에 존재하는 SQL 파일이지만, **빌드 과정에서 데이터베이스에 실행되지 않고 오직 컴파일만 수행**됩니다.

> dbt에서 컴파일(Compile)이란 쉽게 말해 "Jinja 템플릿 문법이 섞인 dbt 전용 SQL 코드를, 데이터베이스가 그대로 알아들을 수 있는 순수 SQL(Raw SQL)로 번역·치환하는 과정"입니다.

### Analysis의 용도

Analysis는 다음과 같은 목적으로 SQL을 관리할 때 가장 이상적인 도구입니다:

- **dbt 코드와 함께 버전 관리(Git):** 팀원이 PR(Pull Request)을 통해 쿼리를 코드 리뷰할 수 있습니다.
- **`ref()`** **및 매크로 사용:** 프로젝트의 다른 모델 구조가 바뀌더라도 `ref()`를 통해 최신 테이블명과 동기화를 유지합니다.
- **실행 가능한 순수 SQL로 컴파일:** 컴파일된 결과 쿼리를 복사하여 쿼리 에디터, BI 도구, 일회성 크론(Cron) 스크립트 등에 바로 붙여넣어 실행할 수 있습니다.
- **테이블이나 뷰로 생성(Materialize)하지 않음:** 일회성 조회, 감사용 쿼리, 또는 신규 팀원 교육용 예시 코드이기 때문에 굳이 웨어하우스에 객체로 남겨둘 필요가 없습니다.

**대표적인 활용 사례:**

- 매일 밤 배치로 돌릴 필요 없이 필요할 때만 수동 실행하는 상위 N개 리포트 (예: "누적 매출 기준 상위 10명 고객")
- 의심스러운 이상 데이터를 점검하는 감사 쿼리 (예: "결제 횟수(`payment_count`)는 0인데 상태는 완료(`completed`)인 이상 주문")
- 마이그레이션 전후를 비교 검증하기 위해 기존 Fact와 신규 Fact를 나란히 대조하는 쿼리
- 특정 코호트 추출법을 신규 분석가에게 설명하기 위한 교육용 가이드 쿼리

> **핵심 공통점:** 프로덕션 데이터 파이프라인의 일부는 아니지만, 팀 차원에서 보존하고 재사용할 가치가 높은 SQL입니다.

### 파일 위치와 `dbt compile`의 동작 방식

Analysis 파일은 `dbt_project/analyses/` 폴더(dbt 기본 생성 폴더)에 위치합니다.

아래 명령어를 실행하면:

```bash
dbt compile --select top_customers_by_revenue
```

dbt는 다음 작업을 수행합니다:

1. 프로젝트를 파싱하여 매니페스트(`manifest.json`)를 생성합니다. 해당 analysis는 `resource_type = "analysis"` 노드로 등록됩니다.
2. SQL 내부의 Jinja 문법(`ref()`, `source()`, 매크로, {% raw %}`{% if %}`{% endraw %} 조건문 등)을 실제 테이블명과 값으로 치환하여 렌더링합니다.
3. 변환 결과를 `target/compiled/<프로젝트명>/analyses/<파일명>.sql` 파일로 저장합니다.

이것이 전부입니다. `CREATE TABLE`이나 `CREATE VIEW` 같은 DDL은 전혀 실행되지 않으며, DuckDB에는 아무런 변화도 일어나지 않습니다. 결과물은 어디든 복사해서 실행할 수 있는 깔끔한 순수 `.sql` 파일 하나입니다.

> **참고:** `dbt run`과 `dbt build`는 analyses를 완전히 건너뜁니다. 웨어하우스에 반영할 대상이 아니기 때문입니다. Analysis를 다루는 유일한 명령어는 `dbt compile`입니다.

### 그냥 Model(뷰/테이블)로 만들면 안 될까?

상위 고객 조회 쿼리를 뷰(View) 형태의 일반 모델로 만들 수도 있습니다:

{% raw %}
```sql
{{ config(materialized='view') }}

select ... from {{ ref('fct_orders') }} ...
limit 10
```
{% endraw %}

동작은 하지만 세 가지 측면에서 낭비가 발생합니다:

| **구분** | **Model (모델)** | **Analysis (분석)** |
| --- | --- | --- |
| **웨어하우스 저장 여부** | 뷰나 테이블로 영구 생성됨 | **생성되지 않음** (`target/compiled/` 파일로만 존재) |
| **`dbt run`** **실행 시** | 매번 빌드 대상에 포함됨 | **전혀 실행되지 않고 건너뜀** |
| **DAG / 문서상 의미** | 프로덕션 결과물로 계보에 표시됨 | 정규 파이프라인과 분리된 별도 노드로 표시 |
| **`LIMIT`****의 의미** | 빌드 시점 기준의 박제된 상위 10명 | 쿼리를 실행하는 바로 그 순간 기준의 실시간 상위 10명 |

> **판단 기준:** 이 쿼리가 운영 환경에서 지속적으로 서빙되어야 하는 핵심 데이터 제품인가요?
>
> 그렇다면 **Model**입니다. 팀 차원에서 보관할 가치가 있는 임베디드성/애드혹(Ad-hoc) 쿼리라면 **Analysis**가 정답입니다.

### 컴파일되어 바로 실행 가능한 SQL 산출물

`dbt compile` 실행 후 `target/compiled/dbt_project/analyses/top_customers_by_revenue.sql`을 열어보면 Jinja 매크로가 모두 해석된 순수 SQL을 볼 수 있습니다:

```sql
select
    c.customer_id,
    c.first_name,
    c.last_name,
    count(o.order_id) as order_count,
    sum(o.amount)     as lifetime_revenue
from "main"."fct_orders" o
join "main"."dim_customers" c using (customer_id)
group by 1, 2, 3
order by lifetime_revenue desc
limit 10
```

{% raw %}`{{ ref(...) }}`{% endraw %} 구문이 실제 물리 스키마를 포함한 `"main"."fct_orders"` 형태로 치환되어 있어, DuckDB CLI나 외부 BI 툴에 그대로 복사-붙여넣기하여 즉시 실행할 수 있습니다.

### 자주 발생하는 실수

- **{% raw %}`{{ config(...) }}`{% endraw %}** **블록 사용:** Analysis는 구체화되지 않으므로 config 설정은 무시됩니다. 만약 `materialized='table'`을 쓰고 싶다면 그 파일은 `analyses/`가 아니라 `models/`로 가야 합니다.
- **폴더명을 단수형(****`analysis/`****)으로 생성:** 기본 설정 경로는 복수형인 `analysis-paths: ["analyses"]`입니다. 폴더 이름은 반드시 복수형이어야 dbt가 인식합니다.
- **`-select`** **누락:** `dbt compile`을 단독으로 실행하면 프로젝트 내 모든 모델과 analysis를 전부 컴파일하므로 시간이 걸릴 수 있습니다. 개발 중에는 `-select <이름>`으로 범위를 좁히는 것이 빠릅니다.

실습을 시작하려면 `n`을 누르세요.

### 단계별 실습 가이드

1. 프로젝트 루트에서 analysis 파일을 생성합니다:
   ```bash
   mkdir -p dbt_project/analyses
   touch dbt_project/analyses/top_customers_by_revenue.sql
   ```
2. `top_customers_by_revenue.sql` 파일에 다음 내용을 붙여넣습니다:
   {% raw %}
```sql
   -- Top 10 customers by lifetime order revenue.
   -- Compiled-only — not materialized, but lives in target/compiled/ and is
   -- versioned alongside the rest of the project.
   select
       c.customer_id,
       c.first_name,
       c.last_name,
       count(o.order_id) as order_count,
       sum(o.amount)     as lifetime_revenue
   from {{ ref('fct_orders') }} o
   join {{ ref('dim_customers') }} c using (customer_id)
   group by 1, 2, 3
   order by lifetime_revenue desc
   limit 10
   ```
{% endraw %}

   **체크포인트:**

   - 상단에 {% raw %}`{{ config(...) }}`{% endraw %}가 없습니다.
   - {% raw %}`{{ ref('fct_orders') }}`{% endraw %}와 {% raw %}`{{ ref('dim_customers') }}`{% endraw %}를 참조하므로 모델 파싱 후 컴파일됩니다.
   - `group by 1, 2, 3`: SELECT 절의 1, 2, 3번째 컬럼 기준 위치 기반 그룹화입니다.
3. 해당 analysis를 컴파일합니다:
   ```bash
   cd dbt_project
   dbt compile --select top_customers_by_revenue
   ```

![image](/assets/img/posts/dbt-14-analyses/img-01.png)

4. 컴파일되어 생성된 SQL 파일을 확인합니다:
   ```txt
   cat target/compiled/dbt_project/analyses/top_customers_by_revenue.sql
   ```

   {% raw %}`{{ ref(...) }}`{% endraw %}가 `"main"."fct_orders"`와 `"main"."dim_customers"`로 깔끔하게 치환된 것을 확인할 수 있습니다.

5. *(선택 사항)* 컴파일된 SQL을 DuckDB에 직접 파이프로 전달해 실행해 봅니다.
   ```bash
   duckdb ../database/dev.duckdb < target/compiled/dbt_project/analyses/top_customers_by_revenue.sql
   ```

   누적 매출 순으로 정렬된 상위 10명의 고객 데이터가 출력됩니다.

6. `v`를 눌러 검증을 진행합니다.

### 검증기(Verifier) 확인 항목

- `dbt compile --select top_customers_by_revenue` 명령어가 정상 종료(Exit code 0)되는지 확인
- `target/compiled/<project>/analyses/top_customers_by_revenue.sql` 경로에 컴파일된 파일 아티팩트가 존재하는지 확인

### 주요 오류 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Compilation Error: 'fct_orders' is undefined** | `ref()` 안의 모델명에 오타가 있습니다. `fct_orders`(언더스코어 1개)가 맞는지 확인하세요. |
| **Found 0 nodes** | 파일이 잘못된 폴더에 있습니다. 경로가 단수형이 아닌 복수형 `analyses/`인지 확인하세요 (`dbt_project/analyses/top_customers_by_revenue.sql`). |
| **Compiled artifact ... not found** | 컴파일 도중 에러가 났을 수 있습니다. `dbt compile --select top_customers_by_revenue`를 다시 실행해 전체 로그를 확인하세요. |
| **Catalog Error: Table with name fct_orders does not exist!** | 컴파일된 SQL을 DuckDB에서 수동 실행할 때 업스트림 테이블이 없을 때 발생합니다. `dbt compile` 자체의 오류가 아니므로, 먼저 `dbt build`를 실행해 테이블을 생성한 뒤 다시 쿼리하세요. |
