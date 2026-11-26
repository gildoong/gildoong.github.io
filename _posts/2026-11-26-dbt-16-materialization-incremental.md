---
title: "dbt Materialization (2) — Incremental 모델과 증분 적재 전략"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, materialization, incremental, merge, data-engineering]
description: "대용량 테이블에서 신규·변경 데이터만 증분 처리하는 Incremental 모델, is_incremental(), unique_key와 전략을 정리한다."
---

지금까지의 모델들은 `dbt run`을 실행할 때마다 매번 테이블 전체를 처음부터 다시 생성(Full Rebuild)했습니다. 99개 행 수준의 시드 데이터에서는 즉시 끝나지만, 수천만 건이 매일 쌓이는 웹 로그나 결제 트랜잭션에서는 전체 재계산이 파이프라인에서 가장 심각한 병목이 됩니다.

**`incremental`** **머티리얼라이제이션**은 이 문제를 해결합니다. 최초 실행 시에는 전체 데이터를 적재하고, 이후 실행부터는 새로 들어온 최신 데이터만 골라서 추가(Insert)합니다.

### 증분 모델의 3가지 핵심 요소

증분 모델은 크게 세 부분으로 구성됩니다.

{% raw %}
```sql
{{ config(materialized='incremental') }}

select
    order_id,
    customer_id,
    order_date,
    status
from {{ ref('stg__orders') }}

{% if is_incremental() %}
where order_date > (select max(order_date) from {{ this }})
{% endif %}
```
{% endraw %}

1. **설정 블록:** {% raw %}`{{ config(materialized='incremental') }}`{% endraw %}로 증분 전략 선언
2. **기본 쿼리:** 최초 전체 적재 시 실행할 순수 `SELECT` 문
3. **증분 필터:** {% raw %}`{% if is_incremental() %}`{% endraw %} 블록으로 감싼 **"마지막 적재 이후 데이터만 필터링하는 조건"**

#### `is_incremental()` 매크로의 동작 조건

아래 3가지 조건이 **모두 참**일 때만 `true`를 반환합니다:

- 대상 테이블이 데이터 웨어하우스에 이미 물리적으로 존재할 때
- CLI 실행 시 `-full-refresh` 옵션을 전달하지 않았을 때
- 모델 설정에 `materialized='incremental'`이 지정되어 있을 때

#### {% raw %}`{{ this }}`{% endraw %}의 의미

dbt에서 {% raw %}`{{ this }}`{% endraw %}는 **현재 실행 중인 모델 자기 자신의 정규화된 테이블 경로**를 의미합니다. 모델 내부에서 자기 자신을 참조할 때 {% raw %}`{{ ref('fct_order_events') }}`{% endraw %}를 쓰면 순환 참조(Circular Dependency) 에러가 발생하므로 반드시 {% raw %}`{{ this }}`{% endraw %}를 사용해야 합니다.

#### SQL 문법 주의사항: `WHERE` 키워드 위치

- `is_incremental()`이 `false`일 때는 Jinja 블록 내부가 통째로 증발합니다.
- 만약 `WHERE` 키워드를 {% raw %}`{% if %}`{% endraw %} 블록 바깥에 두고 조건식만 블록 안에 넣으면, 최초 실행 시 `SELECT ... FROM foo WHERE` 형태로 쿼리가 끝나 문법 오류가 발생합니다. **따라서** **`WHERE`** **키워드까지 블록 안으로 넣어주어야 합니다.**

### 실행 회차별 dbt 동작 차이

- **1회차 실행 (****`is_incremental() = false`****):**

  테이블이 아직 없으므로 `WHERE` 필터가 생략됩니다. dbt는 `CREATE TABLE main.fct_order_events AS SELECT ...`를 실행하여 99건 전체를 테이블로 만듭니다.

- **2회차 실행 (****`is_incremental() = true`****):**

  테이블이 이미 존재하므로 `WHERE` 필터가 활성화됩니다. dbt는 `INSERT INTO main.fct_order_events SELECT ... WHERE order_date > (SELECT MAX(order_date) FROM main.fct_order_events)`를 실행합니다. 실습 데이터는 고정된 시드 파일이므로 추가된 행이 없어 0건이 삽입되고 99건을 유지합니다.

### 실습 진행 단계 (Step-by-Step)

#### 1. 새 모델 파일 생성

프로젝트 루트에서 새 마트 모델 파일을 만듭니다:

```bash
touch dbt_project/models/marts/fct_order_events.sql
```

#### 2. SQL 파일 작성

생성한 `fct_order_events.sql` 파일에 아래 내용을 작성하고 저장합니다:

{% raw %}
```sql
{{ config(materialized='incremental') }}

select
    order_id,
    customer_id,
    order_date,
    status
from {{ ref('stg__orders') }}

{% if is_incremental() %}
where order_date > (select max(order_date) from {{ this }})
{% endif %}
```
{% endraw %}

#### 3. 최초 빌드 (Full Load)

테이블을 생성하고 전체 데이터를 적재합니다:

```bash
cd dbt_project
dbt build --select fct_order_events
```

*로그에* *`START sql incremental model`**,* *`OK created incremental model`**이 출력됩니다.*

![image](/assets/img/posts/dbt-16-materialization-incremental/img-01.png)

#### 4. 데이터 건수 확인 (99건)

```bash
duckdb ../database/dev.duckdb -c "select count(*) from fct_order_events"
```

*출력 결과:* *`99`*

#### 5. 2차 빌드 (증분 적재 동작 확인)

다시 동일한 빌드 명령을 실행합니다:

```bash
dbt build --select fct_order_events
```

#### 6. 건수 유지 확인

```txt
cat target/run/dbt_project/models/marts/fct_order_events.sql
```

*이번에는 dbt가* *`INSERT INTO ... WHERE ...`* *문을 실행하며, 추가된 행이 없으므로 변화가 없습니다.*

![image](/assets/img/posts/dbt-16-materialization-incremental/img-02.png)

#### 7. 검증 통과

터미널에서 `v`를 눌러 검증을 통과합니다.

### 주요 실패 원인 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **`near "where" on the first run`** **에러** | `WHERE` 키워드가 {% raw %}`{% if is_incremental() %}`{% endraw %} 블록 바깥에 나와 있는 경우입니다. `where`를 반드시 {% raw %}`{% if %}`{% endraw %} 안으로 넣으세요. |
| **`'this' is undefined`** **에러** | 대소문자나 철자 오류입니다. 정확히 {% raw %}`{{ this }}`{% endraw %} 소문자로 작성해야 합니다. |
| **`near "is_incremental"`** **에러** | 매크로 괄호 누락입니다. `is_incremental()`처럼 반드시 소괄호 `()`를 붙여 함수 호출 형태로 써야 합니다. |
| **행 수가 0건이거나 잘못된 경우** | 이전 빌드의 찌꺼기가 남아 최초 실행인데도 증분으로 인식된 경우입니다. `dbt build --select fct_order_events --full-refresh`로 깨끗하게 밀고 다시 빌드하세요. |

## **Incremental strategies —** **`append`****,** **`merge`****,** **`delete+insert`****,**

이전 기초 실습에서는 `materialized='incremental'` 설정만 다루었을 뿐, "새로운 데이터나 변경된 행이 들어왔을 때 dbt가 타깃 테이블과 어떻게 합칠 것인가(Strategy)"에 대해서는 다루지 않았습니다.

- dbt는 데이터 웨어하우스(DW)에 따라 기본 전략을 자동으로 선택합니다.
- **DuckDB의 기본 동작:** `unique_key`가 설정되어 있으면 `merge`, 없으면 `append`를 사용합니다.
- 데이터가 단순히 추가(Insert)되는 것뿐만 아니라 기존 데이터가 수정(Update)되는 상황이라면 전략 선택이 매우 중요해집니다.

## 2. 4가지 주요 전략 비교

| **전략** | **동작 방식** | **적합한 사용처** |
| --- | --- | --- |
| **`append`** | `INSERT INTO target SELECT ...` 중복 체크나 업데이트 없이 무조건 행을 추가합니다. | 변경이 전혀 발생하지 않는 불변 이벤트 로그(클릭스트림, IoT 센서 데이터). |
| **`merge`** | `MERGE INTO target USING staging ON unique_key ...` 일치하는 키가 있으면 **UPDATE**, 없으면 **INSERT**(Upsert 방식). | 새 행이 추가되면서 기존 행의 상태값도 수정되는 일반적인 비즈니스 테이블. |
| **`delete+insert`** | 2단계 처리: 기존 대상에서 `DELETE` 후 새 데이터를 `INSERT`. | `MERGE` 구문을 네이티브로 지원하지 않는 구형 웨어하우스(구형 Redshift 등). |
| **`insert_overwrite`** | 테이블의 특정 파티션(예: 특정 일자 데이터 전체)을 통째로 교체. | 날짜 단위로 파티셔닝된 BigQuery 테이블 (스캔 비용과 시간을 대폭 절감). |

> **DuckDB 환경:** DuckDB는 `MERGE` 문을 네이티브로 지원하므로 `unique_key`가 있을 때 `merge` 전략이 가장 널리 쓰입니다.

## 3. `unique_key`의 역할

`unique_key`는 새 배치 데이터가 들어왔을 때 기존 테이블의 어떤 행을 업데이트할지 식별하는 기준 컬럼(들)입니다.

{% raw %}
```sql
{{ config(
    materialized='incremental',
    unique_key='order_id',
    incremental_strategy='merge'
) }}

select ... from {{ ref('stg__orders') }}
{% if is_incremental() %}
where order_date > (select max(order_date) from {{ this }})
{% endif %}
```
{% endraw %}

이 설정으로 2회차 빌드를 수행하면 dbt는 내부적으로 다음과 유사한 SQL을 생성합니다:

```sql
merge into "main"."fct_order_events" as target
using (
    select * from "main"."stg__orders"
    where order_date > (select max(order_date) from "main"."fct_order_events")
) as source
on target.order_id = source.order_id
when matched then update set
    customer_id = source.customer_id,
    order_date = source.order_date,
    status = source.status
when not matched then insert (order_id, customer_id, order_date, status)
values (source.order_id, source.customer_id, source.order_date, source.status)
```

- **동작 예시:** 42번 주문의 상태가 `placed`(주문 접수)에서 `shipped`(배송 완료)로 바뀌면, 새 행이 복제되는 것이 아니라 **기존 42번 행의 컬럼이 수정**됩니다.
- **주의:** `unique_key` 없이 `merge` 전략만 선언하면, dbt는 매칭할 기준을 몰라 경고 없이 조용히 `append`로 폴백(fallback)되어 중복 데이터가 쌓이게 됩니다.

## 4. 실무 관점에서의 핵심 포인트

1. **정적 데이터에서도 중요한 이유:**

   현재 실습 데이터(`jaffle_shop seed`)는 고정되어 있어 실제 수정 행이 들어오지 않지만, 모델에 업데이트 처리 계약(Contract)을 미리 선언해 두는 작업입니다. 실무에서 소스 시스템의 상태 수정 데이터가 유입될 때 중복 적재를 원천 차단합니다.

2. **복합 키(Composite Key) 문법:**
   - 단일 키: `unique_key='order_id'` (단일 문자열)
   - 복합 키: `unique_key=['order_id', 'event_type']` (Jinja/YAML 리스트 형태)
3. **스키마 변경 시** **`-full-refresh`****:**

   새 컬럼을 추가해도 기존 과거 행에 소급 적용되지 않습니다. 스키마를 바꿨다면 `dbt build --select fct_order_events --full-refresh`로 전체 재빌드가 필요합니다.

## 5. 실습 단계

### 1단계: 모델 파일 수정

`dbt_project/models/marts/fct_order_events.sql` 파일을 열고 상단 `config` 블록을 수정합니다:

{% raw %}
```sql
{{ config(
    materialized='incremental',
    unique_key='order_id',
    incremental_strategy='merge'
) }}

select
    order_id,
    customer_id,
    order_date,
    status
from {{ ref('stg__orders') }}

{% if is_incremental() %}
where order_date > (select max(order_date) from {{ this }})
{% endif %}
```
{% endraw %}

### 2단계: 재빌드 실행

```bash
cd dbt_project
dbt build --select fct_order_events
```

### 3단계: 데이터 건수 및 고유값 검증

전체 행 수와 고유한 `order_id` 개수가 모두 **99**인지 확인합니다:

```bash
duckdb ../database/dev.duckdb -c "select count(*) from fct_order_events"
duckdb ../database/dev.duckdb -c "select count(distinct order_id) from fct_order_events"
```

![image](/assets/img/posts/dbt-16-materialization-incremental/img-03.png)

### 4단계 (선택 사항): 실제 생성된 MERGE SQL 확인

```bash
cat target/run/dbt_project/models/marts/fct_order_events.sql | head -30
```

`MERGE INTO ... WHEN MATCHED THEN UPDATE` 구문이 정상 렌더링되었는지 확인할 수 있습니다.

### 5단계: 검증 제출

터미널에서 `v`를 눌러 통과 여부를 확인합니다.

## 6. 주요 오류 해결법

- **Compilation Error: unexpected ',' inside config block:**

  `config()` 인자 구분용 쉼표가 누락되었거나 끝에 불필요한 쉼표(trailing comma)가 있는지 확인하세요.

- **중복 발생 (전체 count != distinct count):**

  `incremental_strategy='merge'`가 빠져 `append`로 돌았거나 `unique_key` 설정이 잘못된 경우입니다.

- **행 수가 0이 되는 경우:**

  테이블이 비정상 초기화된 경우일 수 있으므로 `dbt build --select fct_order_events --full-refresh`로 전체 새로고침 빌드를 실행하세요.
