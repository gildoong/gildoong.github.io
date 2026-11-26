---
title: "dbt 모델링 (2) — Intermediate 모델과 Fact 테이블 설계"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, intermediate, fact-table, marts, data-modeling, data-engineering]
description: "복잡한 조인과 집계를 분리하는 Intermediate 레이어와 최종 비즈니스 마트인 Fact 테이블(fct_) 설계 방법을 정리한다."
---

현재 세 개의 Staging 모델(`stg__customers`, `stg__orders`, `stg__payments`)이 준비되어 있습니다. 다음 실습에서는 이들을 조인하는 팩트(Fact) 테이블인 `fct_orders`를 구축합니다. 하지만 그전에 어느 레이어에도 깔끔하게 들어맞지 않는 작업이 하나 있습니다. 바로 결제(Payments) 데이터를 주문(Order)당 1개의 행으로 롤업(Roll-up, 집계)하는 작업입니다.

이 작업은 세 번째 모델 레이어인 Intermediate(중간 계층)에 속합니다.

![image](/assets/img/posts/dbt-08-intermediate-models-fact-table/img-01.png)

### Intermediate 모델이란 무엇인가

Intermediate(`int_*`) 모델은 다음과 같은 특징을 갖는 변환 작업입니다:

- **Staging과 다른 데이터 단위(Grain)로 변경:** 예를 들어 개별 결제 건을 주문당 하나의 행으로 바꿉니다. Staging 레이어는 원본 소스와 1:1 관계를 유지해야 하므로, 어떤 형태의 집계든 들어가는 순간 Staging 자격을 잃습니다.
- **비즈니스 질문에 바로 답하지 않음:** 분석가가 실제로 조회하는 대상은 팩트(Fact)나 디멘션(Dimension) 테이블입니다. Intermediate는 팩트 모델을 더 쉽게 작성하고 읽을 수 있도록 돕는 디딤돌 역할을 합니다.
- **재사용성:** 특정 로직이 다운스트림(하류)의 여러 모델에서 사용된다면, 이를 Intermediate로 분리하여 중복을 방지합니다.

이번 실습의 예시: `stg__payments`(113개 행, 결제 1건당 1개 행)를 `order_id` 기준으로 묶어 주문당 1개의 행으로 집계하는 작업이 정확히 여기에 해당합니다. 분석가가 직접 쿼리할 데이터는 아니지만, `fct_orders`가 조인해야 하는 대상입니다. Intermediate 모델이 없다면 `fct_orders.sql` 내부에 CTE(공통 테이블 표현식)로 인라인 작성해야 합니다. 사용하는 곳이 하나뿐이라면 괜찮지만, 두 번째 사용처가 생기는 순간 관리가 까다로워집니다.

### 위치 선정

`models/intermediate/` 폴더 내부에 위치하며, `models/staging/`이나 `models/marts/`의 하위가 아닌 **동등한 형제(Peer) 위치**에 둡니다. 폴더 구조는 DAG(비순환 방향 그래프) 흐름을 그대로 반영합니다. 데이터는 `sources → staging → intermediate → marts` 순으로 위에서 아래로 흐르며, 디렉터리 트리 역시 같은 순서로 읽힙니다.

1. **범위(Scope)를 한눈에 파악:** Intermediate는 Marts를 보조하지만 Marts 자체는 아닙니다. 별도 폴더에 분리해 두면 구분이 명확해집니다. `marts/intermediate/` 형태로 중첩하면 운영 환경용 팩트/디멘션 테이블 옆에 작업 중인 중간 단계가 뒤섞이게 됩니다.
2. **깔끔한 설정(Config) 관리:** 각 레이어는 `dbt_project.yml`에서 자체 블록을 가집니다(`staging: view`, `intermediate: view`, `marts: table`). 따라서 한 레이어의 설정을 바꿔도 다른 레이어에 영향을 주지 않습니다.

과거 프로젝트에서는 `models/marts/intermediate/`처럼 Marts 안에 중첩하는 방식을 종종 볼 수 있었으나, 최신 dbt-labs 표준 프로젝트는 동등한 형제 디렉터리 구조를 사용하므로 이 방식을 따릅니다.

### 모델의 형태

아래 실습 가이드에는 `models/intermediate/int_order_payments.sql`의 전체 SQL이 포함되어 있습니다. 코드는 단순하지만 모든 요소가 명확한 역할을 합니다:

- {% raw %}`{{ ref('stg__payments') }}`{% endraw %}: 소스가 아니라 Staging 모델을 참조합니다. Intermediate 모델은 항상 Staging의 다운스트림에 위치합니다.
- `group by order_id`: 113개의 결제 행을 주문별 99개 행으로 압축합니다.
- `sum(amount) + count(*)`: 팩트 테이블에서 필요로 하는 두 가지 집계값, 즉 주문당 총 결제 금액과 해당 주문에 발생한 결제 이벤트 횟수를 계산합니다.

결과 스키마: `(order_id, total_amount, payment_count)`. 총 3개 컬럼, 약 99개 행입니다.

### 왜 CTE 대신 별도 모델로 분리할까?

물론 CTE로 작성할 수도 있습니다. `fct_orders.sql` 안에 다음과 같이 작성해도 동작합니다:

{% raw %}
```sql
with payments_by_order as (
    select order_id, sum(amount) as total_amount, count(*) as payment_count
    from {{ ref('stg__payments') }}
    group by order_id
)
select … from {{ ref('stg__orders') }} o
left join payments_by_order p on p.order_id = o.order_id
```
{% endraw %}

단일 모델에서만 쓴다면 CTE가 더 짧고 간단합니다. 하지만 이를 Intermediate 모델로 승격시켜야 하는 이유는 그 이후의 상황 때문입니다:

- **두 번째 사용처 등장:** 예를 들어 `fct_customer_lifetime_value`에서도 주문당 총 지출액이 필요할 수 있습니다. CTE를 쓰면 복사-붙여넣기를 해야 하지만, `int_order_payments`가 있다면 `ref()`로 참조만 하면 됩니다. 두 쿼리가 동일한 정의를 공유하므로 로직 파편화(Drift)가 발생하지 않습니다.
- **테스트:** 일반적인 테스트(`unique`, `not_null` 등)는 CTE가 아니라 모델 단위에 적용됩니다. 롤업된 결제 데이터에서 `order_id`가 고유(Unique)해야 한다면, 그 테스트는 `int_order_payments`에 붙어야 합니다.
- **구체화(Materialization):** CTE는 매번 재실행됩니다. 반면 Intermediate 모델은 테이블로 구체화하여 한 번 빌드한 뒤 재사용할 수 있습니다. 99개 행짜리 집계에서는 차이가 없겠지만, 1억 개 행 규모라면 몇 분과 몇 밀리초의 성능 차이를 만듭니다.
- **가독성:** `fct_orders.sql` 코드가 200줄에 달할 때는 집계 로직보다 순수한 조인(Join) 구조만 깔끔하게 보이는 편이 좋습니다. Intermediate 모델은 "주문별로 롤업된 결제 데이터"라는 명확한 단위를 제공하므로 팩트 모델의 `FROM` 절이 자연스럽게 읽힙니다.

**기본 원칙:** CTE를 처음 작성할 때가 아니라, **같은 CTE를 두 번째로 다시 작성해야 할 때** Intermediate 모델로 분격시키세요.

### 자주 하는 실수

- **Staging 대신 소스를 직접 조인하는 경우:** {% raw %}`from {{ source('stripe', 'raw_payments') }}`{% endraw %}를 써도 실행은 되지만, `stg__payments`에 작성해 둔 센트(Cent) → 달러(Dollar) 단위 변환 로직을 건너뛰게 됩니다. 항상 Staging을 거쳐야 합니다.
- **`group by`** **누락:** 이를 빠뜨리면 전체 테이블 단위의 `sum()`이 적용되어 결제 건마다 1개 행이 반환되거나, DuckDB 엔진에 따라 오류가 발생하거나 엉뚱한 결과가 나옵니다.
- **모델 이름을** **`int_payments`****로 지정:** 이름은 모델의 위치뿐 아니라 모델이 담고 있는 데이터의 의미를 설명해야 합니다. `int_order_payments`는 "주문 단위로 롤업된 결제 데이터"라는 의미를 명확히 전달하지만, `int_payments`는 모호합니다(어떤 단위로 롤업되었는지 불명확).

### 단계별 실습 가이드

1. 프로젝트 루트 디렉터리에서 `intermediate` 폴더(`staging/` 및 `marts/`와 동등한 위치)와 새 모델 파일을 생성합니다:
   ```bash
   mkdir -p models/intermediate
   touch models/intermediate/int_order_payments.sql
   ```
2. `int_order_payments.sql` 파일에 다음 내용을 붙여넣습니다:
   {% raw %}
```sql
   select
       order_id,
       sum(amount)              as total_amount,
       count(*)                 as payment_count
   from {{ ref('stg__payments') }}
   group by order_id
   ```
{% endraw %}

   **주목할 점 3가지:**

   - {% raw %}`{{ ref('stg__payments') }}`{% endraw %}: Intermediate 모델은 소스가 아닌 Staging을 `ref()`로 참조합니다. Staging에 작성했던 `amount / 100.0` 변환이 이미 적용되어 있으므로 센트가 아닌 달러 단위 데이터가 넘어옵니다.
   - `group by order_id`: 113개의 결제 행을 99개의 고유 주문 행으로 압축합니다.
   - 상단에 {% raw %}`{{ config(...) }}`{% endraw %} 블록이 없음: `dbt_project.yml`에 별도의 `intermediate:` 설정이 없으면 기본값인 뷰(View)로 생성됩니다. 뷰는 디버깅 중 재계산 비용이 적고 웨어하우스 스토리지를 신경 쓸 필요가 없어 Intermediate 레이어의 표준 권장 사항입니다.
3. 모델을 빌드합니다:
   ```bash
   cd dbt_project
   dbt run --select int_order_payments
   ```

   초록색 라인이 1개 출력되어야 합니다. `stg__payments`가 최신 상태가 아니라면 dbt가 자동으로 먼저 재빌드합니다.

![image](/assets/img/posts/dbt-08-intermediate-models-fact-table/img-02.png)

4. 결과가 올바른지 점검합니다:
   ```bash
   dbt show --select int_order_payments --limit 5
   ```

   5개 행, 3개 컬럼이 출력되며, 총액이 센트가 아닌 달러 형식(예: 2600이 아닌 26.00)으로 표시되어야 합니다.

   ```txt
   duckdb ../database/dev.duckdb -c "select count(*) from int_order_payments"
   ```

   `raw_payments`의 고유 `order_id` 개수에 맞춰 **99**가 출력되어야 합니다.

5. `v`를 누릅니다.

### 검증기(Verifier) 확인 항목

- `dbt run --select int_order_payments` 명령어가 에러 없이 종료(Exit code 0)되는지 확인
- `dev.duckdb`에 `int_order_payments` 테이블(뷰)이 존재하는지 확인
- `select count(*) from int_order_payments` 실행 결과가 99인지 확인 (`group by`가 결제 데이터를 주문 단위로 잘 압축했는지 점검)
- `select count(distinct order_id) from int_order_payments` 실행 결과가 99인지 확인 (행마다 `order_id`가 고유한지 점검)
- `payment_count` 및 `total_amount` 컬럼이 존재하는지 확인

### 주요 오류 및 해결 방법

| **증상** | **해결 방법** |
| --- | --- |
| **Compilation Error:** Model 'int_order_payments' depends on a node named 'stg__payments' which was not found | 이전 실습을 건너뛰었거나(`stg__payments`가 없음), 언더스코어를 하나만 써서 `ref('stg_payments')`로 잘못 입력했을 수 있습니다. `models/staging/`에 있는 모델 이름을 확인하세요. |
| 행 수가 99가 아닌 113으로 나옴 | `group by order_id`가 누락되었거나, `count(*)`가 잘못된 집계 단위에 적용되었습니다. |
| `total_amount` 값이 너무 큰 정수로 나옴 | 센트 → 달러 변환이 적용되지 않았습니다. `stg__payments`에 `amount / 100.0` 처리가 되어 있는지 확인하세요. Intermediate 모델은 Staging이 전달한 값을 그대로 합산할 뿐입니다. |
| **Binder Error:** column "order_id" must appear in the GROUP BY clause | `SELECT` 목록에 집계되지도 않고 `GROUP BY`에도 포함되지 않은 컬럼이 있습니다. `GROUP BY`에 추가하거나 `min()`, `max()`, `sum()` 등의 집계 함수로 감싸세요. |

## 팩트(Fact) 테이블 — 분석가가 실제로 쿼리하는 데이터

![image](/assets/img/posts/dbt-08-intermediate-models-fact-table/img-03.png)

세 개의 Staging 모델과 하나의 Intermediate 모델이 준비되었지만, 이들은 대시보드나 BI 툴에서 직접 연결해 조회하는 대상이 아닙니다. 팩트(Fact) 테이블이야말로 분석가가 `SELECT * FROM`을 실행해 원하는 답을 얻는 모델입니다. 복잡한 조인이 이미 해결되어 있고, 사람이 읽기 쉬운 컬럼명을 가지며, 데이터 단위(Grain)가 의도적으로 설계되어 있습니다.

이번 실습에서는 분석가가 "누가, 무엇을, 언제, 얼마에 주문했는가?"라는 질문에 답할 수 있도록 모든 필수 컬럼을 갖춘 주문당 1개 행의 팩트 테이블 `fct_orders`를 구축합니다.

### Fact vs Dimension

데이터 웨어하우스의 핵심 용어 정리:

- **Fact(팩트)는 '이벤트(사건)'입니다.**
  - 예: 주문, 세션, 금융 거래, 페이지 조회수
  - 데이터 단위(Grain)는 "행당 1개의 이벤트"입니다. `fct_orders`는 주문당 1개 행, `fct_payments`는 결제당 1개 행을 가집니다.
  - 컬럼은 주로 수치형 측정값(금액, 건수, 소요 시간 등)과 외부 차원 테이블을 가리키는 외래 키(Foreign Key)로 구성됩니다.
- **Dimension(디멘션, 차원)은 '대상(사물/사람)'입니다.**
  - 예: 고객, 제품, 매장 위치
  - 데이터 단위(Grain)는 "행당 1개의 대상"입니다. `dim_customers`는 고객당 1개 행을 가집니다.
  - 컬럼은 주로 속성 정보(이름, 등급, 지역 등)로 구성됩니다.

Stage 1에서 이미 하나의 디멘션(`dim_customers`)을 구축했습니다. 이번 실습에서는 이에 대응하는 팩트를 추가하며, 이 둘의 조합이 일반적인 비즈니스 분석 쿼리의 핵심 대상이 됩니다.

### 데이터 단위(Grain)를 가장 먼저 정의할 것

팩트 모델을 작성할 때 가장 어려운 부분은 SQL 작성이 아니라 데이터의 단위(Grain)를 결정하는 것입니다. "한 행이 정확히 무엇을 나타내는가?"를 잘못 정의하면 행 수가 왜곡됩니다(조인 팬아웃 발생, 집계 중복 계산, 외래 키 유일성 훼손 등).

이번 모델의 단위는 "주문 1건당 1개 행"입니다. 즉:

- `stg__orders`가 기준 테이블(Driving Table)이 되며, 이 테이블의 행 수가 최종 팩트 테이블의 행 수를 결정합니다.
- 다른 모든 테이블은 `LEFT JOIN`으로 결합됩니다. 조인 과정에서 행 수가 늘어나서는(Fan-out) 안 됩니다. 고객 정보는 주문당 1명이므로 1:1로 결합되고, 결제 정보 역시 이전 실습에서 주문당 1개 행으로 미리 압축해 둔 `int_order_payments`를 사용하므로 1:1 조인이 유지됩니다.
- 만약 113개 행을 가진 원본 `stg__payments`를 직접 조인했다면 최종 행 수가 113개로 늘어났을 것입니다. 이것이 바로 직전 단계에서 Intermediate 모델을 만든 이유입니다.

> **유용한 자가 점검:** 빌드 완료 후 `SELECT COUNT(*) FROM fct_orders`의 결과는 반드시 `SELECT COUNT(*) FROM stg__orders`와 정확히 같아야 합니다. 검증기 역시 이 조건을 검사합니다.

### 팩트 테이블 구성 요소

`models/marts/fct_orders.sql`에 들어갈 전체 SQL의 핵심 구성 요소입니다:

- {% raw %}`{{ ref('stg__orders') }} o`{% endraw %}: 기준 테이블(Driving table)입니다. 가독성을 위해 `o`라는 별칭(Alias)을 부여했습니다.
- `LEFT JOIN … customers USING (customer_id)`: 모든 주문에는 고객이 있으므로 `INNER JOIN`을 써도 동작하지만, `LEFT JOIN`이 훨씬 안전합니다. 업스트림에서 고객 데이터가 유실되더라도 주문 전체가 조용히 증발하는 대신 `NULL` 값으로 남아 문제를 파악할 수 있습니다.
- `LEFT JOIN … int_order_payments USING (order_id)`: 아직 결제가 발생하지 않은 주문은 결제 관련 컬럼이 `NULL`로 채워집니다. `coalesce(…, 0)` 처리를 통해 보고서에 `NULL` 대신 0이 표시되도록 분석가의 편의를 돕습니다.
- `USING (customer_id)`: 조인 대상 양쪽 테이블의 컬럼명이 동일할 때 사용하는 DuckDB/SQL 문법입니다. `ON o.customer_id = c.customer_id`와 동일하며, 컬럼명이 일치할 때 코드를 더 간결하게 만들어 줍니다.
- 상단에 {% raw %}`{{ config(...) }}`{% endraw %} 블록 없음: 이 모델은 `models/marts/` 경로에 있으므로 `dbt_project.yml`의 `+materialized: table` 설정을 그대로 상속받습니다. 팩트 테이블은 한 번 빌드한 후 자주 조회되므로 거의 항상 테이블(Table) 형태로 구체화합니다.

### 조인 순서의 중요성

기준 테이블을 맨 앞(`FROM` 절)에 두고, 디멘션과 집계 테이블을 뒤따라 `LEFT JOIN`하는 것은 데이터 모델링의 중요한 원칙입니다.

반대로 `int_order_payments`에서 시작해 주문 테이블을 조인하면, 아직 결제가 이뤄지지 않은 주문 데이터가 팩트 테이블에서 통째로 누락됩니다. 주문 테이블을 맨 앞에 두어야 결제가 없는 주문도 살아남아 `coalesce(…, 0)`을 통해 결제액 0원으로 정상 기록될 수 있습니다.

> **기본 규칙:** 내가 목표로 하는 데이터 단위(Grain)를 가진 테이블을 기준(Driving)으로 삼고, 나머지 테이블은 단순 참조(Lookup)로 조인하세요.

### 자주 발생하는 실수

- **데이터 단위 폭발(Grain Explosion):** 집계되지 않은 113개 행의 `stg__payments`를 직접 조인하면 행 수가 99개에서 113개로 부풀려집니다.
- **`LEFT JOIN`** **대신** **`INNER JOIN`** **사용:** 행이 조용히 누락됩니다. `fct_orders`의 행 수가 `stg__orders`보다 적다면 어딘가에서 행이 필터링된 것이며, 대개 `INNER JOIN`이 원인입니다.
- **`COALESCE`** **누락:** 분석가가 총액 합계(`sum(amount)`)를 구할 때 결제가 없는 일부 주문으로 인해 `NULL` 결과나 예기치 않은 오류를 겪을 수 있습니다. 다운스트림에서 버그를 잡는 것보다 마트 레이어에서 미리 0으로 채워두는 편이 좋습니다.
- **`USING (id)`** **컬럼명 불일치:** `USING` 구문은 양쪽 테이블의 컬럼명이 완벽히 같을 때만 작동합니다. 이름이 다르면 `ON a.x = b.y`로 명시해야 합니다.

### 단계별 실습 가이드

1. `dbt_project/models/marts/fct_orders.sql` 파일을 생성하고 아래 코드를 작성합니다:
   {% raw %}
```sql
   select
       o.order_id,
       o.customer_id,
       c.first_name,
       c.last_name,
       o.order_date,
       o.status,
       coalesce(p.total_amount, 0)  as amount,
       coalesce(p.payment_count, 0) as payment_count
   from {{ ref('stg__orders') }} o
   left join {{ ref('stg__customers') }}     c using (customer_id)
   left join {{ ref('int_order_payments') }} p using (order_id)
   ```
{% endraw %}

   **작성 시 체크포인트:**

   - `stg__orders`가 주문당 1행이라는 데이터 단위를 결정하는 기준 테이블입니다. 다른 두 모델은 `LEFT JOIN`됩니다.
   - `coalesce(…, 0)`: 분석가가 `NULL` 예외 처리를 직접 하지 않도록 기본값을 방어적으로 지정합니다.
   - `using (...)`: Stage 2에서 컬럼명을 통일해 두었기 때문에 간결하게 사용할 수 있습니다.
   - 상단 설정 블록 없음: `models/marts/` 경로에 의해 자동으로 `table` 구체화가 적용됩니다.
2. 전체 파이프라인 체인을 빌드합니다:
   ```txt
   cd dbt_project
   dbt run --select +fct_orders
   ```

   `+` 접두사는 "이 모델과 이에 필요한 모든 업스트림 모델"을 의미합니다. dbt가 의존성 순서(DAG)에 따라 필요한 이전 모델들을 먼저 빌드한 뒤 `fct_orders`를 생성합니다.

   출력 결과에서 4개의 노드(`stg__customers`, `stg__orders`, `stg__payments`, `int_order_payments`)에 이어 `fct_orders`까지 총 5개의 초록색 성공 메시지를 확인할 수 있습니다.

![image](/assets/img/posts/dbt-08-intermediate-models-fact-table/img-04.png)

3. 행 수가 `stg__orders`와 정확히 일치하는지 점검합니다:
   ```bash
   duckdb ../database/dev.duckdb -c "
     select
       (select count(*) from stg__orders)   as orders_count,
       (select count(*) from fct_orders)    as fact_count;
   "
   ```

   두 수치 모두 **99**가 나와야 합니다. `fact_count`가 더 크다면 조인 팬아웃(intermediate 대신 staging을 직접 조인했을 가능성)이 발생한 것이고, 더 작다면 `INNER JOIN`으로 행이 유실된 것입니다.

4. 몇 개 행의 데이터를 눈으로 직접 확인합니다:
   ```bash
   dbt show --select fct_orders --limit 5
   ```

   각 행마다 고객 이름, 달러 단위 금액(예: 26.00), 결제가 존재하는 주문의 경우 1~3 사이의 `payment_count`가 정상적으로 표시되는지 확인합니다.

5. `v`를 누릅니다.

### 검증기(Verifier) 확인 항목

- `dbt run --select +fct_orders` 명령어가 오류 없이 정상 종료(Exit code 0)되는지 확인
- `dev.duckdb`에 `fct_orders` 테이블이 생성되었는지 확인
- `select count(*) from fct_orders`의 결과가 `select count(*) from stg__orders`와 동일한지 확인 (팬아웃 및 행 누락 여부 검증)
- 올바른 스키마(`order_id`, `customer_id`, `first_name`, `last_name`, `order_date`, `status`, `amount`, `payment_count`)를 갖추고 있는지 확인

### 주요 오류 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Compilation Error:** Model 'fct_orders' depends on a node named 'int_order_payments' which was not found | 이전 단계 실습을 완료하지 않아 `int_order_payments` 모델이 없습니다. 이전 단계로 돌아가 모델을 생성하세요. |
| `fct_orders` 행 수가 99가 아닌 113으로 나옴 | `int_order_payments` 대신 집계되지 않은 `stg__payments`를 직접 조인했습니다. Intermediate 모델을 조인하도록 수정하세요. |
| `fct_orders` 행 수가 99 미만으로 나옴 | `INNER JOIN`으로 인해 데이터가 필터링되었습니다. `customers` 및 `payments` 조인 구문을 모두 `LEFT JOIN`으로 변경하세요. |
| **Binder Error:** Reference to column "customer_id" is ambiguous | `USING (customer_id)`는 양쪽 테이블의 컬럼명이 완벽히 일치해야 합니다. 이전 단계에서 Staging 컬럼명 변경을 빠뜨렸다면 `ON o.user_id = c.customer_id`로 명시하거나 Staging 모델의 alias를 수정하세요. |

### 통과 후 단계

`n`을 누르세요. 이것으로 Stage 2의 핵심 데이터 모델링 레이어 작성이 완료되었습니다. 남은 두 실습에서는 dbt CLI 도구인 `dbt build`(통합 빌드 명령어)와 `dbt docs`(데이터 리니지 및 문서화 사이트)를 다룹니다.
