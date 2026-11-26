---
title: "dbt 테스트 (2) — Singular Test로 비즈니스 규칙 검증하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-test, singular-test, data-quality, data-engineering]
description: "SQL 쿼리로 특정 비즈니스 불변 규칙을 직접 검증하는 Singular Test 작성법과 활용 사례를 정리한다."
---

4가지 기본 내장 Generic 테스트(`unique`, `not_null`, `accepted_values`, `relationships`)는 단순한 컬럼 단위 검증을 대부분 커버합니다. 하지만 프로젝트를 진행하다 보면 기존 틀에 맞지 않는 규칙이 반드시 나타납니다:

- 한 주문의 총 결제 금액(`total_amount`)은 절대로 음수(< 0)여서는 안 된다.
- 환불 일시는 항상 원래 결제 일시보다 늦어야 한다.
- `dim_customers`의 고객은 반드시 `stg__orders`에 1건 이상의 주문 기록이 있어야 한다.

이러한 규칙들은 단순한 컬럼 형태 검증이 아닌 **비즈니스 규칙**입니다. 여러 행 사이의 관계, 계산된 파생 값, 또는 여러 테이블을 넘나드는 검증을 필요로 합니다. `dbt-utils` 같은 패키지에도 이런 특수한 검증이 미리 준비되어 있지 않으므로, 직접 **Singular(단일) 테스트**로 작성해야 합니다.

### Singular 테스트의 구조

Singular 테스트는 `tests/` 폴더 내부에 위치하는 **`.sql`** **파일**입니다. 내부 코드는 단순한 `SELECT` 문입니다.

> **핵심 원칙:**
>
> Singular 테스트는 쿼리 결과가 0개 행(Row)일 때 통과(PASS)합니다.
>
> - 1개 이상의 행이 반환되면 실패(FAIL)합니다.

규칙은 이것이 전부입니다. **"문제가 있는 잘못된 행(Bad rows)"을 찾아내는 SQL**을 직접 작성하면, dbt가 이를 실행해 반환된 행 수를 세어 합격/불합격을 판정합니다.

이번 실습에서는 "결제 총액이 음수이면 안 된다"는 유용한 검증을 작성합니다:

{% raw %}
```sql
-- dbt_project/tests/assert_no_negative_payment_totals.sql
select order_id, total_amount
from {{ ref('int_order_payments') }}
where total_amount < 0
```
{% endraw %}

이 쿼리는 "total_amount가 음수인 행은 없어야 한다"라는 가정을 나타냅니다. Staging 로직에 오류가 생겨 음수 금액이 계산되면 이 테스트가 이를 즉시 잡아냅니다. 정상적인 데이터라면 반환되는 행이 0개이므로 조용히 통과합니다.

### 파일 위치와 dbt의 처리 방식

| **경로** | **의미** |
| --- | --- |
| `dbt_project/tests/assert_no_negative_payment_totals.sql` | 사용자가 직접 작성하는 테스트 파일 |
| `target/run_results.json` | `dbt test` 실행 후 합격/불합격 상태가 기록되는 파일 |
| `target/compiled/dbt_project/tests/...` | 컴파일 후 `ref()` 매크로가 치환되어 실제 생성된 SQL 파일 위치 |

dbt의 `dbt_project.yml`에 지정된 `test-paths:`(기본값: `tests`) 경로 내의 모든 `.sql` 파일은 Singular 테스트로 인식됩니다. 파일명이 곧 테스트의 식별자(unique_id)가 되므로, `test_1.sql` 대신 `assert_no_negative_payment_totals.sql`처럼 검증 내용을 명확히 설명하는 파일명을 사용해야 합니다.

### Singular 테스트만 골라 실행하기

프로젝트에 두 종류의 테스트가 모두 존재할 때 셀렉터를 사용해 구분 실행할 수 있습니다:

```bash
dbt test --select test_type:singular   # tests/ 폴더 내 .sql 파일만 실행
dbt test --select test_type:generic    # YAML에 연결된 일반 테스트만 실행
```

실무에서는 주로 `dbt test`로 한 번에 실행하지만, 특정 Singular 테스트를 단독 디버깅할 때 유용합니다.

### 언제 Singular 테스트를 써야 할까?

판단 순서는 매우 간단합니다:

1. dbt 기본 내장 테스트(unique, not_null, accepted_values, relationships)로 해결 가능한가? → **기본 테스트 사용**
2. `dbt-utils`나 `dbt-expectations` 같은 오픈소스 패키지에 이미 해당 검증이 있는가? → **패키지 테스트 사용**
3. 둘 다 아니라면 → **Singular 테스트 작성**

Singular 테스트의 단점은 모델 간 **재사용이 불가능**하다는 점입니다. 만약 동일한 검증 패턴을 여러 모델에 반복해서 작성하고 있다면, 이를 커스텀 Generic 테스트(Jinja 매크로 기반, `tests/generic/` 하위)로 전환해야 합니다.

### 자주 발생하는 실수

- **`WHERE`** **절 누락으로 전체 행 반환:** `SELECT *`만 적고 조건을 빠뜨리면 모든 행이 '문제 데이터'로 반환되어 무조건 실패(FAIL)합니다. 항상 "잘못된 데이터의 조건"을 `WHERE` 절에 넣어야 합니다.
- **조건 반대로 작성 (Inverting polarity):** 초보자가 자주 하는 실수로 정상 데이터 조건인 `WHERE total_amount >= 0`을 작성하는 경우입니다. 거의 모든 행이 반환되어 영원히 테스트를 통과하지 못합니다. "존재해서는 안 되는 행"을 찾아야 합니다.
- **테이블명 하드코딩:** `main.int_order_payments`처럼 스키마명을 직접 쓰지 말고 항상 {% raw %}`{{ ref('int_order_payments') }}`{% endraw %}를 사용해야 합니다. `ref()`를 써야 DAG 의존성이 연결되어 `dbt build` 시 해당 모델을 먼저 빌드합니다.

### 단계별 실습 가이드

1. 저장소 루트에서 테스트 파일을 생성합니다:
   ```bash
   mkdir -p dbt_project/tests
   touch dbt_project/tests/assert_no_negative_payment_totals.sql
   ```
2. `assert_no_negative_payment_totals.sql` 파일에 다음 코드를 작성합니다:
   {% raw %}
```sql
   -- Singular 테스트는 이 쿼리가 0개의 행을 반환할 때 통과합니다.
   -- 어떤 주문도 total_amount가 음수가 아니어야 함을 검증합니다.
   select order_id, total_amount
   from {{ ref('int_order_payments') }}
   where total_amount < 0
   ```
{% endraw %}

   **체크포인트 3가지:**

   - 정상이 아닌 **잘못된 행**을 찾습니다 (0개 반환 = 통과).
   - 하드코딩 대신 {% raw %}`{{ ref('int_order_payments') }}`{% endraw %}를 사용하여 DAG 순서를 보장합니다.
   - `WHERE total_amount < 0`: 환불 등으로 총액이 0인 주문은 정상 범위이므로 등호 없는 음수 미만(`< 0`) 조건을 둡니다.
3. Singular 테스트만 지정해 실행합니다:
   ```bash
   cd dbt_project
   dbt test --select test_type:singular
   ```

![image](/assets/img/posts/dbt-12-dbt-test-singular/img-01.png)

   1개의 테스트가 성공해야 합니다:

   ```txt
   Completed successfully

   Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1
   ```
4. 매니페스트에 정상 등록되었는지 확인합니다:
   ```txt
   dbt ls --resource-type test --select test_type:singular
   ```

   `dbt_project.assert_no_negative_payment_totals` 라인이 출력됩니다.

5. *(선택 점검)* 고의로 조건을 `where total_amount > 0`으로 바꿔서 실행해 보세요. 양수 데이터들이 잡히면서 `FAIL`과 함께 위반된 행 수가 출력됩니다. 확인 후 다시 `< 0`으로 복구하세요.
6. `v`를 눌러 검증을 진행합니다.

### 검증기(Verifier) 확인 항목

- `dbt test --select test_type:singular` 실행 결과 종료 코드 0(정상)을 반환하고, 1개 이상의 테스트가 실행되어 통과하는지 확인

### 주요 오류 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Compilation Error: dbt found 0 tests of type singular** | 파일이 `tests/` 폴더 내에 없거나 확장자가 `.sql`이 아닙니다. `dbt_project/tests/assert_no_negative_payment_totals.sql` 경로를 확인하세요. |
| **Compilation Error: 'int_order_payments' is undefined** | `from int_order_payments`처럼 일반 이름을 썼습니다. {% raw %}`{{ ref('int_order_payments') }}`{% endraw %}로 감싸세요. |
| **Test reports FAIL N** | 조건이 반대로 적혔거나(`> 0`), 실제 데이터에 음수가 존재합니다. |
| **Catalog Error: Table with name int_order_payments does not exist!** | Intermediate 모델이 아직 빌드되지 않았습니다. `dbt run --select int_order_payments`를 먼저 실행하세요. |

### 통과 후 단계

`n`을 누르세요. 다음 실습은 Git으로 버전 관리되는 소규모 정적 참조 데이터인 Seeds(시드)를 다룹니다. Stage 1에서 파이썬 스크립트로 적재했던 원본 CSV와 비교하며 학습합니다.
