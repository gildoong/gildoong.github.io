---
title: "dbt 고급 테스트 — Severity, Where 필터, Custom Generic Test"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-test, data-quality, custom-test, data-engineering]
description: "테스트 실패 시 warn/error 분기(severity), 조건부 검증(where), 그리고 재사용 가능한 Custom Generic Test 작성법을 정리한다."
---

3단계에서는 `unique`, `not_null`, `accepted_values`, `relationships` 및 단일 테스트(singular tests)를 다루었습니다. 이를 통해 모델의 테스트 성숙도를 L2~L3 수준(모든 기본 키가 테스트되고, 모든 상태 컬럼에 제약 조건이 설정되며, 특이한 엣지 케이스를 위한 단일 테스트가 한두 개 마련된 상태)까지 끌어올릴 수 있었습니다.

6단계는 그 다음 두 단계를 다룹니다. 테스트를 안전하게 배포할 수 있도록 돕는 설정 옵션(config knobs), 프로젝트 규칙을 코드화하는 커스텀 테스트, 사전 구축된 검증 로직을 가져오는 패키지 등을 활용해 테스트를 프로덕션 수준의 품질 관리 시스템으로 발전시키는 과정입니다.

### 테스트 성숙도 5단계

dbt 커뮤니티에서 유용하게 쓰이는 멘탈 모델입니다:

| **레벨** | **상태 및 특징** |
| --- | --- |
| **L1 유아기 (Infancy)** | 테스트 없음. 모든 변경 작업이 추측에 의존함. |
| **L2 걸음마기 (Toddlerhood)** | 최종 모델의 PK 테스트 (`dim_customers.customer_id` 대상 `unique` + `not_null`). |
| **L3 유년기 (Childhood)** | 모델당 약 5개의 테스트. FK 및 Enum 값 커버리지 확보 (3단계 완료 상태). |
| **L4 청소년기 (Adolescence)** | 더 풍부한 검증을 위한 패키지 테스트(`dbt_expectations`), 프로젝트 규칙을 위한 커스텀 제네릭 테스트 도입. |
| **L5 성년기 (Adulthood)** | 높은 커버리지 + 고급 전략 — 심각도(severity) 튜닝, CI 디버깅용 `--store-failures`, 소스 최신성(source freshness), 리팩터링용 `audit_helper`. |

6단계의 목표는 **L3에서 L4로 도약**하는 것입니다.

### 테스트 설정(Config) 매트릭스

모든 제네릭 테스트는 `config:` 블록을 지원합니다. 가장 유용한 5가지 키는 다음과 같습니다:

| **설정 키** | **동작** |
| --- | --- |
| **severity** | `error`(기본값 — 실행 실패 처리) 또는 `warn`(경고 후 계속 진행). 문제는 감지하되 배포 자체를 중단시켜선 안 되는 테스트에 유용합니다. |
| **where** | 테스트 쿼리에 적용되는 행 수준(row-level) 필터. 최근 데이터나 삭제되지 않은 행 등으로 검증 범위를 한정할 때 유용합니다. |
| **limit** | 반환되는 실패 행(bad rows)의 개수를 제한합니다. 수천 건의 오류가 발생할 수 있는 테스트에서 CI 로그의 가독성을 유지하기 위해(예: 100개로 제한) 사용합니다. |
| **error_if / warn_if** | 임계값 기반 심각도 설정. "오류 행이 10건 초과면 경고, 30건 초과면 오류"와 같이 실패 수량이 적을 때는 관대하게, 많을 때는 엄격하게 제어합니다. |
| **store_failures** | 실패한 행들을 실제 데이터 웨어하우스 테이블(기본값: `dbt_test__audit` 스키마)로 구체화(materialize)하여 실행 후 직접 쿼리해 디버깅할 수 있게 합니다. |

**여러 설정을 조합한 예시:**

```yaml
- name: status
  tests:
    - accepted_values:
        values: [placed, shipped, completed, return_pending, returned]
        config:
          severity: warn
          where: "order_date >= '2018-01-01'"
          store_failures: true
```

> **해석:** "허용된 값 목록을 기준으로 `status`를 검사하되, 2018년 이후의 주문만 대상으로 검사하고, 오류(error) 대신 경고(warn)만 발생시킵니다. 나중에 디버깅할 수 있도록 실패한 행들은 쿼리 가능한 테이블에 보관합니다."

### 설정이 위치하는 세 가지 경로

우선순위가 낮은 곳에서 높은 곳 순서입니다:

1. **`dbt_project.yml`** — 프로젝트 전역 기본값: `tests: +severity: warn`으로 설정하면 프로젝트의 모든 테스트가 경고 모드로 동작합니다.
2. **YAML 테스트 config 블록** — 개별 테스트 단위 설정 (위 예시 참조).
3. **단일 테스트 SQL 내 인라인 config 블록** — `tests/*.sql` 파일 상단에 {% raw %}`{{ config(severity='warn') }}`{% endraw %} 작성.

dbt의 일반적인 규칙과 일치합니다: **프로젝트 전역 → 폴더/파일 전역 → 노드별 개별 설정** 순으로 적용되며, 가장 구체적인 설정이 우선합니다.

### 패키지 테스트의 역할

기본 제공 테스트는 기초적인 검증을 담당합니다. dbt 커뮤니티는 그 이상의 공백을 채우기 위해 두 가지 대형 테스트 패키지를 구축했습니다:

| **패키지** | **추가되는 기능** |
| --- | --- |
| **dbt_utils** | 기본 테스트의 확장 변형: `dbt_utils.expression_is_true`, `dbt_utils.unique_combination_of_columns`, `dbt_utils.not_null_proportion`. 가장 기본적으로 활용되는 3가지입니다. |
| **dbt_expectations** | Great Expectations에서 영감을 받음. `expect_column_values_to_be_between`, `expect_column_mean_to_be_between`, `expect_row_values_to_have_data_for_every_n_datepart` 등 풍부한 통계 기반 테스트 제공. |
| **audit_helper** | 리팩터링 전용: 신규 모델과 기존 레거시 버전을 행 단위로 비교합니다. 엄밀히 말해 일반 테스트보다는 감사(audit) 도구에 가깝습니다. |

5단계에서 이미 `dbt_utils`를 설치했습니다. 6단계의 `dbt_expectations_install` 실습에서는 두 번째 패키지를 설치하고 해당 검증 로직 중 하나를 적용합니다.

### 커스텀 제네릭 테스트 — 패키지로 부족할 때

어떤 검증 규칙은 프로젝트 고유의 성격을 띱니다. "이 코드베이스의 모든 주문 금액은 항상 양수여야 한다", "모든 지표 컬럼은 평일에 항상 null이 아니어야 한다" 같은 규칙은 기존 패키지 매크로에 정확히 들어맞지 않지만, 그렇다고 검증이 필요한 모델마다 일일이 단일 테스트(singular test)를 새로 짜는 것도 비효율적입니다.

이때 **커스텀 제네릭 테스트**를 작성합니다. Jinja 테스트 블록을 한 번만 정의하면 됩니다:

{% raw %}
```txt
{% test positive(model, column_name) %}
select * from{{ model }} where{{ column_name }} <= 0{% endtest %}
```
{% endraw %}

정의 후에는 어떤 모델의 어떤 컬럼에든 바로 적용할 수 있습니다:

```yaml
columns:
  - name: total_amount
    tests:
      - positive
  - name: payment_count
    tests:
      - positive
```

커스텀 제네릭 테스트는 일회성 SQL(단일 테스트)과 **프로젝트 컨벤션(기본 제공 테스트)** 사이를 잇는 가교 역할을 합니다. 규칙을 한 번 코드화하면 어디서나 재사용할 수 있습니다.

### 6단계 실습 내용

실습을 통해 L4 수준의 테스트를 직접 구현합니다:

- **`severity_warn`**: 3단계의 `accepted_values` 테스트에 `severity: warn`과 `where:`를 추가하여 config 블록 활용법을 학습합니다.
- **`custom_generic_test`**: `positive` 제네릭 테스트를 작성하고, `int_order_payments`의 숫자형 컬럼에 적용하여 커스텀 테스트 메커니즘을 익힙니다.
- **`dbt_expectations_install`**: 패키지를 설치하고, `fct_orders.amount`에 `expect_column_values_to_be_between`을 추가해 패키지 테스트 활용법을 확인합니다.

그 외 6단계 항목(`dbt_show_command`, `commands_tour`, `target_directory_tour`)은 숙련된 실무자가 일상적으로 dbt CLI 환경을 탐색하고 다루는 방식을 다룹니다.

### 흔히 발생하는 실수 (Common pitfalls)

- **반드시 실패(hard-fail)해야 하는 테스트에** **`severity: warn`****을 지정하는 경우**: 테스트의 목적은 잘못된 데이터를 걸러내는 것입니다. 모든 테스트를 warn으로 낮추면 테스트가 단순 형식적인 절차로 전락합니다. `warn`은 정보 확인용(지표 수치가 약간 틀어졌거나 집계 건수가 평소보다 조금 많은 경우 등)으로만 제한하고, 기본 키 고유성 검사 등에는 절대 사용하지 마세요.
- **실제 문제를 가려버리는** **`where:`** **필터**: `where: "is_active = true"` 절을 추가하면 비활성 행을 건너뛰어 테스트가 통과하게 됩니다. 비활성 행에 해당 제약 조건이 필요 없는 것이 맞다면 괜찮지만, 고쳐야 할 데이터 오류를 단순히 숨기기 위해 `where:`를 사용하는 것은 위험합니다.
- **`store_failures`****가 1회성(단발성)이라는 점을 간과하는 경우**: 감사 테이블(audit table)은 가장 최근 실행 시 실패한 데이터만 보관하며, 자체적인 이력(히스토리) 추적 기능은 없습니다. 시간에 따른 실패 추세를 파악해야 한다면 별도 파이프라인(또는 `dbt_dataquality` 패키지)을 구성해야 합니다.

## **`severity: warn`** **and** **`where:`** **— soft tests with row-level filters**

3단계에서 `stg__orders.status` 컬럼에 설정했던 `accepted_values` 테스트는 엄격하게 고정(hard-pinned)되어 있었습니다. `[placed, shipped, completed, return_pending, returned]` 이외의 값이 하나라도 들어오면 테스트 실패, 전체 실행 중단, 그리고 후속 모델 빌드 차단으로 이어집니다. 대개의 경우 이러한 동작이 적절하지만, 항상 그런 것만은 아닙니다.

이 실습에서는 테스트의 엄격성을 완화할 수 있는 두 가지 설정 키인 **`severity`**(오류를 경고로 완화)와 **`where`**(특정 행 하위 집합으로 테스트 범위 한정)를 다룹니다.

### `severity: warn`의 동작 방식

기본적으로 모든 테스트는 `severity: error`로 설정되어 있습니다. 테스트 쿼리가 1개 이상의 잘못된 행을 반환할 때 dbt는 다음을 수행합니다:

1. 해당 테스트를 실패(failed)로 표시
2. 실행 전체를 실패로 처리 (0이 아닌 종료 코드 반환)
3. `dbt build` 실행 시 해당 모델에 의존하는 하위 모델들의 빌드를 건너뜀(skip)

반면 `severity: warn`은 이 동작을 유연하게 완화합니다:

1. 해당 테스트를 경고(warned)로 표시
2. 실행을 멈추지 않고 계속 진행하며 성공(종료 코드 0)으로 완료
3. 하위 모델들이 정상적으로 계속 빌드됨

경고 내용은 dbt 로그에 `[WARN]` 태그로 출력되며, `target/run_results.json`에 `status: "warn"`으로 기록됩니다. 종료 코드(exit code)만 확인하는 CI 시스템은 정상(Green)으로 통과시키고, 사람이 로그를 볼 때만 문제를 확인할 수 있습니다.

#### 적용하기 좋은 경우

- **정보성 테스트**: 변동성이 있는 지표에 적용된 `expect_column_values_to_be_between` 등. 지난주 값이 일반적인 범위를 벗어났을 때 자연스러운 변동으로 인해 전체 배포가 차단되는 것을 원치 않는 경우.
- **완전히 통제할 수 없는 데이터**: 서드파티 데이터 피드에 대한 `not_null` 테스트 등. 가끔 누락이 발생할 때 배포를 중단하지 않고 현황만 모니터링하려는 경우.
- **마이그레이션 기간**: 예외 케이스가 발생할 것을 이미 알고 있는 전환 작업 중에 엄격한 테스트를 일시적으로 완화한 뒤 나중에 복원하는 경우.

#### 절대 사용해서는 안 되는 경우

- **기본 키(PK)의 고유성(****`unique`****)**: 반드시 즉시 실행을 중단(hard-fail)해야 함
- **외래 키(FK) 무결성(****`relationships`****)**: 동일하게 즉시 실패 처리 필요
- **하위 비즈니스 로직을 조용히 망가뜨릴 수 있는 모든 데이터 불일치**

### `where:`의 동작 방식

`where:`는 테스트 쿼리에 적용되는 행 수준(row-level) 필터입니다. dbt는 작성된 테스트 SQL을 대략 다음과 같은 형태로 감싸서 실행합니다:

```sql
select count(*) from (
    select * from <test_query>
    where <your where clause>
) bad_rows
```

*(개념적인 구조이며, 실제 SQL은 테스트 종류에 따라 조금씩 다릅니다.)*

결과적으로 `where` 조건에 일치하는 행들 사이에서 발생한 위반 사항만 집계됩니다.

대표적인 사용 사례는 "2018년 이후 주문에 대해서만 검증"하는 것입니다. 마이그레이션 이전의 레거시 값(예: 과거에 쓰이던 `pending` 상태)을 가진 이전 주문 데이터는 테스트를 유발하지 않습니다.

#### 주요 사용 사례

- **시간 범위 제한 검증**: "상태 Enum 제약은 최근 주문에만 적용" — 과거 레거시 데이터는 그대로 유지.
- **하위 집합별 고유 규칙**: "활성 사용자에게만 이메일 필수(`not_null`)" — 비활성화된 계정의 빈 이메일은 허용.
- **알려진 오류 제외**: "이미 분류 및 파악이 끝난 특정 5개 행을 제외한 외래 키 무결성 검사" — 근본적인 원인을 수정하는 동안의 임시 조치.

> **주의점:** `where:`는 실패하는 원인을 필터링해 숨김으로써 테스트를 통과시켜 버리기 가장 쉬운 방법이기도 합니다. 따라서 YAML 파일에 해당 `where` 절이 왜 존재하는지 **주석으로 사유를 명시**해 두는 것이 좋습니다.

### 조합: `severity: warn` + `where:`

두 설정은 자연스럽게 결합됩니다. 아래 2단계 실습 예시처럼 `stg__orders.status` 컬럼의 기존 `accepted_values` 테스트 아래 `config:` 블록으로 함께 지정할 수 있습니다.

이는 "2018년 이후 주문 중 상태값이 지정된 목록에 포함되지 않는 경우, 에러를 내지 말고 경고만 표시하라"는 의미입니다. 완화된 처리(`warn`)와 범위 한정(`where`)이 동시에 적용된 형태입니다.

현재 시드(seed) 데이터의 모든 주문 상태는 허용 목록에 포함되어 있으므로, 설정 구문이 정상 작동하더라도 경고 없이 조용히 통과합니다.

### dbt가 매니페스트(manifest)에 설정을 기록하는 방식

`dbt parse`가 실행되면, 테스트의 매니페스트 항목에 다음과 같이 반영됩니다:

```json
{
    "test_metadata": {
        "name": "accepted_values",
        ...
    },
    "config": {
        "severity": "warn",
        "where": "order_date >= '2018-01-01'",
        ...
    }
}
```

검증기(verifier)는 매니페스트의 설정을 직접 파싱하지 않고, YAML 파일 내에 `severity: warn` 문자열이 존재하는지만 단순 검사합니다. 이는 구현이 간단하면서도 설정 누락이나 키 위치 오류 같은 실수를 정확히 잡아낼 수 있습니다.

### 흔히 발생하는 실수 (Common pitfalls)

- **`severity:`****를** **`config:`** **블록 바깥에 두는 경우**: 반드시 `config:` 아래에 중첩되어야 합니다. 테스트 이름 바로 아래에 단독으로 작성하면 적용되지 않습니다.
- **`where:`** **절 컬럼명 인용 부호 누락/오류**: dbt가 해당 `where` 절을 SQL에 직접 삽입하므로, 웨어하우스에서 유효한 식별자여야 합니다. DuckDB에서는 소문자 컬럼명의 경우 따옴표 없이 바로 사용할 수 있습니다.
- **실패 사례 없이** **`severity: warn`** **동작 확인하기**: 테스트가 통과하는 상태에서는 `error`와 `warn`의 차이를 눈으로 확인하기 어렵습니다. 설정이 잘 동작하는지 검증하려면 `values:` 목록 중 하나를 임시로 지워 테스트 실패 상황을 유도해 보세요. 에러 대신 경고가 발생하는 것을 확인할 수 있습니다. (검증을 위해 `v`를 누르기 전에 원상 복구해야 합니다.)

### 실습 단계별 안내 (Walkthrough)

1. `dbt_project/models/staging/_models.yml` 파일을 엽니다. `stg__orders` 아래의 `status` 컬럼을 찾습니다. 현재 구조:
   ```yaml
   - name: status
     description: "Order lifecycle state."
     tests:
       - accepted_values:
           values: [placed, shipped, completed, return_pending, returned]
   ```
2. `config` 블록이 포함된 확장 형태로 수정합니다:
   ```yaml
   - name: status
     description: "Order lifecycle state."
     tests:
       - accepted_values:
           values: [placed, shipped, completed, return_pending, returned]
           config:
             severity: warn
             where: "order_date >= '2018-01-01'"
   ```

   **체크 포인트:**

   - `config:`는 `tests` 레벨이 아닌, `accepted_values:` 아래에 중첩되어야 합니다. 들여쓰기를 `values:`와 동일한 위치에 맞추세요.
   - `where:`의 값은 문자열이어야 합니다. YAML 문자열(`"..."`) 안에 날짜 리터럴이 들어가므로 날짜에는 작은따옴표(`'2018-01-01'`)를 사용하세요.
3. 스테이징 테스트를 실행하여 YAML 구문 파싱과 테스트 동작을 확인합니다.
   ```bash
   cd dbt_project
   dbt test --select stg__orders
   ```

![image](/assets/img/posts/dbt-22-advanced-testing/img-01.png)

   모든 테스트가 오류 없이 통과해야 합니다. 현재 시드 데이터의 상태값들은 모두 유효하므로 경고가 뜨지 않지만, 설정 자체는 정상적으로 적용된 상태입니다.

4. *(선택 사항: warn 동작 직접 확인)* `values:` 목록에서 임시로 `returned`를 제외해 봅니다:
   ```txt
   values: [placed, shipped, completed, return_pending]
   ```

   이 상태에서 `dbt test --select stg__orders`를 다시 실행해 보세요. `FAIL` 대신 `WARN`이 출력되고, 최종 종료 코드는 정상(0)으로 끝나며 `1 of 4 WARN` 메시지가 확인됩니다. 확인 후 `v`를 누르기 전에 반드시 `returned`를 다시 추가해 원래대로 복원하세요.

5. `v`를 눌러 검증을 수행합니다.

### 검증기(Verifier) 검사 항목

- `dbt test --select stg__orders` 명령어가 종료 코드 0으로 성공하는지 여부 (YAML 유효성 및 테스트 실행 확인)
- `dbt_project/models/staging/_models.yml` 파일 내에 `severity: warn` 문자열이 정확히 포함되어 있는지 여부

### 주요 실패 증상 및 조치 방법

| **증상** | **조치 방법** |
| --- | --- |
| `Compilation Error: ... unable to find configuration ... 'severity'` | `severity:` 키의 들여쓰기 위치가 잘못되었습니다. 반드시 `accepted_values:` 아래에 위치한 `config:` 블록 내부로 이동하세요. |
| YAML 파싱 에러로 인한 `dbt test` 실패 | 들여쓰기를 확인하세요. 계층 구조는 `tests:` → `- accepted_values:` → `values:` 및 `config:` (동일 레벨) 순입니다. `config:`가 `tests:`와 같은 레벨에 있으면 구문 에러가 발생합니다. |
| `file 'dbt_project/models/staging/_models.yml' does not contain 'severity: warn'` | 파일에 해당 문자열이 저장되지 않았습니다. 파일을 저장했는지, 오타 없이 정확히 소문자 `severity: warn`으로 작성되었는지 확인하세요. |
| 4단계 실험 후 `Compilation Error: 'placed' is not in the accepted values list` 발생 | `values:` 목록을 복원하는 것을 잊었습니다. 목록 끝에 다시 `returned`를 추가하세요. |

## **Custom generic tests — codify a project convention as a reusable test**

지금까지 세 가지 유형의 테스트를 다루었습니다:

- **기본 제공 제네릭 테스트 (Built-in generic tests)**: `unique`, `not_null`, `accepted_values`, `relationships` (3단계). 사전 정의되어 어디서나 재사용 가능.
- **단일 테스트 (Singular tests)**: `tests/` 폴더에 직접 작성한 SQL 파일. 모델 하나, 검증 규칙 하나에 대응하며 파라미터가 없음 (3단계).
- **패키지 테스트 (Package tests)**: `dbt_utils.expression_is_true`, 곧 다룰 `dbt_expectations.expect_column_values_to_be_between` (5/6단계). 외부에 정의되어 이름으로 호출.

여기에 네 번째 유형이 있습니다. 바로 커스텀 제네릭 테스트(Custom generic tests)입니다. 테스트 로직을 한 번 작성하고 `model`과 `column_name`으로 파라미터화하면, 원하는 만큼 다양한 모델 및 컬럼 조합에 적용할 수 있습니다. 단일 테스트(프로젝트 전용)와 기본 제공 테스트(재사용 가능)의 중간 지점에 위치합니다.

### 커스텀 제네릭 테스트의 구조

커스텀 제네릭 테스트는 `dbt_project/tests/generic/<이름>.sql` 경로에 위치합니다. 아래 실습 가이드에서 작성할 전체 파일은 {% raw %}`select * from {{ model }} where {{ column_name }} < 0`{% endraw %}을 본문으로 하는 {% raw %}`{% test non_negative(model, column_name) %}`{% endraw %} 블록입니다. 주목해야 할 구조적 특징 3가지는 다음과 같습니다:

- {% raw %}`{% test name(args) %}`{% endraw %}: {% raw %}`{% macro %}`{% endraw %}와 동일한 형태이며 키워드만 다릅니다. 첫 두 인자는 항상 `model`(부모 dbt relation)과 `column_name`(테스트 대상 컬럼)이어야 합니다. 파라미터화된 테스트를 위해 인자를 추가로 넘길 수도 있습니다.
- **본문은 실패 행(bad rows)을 반환하는** **`select`** **문**: 단일 테스트와 동일한 계약(contract)을 따릅니다. 반환 행이 0개면 통과(pass), 1개 이상이면 실패(fail)입니다.
- {% raw %}`{{ model }}`{% endraw %} 및 {% raw %}`{{ column_name }}`{% endraw %}: dbt가 파싱 시점에 YAML 설정 위치의 실제 모델 relation과 컬럼명으로 Jinja 치환합니다.

### 적용 방법

스키마 YAML 파일 내 컬럼의 `tests:` 블록 아래에 테스트 이름을 기재합니다. 프로젝트 로컬 테스트이므로 `dbt_utils.`나 `dbt_expectations.` 같은 접두사는 붙이지 않습니다:

```yaml
columns:
  - name: total_amount
    tests:
      - non_negative
  - name: payment_count
    tests:
      - non_negative
```

두 개의 컬럼에 동일한 `non_negative` 매크로 테스트가 적용되며, dbt는 매니페스트(manifest)에서 이를 각각 별도의 테스트 노드로 확장합니다:

- `test.dbt_project.non_negative_int_order_payments_total_amount`
- `test.dbt_project.non_negative_int_order_payments_payment_count`

명명 규칙은 `<테스트이름>_<모델명>_<컬럼명>`으로, 기본 제공 테스트(`unique_stg__customers_customer_id` 등)와 동일합니다.

### 언제 커스텀 제네릭 테스트를 작성해야 하는가?

다음 의사결정 트리를 따르세요:

1. **기본 제공 테스트로 검증 가능한가?** → 기본 제공 테스트 사용.
2. **`dbt_utils`****나** **`dbt_expectations`****로 가능한가?** → 패키지 테스트 사용.
3. **해당 검증 규칙이 단 하나의 모델에만 특화되어 있는가?** → `tests/`에 단일 테스트(singular test) 작성.
4. **여러 모델에 걸쳐 적용되는 프로젝트 전반의 공통 규칙인가?** (예: "모든 매출 관련 컬럼은 음수가 아니어야 한다")→ **커스텀 제네릭 테스트 작성**.

3단계의 단일 테스트(`assert_no_negative_payment_totals.sql`)는 `int_order_payments.total_amount` 하나에만 적용된 1회성이었습니다. 이를 커스텀 제네릭 테스트(`non_negative`)로 승격시키면 SQL을 복사-붙여넣기할 필요 없이 모든 숫자형 컬럼에 손쉽게 동일한 검증을 적용할 수 있습니다.

### 파일 위치 — `tests/generic/` vs `tests/`

| **폴더** | **포함되는 파일** | **dbt의 인식 방식** |
| --- | --- | --- |
| **`tests/`** | 단일 테스트(Singular test) SQL 파일 (실패 행을 반환하는 순수 select 문). | `tests/` 아래의 모든 `.sql` 파일을 스캔하여 각각을 개별 테스트 노드로 처리합니다. 하위 폴더도 동작하지만, 관례적으로 루트 레벨에 단일 테스트를 둡니다. |
| **`tests/generic/`** | 커스텀 제네릭 테스트 정의 파일 ({% raw %}`{% test name(...) %}`{% endraw %} 블록). | `tests/generic/` 폴더를 스캔하여 테스트 블록이 포함된 파일을 찾고, 각각을 호출 가능한 제네릭 테스트로 등록합니다. |

`dbt init`으로 생성된 기본 프로젝트 구조에는 `tests/generic/` 폴더가 없으므로 이번 실습에서 직접 생성합니다.

### 왜 "제네릭(Generic)"이라고 부르는가?

어떤 컬럼에든 범용적으로 호출할 수 있기 때문에 "제네릭"이라고 부릅니다. 기본 제공 테스트(`unique`, `not_null`)도 기본적으로 제네릭 방식입니다. 컬럼을 인자로 받아 특정 속성을 검사합니다. 커스텀 제네릭 테스트 역시 동일한 패턴을 따릅니다.

그 대안인 "단일(singular)" 테스트는 특정 위치 한 곳에 종속적(specific)입니다. 재사용성은 떨어지지만 일회성 검증 규칙을 빠르게 작성할 때 유용합니다.

### 흔히 발생하는 실수 (Common pitfalls)

- **`tests/generic/non_negative.sql`** **대신** **`tests/non_negative.sql`****에 저장하는 경우**: dbt가 이를 단일 테스트로 인식하여({% raw %}`{% test %}`{% endraw %} 블록이 아닌 순수 select SQL을 기대하므로) 구문 오류를 냅니다. 폴더 위치가 중요합니다.
- **{% raw %}`{% endtest %}`{% endraw %}** **누락**: {% raw %}`{% macro %}`{% endraw %} → {% raw %}`{% endmacro %}`{% endraw %}와 마찬가지로 명시적인 닫는 태그가 필수입니다.
- **기본 제공 테스트와의 이름 충돌**: {% raw %}`{% test unique(model, column_name) %}`{% endraw %}처럼 작성하면 프로젝트 전체에서 dbt 기본 `unique` 테스트를 덮어쓰게 됩니다. 의도된 경우가 아니라면 기본 테스트와 겹치지 않는 이름을 지정하세요.
- **컬럼명 하드코딩**: {% raw %}`{% test non_negative(model) %}`{% endraw %}처럼 `column_name` 인자를 제외하면 모델 레벨 검사로 한정되어 재사용성이 떨어집니다. `column_name`을 파라미터로 유지하는 것이 좋습니다.

### 실습 단계별 안내 (Walkthrough)

1. `dbt_project/models/intermediate/int_order_payments.sql`을 열고 {% raw %}`{{ config(materialized='ephemeral') }}`{% endraw %} 라인을 삭제하여 `select` 문만 남깁니다. 명시적 오버라이드가 없으면 폴더 기본값인 `view`로 롤백됩니다.

   수정 후 파일 내용:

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

   웨어하우스에 뷰로 다시 빌드되도록 실행합니다:

   ```bash
   cd dbt_project
   dbt run --select int_order_payments
   ```
2. 레포지토리 루트에서 `tests/generic/` 폴더와 테스트 파일을 생성합니다:
   ```txt
   mkdir -p dbt_project/tests/generic
   touch dbt_project/tests/generic/non_negative.sql
   ```
3. `non_negative.sql`에 다음 내용을 붙여넣습니다:
   {% raw %}
```sql
   {% test non_negative(model, column_name) %}

   select *
   from {{ model }} # from<띄워쓰기 필수>
   where {{ column_name }} < 0 # where<띄워쓰기 필수>

   {% endtest %}
   ```
{% endraw %}

   - {% raw %}`{% test non_negative(model, column_name) %}`{% endraw %}로 정의를 시작합니다.
   - 본문은 검증에 실패하는 행(즉 `< 0`)을 반환하는 select 쿼리입니다.
   - {% raw %}`{% endtest %}`{% endraw %}로 블록을 닫습니다.

     *(참고:* *`<= 0`**이 아닌* *`< 0`**인 이유는 환불 주문의 경우* *`total_amount = 0`**이 정상 값일 수 있기 때문입니다.)*

4. `dbt_project/models/intermediate/_models.yml` 파일을 새로 생성합니다:
   ```yaml
   version: 2

   models:
     - name: int_order_payments
       description: "Per-order rollup of payment events from stg__payments."
       columns:
         - name: order_id
           description: "Primary key."
           tests:
             - unique
             - not_null
         - name: total_amount
           description: "Sum of all payment amounts (in dollars) for the order. Refunds can sum to 0."
           tests:
             - non_negative
         - name: payment_count
           description: "Number of payment events that rolled up into this order."
           tests:
             - non_negative
   ```

   `order_id`에 대한 `unique` + `not_null`, 그리고 두 숫자형 컬럼에 새로 만든 `non_negative` 테스트가 적용되었습니다.

5. 테스트를 실행합니다.
   ```bash
   dbt test --select int_order_payments
   ```

   4개의 테스트가 모두 통과해야 합니다:

![image](/assets/img/posts/dbt-22-advanced-testing/img-02.png)

   ```txt
   Done. PASS=4 WARN=0 ERROR=0 SKIP=0 TOTAL=4
   ```
6. 매니페스트에 테스트가 정상 등록되었는지 확인합니다:
   ```bash
   dbt ls --resource-type test --select int_order_payments
   ```

   다음과 같은 결과 라인이 출력됩니다:

   ```txt
   dbt_project.unique_int_order_payments_order_id
   dbt_project.not_null_int_order_payments_order_id
   dbt_project.non_negative_int_order_payments_total_amount
   dbt_project.non_negative_int_order_payments_payment_count
   ```
7. `v`를 눌러 검증을 수행합니다.

### 검증기(Verifier) 검사 항목

- `dbt_project/tests/generic/non_negative.sql` 파일이 존재하는지 여부
- 해당 파일에 {% raw %}`{% test non_negative`{% endraw %} 문자열이 포함되어 있는지 여부
- `dbt test --select int_order_payments` 명령어가 모든 테스트를 통과하고 종료 코드 0으로 끝나는지 여부

### 주요 실패 증상 및 조치 방법

| **증상** | **조치 방법** |
| --- | --- |
| `path 'dbt_project/tests/generic/non_negative.sql' does not exist` | 파일 위치가 잘못되었습니다. `tests/`가 아니라 반드시 `tests/generic/` 하위에 위치해야 합니다. |
| `Compilation Error: 'non_negative' is undefined` | 두 가지 원인: (a) 파일이 `tests/generic/`이 아닌 `tests/`에 있는 경우 (단일 테스트로 파싱됨), (b) {% raw %}`{% test ... %}`{% endraw %} 구문에 문법 오류가 있어 등록되지 않은 경우. `dbt parse`를 실행해 정확한 오류를 확인하세요. |
| `compiled SQL is not a valid select` 오류 | 테스트 본문이 유효한 select 문이 아닙니다. 테스트 본문은 반드시 행을 반환하는 단일 쿼리여야 합니다. |
| YAML에서 `macro 'non_negative' is undefined` 오류 | dbt가 테스트를 찾지 못했습니다. 파일 경로를 다시 확인하고 `dbt parse`가 정상 종료되는지 확인하세요. |
| 테스트 결과가 `FAIL`로 나오는 경우 | 실제 데이터가 검증 규칙을 위반했습니다. `select * from int_order_payments where total_amount < 0` 쿼리를 실행해 실제 데이터를 확인하세요. (시드 데이터에서는 발생하지 않아야 함) |

### 통과 후 단계

`n`을 누르세요. 다음 실습에서는 `dbt_expectations` 패키지를 설치하고, `expect_column_values_to_be_between` 등 풍부한 통계 검증 테스트를 프로젝트에 적용하는 방법을 다룹니다.
