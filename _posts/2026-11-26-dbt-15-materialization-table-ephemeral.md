---
title: "dbt Materialization (1) — View, Table, Ephemeral 비교와 선택 기준"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, materialization, view, table, ephemeral, data-engineering]
description: "dbt의 기본 Materialization 전략인 View, Table, Ephemeral의 동작 원리와 성능·비용 트레이드오프를 정리한다."
---

### dbt 모델 저장 방식: 머티리얼라이제이션 (Materializations)

dbt의 모든 모델은 기본적으로 `SELECT` 쿼리입니다. 빌드 시 dbt가 던지는 핵심 질문은 "이 쿼리 결과를 어떻게 저장하고 다룰 것인가?"이며, 그에 대한 설정값이 바로 Materialization입니다.

![image](/assets/img/posts/dbt-15-materialization-table-ephemeral/img-01.png)

### 1. 5가지 머티리얼라이제이션 한눈에 보기

| **Materialization** | **실행 시 dbt 동작** | **저장 위치** | **조회 성능 (Read)** | **빌드 비용 (Build)** | **선택 기준** |
| --- | --- | --- | --- | --- | --- |
| **view** | `create or replace view ...` | 웨어하우스 객체 (SQL 쿼리를 가리키는 포인터) | 느림 (조회할 때마다 쿼리 재실행) | 빠름 (데이터 이동 없음) | 기본 시작점. 가벼운 staging 계층, 단순 변환 작업. |
| **table** | `create or replace table ... as ...` | 웨어하우스 객체 (물리적인 행 데이터) | 빠름 | 대용량 데이터 시 느림 | Marts 계층, BI 툴에서 직접 조회하는 모델, 빈번히 호출되는 모델. |
| **ephemeral** | 아무것도 생성 안 함 (다운스트림 모델의 CTE로 인라인 삽입) | 웨어하우스에 저장되지 않음 | 해당 없음 | 없음 (무료) | 1~2개 하위 모델에서만 쓰이는 가벼운 중간(intermediate) 로직. |
| **materialized_view** | `create materialized view ...` (웨어하우스가 갱신 관리) | 웨어하우스 객체 | 빠름 | 웨어하우스 정책에 따른 자동 갱신 | Snowflake, BigQuery, Postgres 등 지원 환경 (DuckDB 미지원). |
| **incremental** | 최초 실행: `create as ...` 이후 실행: 새로운 행만 `insert` | 웨어하우스 테이블 | 빠름 | 이후 실행 시 저렴함 | 대규모 단방향 추가(append-only) 이벤트 테이블, 전체 재빌드가 너무 느려졌을 때. |

### 2. 머티리얼라이제이션 설정 우선순위

설정 위치는 3곳이며, 아래로 갈수록 우선순위가 높아집니다.

1. **`dbt_project.yml`** **폴더 기본값 (가장 낮음)**
   - 예: `staging:` 폴더는 `+materialized: view`로 일괄 지정
2. **YAML 스키마 파일의** **`config`** **속성 (중간)**
   - 모델 정의 아래에 `config: { materialized: table }` 형태로 지정
3. **SQL 파일 최상단의** **{% raw %}`{{ config() }}`{% endraw %}** **블록 (가장 높음, 최우선 적용)**
   - 파일 내 작성된 설정이 위의 두 설정을 모두 덮어씁니다.

{% raw %}
```sql
{{ config(materialized='table') }}

select ... from {{ ref('foo') }}
```
{% endraw %}

> **작동 원리:** dbt는 모델 파일을 파싱해 이 블록을 읽고, `target/manifest.json` 파일의 `nodes.<unique_id>.config.materialized` 경로에 저장합니다. 검증기(verifier)는 이 값을 기준으로 검사합니다.

### 3. 왜 `view`가 기본값인가?

뷰는 단순한 저장된 쿼리이므로 dbt가 빌드하기에 **가장 비용이 적게 듭니다.** 테이블(`table`)로 전환해야 하는 상황은 명확한 성능 이슈가 있을 때뿐입니다.

- BI 툴에서 조회할 때마다 쿼리가 재실행되어 사용자 대기 시간이 길어질 때
- 해당 모델을 참조하는 다운스트림(하위) 모델이 많아, 매번 연산하기보다 물리 테이블에 한 번 써두고 읽는 것이 유리할 때

성능상의 명확한 이유가 없다면 무작정 테이블로 만들지 말고 **뷰(****`view`****)로 시작해 필요할 때 승격**하는 것이 좋습니다.

### 4. `ephemeral`의 실제 동작 방식

`ephemeral` 모델은 웨어하우스에 어떠한 객체(테이블, 뷰 등)도 남기지 않습니다. `information_schema.tables`에도 나타나지 않습니다.

다운스트림 모델에서 {% raw %}`{{ ref('the_ephemeral') }}`{% endraw %}로 호출하면, 컴파일된 SQL 내부에 **CTE(****`WITH`** **절)** 형태로 인라인 삽입됩니다.

```sql
-- 컴파일 결과 예시 (stg_a -> int_b(ephemeral) -> fct_c)
with __dbt__cte__int_b as (
    select ... from "main"."stg_a" ...
)
select ... from __dbt__cte__int_b ...
```

- **장점:** 웨어하우스가 불필요한 테이블로 어질러지지 않고, 중간 모델을 빌드하는 비용이 없습니다.
- **단점:** 디버깅 시 웨어하우스에서 직접 쿼리해볼 수 없으며, 일반 컬럼 테스트(`unique`, `not_null` 등)를 붙일 수 없습니다 (실제 쿼리할 물리 객체가 없기 때문).
- **규칙:** 참조하는 모델이 2개를 넘어가거나 디버깅 시 직접 조회가 필요하다면 일반 `view`나 `table`로 전환하세요.

### 5. `incremental`의 실제 동작 방식

이벤트 로그, 스트림 데이터처럼 **데이터가 계속 쌓이는 대규모 테이블**에 적합한 전략입니다.

{% raw %}
```sql
{{ config(materialized='incremental') }}

select * from {{ ref('events_raw') }}

{% if is_incremental() %}
where event_time > (select max(event_time) from {{ this }})
{% endif %}
```
{% endraw %}

`is_incremental()` 매크로는 다음 조건을 모두 만족할 때만 `true`를 반환합니다.

1. 대상 테이블이 웨어하우스에 이미 존재함
2. 실행 시 `-full-refresh` 옵션을 전달하지 않음
3. 모델 설정이 `materialized='incremental'`임

- **최초 실행:** `is_incremental()`이 `false`가 되어 WHERE 필터를 건너뛰고 전체 데이터를 대상으로 `create table ... as select`를 수행합니다.
- **이후 실행:** `is_incremental()`이 `true`가 되어 필터가 활성화되고, 새로 들어온 행만 `insert into` (또는 전략에 따라 merge/upsert) 합니다.

> `incremental`은 웨어하우스의 현재 상태에 따라 **SQL 쿼리 형태 자체가 달라지는 유일한 머티리얼라이제이션**입니다.

### 6. 자주 하는 실수 (Pitfalls)

- **조회가 빠르다는 이유로 모든 곳에** **`table`** **남발:** 테이블은 dbt를 실행할 때마다 전체 재구축됩니다. 30초마다 조회되는 모델이 5분 걸려 빌드되는 것은 합당하지만, 하루에 한 번 조회되는 모델을 30분씩 들여 매번 재구축하는 것은 비용 낭비입니다.
- **`ephemeral`** **모델에 제네릭 테스트 작성:** `ephemeral`은 실제 테이블 객체가 없으므로 `unique`, `not_null` 테스트를 붙일 수 없습니다. 테스트가 필요하다면 최소 `view` 이상이어야 합니다.
- **{% raw %}`{{ config() }}`{% endraw %}** **블록을** **`SELECT`****문 아래에 배치:** 반드시 파일의 **최상단**에 위치해야 합니다. 쿼리 아래에 두면 단순 텍스트로 취급되어 dbt가 설정을 인식하지 못합니다.

### **Override the folder default — make** **`int_order_payments`** **a table**

현재 `int_order_payments` 모델은 뷰(View)로 생성되고 있습니다. `dbt_project.yml`에 `staging`과 `marts`에 대한 머티리얼라이제이션만 정의되어 있고 `intermediate/` 폴더 설정은 누락되어 있어, dbt의 자체 기본값인 `view`가 적용되었기 때문입니다.

이번 실습은 특정 단일 모델의 저장 방식을 SQL 인라인 설정을 통해 테이블(`table`)로 재정의(Override)하는 방법을 익히는 과정입니다.

### 머티리얼라이제이션 우선순위 규칙

dbt는 아래 4단계 순서로 설정을 확인하며, **번호가 클수록 우선순위가 높아 앞선 설정을 덮어씁니다.**

1. **dbt 기본 내장값** → `view`
2. **`dbt_project.yml`** **설정** → `models: dbt_project: <폴더명>: +materialized: <타입>`
3. **YAML 스키마 파일 설정** → `config: { materialized: ... }`
4. **SQL 파일 최상단 설정** → {% raw %}`{{ config(materialized='...') }}`{% endraw %} (최우선 적용)

SQL 파일 안에 직접 적는 4번 방식은 코드와 설정이 한곳에 있어 가독성이 가장 좋기 때문에 실무에서 단일 모델을 오버라이드할 때 가장 널리 쓰입니다.

> **작동 원리:** {% raw %}`{{ config(...) }}`{% endraw %}는 쿼리 실행 결과로 출력되는 일반 Jinja 표현식이 아니라 dbt가 실행 전 모델을 파싱할 때 읽어내는 **메타데이터**입니다. 따라서 반드시 파일 최상단(`SELECT` 이전)에 위치해야 합니다.

### 실제 데이터 환경에서 이것이 중요한 이유

- **뷰(View)의 한계:** 뷰는 조회할 때마다 내부 SQL(집계 연산)을 매번 다시 실행합니다. 99건 수준의 작은 데이터는 차이가 없지만, **1억 건의 결제 데이터를 8,000만 건의 주문 데이터로 집계하는 쿼리**라면 하위 모델(`fct_orders`)이나 BI 도구에서 호출할 때마다 막대한 연산 비용과 대기 시간이 발생합니다.
- **테이블(Table)의 이점:** dbt 빌드 시점에 무거운 집계 연산을 단 한 번만 수행해 물리 디스크에 기록합니다. 이후 downstream 쿼리들은 이미 집계된 결과를 빠르게 읽기만 하면 됩니다.
- **결정 기준:** 뷰 뒤에 있는 SQL이 무겁고, 그 결과를 자주 조회한다면 테이블로 승격하세요.

### 실습 진행 단계 (Step-by-Step)

#### 1. SQL 파일 수정

`dbt_project/models/intermediate/int_order_payments.sql` 파일을 열고, **맨 첫 줄**에 `config` 블록을 추가합니다.

{% raw %}
```sql
{{ config(materialized='table') }}

select
    order_id,
    sum(amount)              as total_amount,
    count(*)                 as payment_count
from {{ ref('stg__payments') }}
group by order_id
```
{% endraw %}

#### 2. 모델 재실행

변경된 설정을 웨어하우스(DuckDB)에 반영하기 위해 실행합니다.

```bash
cd dbt_project
dbt run --select int_order_payments
```

*실행 로그에* *`create or replace table ...`* *문이 수행되며 초록색 성공 라인이 나타납니다.*

![image](/assets/img/posts/dbt-15-materialization-table-ephemeral/img-02.png)

#### 3. 웨어하우스 객체 타입 확인

DuckDB CLI에서 객체 형태가 `VIEW`에서 `BASE TABLE`로 바뀌었는지 확인합니다.

```txt
duckdb ../database/dev.duckdb -c "select table_type from information_schema.tables where table_name='int_order_payments'"
```

*출력 결과:* *`BASE TABLE`*

#### 4. 매니페스트 확인 (선택 사항)

`target/manifest.json` 파일 내 `nodes."model.dbt_project.int_order_payments".config.materialized` 값이 `"table"`로 변경되었는지 확인합니다.

#### 5. 검증 완료

터미널에서 `v`를 눌러 채점을 진행합니다.

### 주요 실패 원인 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **`expected 'table', got 'view'`** | 1) {% raw %}`{{ config(...) }}`{% endraw %} 블록을 `select`문 아래에 작성했는지 확인하세요 (반드시 최상단). 2) `materialized='table'` 따옴표나 철자 오타를 확인하세요. |
| **`Compilation Error: 'config' is not callable`** | 대소문자 또는 문법 오류입니다. 정확히 소괄호를 포함해 {% raw %}`{{ config(...) }}`{% endraw %} 형태로 작성해야 합니다. |
| **`table_type is still VIEW`** | SQL 파일을 수정한 후 `dbt run --select int_order_payments`를 실행하지 않고 검증(`v`)을 눌렀을 때 발생합니다. 모델을 먼저 재빌드하세요. |
| **`Catalog Error: Table already exists`** | 드물게 이전 빌드 잔여물이 충돌한 경우입니다. `dbt run --select int_order_payments --full-refresh`로 강제 재생성하세요. |

## **Ephemeral models — inlined as CTEs, never persisted**

이전 실습에서는 `int_order_payments`를 데이터 웨어하우스에 직접 물리적으로 존재하는 `table`로 만들었습니다. 이번 실습은 그 반대인 `ephemeral`을 적용하여 **웨어하우스에서 객체를 완전히 사라지게 만드는 작업**을 진행합니다.

설정 변경 후 DuckDB에서 `select * from int_order_payments`를 실행하면 "테이블을 찾을 수 없다"는 에러가 발생하지만, 이를 참조하는 `fct_orders`는 정상적으로 동작합니다.

### `ephemeral`의 실제 동작 원리

모델에 {% raw %}`{{ config(materialized='ephemeral') }}`{% endraw %}을 지정하면 dbt는 DDL(`CREATE TABLE`, `CREATE VIEW`)을 일절 실행하지 않습니다.

대신 다운스트림 모델(`fct_orders`)에서 {% raw %}`{{ ref('int_order_payments') }}`{% endraw %}를 호출할 때, dbt가 컴파일 단계에서 해당 쿼리를 **CTE(****`WITH __dbt__cte__... AS (...)`****)** 형태로 하위 모델 SQL 맨 위에 그대로 삽입합니다.

```sql
-- 컴파일된 target/compiled/.../fct_orders.sql 내부 모습
with __dbt__cte__int_order_payments as (
    select
        order_id,
        sum(amount)              as total_amount,
        count(*)                 as payment_count
    from "main"."stg__payments"
    group by order_id
)
select ... from __dbt__cte__int_order_payments p ...
```

`fct_orders`가 빌드될 때마다 해당 집계 로직이 인라인으로 실행되며, 별도의 물리적 객체는 남지 않습니다.

### 어떤 경우에 `ephemeral`을 써야 할까?

- **가벼운 중간 변환 로직:** 간단한 그룹화, 조건 분기, 파생 컬럼 추가 등 단순한 연산.
- **참조하는 하위 모델이 1~2개 이하:** 3개 이상의 모델이 참조하면 빌드할 때마다 동일한 쿼리를 매번 중복 계산하므로 비용이 낭비됩니다 (이런 경우 `table` 권장).
- **직접 조회할 필요가 없는 경우:** 독립적인 테이블/뷰가 아니므로 단독 `SELECT` 조회가 불가능합니다. 디버깅하려면 하위 모델의 컴파일된 전체 SQL을 실행해야 합니다.
- **제네릭 테스트(unique, not_null)가 없는 경우:** 실제 물리 객체가 없기 때문에 dbt의 제네릭 테스트를 붙일 수 없습니다 (붙이면 컴파일/테스트 시 에러 발생).

### 이전 잔여 객체 주의사항 (The Leftover-Object Gotcha)

기존에 `table`이나 `view`로 빌드해 둔 상태에서 `ephemeral`로 바꾸면, **dbt가 기존에 생성해 둔 웨어하우스 객체를 자동으로 삭제(DROP)해주지 않고 그냥 무시**합니다.

따라서 기존 테이블 잔여물을 깔끔하게 정리하고 하위 모델을 갱신하려면 **`--full-refresh`** 플래그를 붙여 실행해야 합니다:

```bash
dbt run --select +fct_orders --full-refresh
```

- `+fct_orders`: `fct_orders`와 그 상위(업스트림) 모델 전체를 대상으로 지정
- `-full-refresh`: 기존 테이블을 DROP하고 재생성하여 잔여 객체 정리

### 실습 진행 단계 (Step-by-Step)

#### 1. SQL 파일 수정

`dbt_project/models/intermediate/int_order_payments.sql` 파일의 최상단 `config` 값을 `table`에서 `ephemeral`로 변경합니다.

{% raw %}
```sql
{{ config(materialized='ephemeral') }}

select
    order_id,
    sum(amount)              as total_amount,
    count(*)                 as payment_count
from {{ ref('stg__payments') }}
group by order_id
```
{% endraw %}

#### 2. 풀 리프레시 빌드 실행

기존 잔여 테이블을 정리하고 하위 모델을 인라인 CTE로 갱신하기 위해 실행합니다.

```bash
cd dbt_project
dbt run --select +fct_orders --full-refresh
```

*출력 로그에서* *`int_order_payments`**는 건너뛰고(ephemeral이므로),* *`fct_orders`**만 테이블로 재생성되는 것을 확인합니다.*

#### 3. 결과 행 수 확인

`fct_orders`가 99개 행을 정상 유지하는지 확인합니다.

```bash
duckdb ../database/dev.duckdb -c "select count(*) from fct_orders"
```

*출력 결과:* *`99`*

#### 4. (선택) 컴파일된 SQL 및 테이블 부재 확인

- **CTE 인라인 확인:**
  ```bash
  cat target/compiled/dbt_project/models/marts/fct_orders.sql | head -25
  ```

  *상단에* *`with __dbt__cte__int_order_payments as (...)`* *블록이 들어간 것을 볼 수 있습니다.*

- **직접 조회 실패 확인:**
  ```bash
  duckdb ../database/dev.duckdb -c "select * from int_order_payments limit 1"
  ```

  *`Table with name int_order_payments does not exist!`* *에러가 발생하면 의도대로 사라진 것입니다.*

#### 5. 검증 완료

터미널에서 `v`를 눌러 검증을 통과합니다.

### 주요 실패 원인 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **`expected 'ephemeral', got 'table'`** | `int_order_payments.sql` 상단의 `config` 값이 여전히 `table`로 남아있는 경우입니다. `ephemeral`로 변경하세요. |
| **`Compilation Error: ephemeral model has tests attached`** | 해당 모델에 `unique`, `not_null` 같은 제네릭 테스트가 연결되어 있으면 발생합니다. 테스트를 제거하거나 머티리얼라이제이션을 `view` 이상으로 바꿔야 합니다. |
| **`fct_orders has 0 rows`** | 풀 리프레시가 제대로 완료되지 않았거나 모델 재빌드가 누락된 경우입니다. `dbt run --select +fct_orders --full-refresh`를 다시 실행하세요. |

통과 후 `n`을 누르면 실무에서 가장 중요하게 다뤄지는 **`incremental`****(증분 모델)** 실습(`fct_order_events`)으로 넘어갑니다.
