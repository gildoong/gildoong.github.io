---
title: "Apache Airflow 핵심 정리 (14) — Trigger Rule, 재시도(Retries), 타임아웃(Timeouts)"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, trigger-rule, retries, timeouts, data-engineering]
description: "all_success·none_failed_min_one_success 등 Trigger Rule의 동작과 지수 백오프 재시도·실행 타임아웃 설정을 정리한다."
---

![image](/assets/img/posts/airflow-14-trigger-rule-retries-timeouts/img-01.png)

### The Default Behaviour (기본 동작 방식)

기본적으로 하나의 태스크는 자신의 상위(Upstream)에 연결된 **모든 태스크가 성공(****`success`****)했을 때만** 실행됩니다. 이것이 바로 기본 설정인 `all_success` 트리거 규칙입니다. 만약 상위 태스크 중 하나라도 실패하면, 하위(Downstream) 태스크들은 `upstream_failed`(상위 작업 실패) 상태로 표시되며 절대 실행되지 않습니다.

이러한 기본 동작은 대부분의 일반적인 데이터 파이프라인에 적합합니다. 하지만 알림(Notification) 전송, 임시 리소스 정리(Cleanup) 단계, 감사 로그(Audit log) 기록과 같은 일부 태스크들은 상위 태스크의 성공이나 실패 여부와 상관없이 반드시 실행되어야 합니다.

## Available Trigger Rules (사용 가능한 트리거 규칙들)

| **규칙 (Rule)** | **태스크가 실행되는 조건 (Task runs when...)** |
| --- | --- |
| **`all_success`** **(기본값)** | 모든 상위 태스크가 성공(`success`)했을 때 |
| **`all_failed`** | 모든 상위 태스크가 실패(`failed` 또는 `upstream_failed`)했을 때 |
| **`all_done`** | 모든 상위 태스크의 **실행이 끝났을 때** (성공, 실패, 스킵 여부 무관) |
| **`one_success`** | 상위 태스크 중 **최소 하나라도 성공**했을 때 (나머지가 끝날 때까지 기다리지 않고 즉시 실행) |
| **`one_failed`** | 상위 태스크 중 **최소 하나라도 실패**했을 때 (나머지가 끝날 때까지 기다리지 않고 즉시 실행) |
| **`none_failed`** | 실패한 상위 태스크가 **하나도 없을 때** (모두 성공했거나 건너뜀(`skipped`) 처리된 경우) |
| **`none_skipped`** | 건너뜀(`skipped`) 처리된 상위 태스크가 **하나도 없을 때** |
| **`always`** | 상위 태스크의 상태와 무관하게 **무조건 즉시** 실행 |

> **[강의안 보충: 표에는 빠졌지만 Pitfalls에 등장하는 실무 필수 규칙 2가지]**
>
> 강의안 하단 주의사항(Common Pitfalls)에 언급되듯, 실제 실무와 최신 Airflow 버전에서는 아래 두 가지 조합형 규칙이 매우 중요하게 쓰입니다.
>
> - **`none_failed_min_one_success`** **(분기 합류 시 필수):** 실패한 상위 태스크가 없고(`none_failed`), 동시에 **최소 1개 이상의 상위 태스크가 성공**했을 때만 실행됩니다. 단순 `none_failed`는 상위 태스크가 **전부** **`skipped`** 되어도 실행되어 버리는 반면, 이 규칙은 분기(`@task.branch`) 이후 실제로 선택되어 성공한 경로가 최소 하나라도 있을 때만 합류(Join) 태스크를 실행합니다.
> - **`all_done_setup_success`****:** 모든 상위 태스크가 완료되었고, 연결된 Setup(초기화) 태스크가 성공했을 때 실행됩니다.

## Example: Cleanup Task That Always Runs (예제: 항상 실행되는 정리 태스크)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def trigger_rules():

    @task
    def task_a():
        raise ValueError("Intentional failure")  # 의도적인 에러 발생 (실패)

    @task
    def task_b():
        print("task_b succeeded")                # 정상 성공

    @task(trigger_rule="all_done")
    def cleanup():
        print("Cleanup always runs, regardless of upstream state")

    [task_a(), task_b()] >> cleanup()

trigger_rules()
```

`task_a`가 실패했음에도 불구하고 `cleanup` 태스크는 정상적으로 실행됩니다. `trigger_rule="all_done"`은 모든 상위 태스크가 '성공'할 것을 요구하는 것이 아니라, 어떤 상태로든 '실행이 완료(종료)'되기만 하면 조건을 충족하기 때문입니다.

> **[Airflow 3.0 코드 변경점 및 아키텍처 트렌드]**
>
> 1. **TriggerRule Enum(열거형) 임포트 경로 및 문자열 지원:**
>    - 강의안처럼 `trigger_rule="all_done"`과 같이 문자열로 직접 적어도 완벽히 동작하며 가장 간편합니다.
>    - 만약 IDE 자동완성과 오타 방지를 위해 `TriggerRule` Enum 클래스를 쓰고 싶다면, Airflow 2.x의 `from airflow.utils.trigger_rule import TriggerRule`(레거시 호환 지원) 외에도 Airflow 3.0 Task SDK 아키텍처에 맞춘 정의를 사용할 수 있습니다 (`TriggerRule.ALL_DONE`, `TriggerRule.NONE_FAILED_MIN_ONE_SUCCESS` 등).
> 2. **주의!** **`cleanup`****이 성공해도 DAG 전체 상태는** **`failed`****입니다:**
>    - 위 예제에서 마지막 태스크인 `cleanup()`이 초록색(`success`)으로 끝났더라도, 중간에 `task_a()`가 실패(`failed`)했기 때문에 Airflow는 이 **DAG Run의 최종 상태를 실패(****`failed`****)로 판정**합니다.
> 3. **Airflow 최신 권장 패턴:** **`all_done`** **대신** **`@task.teardown`** **활용:**
>    - 과거에는 클러스터 삭제나 임시 파일 삭제 같은 정리 작업에 무조건 `trigger_rule="all_done"`을 썼지만, 최신 Airflow(2.7 도입 ~ 3.0 Task SDK 표준화)에서는 **`from airflow.sdk import setup, teardown`** 데코레이터를 사용하는 **Setup / Teardown** 패턴이 정식 도입되었습니다.
>    - `@teardown`으로 지정된 정리 태스크는 상위 작업이 실패해도 자동으로 실행될 뿐만 아니라, 나중에 실패한 작업만 재실행(Clear)할 때 관련된 Setup/Teardown 태스크를 지능적으로 함께 다시 묶어서 실행해 주는 장점이 있습니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **분기(Branching) + 기본 트리거 규칙의 함정:** 분기 태스크가 일부 태스크를 건너뛰면(`skipped`), 건너뛴 태스크의 하위에 연결된 태스크들도 기본 규칙(`all_success`)에 의해 연쇄적으로 건너뜀 처리됩니다. 분기된 경로가 다시 하나로 합쳐지는(Join) 태스크에는 반드시 `none_failed_min_one_success`를 사용하여 이 문제를 해결하세요.
- **`all_done`****은 건너뜀(****`skipped`****) 상태도 포함합니다:** `trigger_rule="all_done"`이 설정된 태스크는 자신의 모든 상위 태스크가 건너뜀(`skipped`) 처리되었을 때도 실행됩니다. 이는 정리(Cleanup) 목적의 태스크에서 대개 의도한 동작이지만, 상위 작업이 아예 안 돌았을 때는 정리 작업도 건너뛰고 싶다면 주의해야 합니다.
- **`always`****는 상위 태스크의 진행 여부조차 무시합니다:** `trigger_rule="always"`를 설정하면 상위 태스크가 실패했는지는 물론이고, **상위 태스크가 아직 실행 중(****`running`****)인 상태에서도 기다리지 않고 즉시 실행**되어 버립니다. 상위 태스크와 화살표(`>>`)로 연결해 두었더라도 순서를 기다리지 않고 DAG 시작과 동시에 바로 돌아버리므로, 진정으로 조건 없이 즉시 실행되어야 하는 특수한 태스크에만 사용하세요. (상위 작업들이 끝난 뒤에 무조건 실행하고 싶다면 `always`가 아니라 `all_done`을 써야 합니다!)

제공해주신 **Retries and Timeouts(재시도 및 타임아웃)** 강의안 역시 **Airflow 3.0의 Task SDK(****`airflow.sdk`****) 표준 문법**이 적용된 최신 예제입니다. 각 섹션의 한국어 번역과 함께, **Airflow 3.0으로 넘어오면서 달라진 SLA 삭제 이슈, 즉시 실패 처리(****`AirflowFailException`****), 그리고 UI/아키텍처 관점의 변화**를 아래에 상세히 정리해 드립니다.

## Retries and Timeouts (재시도 및 타임아웃)

### Failures Are Inevitable

외부 API 서버가 다운되거나, 원본 데이터베이스에 과부하가 걸리거나, 일시적인 네트워크 오류로 연결이 끊어질 수 있습니다. 사전에 재시도(Retries)와 타임아웃(Timeouts)을 미리 설정해 두면, Airflow가 이러한 일시적인 장애 상황을 자동으로 처리합니다.

![image](/assets/img/posts/airflow-14-trigger-rule-retries-timeouts/img-02.png)

## Configuring Retries (재시도 설정하기)

```py
from airflow.sdk import dag, task
from datetime import datetime, timedelta

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def retries():

    @task(
        retries=3,                                # 최대 3번까지 재시도 (최초 실행 포함 총 4번 시도)
        retry_delay=timedelta(minutes=1),         # 기본 재시도 대기 시간: 1분
        retry_exponential_backoff=True,           # 재시도할 때마다 대기 시간을 지수적(2배씩)으로 증가
        execution_timeout=timedelta(hours=1),     # 1시간 이상 실행되면 태스크 강제 종료)
    def flaky_task():
        raise RuntimeError("Simulated transient failure")

    flaky_task()

retries()
```

| **파라미터 (Parameter)** | **동작 효과 (Effect)** |
| --- | --- |
| **`retries`** | 최초 실패 이후 몇 번 더 재시도할지 결정 |
| **`retry_delay`** | 다음 재시도까지 기다릴 대기 시간 |
| **`retry_exponential_backoff`** | 재시도할 때마다 대기 시간을 2배씩 증가 (지수 백오프) |
| **`execution_timeout`** | 지정된 시간보다 오래 실행되면 태스크를 강제 종료 (`AirflowTaskTimeout` 발생) |

> **[Airflow 3.0 코드 및 아키텍처 변경점 분석]**
>
> 1. **SLA(Service Level Agreement) 기능의 완전 삭제 (Breaking Change):**
>    - **Airflow 2.x:** 태스크나 DAG에 `sla=timedelta(hours=2)` 파라미터를 넣어 예상 시간을 초과하면 이메일을 보내는 SLA 기능이 있었습니다. 하지만 내부 동작이 불안정하고 스케줄러 부하를 유발한다는 문제가 많았습니다.
>    - **Airflow 3.0:** 기존의 `sla` 파라미터와 `sla_miss_callback`이 완전히 제거(Removed)되었습니다. 따라서 태스크의 최대 실행 시간을 강제하려면 위 강의안처럼 `execution_timeout`을 사용하고, 전체 DAG의 실행 시간을 제한하려면 `@dag(..., dagrun_timeout=timedelta(hours=3))`을 사용하는 것이 Airflow 3.0의 표준입니다. (향후 별도의 고도화된 알림 시스템인 Deadline 기능이 이를 대체합니다.)
> 2. **Task Execution Interface에서의 타임아웃 감시:**
>    - Airflow 3.0에서는 워커(Task Runner)가 독립적인 Task SDK 프로세스로 실행되면서, `execution_timeout` 도달 시 로컬 감독 프로세스(Supervisor)가 해당 태스크 서브프로세스에 즉시 종료 시그널(`SIGTERM`)을 보내고 API 서버를 통해 상태를 업데이트하도록 구조가 훨씬 깔끔해졌습니다.

## DAG-Level Defaults (DAG 수준의 기본값 설정)

`default_args` 딕셔너리를 사용하면 하나의 DAG 안에 있는 모든 태스크에 공통 기본값을 한 번에 지정할 수 있습니다.

```py
default_args = {
    "retries": 2,
    "retry_delay": timedelta(minutes=5),
    "retry_exponential_backoff": True,
}

@dag(schedule="@daily", default_args=default_args, ...)
def my_dag():

    @task# default_args로부터 retries=2 설정을 그대로 상속받음
    def task_1():
        ...

    @task(retries=5)# default_args를 덮어쓰고(Override) retries=5로 동작함
    def critical_task():
        ...
```

## What Happens After All Retries Are Exhausted

태스크가 마지막 재시도에서도 실패하면, Airflow는 해당 태스크를 최종적으로 **실패(****`failed`****)** 상태로 표시합니다.(참고: 아직 재시도 횟수가 남아 대기 중인 동안에는 태스크 상태가 노란색인 `up_for_retry`*로 표시됩니다.)*

이후 해당 태스크의 바로 아래(Downstream)에 연결된 태스크들은 **`upstream_failed`** 상태로 표시되며 실행을 건너뜁니다. 그리고 전체 DAG 실행(DAG Run) 자체도 최종 실패(`failed`)로 기록됩니다.

> **[Airflow 3.0 UI 개선: 시도 횟수(Task Try)별 로그 분리 확인]**
>
> - 태스크가 3번 재시도 끝에 실패했다면 총 4번(최초 1회 + 재시도 3회) 실행된 것입니다.
> - **Airflow 3.0 신규 React UI**에서는 태스크를 클릭했을 때 상단에 **`Try 1`****,** **`Try 2`****,** **`Try 3`****,** **`Try 4`** **탭 버튼**이 직관적으로 제공되어, 몇 번째 시도에서 어떤 에러 메시지(타임아웃인지, 네트워크 에러인지)가 났는지 각각의 실행 로그를 훨씬 빠르게 비교할 수 있습니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **일시적이지 않은(Non-transient) 오류까지 무조건 재시도하는 실수:** 잘못된 데이터 포맷이나 코드 버그(예: `SyntaxError`, 잘못된 SQL 컬럼명) 때문에 실패한 태스크를 3번씩 재시도하는 것은 시간과 리소스만 낭비할 뿐입니다. 재시도는 네트워크 순단, API 호출 횟수 제한(Rate limit), 일시적인 리소스 경합 등 '다시 시도하면 성공할 가능성이 있는 일시적 장애'에만 활성화하세요.
- **`execution_timeout`****을 설정하지 않는 실수:** 응답 없이 무한정 멈춰버린(Hang) 태스크는 워커 슬롯을 영원히 붙잡고 놓아주지 않습니다. 외부 시스템(DB, API, 외부 서버)을 호출하는 모든 태스크에는 반드시 `execution_timeout`을 설정하세요.
- **상한선(Ceiling) 없는 지수 백오프(****`retry_exponential_backoff`****):** `retry_exponential_backoff=True`는 매 재시도마다 대기 시간을 2배씩 늘립니다. 만약 `retry_delay=timedelta(minutes=1)`이고 `retries=10`이라면, 마지막 10번째 재시도는 무려 512분(약 8시간 반)을 기다리게 됩니다. 이를 방지하려면 반드시 **`max_retry_delay`**(예: `max_retry_delay=timedelta(minutes=30)`)를 함께 설정하여 최대 대기 시간의 상한선을 지정하세요.

> **[실무 핵심 팁: 재시도 횟수가 남아있어도 '즉시 실패' 시키기 (****`AirflowFailException`****)]**
>
> 첫 번째 주의사항과 연결되는 매우 중요한 실무 패턴입니다. 하나의 태스크 안에서 네트워크 에러(재시도 필요)와 데이터 검증 에러(재시도 불필요)가 모두 발생할 수 있다면 어떻게 해야 할까요?
>
> - 일반 에러(`RuntimeError`, `ValueError` 등)가 발생하면 Airflow는 설정된 `retries=3`만큼 재시도를 수행합니다.
> - 하지만 코드상의 문제나 잘못된 파라미터처럼 **재시도해도 어차피 100% 실패할 상황**이라면, `AirflowFailException`을 발생시키면 됩니다. 이 예외를 던지면 남은 `retries` 횟수를 모두 무시하고 **즉시 최종** **`failed`** **상태**로 직행합니다.
>
> ```py
> from airflow.exceptions import AirflowFailException
>
> @task(retries=3, retry_delay=timedelta(minutes=5))
> def call_api(api_key: str):
>     if not api_key:
>         # API 키가 아예 없다면 3번 재시도해봤자 소용없으므로 즉시 실패 처리!
>         raise AirflowFailException("API Key가 누락되었습니다. 재시도 없이 즉시 종료합니다.")
>
>     # 이후 네트워크 타임아웃 등으로 발생하는 일반 Exception은 정상적으로 최대 3회 재시도됨
> ```
