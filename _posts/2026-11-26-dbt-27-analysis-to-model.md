---
title: "실무 워크플로우 — 일회성 SQL 분석을 테스트된 마트 모델로 승격하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, analytics-engineering, data-modeling, workflow, data-engineering]
description: "애드혹 SQL 쿼리를 스테이징·중간·마트 레이어로 구조화하고 테스트와 문서를 붙여 프로덕션 모델로 승격하는 과정을 정리한다."
---

3단계에서는 `analyses/top_customers_by_revenue.sql`을 작성했습니다. 이는 `target/compiled/` 경로로 컴파일만 될 뿐, 데이터 웨어하우스에 테이블이나 뷰로 물리화(Materialize)되지 않는 빠른 `SELECT ... GROUP BY ... LIMIT 10` 쿼리였습니다. 적어도 버전 관리(Git)가 되고 `ref()` 함수를 인식할 수 있는 형태의 **임시(Ad-hoc) SQL**이었던 셈입니다.

대부분의 분석 쿼리는 그렇게 생을 마감합니다. 누군가 미팅에 필요한 지표를 확인하기 위해 쿼리를 짜고, 수치를 얻은 뒤 잊어버립니다. 하지만 어떤 분석 쿼리는 **반복해서 조회**됩니다. 대시보드에서 쓰이고, 다른 분석가가 참조하며, 외부 파트너에게 제공되기도 합니다. 어느 순간 특정 임계점을 넘어서며 프로덕션 자산(Production Asset)이 되는데, 이때 `analyses/` 형태는 더 이상 적합하지 않습니다.

바로 이 시점이 분석 쿼리를 정식 모델로 승격(Graduate)시켜야 하는 순간입니다. 이번 실습은 그 승격 과정을 체계적으로 수행하는 방법을 다룹니다.

### 분석 쿼리는 언제 모델로 승격해야 할까?

다음 세 가지 신호 중 **하나라도 해당**되면 충분합니다:

1. **두 번 이상 조회될 때**: 누군가 같은 지표를 두 번째로 요청하는 순간, 일회성 쿼리는 영구 자산이 됩니다.
2. **대시보드가 이 쿼리에 의존할 때**: Looker, Tableau, Metabase 같은 BI 도구가 해당 SQL을 바라보기 시작하면 소비자가 생긴 것이며, 소비자는 테스트, 스키마, 일관된 컬럼명을 요구합니다.
3. **문서화나 계약(Contract)이 필요할 때**: `"lifetime_revenue(생애 매출)가 정확히 무슨 뜻인가요?"`라는 질문이 나오기 시작할 때입니다. 모델에는 설명(Description)을 달 수 있지만, 분석 쿼리에는 달 수 없습니다.

셋 중 하나라도 참이라면 그 분석 쿼리는 더 이상 일회성 스크립트가 아니라 **인프라**입니다. 즉시 모델로 승격해야 합니다.

### 분석(Analysis)과 모델(Model)의 차이점

| **구분** | **분석 (analyses/)** | **모델 (models/marts/)** |
| --- | --- | --- |
| **저장 위치** | `analyses/` | `models/marts/` 등 |
| **물리화 (Materialization)** | 없음 (컴파일만 수행) | 설정 가능 (`view`, `table`, `incremental` 등) |
| **테스트** | 없음 | YAML에 선언한 모든 테스트 지원 |
| **설명 (Description)** | 불가 | `description:` 필드로 공식 문서화 |
| **메타데이터 (****`meta:`****,** **`tags:`****)** | 없음 | 지원 (담당자 지정, 개인정보 플래그, 선택 빌드용) |
| **계통도 (Lineage)** | 독립형 일회성 쿼리 | DAG의 정식 노드 (하위 모델이 `ref()` 가능) |
| **BI 도구 접근 여부** | 불가 | 가능 (실제 쿼리 가능한 테이블/뷰로 존재) |

승격은 단순히 파일을 다른 폴더로 옮기는 작업이 아닙니다. "이 SQL은 이제 분석 엔지니어링의 공식 관리 영역에 포함되며, 명확한 의미, 담당자, 테스트 규칙을 갖춘다"고 선언하는 행위입니다.

### CTE 리팩터링 패턴 — Import → Logic → Final

승격할 때는 코드를 정돈해야 합니다. dbt 커뮤니티에서는 **3단계 CTE 패턴**을 표준으로 사용합니다:

1. **Import CTE (최상단)**: 상위 `ref()` 또는 `source()` 하나당 1개의 CTE를 할당하여 원천 데이터를 그대로 가져옵니다 (`SELECT * FROM ref(...)`).
2. **Logic CTE (중간)**: JOIN, 집계(GROUP BY), 비즈니스 로직 변환을 수행합니다. 각 CTE에 계산 목적을 드러내는 이름을 부여합니다.
3. **Final CTE (최하단)**: 최종 결과를 정리하고, 파일 맨 끝은 항상 `SELECT * FROM final` 한 줄로 마무리합니다.

#### 이 구조를 사용하는 이유:

- 최상단 Import CTE 덕분에 **의존성이 한눈에 파악**됩니다. 리뷰어가 쿼리 본문을 훑지 않고도 어떤 모델이 인입되는지 바로 알 수 있습니다.
- 중간 Logic CTE를 통해 복잡한 비즈니스 계산 과정이 단계별로 분리됩니다.
- `final` CTE로 감싸두면 정렬, 필터, 컬럼 이름 변경 같은 후처리를 추가할 자리가 명확해집니다.

5줄짜리 간단한 모델이든 200줄짜리 복잡한 모델이든 구조는 동일하게 유지됩니다.

### YAML 메타데이터 — description, meta, tags

모델을 생성한 후에는 `_models.yml`에 메타데이터를 선언합니다:

- **`description`**: 사람이 읽는 설명문입니다. dbt 문서 사이트, dbt 메타데이터를 연동한 BI 도구, `manifest.json`에 노출됩니다.
- **`meta`**: 구조화된 Key/Value 쌍입니다. 담당자(`owner`), 개인정보 포함 여부(`pii`), 담당 팀, 긴급도, 알림 채널 등을 지정합니다.
- **`tags`**: 태그 문자열 배열입니다. 모델 선택 빌드용 단축키로 활용됩니다. (예: `dbt build --select tag:finance`)

`meta`나 `tags`가 없는 모델은 거버넌스 도구에서 추적할 수 없습니다. 두 속성을 갖춘 모델은 관리 가능해지며, `"매출 마트 담당자가 누구인가?"`라는 질문에 manifest 조회를 통해 즉시 답할 수 있습니다.

### 자주 발생하는 실수 (Common Pitfalls)

- **너무 이른 승격**: 모든 탐색용 SQL을 모델로 만들 필요는 없습니다. 반복해서 조회하는 소비자가 생겼을 때 승격하세요.
- **CTE 리팩터링 생략**: 쿼리를 그대로 복사하고 {% raw %}`{{ config(materialized='table') }}`{% endraw %}만 붙이는 것은 가독성을 해칩니다. 승격 시점의 5분 리팩터링이 가장 비용 효율적인 코드 정리 기회입니다.
- **`meta`****와** **`tags`** **누락**: 설명문만 적는 것으로 끝내지 마세요. 조직 규모가 커지면 장애 대응과 오케스트레이션을 위해 소유권 및 태그 정보가 필수적입니다.
- **기존 분석 쿼리 삭제**: `analyses/top_customers_by_revenue.sql`을 지우지 마세요. 해당 분석 쿼리는 "이 모델이 어떤 목적에서 출발했는가"를 보여주는 이력(Audit artifact) 역할을 합니다.

### 실습 진행 단계 (Exercise Walkthrough)

#### 1단계: 마트 모델 파일 생성

`dbt_project/models/marts/mart_customer_revenue.sql` 경로에 아래 SQL을 작성합니다:

{% raw %}
```sql
{{ config(materialized='table') }}

with

customers as (
    select * from {{ ref('dim_customers') }}
),

orders as (
    select * from {{ ref('fct_orders') }}
),

customer_revenue as (
    select
        c.customer_id,
        c.first_name,
        c.last_name,
        sum(o.amount) as lifetime_revenue,
        count(o.order_id) as lifetime_orders
    from customers c
    left join orders o on c.customer_id = o.customer_id
    group by c.customer_id, c.first_name, c.last_name
),

final as (
    select * from customer_revenue
    order by lifetime_revenue desc
)

select * from final
```
{% endraw %}

*검증 포인트:*

- `customers`와 `orders`는 상위 모델을 그대로 통과시키는 Import CTE입니다.
- 결과는 `final as (` 블록으로 감싸져 있으며, 파일 마지막은 반드시 `select * from final`로 끝납니다. 검증기가 `final as (` 문자열을 확인합니다.

#### 2단계: `_models.yml`에 메타데이터 및 테스트 정의 추가

`dbt_project/models/marts/_models.yml`을 열고 `models:` 하위에 새 블록을 추가합니다:

```yaml
  - name: mart_customer_revenue
    description: "Customer-grain lifetime revenue and order count, derived from fct_orders + dim_customers."
    config:
      meta:
        owner: data_eng
        pii: false
      tags:
        - revenue
        - finance
    columns:
      - name: customer_id
        description: "Stable customer identifier."
        tests:
          - unique
          - not_null
      - name: lifetime_revenue
        description: "Sum of fct_orders.amount across all orders for this customer."
```

*주의사항:*

- 들여쓰기는 기존 `fct_orders` 블록과 같은 레벨이어야 합니다.
- `customer_id`에 선언된 `unique`와 `not_null` 테스트를 통해 해당 마트가 고객 단위(Customer grain)의 고유성을 보장하는지 증명합니다.

#### 3단계: 신규 모델 실행 및 테스트

`dbt_project/` 디렉터리 내부에서 다음 명령어를 실행합니다:

```bash
cd dbt_project
dbt run --select mart_customer_revenue
dbt test --select mart_customer_revenue
```

두 명령 모두 에러 없이 종료되어야 합니다. 모델은 테이블 형태로 생성되고, 두 가지 무결성 테스트가 통과합니다.

#### 4단계: (선택) 태그 기반 빌드 테스트

새로 지정한 태그를 사용해 봅니다:

```bash
dbt build --select tag:finance
```

`finance` 태그가 붙은 신규 마트(및 동일 태그를 가진 다른 모델)만 선택적으로 다시 빌드됩니다.

#### 5단계: 검증

`v` 키를 눌러 검증을 수행합니다.

### 주요 실패 증상 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `path '.../mart_customer_revenue.sql' does not exist` | 파일 위치 오류입니다. `models/`가 아니라 `models/marts/` 경로에 생성하세요. |
| `file does not contain 'final as ('` | CTE 패턴 없이 평면적인 `SELECT`를 작성했습니다. `final as (` 블록으로 감싸고 맨 끝을 `select * from final`로 수정하세요. |
| `relation "dim_customers" does not exist` | `dbt run`은 기본 타깃(`dev`)을 바라봅니다. 이전 실습 이후 `dev.duckdb`가 비어있다면 `dbt build`(플래그 없이)를 먼저 실행하세요. |
| `model has 0 tests, expected ≥2` | `tests:` 블록이 `customer_id` 컬럼 아래가 아닌 엉뚱한 위치에 들여쓰기되었거나, 모델명이 YAML과 일치하지 않는 경우입니다. |
| `file does not contain 'meta:' or 'tags:'` | `config:` 블록을 누락했습니다. `meta:`와 `tags:`는 모델의 `config:` 키 하위에 작성해야 합니다. |
