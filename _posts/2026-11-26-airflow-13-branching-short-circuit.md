---
title: "Apache Airflow 핵심 정리 (13) — 분기 처리(Branching)와 단락 평가(Short Circuit)"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, branching, short-circuit, control-flow, data-engineering]
description: "조건에 따라 실행 경로를 분기하는 @task.branch와 조건 미충족 시 하위 태스크를 건너뛰는 @task.short_circuit을 정리한다."
---

### The Problem (문제 상황)

일부 파이프라인은 런타임(실행 시점)의 조건에 따라 서로 다른 경로로 실행되어야 합니다. 예를 들어, 데이터 품질 검사(Data Quality Check) 태스크가 실패하면 알림(Alert) 태스크로 이동하고, 성공하면 데이터 적재(Load) 태스크로 이동해야 할 수 있습니다. 또는 평일 실행은 증분 적재(Incremental)로 처리하고, 주말 실행은 전체 갱신(Full refresh)을 수행하도록 구성할 수도 있습니다. 핵심 요구사항은 명확합니다. **하나의 경로를 선택하고, 나머지 경로는 건너뛰는(Skip) 것**입니다.

## `@task.branch` 데코레이터

`@task.branch`는 다음 단계에서 실제로 실행되어야 할 하위(Downstream) 태스크의 `task_id` 문자열(또는 `task_id`들의 리스트)을 반환합니다. 선택받지 못한 다른 모든 하위 태스크들은 자동으로 건너뜀(`skipped`) 처리됩니다.

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def branching():

    @task.branch
    def check_quality():
        quality_ok = True  # 실제 환경에서는 데이터 품질 검증 로직으로 대체
        if quality_ok:
            return "load"
        else:
            return "skip"

    @task
    def load():
        print("Data quality passed, loading to warehouse")

    @task
    def skip():
        print("Data quality failed, skipping load")

    # 분기 태스크 뒤에 후보가 될 모든 하위 태스크를 리스트로 연결
    check_quality() >> [load(), skip()]

branching()
```

> **[Airflow 3.0 코드 및 패키지 변경점 분석]**
>
> 1. **Task SDK 통합 (****`from airflow.sdk import dag, task`****):**
>    - **Airflow 2.x:** `from airflow.decorators import dag, task`를 사용했습니다.
>    - **Airflow 3.0:** `@task.branch` 역시 코어에서 분리된 **`airflow.sdk`*에 기본 탑재되어 제공됩니다.
> 2. **전통적인** **`BranchPythonOperator`****의 패키지 이동:**
>    - 데코레이터(`@task.branch`) 대신 클래스를 직접 가져다 쓰는 레거시/전통 방식을 사용할 경우, 임포트 경로가 크게 바뀌었습니다.
>    - **Airflow 2.x:** `from airflow.operators.python import BranchPythonOperator`
>    - **Airflow 3.0:** 코어 경량화로 인해 `from airflow.providers.standard.operators.python import BranchPythonOperator` (Standard 프로바이더 패키지)로 이동했습니다. 신규 작성 시에는 위 강의안처럼 `@task.branch`를 쓰는 것이 Airflow 3.0의 표준 권장 방식입니다.
> 3. **SQL 및 시간 기반 분기 오퍼레이터 활용:**
>    - 파이썬 코드로 조건을 짜는 것 외에도, DB 쿼리 결과(True/False/1/0)에 따라 분기하는 `BranchSQLOperator`(`common.sql` 프로바이더)나 요일/시간대에 따라 분기하는 `BranchDayOfWeekOperator`, `BranchDateTimeOperator`(`standard` 프로바이더)도 동일하게 지원됩니다.

## Returning Multiple Task IDs (여러 개의 Task ID 반환하기)

`@task.branch` 함수가 문자열 하나 대신 리스트(List)를 반환하면, 여러 분기 경로를 동시에 병렬로 실행할 수 있습니다.

```py
@task.branch
def route():
    return ["notify_slack", "write_audit_log"]   # 두 태스크 모두 실행됨
```

*(참고: 만약 아무 태스크도 실행하고 싶지 않다면 빈 리스트* *`[]`* *또는* *`None`**을 반환하면 연결된 모든 하위 태스크가* *`skipped`* *처리됩니다.)*

## Downstream of Skipped Tasks (건너뛴 태스크의 하위 작업 처리)

기본적으로, 건너뛴(`skipped`) 태스크의 하위에 연결된 모든 후속 태스크들도 연쇄적으로 함께 건너뜀 처리됩니다 (Cascading skip, 연쇄 스킵).

> **[실무 핵심 팁: 분기된 경로를 다시 하나로 합칠 때 (****`TriggerRule`****)]**
>
> 강의안의 **"연쇄 스킵(Cascading skip)"** 특성 때문에 실무에서 가장 많이 겪는 문제가 바로 **분기 후 합류(Join) 구간**입니다.
>
> 예를 들어 `check_quality() >> [load(), skip()] >> cleanup()` 처럼 마지막에 공통 정리 작업(`cleanup`)을 붙이면 어떻게 될까요?
>
> - Airflow 태스크의 기본 실행 규칙(`trigger_rule`)은 **`all_success`**(상위 태스크가 **모두 성공**해야 실행)입니다.
> - 하지만 분기 처리가 되면 `load`와 `skip` 중 하나는 무조건 `skipped` 상태가 되므로, `cleanup()` 태스크는 영원히 실행되지 않고 덩달아 **`skipped`** 되어버립니다!
> - 따라서 분기된 경로가 다시 하나로 합쳐지는 지점의 태스크에는 반드시 **`trigger_rule="none_failed_min_one_success"`** 옵션을 지정해야 합니다.
>
> ```py
> @task(trigger_rule="none_failed_min_one_success")
> def cleanup():
>     print("실패한 상위 태스크가 없고 최소 1개 경로가 성공했으므로 정상 실행됩니다!")
> ```

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **`task_id`** **문자열 대신 태스크 객체(함수)를 반환하는 실수:** `return load`라고 작성하면 문자열 `"load"`가 아니라 파이썬 함수 객체 자체를 반환하게 되어 에러가 발생합니다. 반드시 실행할 태스크의 `task_id`와 일치하는 문자열(`"load"`)을 반환하세요. *(만약* *`@task(task_id="custom_name")`**으로 이름을 바꿨거나* *`@task_group`* *내부에 있다면* *`"group_id.task_id"`* *형태의 정확한 ID 문자열을 반환해야 합니다.)*
- **분기 태스크가 상위 XCom에 의존할 때의 실패 전파:** Airflow가 어느 경로로 갈지 결정하려면 먼저 분기 태스크(`@task.branch`) 자체가 성공적으로 끝나야 합니다. 만약 분기 태스크 내부에서 예외(Exception)가 발생해 실패(Crash)하면, 연결된 모든 하위 태스크들은 `skipped`가 아니라 **`upstream_failed`**(상위 작업 실패로 인한 실행 불가) 상태로 표시됩니다.
- **양쪽 분기 경로를 모두 연결(Wire)하는 것을 잊는 실수:** `check_quality() >> [load(), skip()]` 구문은 분기 태스크에서 두 후보 태스크로 향하는 화살표(Edge, 의존성 선)를 생성합니다. 이 연결 선언을 빠뜨리면, `check_quality()`가 `"load"`를 반환하더라도 Airflow는 `load`와 `skip`이 분기 대상 후보라는 사실을 알지 못해 의도대로 건너뛰기(Skip) 처리를 할 수 없습니다.

`<@task.short_circuit>` 강의안 역시 **Airflow 3.0의 Task SDK(****`airflow.sdk`****) 표준 문법**이 적용된 최신 예제입니다. 각 섹션의 한국어 번역과 함께, **Airflow 3.0으로 넘어오면서 달라진 패키지 경로 및 실무에서 자주 부딪히는** **`ignore_downstream_trigger_rules`** **옵션**에 대해 정리해 드립니다.

## Short Circuit (단락 평가 / 조기 종료)

![image](/assets/img/posts/airflow-13-branching-short-circuit/img-01.png)

### The Problem (문제 상황)

때로는 특정 조건이 충족될 때만 파이프라인이 계속 진행되어야 하는 경우가 있습니다. 예를 들어, 새로 들어온 데이터가 없다면 변환(Transform) 및 적재(Load) 단계를 건너뛰어야 하고, 환경 점검(Environment check)에 실패했다면 배포(Deployment) 단계를 건너뛰어야 합니다. 앞서 배운 분기(Branching)는 서로 다른 태스크들로 경로를 나누어 라우팅해야 할 때 적합합니다. 반면 쇼트 서킷(Short-circuiting, 단락 평가)은 훨씬 단순합니다. **계속 진행하거나, 아니면 이후의 모든 것을 멈추는(건너뛰는) 것**입니다.

## `@task.short_circuit` 데코레이터

`@task.short_circuit`은 불리언(`bool`: `True` 또는 `False`) 값을 반환합니다. 반환값이 `True`이면 하위(Downstream) 태스크들이 평소처럼 정상 실행되고, `False`이면 연결된 모든 하위 태스크들이 건너뜀(`skipped`) 처리됩니다.

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def short_circuit():

    @task.short_circuit
    def sc_has_new_data():
        row_count = 0   # 실제 환경에서는 DB 쿼리나 파일 체크 로직으로 대체
        return row_count > 0   # False 반환 → 모든 하위 태스크를 건너뜀(Skip)

    @task
    def sc_transform():
        print("Transforming data...")

    @task
    def sc_load():
        print("Loading data...")

    sc_has_new_data() >> sc_transform() >> sc_load()

short_circuit()
```

`sc_has_new_data`가 `False`를 반환하면, 직후의 `sc_transform`뿐만 아니라 그 뒤에 연결된 `sc_load`까지 모두 건너뜀(`skipped`) 처리됩니다. 건너뛴 태스크는 실패(Failure)로 간주되지 않으므로, 전체 DAG 실행(DAG Run)은 최종적으로 **성공(****`success`****)** 상태로 완료됩니다.

> **[Airflow 3.0 코드 변경점 및 핵심 실무 옵션]**
>
> 1. **Task SDK 통합 (****`from airflow.sdk import dag, task`****):**
>    - **Airflow 2.x:** `from airflow.decorators import dag, task`를 사용했습니다.
>    - **Airflow 3.0:** `@task.short_circuit` 데코레이터 역시 `airflow.sdk`에 기본 탑재되어 제공됩니다.
> 2. **전통적인** **`ShortCircuitOperator`****의 패키지 이동:**
>    - 데코레이터 대신 클래스를 직접 임포트해서 쓰는 경우, 코어 경량화 정책에 따라 패키지 경로가 변경되었습니다.
>    - **Airflow 2.x:** `from airflow.operators.python import ShortCircuitOperator`
>    - **Airflow 3.0:** `from airflow.providers.standard.operators.python import ShortCircuitOperator` (Standard 프로바이더 패키지로 분리)
> 3. **실무 필수 옵션:** **`ignore_downstream_trigger_rules`** **(기본값** **`True`****):**
>    - `@task.short_circuit`이 일반 `@task.branch`와 내부적으로 가장 크게 다른 점은 **하위 태스크의** **`trigger_rule`****을 무시하고 강제로 다 스킵시켜 버린다**는 점입니다.
>    - 예를 들어, 파이프라인 맨 끝에 무조건 실행되어야 하는 알림/정리 태스크(`@task(trigger_rule="all_done")` 또는 `"always"`)가 붙어 있더라도, 상위에서 `@task.short_circuit`이 `False`를 반환하면 기본적으로 이 정리 태스크까지 **강제로** **`skipped`** **처리**해 버립니다.
>    - 만약 쇼트 서킷이 `False`가 되어 중간 과정은 건너뛰더라도, 맨 끝의 알림/정리 태스크만큼은 자신의 `trigger_rule`에 따라 실행되게 만들고 싶다면 다음과 같이 옵션을 `False`로 주어야 합니다:
>
>    ```py
>    @task.short_circuit(ignore_downstream_trigger_rules=False)
>    def sc_has_new_data():
>        return False
>    ```

## Short Circuit vs Branch (비교 정리)

| **구분** | **@task.short_circuit** | **@task.branch** |
| --- | --- | --- |
| **반환값 (Returns)** | `bool` (`True` / `False` 또는 Truthy/Falsy 값) | 실행할 `task_id` 문자열 또는 리스트 |
| **거짓/불일치 시 동작** | 연결된 모든 하위 태스크를 건너뜀 (`skipped`) | 선택받지 못한 분기 경로만 건너뜀 (`skipped`) |
| **주요 사용처 (Use case)** | 계속 진행할지, 모든 것을 멈출지 결정 | 상황에 따라 서로 다른 작업을 수행하는 경로 선택 |

결정이 이분법적(진행 또는 중단)일 때는 `@task.short_circuit`을 사용하고, 조건에 따라 서로 다른 작업을 수행해야 할 때는 `@task.branch`를 사용하세요.
