---
title: "dbt Jinja와 Macro — 반복 SQL을 재사용 가능한 코드로"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, jinja, macro, sql, data-engineering]
description: "Jinja 템플릿 문법과 커스텀 Macro를 활용해 반복적인 SQL 로직을 모듈화하고 DRY하게 관리하는 방법을 정리한다."
---

### 1. Jinja의 3가지 핵심 구분자 (Delimiters)

dbt는 Jinja를 사용해 SQL 템플릿을 실제 웨어하우스가 실행할 최종 SQL 텍스트로 컴파일합니다. 문법의 70%는 아래 세 가지 구분자를 구분하는 것에서 출발합니다.

| **구분자** | **용도** | **렌더링 결과** | **예시** |
| --- | --- | --- | --- |
| **{% raw %}`{{ ... }}`{% endraw %}** | **표현식 (Expressions)** 값을 계산하여 결과 텍스트를 화면/SQL에 직접 출력 | 내부 값의 문자열 표현 | {% raw %}`{{ ref('stg__orders') }}`{% endraw %} → 테이블/뷰 이름으로 치환 |
| **{% raw %}`{% ... %}`{% endraw %}** | **구문/제어문 (Statements)** 변수 선언, 흐름 제어(`if`, `for`), 매크로 정의 | **출력 없음** (로직만 실행되고 SQL에 남지 않음) | {% raw %}`{% if is_incremental() %}`{% endraw %} {% raw %}`{% set x = 1 %}`{% endraw %} |
| **`{# ... #}`** | **주석 (Comments)** Jinja 레벨 주석 | **출력 없음** (컴파일된 SQL에도 전혀 남지 않음) | `{# 주석 내용 #}` |

- **동작 원리:** dbt는 SQL 파일을 읽다가 구분자를 만나면 "Jinja 해석 모드"로 전환해 값을 계산하고, 구분자가 닫히면 다시 일반 SQL 복사 모드로 돌아갑니다.

### 2. 변수 선언과 제어문 (Control Flow)

#### 변수 선언 ({% raw %}`{% set %}`{% endraw %})

값 설정은 구문({% raw %}`{% %}`{% endraw %})이고, 설정된 값을 출력하는 것은 표현식({% raw %}`{{ }}`{% endraw %})입니다.

{% raw %}
```sql
{% set today = '2026-10-10' %}

select * from orders where order_date = '{{ today }}'
-- {% set %}은 아무것도 출력하지 않고, {{ today }}가 실제 날짜 문자열로 치환됩니다.
```
{% endraw %}

#### 조건문 (`if / else`)

환경(타깃)에 따라 쿼리 조건을 다르게 컴파일할 때 자주 사용합니다.

{% raw %}
```sql
{% if target.name == 'prod' %}
where date >= current_date - interval '90 days'
{% else %}
where date >= current_date - interval '7 days'
{% endif %}
```
{% endraw %}

#### 반복문 (`for loop`)

반복문 내부에서는 Jinja 기본 제공 변수인 `loop.last`(마지막 반복 여부)를 활용해 마지막 쉼표 처리를 깔끔하게 구현할 수 있습니다.

{% raw %}
```sql
{% for status in ['placed', 'shipped', 'completed'] %}
  sum(case when status = '{{ status }}' then 1 else 0 end) as {{ status }}_count
  {% if not loop.last %},{% endif %}
{% endfor %}
```
{% endraw %}

### 3. 매크로(Macro) — 재사용 가능한 Jinja 함수

매크로는 프로젝트 전역에서 호출할 수 있는 함수입니다. 반복되는 SQL 계산 로직을 하나의 매크로로 관리하면 **DRY(Don't Repeat Yourself)** 원칙을 만족할 수 있습니다.

#### 매크로 정의

{% raw %}
```sql
{% macro cents_to_dollars(column_name, decimal_places=2) %}
round( 1.0 * {{ column_name }} / 100, {{ decimal_places }} )
{% endmacro %}
```
{% endraw %}

#### 모델에서 호출

{% raw %}
```sql
select
    {{ cents_to_dollars('amount') }} as amount,
    {{ cents_to_dollars('refund_amount', decimal_places=4) }} as refund_amount
from raw_payments
```
{% endraw %}

#### 최종 컴파일 결과 (웨어하우스로 전송되는 쿼리)

```sql
select
    round( 1.0 * amount / 100, 2 ) as amount,
    round( 1.0 * refund_amount / 100, 4 ) as refund_amount
from raw_payments
```

### 4. 매크로 관리 규칙 및 유용한 문법

- **파일 저장 위치:**

  `dbt_project/macros/*.sql` 경로에 저장해야 합니다. dbt는 파싱 시점에 해당 디렉터리를 스캔하여 매크로를 등록합니다. 관례상 파일 1개당 매크로 1개를 작성하며 이름도 동일하게 맞춥니다.

- **공백/줄바꿈 제거 ( 플래그):**SQL

  구분자 기호 안쪽에 `-`를 붙이면({% raw %}`{%-`{% endraw %}, `-%}`) 해당 방향의 불필요한 공백과 줄바꿈(Newline)을 제거합니다.

  {% raw %}
```sql
  {% macro cents_to_dollars(column_name, decimal_places=2) %}
  round( 1.0 * {{ column_name }} / 100, {{ decimal_places }} )
  {% endmacro %}

  VS

  {% macro cents_to_dollars(column_name, decimal_places=2) -%}
  round( 1.0 * {{ column_name }} / 100, {{ decimal_places }} )
  {%- endmacro %}
  ```
{% endraw %}

  ```sql
  select

  round( 1.0 * amount / 100, 2 )

   as amount
  from raw_payments

  VS

  select
      round( 1.0 * amount / 100, 2 ) as amount
  from raw_payments

  ```

  이 방식을 쓰면 컴파일된 SQL에서 매크로 부분이 여러 줄로 벌어지지 않고 단일 인라인 수식으로 깔끔하게 결합됩니다.

### 5. 자주 발생하는 실수 (Pitfalls)

1. **구문 제어에** **{% raw %}`{{ }}`{% endraw %}** **사용:**

   {% raw %}`{{ if x }}`{% endraw %}처럼 작성하면 에러가 납니다. 조건문/반복문은 출력이 목적이 아니므로 반드시 {% raw %}`{% if x %}`{% endraw %} 형태를 써야 합니다.

2. **닫는 태그 누락:**

   {% raw %}`{% if %}`{% endraw %}, {% raw %}`{% for %}`{% endraw %}, {% raw %}`{% macro %}`{% endraw %}는 각각 {% raw %}`{% endif %}`{% endraw %}, {% raw %}`{% endfor %}`{% endraw %}, {% raw %}`{% endmacro %}`{% endraw %}로 명시적으로 닫아주어야 합니다.

3. **매크로를 models 디렉터리에 작성:**

   `models/` 폴더 내에 매크로를 정의하면 해당 파일 외부에서 정상적으로 참조하기 어렵습니다. 매크로는 반드시 `macros/` 폴더에 둡니다.

## **`first_macro`** **— write** **`cents_to_dollars`** **and refactor** **`stg__payments`**

## first_macro — cents_to_dollars 매크로 작성 및 stg__payments 리팩토링

현재 `stg__payments.sql` 파일에는 센트(cents)를 달러(dollars)로 변환하는 로직이 쿼리 내부에 직접 작성되어 있습니다:

{% raw %}
```sql
select
    id              as payment_id,
    order_id,
    payment_method,
    amount / 100.0  as amount
from {{ source('stripe', 'raw_payments') }}
```
{% endraw %}

단일 모델에서는 이 방식도 괜찮습니다. 하지만 향후 추가될 `stg__refunds`나 `stg__chargebacks` 같은 다른 모델에서도 동일한 단위 변환이 필요해지면 문제가 발생합니다. **복사-붙여넣기 방식은 반올림 정책이 변경될 때마다 여러 곳을 일일이 수정해야 하기 때문입니다**. 매크로를 사용하면 이 로직을 한곳에 정의해 두고 프로젝트 전역에서 재사용할 수 있습니다.

### 매크로 정의와 리팩토링의 연결 방식

실습은 다음 두 단계로 구성됩니다:

- **새 파일** **`macros/cents_to_dollars.sql`** **작성:**

  {% raw %}`round( 1.0 * {{ column_name }} / 100, {{ decimal_places }} )`{% endraw %} 수식을 {% raw %}`{% macro %}`{% endraw %} 블록으로 감싸며, 기본값으로 `decimal_places=2`를 지정합니다. 시작 태그의 `-%}`와 끝 태그의 {% raw %}`{%-`{% endraw %}는 공백과 줄바꿈을 제거하여 매크로가 단일 인라인 표현식으로 깔끔하게 치환되도록 만듭니다.

- **`stg__payments.sql`** **파일 수정:**

  기존의 `amount / 100.0` 구문을 {% raw %}`{{ cents_to_dollars('amount') }} as amount`{% endraw %}로 교체합니다. 여기서 `'amount'`는 매크로가 처리할 컬럼의 이름을 문자열로 전달하는 것이며, 매크로는 렌더링된 SQL에 이 이름을 그대로 삽입합니다.

컴파일 후 해당 줄은 `round( 1.0 * amount / 100, 2 ) as amount`로 변환됩니다. `1.0`을 곱해 부동소수점(float) 연산을 강제하고, `round(..., 2)`로 소수점 둘째 자리까지 제한합니다. 기존 로직보다 정교해졌으며, 시드 데이터 기준으로는 완전히 동일하게 동작합니다.

### 파싱 시점에 dbt가 수행하는 작업

`dbt parse` 또는 파싱을 유발하는 명령어를 실행할 때 dbt는 다음 단계를 거칩니다:

1. `macros/` 디렉터리를 스캔하여 `cents_to_dollars.sql`에 정의된 `cents_to_dollars`를 찾습니다.
2. `target/manifest.json` 파일의 `macros.macro.dbt_project.cents_to_dollars` 경로에 해당 매크로를 등록합니다.
3. 모든 모델 파일을 순회합니다. `stg__payments.sql`에서 {% raw %}`{{ cents_to_dollars('amount') }}`{% endraw %}를 발견하면, `column_name='amount'` 및 `decimal_places=2`를 대입하여 매크로 본문으로 치환합니다.
4. 치환된 최종 SQL을 `target/compiled/dbt_project/models/staging/stg__payments.sql` 경로에 저장합니다.

데이터 웨어하우스가 실제로 실행하는 것은 이 컴파일된 파일입니다. 즉, {% raw %}`{{ cents_to_dollars('amount') }}`{% endraw %}는 사라지고 `round( 1.0 * amount / 100, 2 )`로 대체됩니다. Jinja 레이어는 순수한 전처리기(preprocessor) 역할을 수행합니다.

### 리팩토링 검증 기준

매크로는 기존의 `amount / 100.0`과 동일한 달러 금액을 산출해야 합니다. 검증기는 다음 항목을 간접적으로 점검합니다:

- 모델이 정상적으로 컴파일되고 실행되는지 확인합니다.
- 113개의 결제 행이 여전히 `amount > 0` 및 `amount < 100` 조건을 만족하는지 확인합니다. (센트 단위인 `2600` 등은 100보다 크지만, 달러 단위인 `26.00`은 100 미만이므로 단위 변환 여부를 검증할 수 있습니다.)

다운스트림 모델인 `int_order_payments`와 `fct_orders`는 각각 `sum(amount)`와 `coalesce(p.total_amount, 0) as amount` 집계를 사용하므로, 리팩토링이 정상적이라면 집계 결과 역시 변함없이 유지됩니다.

### 자주 발생하는 실수 (Common pitfalls)

- **컬럼 이름에 따옴표 누락:**

  따옴표 없이 {% raw %}`{{ cents_to_dollars(amount) }}`{% endraw %}로 호출하면 파이썬 변수 `amount`를 찾으려다 파싱 에러가 발생합니다. 반드시 문자열 형태인 {% raw %}`{{ cents_to_dollars('amount') }}`{% endraw %}로 전달해야 합니다.

- **매크로를 모델 파일 내부에 작성:**

  {% raw %}`{% macro %}`{% endraw %} 블록을 모델 파일 내부에 작성해도 기술적으로는 동작하지만, dbt 프로젝트 전역 매크로로 등록되려면 반드시 `macros/` 디렉터리 안에 위치해야 합니다. 관례상 `macros/` 폴더 내에 매크로당 하나의 파일로 관리합니다.

- **공백 제어 대시() 누락:**
  - `%}`와 {% raw %}`{%-`{% endraw %}가 없으면 매크로가 여러 줄로 확장되어 컴파일된 SQL에 불필요한 공백과 빈 줄이 생깁니다. 인라인 수식으로 깔끔하게 떨어지게 하려면 공백 제거 대시를 사용하는 것이 좋습니다.

터미널에서 `n`을 눌러 실습을 시작합니다.

## 단계별 실습 진행 (Steps — exercise walkthrough)

### 1단계: 매크로 파일 생성

프로젝트 루트에서 매크로 디렉터리와 파일을 생성합니다:

```bash
mkdir -p dbt_project/macros
touch dbt_project/macros/cents_to_dollars.sql
```

### 2단계: 매크로 작성

`dbt_project/macros/cents_to_dollars.sql` 파일에 아래 내용을 작성하고 저장합니다:

{% raw %}
```sql
{% macro cents_to_dollars(column_name, decimal_places=2) -%}
round( 1.0 * {{ column_name }} / 100, {{ decimal_places }} )
{%- endmacro %}
```
{% endraw %}

- `column_name`(필수 위치 인자)과 `decimal_places`(기본값 2)를 받습니다.
- SQL 표현식인 `round( 1.0 * <col> / 100, <decimal_places> )`로 렌더링됩니다.
- 시작 부분의 `%}`와 끝 부분의 {% raw %}`{%-`{% endraw %}가 공백을 제거하여 단일 인라인 수식으로 치환됩니다.

### 3단계: stg__payments 모델 수정

`dbt_project/models/staging/stg__payments.sql` 파일을 열고, 기존 `amount / 100.0` 구문을 매크로 호출문으로 교체합니다. 전체 파일 내용은 다음과 같습니다:

{% raw %}
```sql
select
    id                                  as payment_id,
    order_id,
    payment_method,
    {{ cents_to_dollars('amount') }}    as amount
from {{ source('stripe', 'raw_payments') }}
```
{% endraw %}

- 첫 번째 인자로 컬럼 이름을 문자열(`'amount'`)로 전달합니다.

### 4단계: 모델 재실행

매크로가 적용된 스테이징 모델을 실행합니다:

```bash
cd dbt_project
dbt run --select stg__payments
```

초록색 성공 라인이 출력됩니다. 백그라운드에서 dbt가 매크로를 `round( 1.0 * amount / 100, 2 )`로 변환하여 처리합니다.

![image](/assets/img/posts/dbt-18-jinja-macro/img-01.png)

### 5단계: 컴파일된 SQL 확인

매크로가 정상 확장되었는지 확인합니다:

```bash
cat target/compiled/dbt_project/models/staging/stg__payments.sql
```

![image](/assets/img/posts/dbt-18-jinja-macro/img-02.png)

{% raw %}`{{ cents_to_dollars('amount') }}`{% endraw %} 부분이 `round( 1.0 * amount / 100, 2 )`로 변경되어 출력되는 것을 확인할 수 있습니다.

### 6단계: 데이터 확인

변환된 값이 정상인지 조회합니다:

```bash
duckdb ../database/dev.duckdb -c "select payment_id, amount from stg__payments limit 5"
```

`1.00`, `26.00`, `1.50`과 같이 센트가 아닌 달러 단위로 출력되어야 합니다.

### 7단계: 검증 제출

터미널에서 `v`를 눌러 검증을 완료합니다.

### 검증기(Verifier) 확인 기준

- `dbt run --select stg__payments` 명령이 종료 코드 0으로 정상 완료되는지 확인합니다.
- `target/manifest.json`에 `cents_to_dollars`라는 매크로가 등록되어 있는지 확인합니다.
- `select count(*) from stg__payments where amount > 0 and amount < 100` 결과가 **113건**인지 확인합니다 (모든 데이터가 달러 단위로 정상 변환되었는지 검증).

### 주요 실패 원인 및 해결 방법

| **증상** | **해결 방법** |
| --- | --- |
| **Compilation Error: macro 'cents_to_dollars' is undefined** | 매크로 파일 위치가 `dbt_project/macros/`가 아니거나 확장자가 `.sql`이 아닌 경우입니다. 경로(`dbt_project/macros/cents_to_dollars.sql`)를 확인하세요. |
| **Macro cents_to_dollars not found in target/manifest.json** | 매크로 파일은 존재하지만 파싱 에러가 발생한 상태입니다. {% raw %}`{% endmacro %}`{% endraw %} 누락 여부나 이름 오타를 확인하세요. |
| **Compilation Error: '<class ...>' object has no attribute 'amount'** | 따옴표 없이 {% raw %}`{{ cents_to_dollars(amount) }}`{% endraw %}로 작성한 경우입니다. 반드시 `'amount'` 형태로 문자열을 전달해야 합니다. |
| **amount > 0 and amount < 100 조회 결과가 0 또는 다른 값인 경우** | 센트 → 달러 변환 수식이 누락되었거나 나눗셈 수식이 잘못된 경우입니다. 매크로 본문에 `/ 100`이 올바르게 들어갔는지 확인하세요. |
| **Stage 3 테스트 실패 (예: payment_id not_null 등)** | 수정 과정에서 다른 컬럼이 누락되었는지 `select` 목록을 확인하세요. |
