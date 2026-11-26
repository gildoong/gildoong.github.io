---
title: "dbt_expectations — 통계적·분포 기반의 풍부한 데이터 품질 검증"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-expectations, data-quality, testing, data-engineering]
description: "Great Expectations에서 영감을 받은 dbt_expectations 패키지로 범위, 정규식, 분포 등 고급 데이터 품질 검증을 수행하는 방법을 정리한다."
---

5단계의 `dbt_utils`는 `generate_surrogate_key`나 `expression_is_true`처럼 코드 중복을 줄여주는(DRY) 빌딩 블록을 제공했습니다. 유용하지만, 이러한 테스트들은 여전히 주로 행 수준의 형태 검증("이 컬럼은 고유한가", "이 표현식이 참인가")에 머물러 있습니다.

실제 데이터 품질 관리에서는 분포에 대한 검증이 필요할 때가 많습니다:

- "이번 주 평균 주문 금액은 \$10에서 \$200 사이여야 한다"
- "행의 95% 이상은 null이 아닌 이메일을 가져야 한다"
- "이 컬럼의 값은 과거 평균값의 +-2\$ 표준편차 범위 내에 들어와야 한다"

이러한 검증에는 통계적 원시 연산자(statistical primitives)를 갖춘 테스트 프레임워크가 필요합니다. 그것이 바로 `dbt_expectations`입니다. 널리 쓰이는 Python 라이브러리인 Great Expectations를 dbt 네이티브 환경에 맞게 포팅한 패키지입니다.

### 패키지 구성 요소

`dbt_expectations`는 약 50여 개의 제네릭 테스트를 제공하며, 다음과 같은 카테고리로 분류됩니다:

| **분류** | **대표적인 테스트 예시** |
| --- | --- |
| **값 범위 (Value-range)** | `expect_column_values_to_be_between`, `expect_column_values_to_match_regex`, `expect_column_values_to_be_in_set` |
| **집계 (Aggregate)** | `expect_column_mean_to_be_between`, `expect_column_median_to_be_between`, `expect_column_max_to_be_between` |
| **분포 (Distribution)** | `expect_column_values_to_be_within_n_moving_stdevs`, `expect_column_quantile_values_to_be_between` |
| **행 형태 (Row-shape)** | `expect_table_row_count_to_be_between`, `expect_compound_columns_to_be_unique` |
| **컬럼 간 비교 (Cross-column)** | `expect_column_pair_values_A_to_be_greater_than_B` |
| **패턴 (Pattern)** | `expect_column_values_to_match_regex_list`, `expect_column_values_to_be_increasing` |

전체 목록은 패키지의 GitHub README에서 확인할 수 있습니다.

<unknown url="https://app.notion.com/p/3f5e1fb0871280abb1d4fbdff80070b8#3f5e1fb08712802eafb8d61a743a0883" alt="external_object_instance" />

### 설치 방법

`dbt_utils`와 동일한 패턴입니다:

1. `packages.yml`에 패키지 추가
2. `dbt deps`를 실행하여 `dbt_packages/dbt_expectations/` 경로로 복제
3. `dbt_expectations.` 접두사를 붙여 테스트 참조

```yaml
# dbt_project/packages.yml
packages:
  - package: dbt-labs/dbt_utils
    version: [">=1.1.0", "<2.0.0"]
  - package: calogica/dbt_expectations
    version: [">=0.10.0", "<0.11.0"]
```

> **참고:** 버전 범위는 시맨틱 버저닝(semver)을 따릅니다. 이 과정 기준 `0.10.x`가 최신 버전이며, 버전을 올리려면 GitHub 릴리스 페이지를 확인하세요.

### `expect_column_values_to_be_between`의 동작 방식

6단계 실습에서 사용하는 테스트입니다. 컬럼의 모든 값이 `[min_value, max_value]` 범위 내에 있는지 검증합니다:

```yaml
- name: amount
  tests:
    - dbt_expectations.expect_column_values_to_be_between:
        min_value: 0
        max_value: 100
```

컴파일되면 대략 다음과 같은 쿼리로 변환됩니다:

```sql
select *
from "main"."fct_orders"
where amount < 0 or amount > 100
```

모든 주문 금액이 0에서 100 사이에 있으면 0개의 행을 반환하여 통과하고, 범위를 벗어나는 행이 있으면 위반 데이터(bad rows)를 반환합니다.

#### 선택적 옵션 (Optional knobs)

- `row_condition`: 특정 행 하위 집합으로 필터링 (기본 제공 테스트의 `where:`와 유사)
- `strictly`: `<` / `>`(엄격한 경계)는 `true`, `<=` / `>=`(기본값, 경계값 포함)는 `false`
- `group_by`: 그룹별로 검증 적용 (예: `customer_id`별)

### `dbt_utils.expression_is_true`와 비교

`dbt_utils.expression_is_true`는 모든 불리언 SQL 표현식을 처리할 수 있는 범용 도구입니다. 범위 검증도 동일하게 가능합니다:

```yaml
tests:
  - dbt_utils.expression_is_true:
      expression: "amount >= 0 and amount <= 100"
```

결과는 같지만 문법이 다릅니다.

- **`dbt_expectations`****를 써야 할 때**: 검증하려는 내용에 일치하는 명명된 테스트가 존재할 때. 이름 자체가 자체 문서화 역할을 합니다 (`expression_is_true(expression='avg(amount) between 1 and 500')`보다 `expect_column_mean_to_be_between`이 훨씬 명확함).
- **`dbt_utils.expression_is_true`****를 써야 할 때**: 전용 테스트가 없거나, 별도의 이름이 필요 없을 만큼 단순한 SQL 표현식일 때.

대부분의 실무 프로젝트에서는 PR 리뷰나 문서 사이트(docs site)에서 명확하게 읽히기 때문에, 일반적이지 않은 검증에는 `dbt_expectations`를 기본으로 사용하는 편이 더 좋습니다.

### 6단계 실습 적용 위치

`fct_orders.amount` 컬럼에 `min_value: 0`, `max_value: 100` 조건으로 `expect_column_values_to_be_between`을 추가합니다. 범위를 이렇게 설정한 이유는 다음과 같습니다:

- 시드 데이터는 `stg__payments`에서 센트를 달러로 변환하므로 금액은 달러 단위입니다.
- 시드 원본 데이터에는 음수 금액이 없습니다 (환불 제외).
- 주문당 최대 `total_amount`는 100달러보다 훨씬 적습니다.

따라서 시드 데이터에서 테스트가 정상 통과합니다. 실제 프로젝트에서는 "단일 주문은 1,000달러를 넘지 않아야 한다"거나 "0.50달러 미만의 결제는 이상 징후이다" 같은 비즈니스 규칙에 따라 경계값을 정의합니다.

### 흔히 발생하는 실수 (Common pitfalls)

- **`packages.yml`****의 조직명(org) 오기**: `calogica/dbt_expectations`입니다 (조직명이 `calogica`). 과거 문서에 나오는 `dbt-labs/dbt_expectations`는 잘못된 경로이며 dbt Labs에서 관리하지 않습니다.
- **`packages.yml`** **수정 후** **`dbt deps`** **누락**: 5단계와 마찬가지로 YAML 수정만으로는 설치되지 않습니다. 반드시 `dbt deps`를 실행해야 합니다.
- **접두사 누락**: {% raw %}`{{ expect_column_values_to_be_between }}`{% endraw %}처럼 접두사 없이 호출하면 로컬 매크로를 찾지 못해 실패합니다. 항상 `dbt_expectations.` 접두사를 붙여야 합니다.
- **실제 데이터와 맞지 않는 경계값 설정**: 100까지 존재하는 컬럼에 `min_value: 0, max_value: 1`을 걸면 테스트가 실패합니다. 테스트가 잘못된 것이 아니라 경계값이 틀린 것입니다. 데이터를 먼저 확인하고 비즈니스 기대치에 맞게 범위를 설정하세요.

### 실습 단계별 안내 (Walkthrough)

1. `dbt_project/packages.yml` 파일을 엽니다. 두 번째 항목으로 새 패키지를 추가합니다:
   ```yaml
   packages:
     - package: dbt-labs/dbt_utils
       version: [">=1.1.0", "<2.0.0"]
     - package: calogica/dbt_expectations
       version: [">=0.10.0", "<0.11.0"]
   ```

   *(조직명이* *`dbt-labs`**가 아닌* *`calogica`**임에 유의하세요.)*

2. 새 패키지를 설치합니다:
   ```bash
   cd dbt_project
   dbt deps
   ```

   두 개의 패키지가 설치되었거나 최신 상태라는 메시지가 출력되며, 이후 `dbt_packages/dbt_expectations/` 폴더가 생성됩니다.

3. `dbt_project/models/marts/_models.yml`을 열고 `fct_orders` 블록을 찾은 뒤, 새 테스트가 포함된 `amount` 컬럼을 추가하도록 수정합니다:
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
         - name: amount
           description: "Total dollar amount paid across all payments for this order."
           data_tests:
             - dbt_expectations.expect_column_values_to_be_between:
                 arguments:
                   min_value: 0
                   max_value: 100
   ```

   새로운 컬럼에 `min_value`와 `max_value` 인자를 가진 `dbt_expectations.expect_column_values_to_be_between` 테스트가 추가되었습니다.

4. 테스트를 실행합니다:
   ```bash
   dbt test --select fct_orders
   ```

   기존 3개 테스트(`unique`, `not_null`, `relationships`)와 새 테스트까지 총 4개가 모두 통과해야 합니다:

   ```txt
   Done. PASS=4 WARN=0 ERROR=0 SKIP=0 TOTAL=4
   ```

![image](/assets/img/posts/dbt-23-dbt-expectations/img-01.png)

5. 매니페스트에 등록된 테스트 수를 확인합니다:
   ```bash
   dbt ls --resource-type test --select fct_orders
   ```

   `dbt_expectations_expect_column_values_to_be_between_fct_orders_amount`로 시작하는 항목을 포함해 4개 라인이 출력됩니다.

6. `v`를 눌러 검증을 수행합니다.

### 검증기(Verifier) 검사 항목

- `dbt_project/dbt_packages/dbt_expectations/` 폴더 존재 여부 (`dbt deps` 정상 실행 증명)
- `dbt test --select fct_orders`가 0으로 종료되며 모든 테스트 통과 여부
- `target/manifest.json`에서 `fct_orders`에 최소 4개 이상의 테스트가 등록되어 있는지 여부

### 주요 실패 증상 및 조치 방법

| **증상** | **조치 방법** |
| --- | --- |
| `path 'dbt_project/dbt_packages/dbt_expectations' does not exist` | `dbt deps` 명령을 실행하지 않았습니다. `dbt_project/` 폴더 안에서 실행하세요. |
| `Encountered an error: package_name 'dbt-labs/dbt_expectations' not found` | 패키지 조직명은 `dbt-labs`가 아닌 `calogica/dbt_expectations`입니다. 경로를 수정하세요. |
| `Compilation Error: macro 'expect_column_values_to_be_between' is undefined` | `dbt_expectations.` 접두사를 빠뜨렸습니다. 패키지 내 테스트는 패키지 이름을 앞에 붙여야 합니다. |
| 테스트 결과가 `FAIL`로 나오는 경우 | 데이터가 설정 범위를 벗어났습니다. `select max(amount), min(amount) from fct_orders`로 실제 범위를 확인하고 필요 시 설정을 조정하세요. (기본 시드 데이터에서는 0 ~ 100 미만이어야 함) |
| `Model 'fct_orders' has 3 test(s) — expected at least 4` | 새 테스트가 연결되지 않았습니다. YAML 들여쓰기를 확인하세요. `tests: -` 아래에 `dbt_expectations.expect_column_values_to_be_between:`이 오고, 그 아래에 `min_value:`와 `max_value:`가 중첩되어야 합니다. |

### 통과 후 단계

`n`을 누르세요. 다음은 dbt CLI 둘러보기 실습으로, 숙련된 dbt 실무자가 일상적으로 활용하는 `dbt show`, `dbt parse`, `dbt ls` 등 핵심 명령어들을 다룹니다.
