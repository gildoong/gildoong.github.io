---
title: "Apache Airflow 핵심 정리 (19) — max_active_tasks의 정확한 동작과 흔한 오해"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, max-active-tasks, max-active-runs, concurrency, data-engineering]
description: "max_active_runs와 max_active_tasks의 실제 동작 차이, 흔한 오해 교정, 그리고 단일 Run당 제한을 위한 max_active_tis_per_dagrun을 정리한다."
---

`max_active_runs`가 얼마나 많은 DAG Run(기둥)이 동시에 실행될 수 있는지를 제어한다면, `max_active_tasks`는 다른 것을 제어합니다: 바로 (단일) DAG Run 안에서 얼마나 많은 태스크들이 동시에 실행될 수 있는지입니다.

만약 어떤 DAG에 서로 독립적인(병렬) 태스크가 10개 있고 `max_active_tasks=3`으로 설정되어 있다면, 한 번에 딱 3개의 태스크만 동시에 실행됩니다. 나머지 7개의 태스크는 동일한 Run 안에서 대기하다가 빈자리가 나면 순차적으로 시작됩니다. *(참고: DAG Run이 딱 1개만 돌고 있을 때는 이 설명이 맞습니다.)*

## 2. 예제 코드 (Example)

```py
from airflow.sdk import dag, task
from datetime import datetime
import time

@dag(
    schedule=None,
    start_date=datetime(2024, 1, 1),
    catchup=False,
    max_active_tasks=2,)
def max_active_tasks():

    @task
    def task_a():
        print("task_a started")
        time.sleep(10)
        print("task_a done")

    @task
    def task_b():
        print("task_b started")
        time.sleep(10)
        print("task_b done")

    @task
    def task_c():
        print("task_c started")
        time.sleep(10)
        print("task_c done")

    # 3개의 태스크가 의존성 없이 동시에 시작됨
    [task_a(), task_b(), task_c()]

max_active_tasks()
```

세 태스크는 모두 독립적입니다(서로 간의 선후 의존성이 없음). `max_active_tasks=2`로 설정되어 있으므로, 트리거하면 **즉시 2개의 태스크만 시작**됩니다. 세 번째 태스크는 먼저 실행된 두 태스크 중 하나가 끝난 뒤에야 비로소 시작됩니다.

이 DAG를 트리거한 직후 Airflow UI를 열어보세요. 정확히 2개의 태스크만 `running` 상태이고 나머지 1개는 대기(`scheduled` 또는 `queued`) 상태에 머물러 있는 것을 볼 수 있습니다.

## 3. `max_active_runs` vs `max_active_tasks` 비교

| **설정 (Setting)** | **제어 대상 (Controls - 원문 번역)** | **실제 정확한 동작 (교정)** |
| --- | --- | --- |
| **`max_active_runs`** | 동시에 실행되는 DAG Run의 개수 | 동시에 `running` 상태가 될 수 있는 **DAG Run(세로 기둥)의 최대 개수** |
| **`max_active_tasks`** | *(원문)* 하나의 Run 안에서 동시에 실행되는 태스크 개수 | **이 DAG의 모든 활성 DAG Run을 통틀어** 동시에 실행될 수 있는 태스크 인스턴스(네모 칸)의 최대 합계 |

이 두 설정은 서로 독립적입니다. 어떤 DAG에 `max_active_runs=4`(동시에 4개의 Run)와 `max_active_tasks=2`(Run당 2개의 태스크)를 설정할 수 있으며 — 이는 이 DAG의 모든 Run을 통틀어 최대 8개의 태스크가 동시에 실행됨을 의미합니다.

> **[원문의 치명적 오류 교정: 8개가 아니라 무조건 2개입니다!]**
>
> 위 문단에서 강의안 저자는 **`max_active_runs=4`****이고** **`max_active_tasks=2`****이면** **`4 × 2 = 8`****개가 동시에 돈다**고 적어놓았는데, **이것은 100% 틀린 설명입니다!**
>
>
- > **Airflow 공식 소스코드의 정의:** `max_active_tasks`(과거 Airflow 1.x/2.0 초반의 파라미터 이름은 아예 `concurrency`였습니다)의 공식 설명은 ***"the number of task instances allowed to run concurrently in this DAG across all active DAG runs"*** (모든 활성화된 DAG Run 전체에 걸쳐 이 DAG에서 동시에 실행이 허용되는 태스크 인스턴스의 총개수)입니다. >
- > **실제 결과:** 만약 `max_active_runs=4`이고 `max_active_tasks=2`로 설정한 뒤 4개의 Run을 동시에 띄우면, 기둥(DAG Run)은 4개가 `running` 상태가 되지만, 그 4개의 기둥 안에 있는 모든 태스크들을 통틀어 **실제로 워커에서 실행되는 태스크는 총 8개가 아니라 딱 2개뿐**입니다 >
- > 따라서 만약 4개의 Run이 동시에 돌 때 각 Run마다 2개씩 총 8개의 태스크가 시원하게 돌게 만들고 싶다면, 코드에 `max_active_tasks=2`가 아니라 **`max_active_tasks=8`****이라고 직접 곱한 숫자를 적어주어야 합니다.**  >

## 4. 흔히 하는 실수 (Common Pitfalls)

- **`max_active_tasks`****는 전역(Global)이 아니라 개별 DAG 단위 설정입니다:**
  - 이 설정은 오직 해당 DAG에 속한 태스크들의 동시 실행 개수만 제한합니다. 다른 DAG들의 실행에는 아무런 영향을 주지 않습니다.
- **값을 너무 낮게 잡으면 전체 완료 시간이 크게 지연됩니다:**
  - 병렬로 돌 수 있는 태스크가 20개인데 `max_active_tasks=1`로 설정해 버리면, 한 번에 하나씩만 돌기 때문에 원래 걸릴 시간보다 완료 시간이 **20배**나 더 걸리게 됩니다.
- **풀 슬롯(Pool slots)과 혼동하는 경우:**
  - 풀(Pool)은 여러 DAG가 함께 사용하는 **외부 공유 리소스(데이터베이스, 외부 API 등)를 보호**하기 위한 것입니다. 반면 `max_active_tasks`는 특정 DAG 하나가 워커 자원을 과도하게 독식하지 못하도록 **DAG 자체의 병렬도를 제어**하기 위한 것입니다. 이 둘은 목적에 맞게 함께 조합해서 사용할 수 있습니다.

> **[실무 팁: 그렇다면 진짜로 "단일 DAG Run당" 태스크 개수를 제한하는 옵션은 없을까?]**
>
> - 강의안 저자가 착각한 "전체 DAG가 아니라 개별 DAG Run 1개당 동시 실행 수를 제한"하는 기능은 사실 태스크 레벨(`@task`)에 따로 존재합니다!
> - 특히 Dynamic Task Mapping(`.expand()`)으로 태스크 하나가 100개로 복제될 때 주로 사용하는데:
>   - **`@task(max_active_tis_per_dag=4)`****:** 이 특정 태스크가 **모든 DAG Run을 합쳐서** 최대 4개까지만 동시에 실행됨.
>   - **`@task(max_active_tis_per_dagrun=2)`****:** 이 특정 태스크가 **단일 DAG Run(기둥 1개) 안에서** 최대 2개까지만 동시에 실행됨 (이게 바로 강의안 저자가 착각한 "Run당 곱해지는" 옵션입니다!).
