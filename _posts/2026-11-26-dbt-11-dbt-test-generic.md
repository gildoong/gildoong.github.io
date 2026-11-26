---
title: "dbt 테스트 (1) — Generic Test로 데이터 품질 자동 검증하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-test, data-quality, generic-test, data-engineering]
description: "not_null, unique, accepted_values, relationships 등 dbt 기본 Generic Test를 YAML로 선언하고 검증하는 방법을 정리한다."
---

Stage 2를 통해 소스 → Staging → Intermediate → Marts로 이어지는 정상 동작하는 DAG를 완성했습니다. 컴파일도 잘 되고, 실행도 문제없으며, `fct_orders`의 숫자들도 그럴듯해 보입니다. 하지만 스스로에게 다음 질문을 던져보세요:

- `dim_customers` 테이블에서 `customer_id`가 정말 유일(Unique)하다고 어떻게 확신할 수 있나요?
- `fct_orders`의 모든 `order_id`가 실제로 존재하는 고객과 연결(Join)되었는지 어떻게 아나요?
- `status` 컬럼에 `"shippeed"`와 같은 오타가 들어가 다운스트림의 필터 조건을 망가뜨리지 않는다고 장담할 수 있나요?

지금 상태에서는 알 수 없습니다. 그저 잘 들어갔길 바랄 뿐이며, 누군가 Staging 모델을 수정할 때마다 계속 불안해해야 합니다.

이 문제를 해결하기 위해 존재하는 것이 바로 `dbt test`입니다. 테스트는 데이터에 대한 전제(가정)를 실행 가능한 검증 코드로 바꾸어 모델과 함께 실행되도록 만듭니다. 동일한 DAG, 동일한 `dbt build`, 그리고 초록색(성공) 또는 빨간색(실패)이라는 명확한 피드백 루프를 제공합니다.

![image](/assets/img/posts/dbt-11-dbt-test-generic/img-01.png)

### 두 가지 유형의 테스트

dbt에는 정확히 두 가지 종류의 테스트가 있습니다:

| **유형** | **위치** | **형태** | **주로 사용할 때** |
| --- | --- | --- | --- |
| **Generic (일반 테스트)** | 모델 정의 옆의 YAML 파일 | 특정 컬럼에 적용하는 사전 정의된 검사 | "이 컬럼은 유일해야 해(Unique)." |
| **Singular (단일 테스트)** | `tests/` 폴더 내의 `.sql` 파일 | 잘못된 행(Bad rows)을 반환하는 커스텀 `SELECT` 쿼리 | "기본 테스트로는 잡을 수 없는 특이한 비즈니스 규칙이 있어." |

두 유형 모두 `dbt test` 명령어로 실행되며, 나오면 안 되는 행이 1개라도 반환되면 해당 테스트는 실패(Fail)로 처리됩니다.

### 4가지 기본 내장 Generic 테스트

dbt는 설치 즉시 사용할 수 있는 4가지 Generic 테스트를 기본 제공합니다. 이 4가지만으로도 애널리틱스 엔지니어가 일상적으로 필요한 검증의 약 80%를 해결할 수 있습니다:

| **테스트** | **검증 내용** | **대표적인 활용 사례** |
| --- | --- | --- |
| **`unique`** | 해당 컬럼의 모든 값이 정확히 한 번씩만 등장해야 함 | 기본 키(PK) 검증 (`customer_id`, `order_id`) |
| **`not_null`** | 해당 컬럼에 `NULL` 값이 없어야 함 | 필수 입력 필드, 외래 키(FK) |
| **`accepted_values`** | 해당 컬럼의 모든 값이 지정된 리스트에 포함되어야 함 | 상태(Status), 단계(State), 열거형(Enum) 컬럼 |
| **`relationships`** | 해당 컬럼의 모든 값이 다른 모델의 특정 컬럼 값과 일치해야 함 | 외래 키 무결성 검증 (`fct_orders.customer_id` → `dim_customers`) |

이 4가지 테스트는 스키마 YAML 파일에서 검사하려는 컬럼 바로 아래에 선언합니다:

```yaml
version: 2

models:
  - name: stg__customers
    columns:
      - name: customer_id
        tests:
          - unique
          - not_null
```

이것이 전부입니다. 각 검증 조건마다 단 두 줄이면 됩니다. dbt가 보이지 않는 백그라운드에서 실제 SQL을 대신 생성하여 실행합니다.

### Generic 테스트의 실제 동작 방식

`dbt test --select stg__customers`를 실행하면 dbt는 다음과 같이 동작합니다:

1. 프로젝트를 파싱하여 해당 모델에 연결된 모든 테스트를 찾습니다.
2. 각 테스트마다 **검증 조건에 위배되는(잘못된) 행을 반환하는 SQL 쿼리**를 생성합니다. 예를 들어 `customer_id`에 걸린 `unique` 테스트의 경우 다음과 같은 SQL이 생성됩니다:
   ```sql
   select customer_id, count(*)
   from "main"."stg__customers"
   group by customer_id
   having count(*) > 1
   ```
3. 쿼리를 실행합니다. 반환된 행이 0개이면 테스트 통과(Pass)입니다. 1개 이상의 행이 반환되면 테스트 실패(Fail)이며, dbt는 발견된 잘못된 행의 개수를 출력합니다.

이것이 테스트의 핵심 멘탈 모델입니다. "쿼리가 아무것도 반환하지 않아야 테스트 통과"입니다. Singular 테스트도 똑같은 원리로 작동합니다. dbt가 SQL을 자동 생성해 주는 대신, 개발자가 직접 '문제가 있는 행을 찾는 SQL'을 작성할 뿐입니다.

### YAML 파일의 위치 규칙

각 `models/staging/*.sql` 파일은 대응하는 YAML 정의를 가져야 합니다. 실무적인 표준 규칙은 폴더당 하나의 YAML 파일에 모아서 관리하는 것입니다:

```txt
models/staging/
├── _models.yml          ← 모든 staging 모델의 설명(description)과 테스트
├── _sources.yml         ← Stage 2에서 작성한 소스 선언
├── stg__customers.sql
├── stg__orders.sql
└── stg__payments.sql
```

`_models.yml` 이름 앞에 언더스코어(`_`)를 붙이는 것은 정렬을 위한 팁입니다. 폴더 내 파일 목록을 알파벳순으로 볼 때 YAML 파일이 항상 최상단에 오도록 유지해 줍니다. dbt 엔진 자체는 파일명이 무엇이든 상관하지 않으며, `model-paths` 경로 아래의 모든 `.yml` 파일을 탐색해 하나로 병합합니다.

### `dbt build`의 일부로 실행되는 테스트

Stage 2에서 살펴봤듯, `dbt build`는 모델과 테스트를 DAG 순서에 따라 교차 실행(Interleaved)합니다. 이번 Stage를 거치고 나면 `dbt build`는 `dbt run`과 결정적으로 달라집니다. **특정 모델의 테스트가 실패하면, 그 모델에 의존하는 다운스트림 모델의 빌드가 즉시 차단**됩니다. 잘못된 데이터가 BI 대시보드로 조용히 흘러 들어가는 것을 막아주는 데이터 안전장치가 바로 여기에 있습니다.

### Stage 3에서 다룰 내용

Stage 3을 마치면 프로젝트에 다음과 같은 요소들이 완성됩니다:

- 모든 기본 키(PK)와 외래 키(FK)에 대해 `unique`, `not_null`, `accepted_values`, `relationships`를 선언한 `models/staging/_models.yml` 및 `models/marts/_models.yml`
- 특정 비즈니스 규칙 위반을 감지하는 `tests/` 폴더 내의 Singular 테스트
- 참조용 소규모 시드(`order_status_descriptions.csv`) 및 분석 파일(`top_customers_by_revenue.sql`) — dbt의 부가 기능 파일들

## Generic 테스트 — unique, not_null, 그리고 설명(description) 작성하기

첫 테스트 코드를 작성할 차례입니다. 앞선 `tests_intro` 강의에서 테스트의 필요성을 배웠다면, 이번 실습에서는 실제 파일 구조를 다룹니다. 즉, `_models.yml` 파일의 형태와 위치, 그리고 특정 컬럼에 테스트를 연결하는 구체적인 방법을 배웁니다.

### 스키마 YAML 파일 구조

모든 Staging 모델은 해당 모델이 무엇을 나타내는지 문서화하고 데이터의 형태를 검증하는 YAML 정의를 가져야 합니다. 표준 파일 경로는 `models/staging/_models.yml`입니다:

```yaml
version: 2

models:
  - name: stg__customers
    description: "Jaffle Shop 애플리케이션 데이터베이스의 고객당 1개 행 모델."
    columns:
      - name: customer_id
        description: "raw_customers.id에서 가져온 대리 기본 키(Surrogate PK)."
        tests:
          - unique
          - not_null
      - name: first_name
      - name: last_name
```

**주목할 점 3가지:**

1. **최상단의** **`version: 2`****:** 사용자의 프로젝트 버전이 아니라 dbt의 스키마 YAML 포맷 버전입니다. 필수 입력 항목입니다.
2. **`models:`****는 리스트 형태:** 해당 폴더에 위치한 모델 파일당 하나의 항목을 갖습니다. `name:`은 SQL 파일의 이름(`.sql` 확장자 제외)과 정확히 일치해야 합니다.
3. **컬럼 하위의** **`tests:`****:** 해당 컬럼에 Generic 테스트를 연결합니다. dbt 기본 내장 테스트나 외부 패키지 테스트명을 지정합니다. `unique`와 `not_null`이 가장 흔히 사용되며, `accepted_values`와 `relationships`는 다음 실습에서 다룹니다.

### 테스트와 함께 작성하는 컬럼 설명(Description)

테스트를 추가하기 위해 YAML 파일을 수정할 때 설명(`description`)도 함께 적어주는 것이 좋습니다. 필드당 한 줄만 적으면 되며 다음과 같은 이점이 있습니다:

- **문서 사이트 반영:** `dbt docs generate`가 `description:`을 읽어 리니지 뷰의 컬럼명 옆에 바로 표시해 줍니다.
- **의도 검증 및 코드 리뷰:** "raw_customers.id에서 가져온 대리 기본 키"와 같은 설명은 YAML을 읽는 동료에게 `unique` 테스트가 무엇을 왜 검증하고 있는지 명확히 알려줍니다.

모든 컬럼을 전부 채울 필요는 없습니다. 모델 자체에 대한 설명, 기본 키(PK), 외래 키(FK), 상태 코드와 같이 의미가 모호한 컬럼을 우선 작성하세요.

### `dbt test --select staging`의 동작 방식

YAML 파일을 저장한 후 아래 명령어를 실행하면:

```bash
cd dbt_project
dbt test --select staging
```

dbt는 다음 과정을 수행합니다:

1. 프로젝트를 파싱하여(`target/manifest.json` 갱신) `models/staging/`에 속한 모델에 선언된 모든 테스트를 탐색합니다.
2. 각 테스트에 대해 잘못된 행을 찾아내는 SQL을 생성합니다 (예: `customer_id`의 `unique` 테스트의 경우 `HAVING count(*) > 1` 쿼리 생성).
3. 쿼리를 실행하여 결과가 0개 행이면 통과(PASS)시키고, 1개 이상이면 위반된 값의 개수를 출력하며 실행을 실패(FAIL) 처리합니다.

### 카디널리티(Cardinality)와 단위(Grain)

Staging의 키 값에 `unique` 테스트가 중요한 이유는 다운스트림 조인의 계약(Contract)이기 때문입니다. `fct_orders`는 `stg__orders`와 `stg__customers`를 `customer_id`로 조인합니다. 만약 `stg__customers`에서 `customer_id`가 고유하지 않다면 조인 과정에서 행이 곱절로 늘어나며 매출 통계가 왜곡됩니다.

YAML 단 한 줄의 `unique` 테스트는 "왜 매출이 갑자기 2.3배로 뛰었는가"를 며칠 동안 디버깅하는 수고를 사전에 막아줍니다.

### 자주 발생하는 실수

- **테스트를 모델 레벨에 선언:** Generic 테스트는 모델이 아니라 컬럼에 붙습니다. 모델 바로 아래가 아니라 반드시 `columns: - name: <컬럼명> tests:` 하위에 작성해야 합니다.
- **`version: 2`** **누락:** dbt가 파일을 파싱하지 못하며 난해한 오류를 출력합니다.
- **파일명 불일치:** `_models.yml`, `schema.yml`, `models.yml` 모두 유효하지만, 폴더 목록 상단에 위치하도록 맨 앞에 언더스코어(`_`)를 붙인 `_models.yml` 형태를 권장합니다.

### 단계별 실습 가이드

1. 저장소 루트에서 `dbt_project/models/staging/_models.yml` 파일을 새로 생성하고 아래 내용을 입력합니다:
   ```yaml
   version: 2

   models:
     - name: stg__customers
       description: "One row per customer from the Jaffle Shop application database."
       columns:
         - name: customer_id
           description: "Surrogate primary key from raw_customers.id."
           tests:
             - unique
             - not_null
         - name: first_name
         - name: last_name

     - name: stg__orders
       description: "One row per order placed in the Jaffle Shop app."
       columns:
         - name: order_id
           description: "Primary key, renamed from raw_orders.id in staging."
           tests:
             - unique
             - not_null
         - name: customer_id
           description: "Foreign key to stg__customers.customer_id."
           tests:
             - not_null
         - name: status
           description: "Order lifecycle state. Constrained to a known set in the next exercise."

     - name: stg__payments
       description: "One row per payment event from Stripe (cents converted to dollars in staging)."
       columns:
         - name: payment_id
           description: "Primary key, renamed from raw_payments.id in staging."
           tests:
             - unique
             - not_null
         - name: order_id
           description: "Foreign key to stg__orders.order_id."
           tests:
             - not_null
   ```
2. `dbt_project` 디렉터리 내부로 이동해 테스트를 실행합니다:
   ```bash
   cd dbt_project
   dbt test --select staging
   ```

   총 8개의 테스트가 실행되어 통과해야 합니다:

   ```txt
   Completed successfully

   Done. PASS=7 WARN=0 ERROR=0 SKIP=0 TOTAL=7
   ```

![image](/assets/img/posts/dbt-11-dbt-test-generic/img-02.png)

3. manifest 파일에 테스트가 정상 등록되었는지 확인합니다:
   ```bash
   dbt ls --resource-type test --select staging
   ```

   `dbt_project.unique_stg__customers_customer_id`와 같은 형식으로 7개 라인이 출력되어야 합니다.

4. `v`를 눌러 검증을 진행합니다.

### 검증기(Verifier) 확인 항목

- `dbt test --select staging` 명령어가 정상 종료(Exit code 0)되고 모든 테스트가 통과하는지 확인
- `target/manifest.json`에 `stg__customers`에 대한 테스트가 최소 2개(`unique`, `not_null`) 등록되어 있는지 확인
- `stg__orders`에 최소 2개의 테스트가 등록되어 있는지 확인
- `stg__payments`에 최소 2개의 테스트가 등록되어 있는지 확인

### 주요 오류 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Compilation Error: Invalid version 'version' for models.yml** | 최상단에 `version: 2`가 누락되었습니다. 파일 첫 줄에 반드시 명시하세요. |
| **Model stg__customers has 0 test(s) — expected at least 2** | YAML 파일은 로드되었으나 테스트가 컬럼에 연결되지 않았습니다. `tests:` 블록이 모델 레벨이 아니라 `columns: - name: customer_id` 하위에 들여쓰기되어 있는지 확인하세요. |
| **Model stg__customers has tests but none of type unique** | `not_null`만 추가하고 `unique`를 빠뜨렸거나 그 반대의 경우입니다. 동일 컬럼 아래에 두 테스트를 모두 작성하세요. |
| **dbt test reports FAIL N** | 데이터가 검증 조건을 위반했습니다. `dbt show --select <test_name>`으로 어떤 데이터가 문제인지 확인하세요. (결정론적 CSV 시드를 사용하므로 오타가 없다면 발생하지 않습니다.) |
| **relationships test failed on customer_id** | 이번 실습에 미리 `relationships` 테스트를 추가했습니다. 이는 다음 실습 범위이므로 이번 단계에서는 `unique`와 `not_null`만 유지하세요. |

## accepted_values와 relationships — 나머지 두 가지 내장 Generic 테스트

`unique`와 `not_null`은 Generic 테스트의 핵심 기본기입니다. 대부분의 기본 키(PK)는 이 두 가지를 필수로 갖춥니다. 반면 나머지 두 가지 기본 내장 테스트인 `accepted_values`와 `relationships`는 실행 빈도는 적지만, 완전히 다른 종류의 데이터 오류(버그)를 잡아냅니다. 이번 실습에서는 이 두 테스트를 각각 하나씩 연결해 봅니다.

### `accepted_values` — 열거형(Enum) 스타일의 데이터 검증

비즈니스 데이터에는 특정 고정값 목록만 허용되어야 하는 컬럼들이 반드시 존재합니다. 주문 상태, 구독 등급, 국가 코드, 결제 수단 등이 대표적입니다. 만약 허용된 목록 외의 값(예: `"shippeed"` 같은 오타, 또는 웨어하우스에서 아직 처리되지 않은 신규 상태값 `"refund_pending"`)이 들어오면, 다운스트림에서 `WHERE status = 'shipped'`로 필터링하는 모든 쿼리에서 해당 데이터가 조용히 누락됩니다.

`accepted_values`는 "이 컬럼에 허용된 유효한 값은 오직 X, Y, Z뿐이다"라는 검증 규칙을 적용합니다. 그 외의 값이 들어오면 즉시 테스트 실패로 처리됩니다.

```yaml
- name: status
  tests:
    - accepted_values:
        values: [placed, shipped, completed, return_pending, returned]
```

> **들여쓰기 주의:** `unique`처럼 이름만 적는 방식과 달리, `accepted_values`는 인자(Argument)를 전달받으므로 YAML 매핑 형태(`accepted_values: {values: [...]}`)로 작성해야 합니다. `relationships` 역시 마찬가지입니다.

업스트림 소스에서 새로운 상태값이 추가되면 다음번 `dbt test` 실행 시 즉시 감지됩니다. 이를 통해:

- 새 상태값이 정상적인 비즈니스 변경이라면 목록에 추가 업데이트를 진행하거나,
- 오타나 공급업체(Vendor)의 데이터 오류라면 원본 데이터를 수정할 수 있습니다.

어느 쪽이든 분기 보고서가 잘못 나오고 나서야 발견하는 것이 아니라, 데이터가 시스템에 유입된 당일에 문제를 파악할 수 있습니다.

### `relationships` — 외래 키(FK) 참조 무결성 검증

dbt 모델은 데이터 웨어하우스 안에서 동작하지만, 일반적인 클라우드 웨어하우스(Snowflake, BigQuery, DuckDB 등)는 트랜잭션 DB처럼 외래 키 제약조건을 강제로 검증하지 않습니다.

즉, `fct_orders`의 `customer_id`를 조인할 때, `dim_customers`에 전혀 존재하지 않는 `customer_id`가 팩트 테이블에 몰래 끼어들어도 웨어하우스는 이를 막지 않습니다. 그 결과 `INNER JOIN`에서는 행이 조용히 삭제되고, `LEFT JOIN`에서는 `NULL`이 채워져 분석을 왜곡합니다.

`relationships`는 "이 컬럼의 모든 값은 반드시 참조 대상 모델의 특정 컬럼에 존재해야 한다"를 검증합니다.

```yaml
- name: customer_id
  tests:
    - relationships:
        to: ref('dim_customers')
        field: customer_id
```

- `to:`: 부모 테이블에 해당하는 모델을 가리키는 `ref()` 구문
- `field:`: 부모 모델에서 값이 반드시 존재해야 하는 대상 컬럼명

이 테스트가 실행될 때 dbt는 내부적으로 다음과 같은 SQL 쿼리를 실행합니다:

```sql
select customer_id
from "main"."fct_orders"
where customer_id is not null
  and customer_id not in (select customer_id from "main"."dim_customers")
```

이 쿼리의 결과가 0행이면 `fct_orders`의 모든 `customer_id`가 정상적으로 존재하는 것입니다. 만약 1행 이상 반환된다면 고아 행(Orphan rows)이 발생한 것이며, 대개 한 Staging 모델이 다른 모델과 달리 특정 고객을 사전에 필터링해 버렸을 때 발생합니다.

### 파일 배치 위치

이번 실습에서 추가되는 테스트는 두 곳에 배치됩니다:

- `models/staging/_models.yml`: `stg__orders`의 `status` 컬럼에 `accepted_values` 추가
- `models/marts/_models.yml`: `staging`과 동등한 위치(Peer)에 새로 생성하며, `fct_orders` 및 관련 테스트 선언

Marts 폴더에 지금까지 YAML 파일이 없었던 이유는 Stage 2에서 생성하지 않았기 때문이며 이는 자연스러운 흐름입니다. 각 레이어는 문서화와 테스트를 추가하기 시작할 때 고유한 `_models.yml`을 갖추게 됩니다.

### `unique`가 잡지 못하는 버그를 잡아내는 이유

`unique`와 `not_null`은 해당 컬럼 자체만 단독으로 검증합니다. `fct_orders.customer_id`가 실제로 존재하는 고객인지 여부는 알 수 없으며, 단지 값이 채워져 있고 중복되지 않았는지만 확인할 뿐입니다.

`relationships`는 모델 간 교차 검증(Cross-model assertion)입니다. 웨어하우스 엔진이 강제해 주지 못하는 무결성 규칙을 직접 적용합니다. 부모 모델의 `customer_id`에 걸린 `unique` 테스트와 결합되면, 일반 관계형 DB 수준의 외래 키 안전망을 구축할 수 있습니다. 둘 중 하나라도 누락되면 조인이 항상 올바르게 동작할 것이라는 막연한 기대에 의존하게 됩니다.

### 자주 발생하는 실수

- **`relationships`** **문법 오류 (****`to: 'dim_customers'`****):** 구버전 dbt에서는 파싱을 통과할 수 있으나 실제 참조로 컴파일되지 않습니다. 반드시 dbt가 평가하는 Jinja 표현식인 `to: ref('dim_customers')`를 사용하세요.
- **`values:`** **키 누락:** `accepted_values`는 반드시 인자가 필요합니다. 단순 목록 없이 선언하면 런타임에 혼란스러운 에러를 발생시킵니다.
- **실제 데이터와 다른 값 입력:** `status` 컬럼에 들어있는 실제 값이 `'returned'`인데 YAML에 `'return'`으로 적으면 모든 반품 행이 테스트 실패 처리됩니다. 프로젝트의 공식 목록을 오타 없이 정확히 입력하세요.

실습을 시작하려면 `n`을 누르세요.

### 단계별 실습 가이드

1. `dbt_project/models/staging/_models.yml` 파일을 엽니다. `stg__orders` 아래의 `status` 컬럼을 찾아 다음과 같이 테스트를 추가합니다:
   ```yaml
         - name: status
           description: "Order lifecycle state. Constrained to a known set in the next exercise."
           data_tests:
             - accepted_values:
                 arguments:
                   values: [placed, shipped, completed, return_pending, returned]
   ```

   (나머지 내용은 그대로 두고 `status` 컬럼 하위에만 해당 테스트를 추가합니다.)

2. `dbt_project/models/marts/_models.yml` 파일을 새로 생성하고 아래 내용을 입력합니다:
   ```yaml
   version: 2

   models:
     - name: fct_orders
       description: "One row per order, denormalized with customer attributes and payment totals."
       columns:
         - name: order_id
           description: "Primary key. Inherited from stg__orders."
           data_tests:
             - unique
             - not_null

         - name: customer_id
           description: "Foreign key to dim_customers."
           data_tests:
             - not_null
             - relationships:
                 arguments:
                   to: ref('dim_customers')
                   field: customer_id
   ```

   **주목할 점 2가지:**

   - `to: ref('dim_customers')`: 문자열 리터럴이 아닌 dbt 파싱 시점에 평가되는 Jinja 표현식입니다. `ref()` 내부 모델명에 따옴표를 넣어야 합니다.
   - 이 파일은 `models/staging/` 하위가 아니라 `models/marts/` 경로에 위치한 별도의 스키마 YAML 파일입니다.
3. `dbt_project` 디렉터리로 이동해 팩트 테이블에 걸린 테스트만 실행해 봅니다:
   ```bash
   cd dbt_project
   dbt test --select fct_orders
   ```

![image](/assets/img/posts/dbt-11-dbt-test-generic/img-03.png)

4. 프로젝트 전체 테스트를 실행합니다:
   ```bash
   dbt test
   ```

![image](/assets/img/posts/dbt-11-dbt-test-generic/img-04.png)

5. `v`를 눌러 검증을 진행합니다.

### 검증기(Verifier) 확인 항목

- `dbt test --select fct_orders` 명령어가 정상 종료(Exit code 0)되고 모든 테스트가 통과하는지 확인
- `target/manifest.json`에서 `stg__orders`에 최소 3개의 테스트(기존 `unique`, `not_null` + 신규 `accepted_values`)가 존재하는지 확인
- `fct_orders`에 최소 3개의 테스트(`unique`, `not_null`, `relationships`)가 존재하는지 확인

### 주요 오류 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Compilation Error: 'dim_customers' is undefined** | `to: 'dim_customers'`와 같이 문자열로 작성했습니다. `to: ref('dim_customers')` 형태로 `ref()` 래퍼를 씌워주세요. |
| **accepted_values test fails with FAIL N** | 5개 허용 목록 외의 값이 주문 데이터에 포함되어 있습니다. YAML에 작성한 리스트에 오타가 없는지 확인하세요. |
| **Model fct_orders has 2 test(s) — expected at least 3** | `relationships` 테스트가 정상적으로 연결되지 않았습니다. YAML 들여쓰기를 확인하여 `not_null`과 동일한 레벨로 `tests: -` 블록 아래에 위치하도록 맞추세요. |
| **Compilation Error: Could not find a model named 'dim_customers'** | `ref()` 내부의 모델 이름이 잘못되었습니다. 언더스코어가 1개인 `dim_customers`가 맞는지 확인하세요. |

### 통과 후 단계

`n`을 누르세요. 다음 실습에서는 내장 테스트로 표현할 수 없는 독자적인 비즈니스 로직을 직접 SQL로 작성해 검증하는 **단일(Singular) 테스트**를 다룹니다.
