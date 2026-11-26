---
title: "dbt 패키지 — dbt_utils로 대리 키 생성 및 검증된 매크로 활용하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-utils, packages, surrogate-key, data-engineering]
description: "packages.yml과 dbt deps를 통한 패키지 관리 및 dbt_utils.generate_surrogate_key 등 실무 핵심 매크로 활용법을 정리한다."
---

앞서 직접 작성한 `cents_to_dollars`처럼, dbt 커뮤니티와 dbt Labs는 수년간 자주 쓰이는 패턴들을 모아 오픈소스 매크로 라이브러리로 관리해 왔습니다. 그중 가장 널리 쓰이는 표준 패키지가 `dbt_utils`입니다. 대리 키(Surrogate Key) 생성, 날짜 스파인(Date Spine), 피벗(Pivot), 사용자 정의 테스트 등 수십 가지 필수 매크로를 제공합니다.

### 1. dbt 패키지의 동작 원리

dbt의 패키지 관리 메커니즘은 매우 단순합니다:

1. 프로젝트 루트의 `packages.yml` 파일에 필요한 패키지와 버전을 명시합니다.
2. `dbt deps` 명령어를 실행하면 dbt가 해당 패키지 코드를 `dbt_packages/` 폴더(`models/`, `macros/`와 나란히 위치)로 다운로드(Clone)합니다.

```yaml
# dbt_project/packages.yml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.1.0", "<2.0.0"]
```

#### 버전(`version:`) 표기 방식 3가지

- **버전 고정 (Pinned):** `version: 1.1.0` (정확히 특정 버전만 사용)
- **버전 범위 (Range):** `version: [">=1.1.0", "<2.0.0"]` (가장 권장됨, 메이저 버전 내 하위 호환성 유지)
- **버전 생략 (Latest):** 버전을 적지 않음 (위험, 재현성 깨짐 가능성)

### 2. 패키지 매크로 호출 및 대리 키(Surrogate Key) 생성

패키지에 포함된 매크로는 **`<패키지명>.<매크로명>`** 형태로 호출합니다:

{% raw %}
```sql
select
    {{ dbt_utils.generate_surrogate_key(['order_id', 'customer_id']) }} as order_key,
    ...
```
{% endraw %}

- 네임스페이스 접두사(`dbt_utils.`)를 붙여 프로젝트 자체 매크로와의 충돌을 방지합니다.

#### `generate_surrogate_key` 매크로의 동작

- 여러 컬럼의 조합을 받아 **결정론적 해시(Deterministic MD5 Hash)** 문자열을 만듭니다.
- 입력 값이 같으면 언제나 같은 해시가 나오며, DBMS 종류(Snowflake, BigQuery, DuckDB 등)에 상관없이 이식성이 보장됩니다.
- 컴파일 결과는 다음과 같습니다:
  ```sql
  md5(cast(coalesce(cast(order_id as text), '') || '-' || coalesce(cast(customer_id as text), '') as text)) as order_key
  ```

  - `coalesce`와 `'-'` 구분자를 넣어 `NULL`을 방어하고, `('1', '23')`과 `('12', '3')`이 동일한 `'123'` 해시로 충돌하는 현상을 원천 방지합니다.
- **실무 활용처:** 복합 기본 키(Composite PK)를 단일 키로 다루어야 할 때(예: `session_id` + `event_sequence`, `invoice_id` + `line_number`) 필수적입니다.

### 3. 실습 진행 단계 (Step-by-Step)

#### 1단계: `packages.yml` 파일 생성

프로젝트 폴더 내에 패키지 설정 파일을 만듭니다:

```bash
touch dbt_project/packages.yml
```

#### 2단계: 패키지 의존성 선언

`dbt_project/packages.yml` 파일에 아래 내용을 작성하고 저장합니다:

```yaml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.1.0", "<2.0.0"]
```

#### 3단계: 패키지 다운로드 (`dbt deps`)

```bash
cd dbt_project
dbt deps
```

초록색 완료 로그가 출력되며 `dbt_project/dbt_packages/dbt_utils/` 경로에 소스코드가 내려받아집니다.

#### 4단계: `fct_orders.sql` 모델에 매크로 적용

`dbt_project/models/marts/fct_orders.sql` 파일을 열고, `select` 절 맨 끝에 `generate_surrogate_key` 호출문을 추가합니다:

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
    coalesce(p.payment_count, 0) as payment_count,
    {{ dbt_utils.generate_surrogate_key(['o.order_id', 'o.customer_id']) }} as order_key
from {{ ref('stg__orders') }} o
left join {{ ref('stg__customers') }}     c using (customer_id)
left join {{ ref('int_order_payments') }} p using (order_id)
```
{% endraw %}

- 인자는 파이썬 스타일 리스트(`['o.order_id', 'o.customer_id']`) 형태로 전달하며, 테이블 별칭을 포함할 수 있습니다.

#### 5단계: 모델 재빌드

```bash
dbt run --select fct_orders
```

![image](/assets/img/posts/dbt-21-dbt-utils/img-01.png)

#### 6단계: 고유값 및 생성 데이터 확인

생성된 `order_key`의 고유값 개수가 99건인지 확인합니다:

```bash
duckdb ../database/dev.duckdb -c "select count(distinct order_key) from fct_orders"
```

실제 생성된 32자리 MD5 해시값을 확인합니다:

```bash
duckdb ../database/dev.duckdb -c "select order_id, order_key from fct_orders limit 3"
```

### 주요 실패 원인 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **path 'dbt_project/dbt_packages/dbt_utils' does not exist** | `dbt deps`를 실행하지 않았습니다. `cd dbt_project && dbt deps`를 실행하세요. |
| **Compilation Error: 'dbt_utils' is undefined** | 접두사 없이 {% raw %}`{{ generate_surrogate_key(...) }}`{% endraw %}로 호출했거나 패키지 설치가 누락되었습니다. 접두사를 포함해 호출하세요. |
| **count(distinct order_key)가 99 미만인 경우** | 인자로 넘긴 컬럼 목록이 잘못되어 해시 충돌이 발생한 경우입니다. `['o.order_id', 'o.customer_id']`로 작성되었는지 확인하세요. |
| **Error: Module 'dbt-labs/dbt_utils' not found** | `packages.yml` 문법 오류입니다. 각 목록 아이템 키는 `name:`이 아니라 **`package:`**여야 합니다. |
