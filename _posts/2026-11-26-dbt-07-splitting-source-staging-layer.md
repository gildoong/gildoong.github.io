---
title: "dbt 모델링 (1) — 소스 분리와 Staging 레이어 구축"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, staging, sources, data-modeling, data-engineering]
description: "하나의 소스를 여러 스테이징 모델로 분리하고 sources.yml과 source() 매크로로 Staging 레이어를 완성하는 방법을 정리한다."
---

Stage 1에서는 `raw`라는 단일 소스 블록을 선언하고 그 아래에 세 테이블(`customers`, `orders`, `payments`)을 모두 포함했습니다. 동작에는 문제가 없지만, 이는 실무의 현실과는 동떨어진 가상의 설정입니다.

실제 데이터 웨어하우스에서 이 데이터들은 결코 한곳에서 오지 않습니다. 고객(customers)과 **주문(orders)** 데이터는 운영 애플리케이션 데이터베이스에서 생성되며, **결제(payments)** 데이터는 결제 대행 서비스인 **Stripe**에서 들어옵니다. 데이터의 담당 팀도 다르고, 동기화 주기(배치 주기)도 다르며, 스키마 구조와 장애 발생 시 대처 방법도 완전히 다릅니다.

이번 실습에서는 기존의 단일 `raw` 소스를 실제 원천 시스템에 맞추어 `jaffle_shop`(운영 앱)과 `stripe`(결제 서비스)라는 2개의 독립된 소스로 리팩터링합니다.

![image](/assets/img/posts/dbt-07-splitting-source-staging-layer/img-01.png)

### 왜 소스를 분리해야 하는가?

dbt에서 **소스(Source)는 하나의 업스트림(상류) 시스템을 정의하는 단위**입니다. 원천 시스템별로 소스를 분리하면 다음과 같은 네 가지 실무적 이점을 얻을 수 있습니다.

| **실무적 이점** | **구체적인 효과** |
| --- | --- |
| **스스로를 설명하는 계보도 (Lineage)** | DAG에 녹색 소스 노드가 2개로 분리되어 표시됩니다. 문서를 보는 누구라도 `fct_orders` 모델이 불분명한 `raw` 데이터 덩어리가 아니라 **앱 데이터**와 **Stripe 데이터**를 조합해 만들어졌다는 사실을 한눈에 파악할 수 있습니다. |
| **시스템별 최신성(Freshness) 규칙 적용** | Stripe 결제 데이터는 15분마다 동기화될 수 있고, 앱 데이터는 매일 자정에만 동기화될 수 있습니다. `dbt source freshness`를 사용하면 소스별로 서로 다른 경고/에러 기준(`warn_after` / `error_after`)을 부여할 수 있습니다. 하나의 소스로 묶여 있으면 이것이 불가능합니다. |
| **시스템별 담당자(Ownership) 명확화** | 특정 컬럼이 누락되었을 때 어느 팀에 연락해야 할지(Stripe 연동 팀인지, 앱 백엔드 팀인지) 즉시 알 수 있습니다. 소스 블록마다 담당자 메타데이터(`owner`)를 다르게 지정할 수 있습니다. |
| **팀의 멘탈 모델에 맞는 선택자(Selectors)** | `dbt run --select source:stripe+`를 실행하면 Stripe 결제와 관련된 다운스트림 모델만 선별하여 다시 빌드할 수 있습니다. Stripe 쪽 스키마가 바뀌었을 때 앱 쪽 모델에 영향을 주지 않고 안전하게 처리할 수 있습니다. |

비용은 그저 YAML 설정 블록 하나를 더 작성하는 것뿐이지만, 원천 시스템이 둘 이상인 환경에서는 언제나 그 이상의 가치를 제공합니다.

### `_sources.yml`의 변경점

Stage 1에서는 `raw`라는 이름 아래 세 테이블이 모두 들어 있었습니다. 이번 실습에서는 최상위에 2개의 소스 블록을 만들고, `raw_customers`와 `raw_orders`는 `jaffle_shop` 아래로, `raw_payments`는 `stripe` 아래로 분리합니다.

본 강의에서는 `scripts/ingest_raw.py`가 세 CSV를 모두 DuckDB의 `main` 스키마에 적재했기 때문에 두 소스 블록의 `schema:` 값은 모두 `main`으로 유지됩니다. 실제 클라우드 웨어하우스에서는 소스마다 물리 스키마가 다른 경우가 많으므로(예: `raw.app_db`, `raw.stripe`), 그에 맞춰 각 블록의 `schema:` 값을 다르게 지정하게 됩니다.

### `source()` 호출 수정 필수

`_sources.yml`에서 소스 이름을 변경하면, 기존 모델의 SQL 코드가 더 이상 컴파일되지 않습니다. dbt 매크로가 `raw`라는 소스를 찾지 못하기 때문입니다.

따라서 `stg__customers.sql` 파일의 `source(...)` 첫 번째 인자를 `'raw'`에서 `'jaffle_shop'`으로 반드시 수정해야 합니다. 수정을 빠뜨리면 `dbt run --select stg__customers` 실행 시 *"Found a source… but no matching source declaration"* 에러가 발생합니다.

### 소스 분리 후 가능해지는 것

분리가 완료되면 `dbt ls --select source:stripe+`와 같은 선택자 명령어를 통해 결제와 관련된 하류 모델만 골라낼 수 있게 됩니다. 이는 다음 실습에서 `stg__payments` 모델을 구축할 때 매우 유용합니다.

### 흔한 실수 및 주의사항

- **`stg__customers.sql`****의** **`source()`** **인자 수정 누락:** YAML 파일만 수정하고 SQL을 수정하지 않으면 모델 컴파일이 깨집니다. 두 파일을 항상 세트로 수정하세요.
- **`schema:`** **설정을 최상위에 두는 실수:** `schema:` 필드는 각 소스 블록마다 개별적으로 적어주어야 합니다.
- **동일한 소스 이름을 중복 선언하는 경우:** YAML 문법상 허용되더라도 dbt는 프로젝트 내에서 소스 `name:`의 중복을 허용하지 않습니다. `duplicate source name` 에러가 발생합니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. `_sources.yml` 파일 내용 교체

저장소 루트에서 `dbt_project/models/staging/_sources.yml` 파일을 열고 내용을 아래 코드로 완전히 교체합니다.

```yaml
version: 2

sources:
  - name: jaffle_shop
    description: "Application data from the Jaffle Shop app database"
    schema: main
    tables:
      - name: raw_customers
      - name: raw_orders

  - name: stripe
    description: "Payment data landed from the Stripe payment processor"
    schema: main
    tables:
      - name: raw_payments
```

#### 2. `stg__customers.sql` 파일 수정

`dbt_project/models/staging/stg__customers.sql` 파일을 열고 `from` 절의 첫 번째 인자를 `jaffle_shop`으로 수정합니다.

{% raw %}
```sql
select
    id          as customer_id,
    first_name,
    last_name
from {{ source('jaffle_shop', 'raw_customers') }}
```
{% endraw %}

#### 3. 모델 빌드 및 파싱 점검

터미널에서 프로젝트 경로로 이동하여 모델을 실행합니다.

```bash
cd dbt_project
dbt run --select stg__customers
```

컴파일된 SQL은 여전히 `main.raw_customers`를 가리키므로 동일하게 녹색 성공 메시지가 나타납니다. 하지만 dbt가 파악하는 출처 정보는 완전히 새로워졌습니다.

![image](/assets/img/posts/dbt-07-splitting-source-staging-layer/img-02.png)

#### 4. DAG 상의 소스 노드 확인

새로운 소스 구성을 확인하기 위해 다음 명령어를 실행합니다.

```bash
dbt ls --resource-type source
```

출력 결과:

```txt
dbt_project.jaffle_shop.raw_customers
dbt_project.jaffle_shop.raw_orders
dbt_project.stripe.raw_payments
```

소스가 두 그룹으로 깔끔하게 나뉘어 등록된 것을 확인할 수 있습니다.

#### 5. 실습 검증

터미널에서 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `target/manifest.json`에 `jaffle_shop` 소스가 `raw_customers`, `raw_orders` 테이블과 함께 선언되어 있는가
- `target/manifest.json`에 `stripe` 소스가 `raw_payments` 테이블과 함께 선언되어 있는가
- `dbt run --select stg__customers`가 정상 종료(`0`)되어 SQL 수정이 올바른가

### 실패 시 조치 방법

| **에러 증상** | **원인 및 해결 방법** |
| --- | --- |
| `Found a source named 'raw' but there is no matching source declaration` | YAML은 수정했지만 SQL 파일을 수정하지 않았습니다. `stg__customers.sql`의 첫 번째 인자를 `'jaffle_shop'`으로 바꾸세요. |
| `Source 'jaffle_shop' not found in target/manifest.json` | YAML 수정 내용이 저장되지 않았거나 경로가 잘못되었습니다. 최상위 키가 `sources:`(복수형)인지 확인하세요. |
| `duplicate source name 'jaffle_shop'` | `name: jaffle_shop` 블록이 두 번 선언되었습니다. 이름을 확인하세요. |
| YAML parse error | 들여쓰기 오류입니다. 탭 대신 스페이스 2칸을 사용하세요. |

> 검증을 통과했다면 **n**을 누르세요. 다음 실습에서는 새롭게 분리한 소스들을 바탕으로 `stg__orders`와 `stg__payments` 모델을 추가하여 Staging 레이어를 완성합니다.

# Filling out the staging layer

지금까지 작성된 스테이징 모델은 `stg__customers` 하나뿐이었습니다. dbt의 표준 설계 원칙은 원천 테이블 하나당 스테이징 모델 하나(1:1 매핑, 동일한 데이터 단일 행 기준/Grain)를 두어 하류(다운스트림) 모델들이 사용하기 편하게 최소한의 정제만 거치는 것입니다. 이번 실습에서는 누락된 나머지 두 모델인 `stg__orders`와 `stg__payments`를 추가합니다.

### 스테이징 모델의 목적

스테이징 모델은 **가벼운 정제 작업**을 수행합니다. 모호한 컬럼 이름을 변경하고, 데이터 타입을 표준 형식으로 캐스팅하며, 직관적이지 않은 식별자에 별칭(alias)을 붙인 뒤 나머지 데이터는 있는 그대로 둡니다.

스테이징 모델은 **의도적으로 지루하고 단순해야 합니다.** 이 단순함이 핵심입니다. 그래야 하류의 모든 모델이 `id`가 주문 번호인지 유저 번호인지 고민할 필요 없이 안심하고 `stg__orders`와 조인할 수 있기 때문입니다.

#### 스테이징 모델이 하는 일

- **식별자 명확화:** `id` → `order_id` / `customer_id` / `payment_id`로 변경합니다. 이렇게 하지 않으면 이후 모든 조인 조건문(`ON a.id = b.id`)이 스무고개처럼 모호해집니다.
- **기본 형식 변환:** 센트(cent)를 달러(dollar)로 변환, 유닉스 타임스탬프(Epoch)를 타임스탬프로 변환, 문자열을 표준 열거형(Enum)으로 통일하는 등 "질문에 답하기 위한 가공"이 아닌 "원시 데이터의 원본 형태를 바로잡는 작업"을 수행합니다.
- **사용하지 않는 컬럼 제거:** 선택 사항이지만, 분석에 불필요한 노이즈 컬럼을 미리 덜어내어 데이터 표면적을 줄입니다.

#### 스테이징 모델이 절대 하지 말아야 할 일

- **테이블 조인(JOIN) 금지:** 스테이징은 원본 데이터의 행 단위(Grain)를 그대로 보존해야 합니다. **1개 행이 들어가면 1개 행이 나와야 합니다.** 테이블 결합이 필요하다면 그것은 Intermediate(중간)나 Marts(마트) 모델의 역할입니다.
- **비즈니스 로직 작성 금지:** "활성 고객" 판별 규칙, 매출 계산, 중복 제거 정책 등을 넣지 않습니다. 이러한 결정은 Intermediate 이후 단계에서 내려져야 합니다.
- **과도한 행 필터링 금지:** 기본 키의 결측치(`NULL`)나 전사적으로 숨겨야 하는 논리적 삭제(Soft delete) 행을 제외하고는 임의로 데이터를 걸러내지 않습니다.

> 만약 위와 같은 작업을 하고 싶어진다면, 그것은 이미 스테이징이 아니라 `int_*`나 `fct_*` 영역으로 넘어가야 한다는 신호입니다.

### 새롭게 생성할 파일들의 역할

실습 가이드에서 다룰 두 SQL 파일은 분량이 적지만 모든 줄이 명확한 목적을 가지고 있습니다.

- **`stg__orders`** **— 두 가지 컬럼명 변경:**
  - `id` → `order_id`: 하류에서 결제 테이블의 `order_id`와 자연스럽게 매칭되도록 변경
  - `user_id` → `customer_id`: `stg__customers.customer_id`와 통일
  - `order_date`와 `status`는 이미 직관적이므로 그대로 유지
- **`stg__payments`** **— 두 가지 변경:**
  - `id` → `payment_id`: 다른 테이블의 `id` 컬럼과 충돌하지 않도록 명확화
  - `amount / 100.0 as amount`: Stripe는 결제 금액을 센트 단위(예: \$10.00는 `1000`)로 저장합니다. 스테이징 레이어에서 한 번만 달러로 변환해 두면, 하류의 모든 쿼리에서 실수로 100을 곱하거나 나누는 일을 방지할 수 있습니다. 정수 나눗셈에 의한 절사를 방지하고 DuckDB가 소수점(`DOUBLE`) 타입으로 처리하도록 `100.0`으로 표기합니다.

두 파일 모두 이전 실습(`multi_source_split`)에서 분리 선언한 소스(`jaffle_shop`, `stripe`)를 참조합니다. 소스 이름을 올바르게 지정하지 않으면 컴파일 단계에서 오류가 발생합니다.

### 왜 원천 테이블당 1개의 모델만 두는가?

1. **데이터 탐색의 용이성 (Discoverability):**

   어떤 분석가가 "다운스트림에서 쓸 수 있는 테이블이 뭐가 있지?"라고 궁금해할 때 `models/staging/` 폴더만 열어보면 됩니다. 원천 테이블 1개당 파일 1개로 대응되어 있어 전체 데이터 지도를 한눈에 파악할 수 있습니다.

2. **상류 변경 사항의 영향 격리 (Isolation of upstream changes):**

   예를 들어 Stripe 쪽에서 `payment_method` 컬럼명을 바꾸거나 제거하더라도, 수정해야 할 파일은 `stg__payments.sql` 딱 하나뿐입니다. 조인 관계가 복잡하게 얽힌 상태에서 소리 없이 `NULL`이 발생하는 대신, 테스트 과정에서 문제가 명확하게 드러납니다.

> **흔한 안티패턴:** 고객, 주문, 결제를 하나의 거대한 `stg__all_orders.sql`로 몽땅 조인해 버리는 방식입니다. 이런 모델은 그 자체로는 유용할지 몰라도 스테이징이 아니라 팩트 모델(`fct_orders`)에 해당하며, 다음 실습에서 정식으로 다루게 됩니다.

### 흔한 실수 및 주의사항

- **소스 이름 오타:** 소스 분리 실습을 마쳤으므로 `source('raw', 'raw_orders')`는 에러를 냅니다. 주문은 `jaffle_shop`, 결제는 `stripe` 소스로 지정해야 합니다.
- **`id`** **컬럼 이름을 그대로 방치하는 실수:** dbt 실행 자체는 성공하겠지만, 하류 모델에서 `a.id = b.id` 같은 조인을 작성할 때마다 어떤 ID인지 헷갈리게 됩니다. 입구(Staging)에서 미리 고쳐주어야 합니다.
- **너무 많은 일을 처리하려는 유혹:** 조인 금지, 비즈니스 계산 금지 원칙을 잊지 마세요.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 주문 스테이징 모델 생성

`dbt_project/models/staging/stg__orders.sql` 파일을 생성하고 아래 코드를 입력합니다.

{% raw %}
```sql
select
    id          as order_id,
    user_id     as customer_id,
    order_date,
    status
from {{ source('jaffle_shop', 'raw_orders') }}
```
{% endraw %}

#### 2. 결제 스테이징 모델 생성

`dbt_project/models/staging/stg__payments.sql` 파일을 생성하고 아래 코드를 입력합니다.

{% raw %}
```sql
select
    id                       as payment_id,
    order_id,
    payment_method,
    amount / 100.0           as amount
from {{ source('stripe', 'raw_payments') }}
```
{% endraw %}

#### 3. 스테이징 폴더 일괄 빌드

프로젝트 루트에서 다음 명령어를 실행합니다.

```bash
cd dbt_project
dbt run --select staging
```

`stg__customers`, `stg__orders`, `stg__payments` 세 모델 모두 녹색 성공 메시지가 출력되는지 확인합니다.

![image](/assets/img/posts/dbt-07-splitting-source-staging-layer/img-03.png)

#### 4. 데이터 및 컬럼명 확인

dbt의 미리보기 기능으로 생성된 결과를 점검합니다.

```bash
dbt show --select stg__orders --limit 3
dbt show --select stg__payments --limit 3
```

- `stg__orders`: `order_id`, `customer_id` 컬럼명이 정상 적용되었는지 확인
- `stg__payments`: `payment_id` 컬럼명과 소수점 형태의 `amount` 금액을 확인

#### 5. 실습 검증

터미널에서 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `dbt run --select staging` 명령어가 정상 종료(`0`)되는가
- `dev.duckdb` 데이터베이스에 `stg__orders`와 `stg__payments` 객체가 존재하는가
- 각 테이블에서 SELECT 조회가 정상 동작하며 변경된 컬럼명이 존재하는가

### 실패 시 조치 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `'raw' is not a source declared in this project` | 이전 실습에서 소스를 분리했으므로 `source('jaffle_shop', ...)` 또는 `source('stripe', ...)`로 수정해야 합니다. |
| `Referenced column "user_id" not found` | 원본 컬럼명 오타입니다. `data/raw_orders.csv`의 컬럼명은 `user_id`입니다. |
| 결제 금액이 10달러 대신 1000 같은 큰 정수로 나옴 | `/ 100.0` 처리가 누락되었거나 `100`으로 나누어 정수 절사가 일어났습니다. `.0`을 붙여주세요. |
| `references unknown source 'jaffle_shop.raw_payments'` | 결제 테이블의 소스를 잘못 적었습니다. 결제는 `stripe`에 속해 있습니다. |
