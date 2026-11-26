---
title: "Apache Airflow 핵심 정리 (18) — Priority Weight와 Concurrency Limits"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, priority-weight, concurrency, scheduling, data-engineering]
description: "대기열 실행 순서를 결정하는 priority_weight·weight_rule과 계층별 동시성 제한 설정을 정리한다."
---

풀(Pool)은 한 번에 몇 개의 태스크가 동시에 실행될지 제어합니다. 하지만 여러 개의 태스크가 빈 슬롯이 나기를 기다리며 줄을 서 있을 때, **과연 어떤 태스크가 먼저 실행될까요?**

별다른 설정이 없다면 Airflow는 대체로 먼저 들어온 작업을 먼저 처리하는 선입선출(FIFO) 순서로 태스크를 선택합니다. `priority_weight`는 이 순서를 제어할 수 있는 권한을 줍니다. 두 태스크가 동일한 풀 슬롯을 두고 경쟁할 때, **가중치(Weight) 숫자가 더 높은 태스크가 승리하여 먼저 실행**됩니다.

![image](/assets/img/posts/airflow-18-priority-weight-concurrency-limits/img-01.png)

## 우선순위 가중치 설정하기 (Setting Priority Weight)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def priority_weight():

    @task(pool="limited_pool", priority_weight=10)
    def heavy_task():
        print("Heavy task running first")

    @task(pool="limited_pool", priority_weight=1)
    def light_task():
        print("Light task running after heavy_task released slots")

    # 두 태스크가 동시에 시작되도록 병렬 배치
    [heavy_task(), light_task()]

priority_weight()
```

만약 `limited_pool`의 크기가 **1 슬롯**으로 제한되어 있다면, 동시에 대기열에 들어갔을 때 `heavy_task`의 가중치(10)가 `light_task`의 가중치(1)보다 높기 때문에 `heavy_task`가 경쟁에서 이겨 먼저 실행됩니다.

## 가중치 계산 규칙 (Weight Rules)

코드에 적어준 `priority_weight` 숫자가 항상 Airflow가 최종적으로 사용하는 값과 일치하는 것은 아닙니다. 실제 적용되는 유효 가중치(Effective weight)를 어떻게 계산할지 결정하는 **`weight_rule`** 파라미터가 있기 때문입니다:

| **규칙 (Rule)** | **유효 가중치 계산 방식 (Effective weight)** | **특징 및 활용 시점** |
| --- | --- | --- |
| **`downstream`** *(기본값)* | **자신의 가중치 + 뒤에 연결된 모든 하류(Downstream) 태스크들의 가중치 총합** | DAG 초반부 태스크들이 공격적으로 먼저 스케줄링되어 뒤따르는 후속 작업들의 길을 빨리 열어줍니다. |
| **`upstream`** | **자신의 가중치 + 앞에 연결된 모든 상류(Upstream) 태스크들의 가중치 총합** | DAG 후반부(마무리 단계) 태스크들이 우선순위를 얻어, 새로운 작업을 벌리기보다 **이미 시작한 DAG Run을 빨리 끝내는 데** 집중합니다. |
| **`absolute`** | **내가 설정한 숫자 그대로 적용 (그래프 탐색 및 합산 없음)** | 상/하류 태스크 개수에 영향받지 않고 내가 적은 숫자 그대로 정밀하게 순서를 통제하고 싶을 때 사용합니다. |

그래프 탐색(상/하류 합산)으로 인해 점수가 뻥튀기되는 효과를 피하고 정확한 제어를 원한다면 `@task(priority_weight=10, weight_rule="absolute")`처럼 사용하세요.

## 흔히 하는 실수 (Common Pitfalls)

- **우선순위 가중치는 풀 슬롯 한도를 무시(Override)하지 못합니다:**
  - 만약 풀이 이미 가득 차 있다면, 아무리 우선순위가 높은 태스크(예: `priority_weight=9999`)라도 빈자리가 날 때까지 무조건 기다려야 합니다. 우선순위는 **대기열(Queue) 안에서의 줄 서기 순서만 결정**할 뿐, 슬롯 제한을 뚫고 들어가는 프리패스권이 아닙니다.
- **기본 가중치는** **`1`****입니다:**
  - 별도로 지정하지 않으면 모든 태스크는 기본값 `1`을 가집니다. 또한 우선순위 효과는 태스크들이 **동일한 풀(Pool)에서 빈 슬롯을 두고 대기(경쟁)할 때만** 눈으로 확인할 수 있습니다. (슬롯이 남아돌면 둘 다 즉시 실행되므로 순서 차이가 나지 않습니다.)
- **기본값인** **`downstream`** **규칙은 예상치 못한 결과를 낳을 수 있습니다:**
  - 단계가 깊고 복잡한 DAG에서는, 내가 특정 태스크의 `priority_weight`를 낮게 설정했더라도 그 뒤에 수십 개의 후속 태스크가 매달려 있으면 그것들이 전부 합산되어 엄청나게 높은 유효 가중치를 갖게 됩니다. 다른 짧은 DAG의 중요한 태스크보다 이 태스크가 무조건 먼저 실행되는 현상이 생길 수 있으므로, 이를 방지하려면 `weight_rule="absolute"`를 명시하세요.

> **[Airflow 3.0 변경 사항 및 실무 심화 디테일]**
>
> **1. 이번 실습 진행 시 주의점 (****`limited_pool`** **슬롯 크기 체크):**
>
> - 앞선 31~32번 실습에서 `limited_pool`을 **2 슬롯**으로 만들어 두셨을 텐데요, 위 예제 코드는 태스크가 2개(`heavy_task`, `light_task`)뿐이고 각각 기본 1슬롯을 차지합니다.
> - 만약 풀이 2슬롯인 상태 그대로 실행하면 두 태스크가 경쟁 없이 **동시에 실행**되어 버립니다. 강의안 본문 설명처럼 `heavy_task`가 먼저 돌고 끝난 뒤 `light_task`가 도는 것을 정확히 검증하려면 풀 크기를 1로 줄이거나(`airflow pools set limited_pool 1 "..."`), 문제 지시사항에 맞춰 설정되었는지 확인하세요.
>
> **2. 실무 함정 — 스케줄러의 우선순위 vs Celery 브로커(Redis)의 우선순위:**
>
> - `priority_weight`는 정확히 말하면 "스케줄러가 `scheduled` 상태의 태스크들 중 누구를 먼저 꺼내서 Executor(Redis 큐)로 보낼 것인가"를 결정합니다.
> - 일단 풀에 빈자리가 나서 스케줄러가 태스크들을 Redis 브로커(`queued` 상태)로 밀어 넣고 나면, Redis는 기본적으로 단순 선입선출(FIFO) 리스트로 동작하기 때문에 브로커 안에서는 `priority_weight` 순서가 완벽히 보장되지 않을 수 있습니다.
> - 따라서 실무에서 `priority_weight`가 칼같이 작동하게 만들려면, 워커 대수보다 **Pool의 슬롯 크기를 타이트하게 잡아서 태스크들이 Redis(****`queued`****)가 아닌 Airflow 스케줄러(****`scheduled`****) 단계에서 줄을 서게 만드는 것**이 핵심 노하우입니다.
>
> ```py
> [1단계: 스케줄러 대기실] ──(Pool 문지기)──> [2단계: Redis 복도] ──> [3단계: Celery 워커 (실행!)]
>    상태: scheduled                   상태: queued              상태: running
> 	 (번호표 순으로 줄 세움)               (번호표 무시, 선착순)
> ```
>
> **3. 음수(-) 가중치 지원 여부:**
>
> - `priority_weight`에는 정수(Integer)가 들어가며, 정말 급하지 않은 백그라운드 정리 작업 같은 경우 기본값(`1`)보다도 뒤로 밀기 위해 `0`이나 음수(예: `10`)를 부여하는 것도 가능합니다 (`pool_slots`는 1 이상이어야 하지만 `priority_weight`는 음수가 허용됩니다).

## Concurrency Limits: 문제 상황 (The Problem)

평소에 10개의 태스크가 동시에 실행되는 일일(Daily) 배치는 잘 작동합니다. 그러다 90일 치 백필(Backfill)이 시작됩니다. 갑자기 900개의 태스크가 한꺼번에 실행되려고 몰려듭니다. 워커들은 리소스가 고갈되고, 동시 쿼리 10개 수준으로 설정된 운영 데이터베이스는 커넥션 에러를 뱉어내기 시작합니다.

동시성 제한(Concurrency limits)을 설정하면 동시에 실행될 수 있는 **DAG Run의 개수**와 **태스크(Task Instance)의 개수**에 상한선(Cap)을 씌울 수 있습니다.

![image](/assets/img/posts/airflow-18-priority-weight-concurrency-limits/img-02.png)

## `max_active_runs` (최대 활성 DAG Run 수)

`max_active_runs`는 하나의 DAG가 동시에 가질 수 있는 활성 DAG Run(기둥)의 개수를 제한합니다. `max_active_runs=2`로 설정된 DAG는 설령 대기열에 10개의 실행 요청이 쌓여 있더라도 동시에 딱 2개의 Run만 활성화(`running`)됩니다.

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(
    schedule="@daily",
    start_date=datetime(2024, 1, 1),
    catchup=False,
    max_active_runs=2,)
def concurrency_limits():

    @task
    def process():
        import time
        time.sleep(30)
        print("Processing complete")

    process()

concurrency_limits()
```

이 상태에서 수동으로 5번 연속 트리거(Trigger)를 누르면, `max_active_runs=2` 제한에 의해 **동시에 딱 2개의 Run만 실행**됩니다. 나머지 3개의 Run은 `queued` 상태로 대기하다가 앞선 Run이 끝나서 자리가 비면 순차적으로 시작됩니다.

> **[Airflow 3.0 변경 사항 체크]**
>
> - 앞서 안내해 드렸듯 Airflow 3.0에서는 `schedule="@daily"` 같은 레거시 프리셋 문자열 대신 크론 표현식(`schedule="0 0 * * *"`)이나 `timedelta`를 사용하는 것이 표준입니다. (단, 현재 학습 중인 CLI 검증 도구가 `@daily`를 기준으로 채점할 수 있으니 실습 코드 제출 시에는 지시사항을 따르세요!)
> - **Airflow 3.0의 Backfill 전용 제한:** 3.0에서 새로 도입된 Backfill 기능을 실행할 때는 DAG에 적힌 `max_active_runs`와 별개로, 백필 실행 시점에 해당 백필 작업만의 `max_active_runs`를 별도로 지정해 속도를 조절할 수 있습니다.

## `max_active_tasks` (DAG당 최대 활성 태스크 수)

`max_active_tasks`는 단일 DAG Run 내부에서 얼마나 많은 태스크가 동시에 실행될 수 있는지를 제한합니다:

```py
@dag(
    schedule="@daily",
    max_active_runs=4,
    max_active_tasks=8,   # 원문 주석: 이 DAG 안에서 동시에 실행되는 태스크는 최대 8개)
def my_dag():
    ...
```

이 설정은 50개의 독립적인(병렬) 태스크를 가진 DAG가 한 번 실행될 때 워커의 모든 슬롯을 독차지하는 것을 방지합니다.

> **[원문 오류 다시 한번 교정: 본문 설명 vs 코드 주석의 모순]**
>
> 강의안 작성자가 본문 텍스트와 코드 주석을 서로 다르게 적어두었습니다!
>
> - **본문 텍스트 (❌ 틀림):** *"limits how many tasks within a* ***single DAG run*** *can execute simultaneously"* (단일 DAG Run 내에서의 동시 실행 태스크 수 제한)
> - **코드 주석 (⭕ 맞음):** *"# at most 8 tasks running* ***within this DAG*** *at once"* (이 DAG 전체에서 동시에 도는 태스크가 최대 8개)
>
> **정확한 팩트 정리:**
>
> 위 코드처럼 `max_active_runs=4`, `max_active_tasks=8`로 설정하면, 4개의 DAG Run(기둥 4줄)이 동시에 돌고 있을 때 **4개의 기둥 안에 있는 실행 중인 태스크들을 전부 합쳐서 최대 8개**까지만 돌 수 있습니다(기둥 1개당 8개씩 총 32개가 도는 것이 아닙니다.).

## 제어 계층 구조 요약 (The Layers)

Airflow에서 동시성을 제어하는 4가지 방어막(Layer)의 적용 범위입니다:

| **설정 항목 (Setting)** | **적용 범위 (Scope)** | **정확한 설명** |
| --- | --- | --- |
| **`AIRFLOW__CORE__PARALLELISM`** | **전역 상한선 (Global cap)** | Airflow 클러스터 전체의 모든 DAG를 통틀어 동시에 실행될 수 있는 최대 태스크 인스턴스(TI) 수 |
| **`max_active_runs`** **(DAG)** | **특정 DAG의 Run 개수** | 이 DAG에서 동시에 `running` 상태가 될 수 있는 최대 DAG Run(세로 기둥)의 수 |
| **`max_active_tasks`** **(DAG)** | **특정 DAG의 태스크 개수** | *(원문: 한 Run 내 최대 동시 태스크)* **실제:** 이 DAG의 **모든 활성 Run을 통틀어** 동시에 실행될 수 있는 최대 태스크 인스턴스(네모 칸)의 수 |
| **Pool slots (풀 슬롯)** | **공유 리소스 보호** | 특정 이름의 리소스(예: 운영 DB, 외부 API)를 공유하는 태스크들이 모든 DAG에 걸쳐 동시에 실행될 수 있는 최대 슬롯 수 |

## 흔히 하는 실수 (Common Pitfalls)

- **`max_active_runs=1`****은 백필을 완전히 직렬화(한 줄 세우기)합니다:**
  - 이전 날짜의 Run이 완전히 끝나야만 다음 날짜의 Run이 시작됩니다. 안전하긴 하지만 엄청나게 느립니다. 계획된 대규모 백필 작업을 수행할 때는 이 숫자를 일시적으로 늘려주는 것이 좋습니다.
- **전역 설정인** **`parallelism`****은 절대 뚫을 수 없는 천장(Hard ceiling)입니다:**
  - 내 DAG의 `max_active_tasks`를 20으로 넉넉하게 잡아두었더라도, 만약 환경 변수인 `AIRFLOW__CORE__PARALLELISM=16`으로 설정되어 있다면 전체 시스템에서 동시에 딱 16개의 태스크만 실행됩니다. 게다가 내 DAG 혼자 쓰는 것이 아니라 다른 모든 DAG들과 이 16자리를 두고 경쟁해야 합니다.
- **`max_active_runs`****를 너무 높게 설정하는 경우:**
  - 무거운 DAG의 동시 실행 Run 개수를 너무 높게 풀어두면, 그 DAG 하나가 워커 자원과 전역 `parallelism` 슬롯을 전부 집어삼켜서 다른 중요한 DAG들이 실행되지 못하고 굶는(Starve) 현상이 발생합니다. 전체 인프라 용량에 맞춰 개별 DAG의 제한값을 균형 있게 설정해야 합니다.

```py
[대기 중인 태스크 100개]
│
▼
[1차 검문소: 전역 PARALLELISM (32자리)] ──> "최대 32명까지만 통과 가능!" (32명 통과)
│
▼
[2차 검문소: DAG max_active_tasks (10자리)] ──> "이 DAG 소속은 10명만 통과 가능!" (10명 통과)
│
▼
[3차 검문소: Pool 슬롯 (3자리)] ──> "이 DB 쓰는 애들은 3명만 통과 가능!" (최종 3명 통과!)
```
