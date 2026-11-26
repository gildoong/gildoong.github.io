---
title: "Apache Airflow 핵심 정리 (9) — Catchup과 Backfill 완벽 이해"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, catchup, backfill, scheduling, data-engineering]
description: "과거 누락 구간을 자동 실행하는 Catchup과 수동으로 재처리하는 Backfill의 차이, 멱등성 설계 및 실행 방법을 정리한다."
---

### Catchup이란 무엇인가? (What Is Catchup?)

`start_date`(시작일)를 과거 날짜로 설정하여 DAG를 생성할 때, Airflow는 `start_date`부터 현재(`now`) 사이에 놓친(missed) 모든 스케줄 구간에 대해 자동으로 과거 실행을 채워 넣을(backfill) 수 있습니다. 이 동작을 제어하는 옵션이 바로 `catchup`입니다.

![image](/assets/img/posts/airflow-09-catchup-backfill/img-01.png)

```txt
# (원문 주석) catchup=True (기본값): Airflow가 놓친 구간마다 실행(Run)을 하나씩 큐에 넣음
@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=True)
def my_dag():
    ...
```

만약 오늘이 `2024-01-10`이라면, 이 DAG를 배포하고 켜는 순간 Airflow는 즉시 9개의 실행(1월 1일 ~ 1월 9일 구간)을 대기열(Queue)에 등록합니다.

> **Airflow 3.0 변경 사항 (가장 중요!)**
>
> - **기본값이** **`catchup=False`****로 변경됨**: 강의안 코드 주석에는 `catchup=True (the default)`라고 적혀 있지만, 이는 Airflow 2.x까지의 이야기입니다. **Airflow 3.0부터는 시스템 전역 기본값(****`catchup_by_default`****)이** **`False`****로 변경**되었습니다. 이제 실수로 `catchup` 옵션을 안 적었다고 해서 과거 수백 개의 작업이 갑자기 폭주하는 대참사는 일어나지 않습니다.

### Catchup=False 설정 (Catchup=False)

```py
@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def my_dag():
    ...
```

가장 최근(현재) 주기의 작업만 실행됩니다. 이전의 과거 구간들은 전부 건너뜁니다(skipped).

### 언제 무엇을 사용해야 할까? (When to Use Each)

| **상황 (Situation)** | **설정 (Setting)** |
| --- | --- |
| 새로운 DAG를 만들었고, 과거 데이터는 처리할 필요 없을 때 | `catchup=False` (Airflow 3.0 기본값) |
| 새로운 DAG를 만들었고, 과거의 모든 데이터를 처리해야 할 때 | `catchup=True` *(3.0에서는 Backfill 권장)* |
| 잠시 멈췄다가 재배포하면서, 멈춰있던 공백 기간을 채워야 할 때 | `catchup=True` |
| 기존에 운영 중인 DAG에서 오랜 기간의 과거 데이터를 소급 처리할 때 | `airflow backfill` 명령어(또는 UI) 사용 |

> **Airflow 3.0 변경 사항: Backfill(백필)의 대대적인 진화**
>
> - 표의 마지막 줄에는 CLI 명령어(`airflow backfill`)를 쓰라고 되어 있지만, **Airflow 3.0에서는 Backfill이 완전히 새로운 1급 객체(First-class citizen)로 재탄생**했습니다.
> - **Airflow 2.x**: 터미널(CLI)에 직접 접속해서 `airflow dags backfill` 명령어를 쳐야 했고, 별도의 로컬 프로세스로 돌아가서 웹 UI에서 진행 상황을 관리하거나 취소하기가 매우 불편했습니다.
> - **Airflow 3.0**: 이제 **웹 UI나 REST API에서 클릭 몇 번으로 직접 Backfill 작업을 생성, 일시정지, 취소**할 수 있습니다! 백필 작업도 일반 작업과 똑같이 메인 스케줄러(Scheduler)가 중앙에서 안전하게 관리합니다. 따라서 Airflow 3.0에서는 초기 과거 데이터를 적재할 때 코드에 `catchup=True`를 켜두기보다, 코드는 기본값(`catchup=False`)으로 두고 **UI에서 원하는 기간만 지정해 Backfill을 실행하는 것이 새로운 표준**입니다.

### 예제: 의도적인 Catchup 사용하기 (Example: Intentional Catchup)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=True)
def catchup():

    @task
    def process(data_interval_start=None):
        print(f"Processing partition: {data_interval_start.date()}")

    process()

catchup()
```

각각의 과거 실행(Historical run)은 자기 자신만의 `data_interval_start` 값을 전달받으므로, 각자 맡은 날짜 조각(slice)의 데이터를 처리하게 됩니다. 단, 이 방식이 올바르게 작동하려면 태스크가 반드시 멱등성(Idempotent, 동일한 구간을 여러 번 재실행해도 항상 같은 결과가 나오는 성질)을 갖추고 있어야 합니다.

> **🔄 Airflow 3.0 주의 사항 (이전 챕터와 연결!)**
>
> - 앞서 살펴봤듯이, Airflow 3.0의 기본 설정(`CronTriggerTimetable`)에서는 데이터 구간(Data Interval) 개념이 없더라도 `catchup=True`를 켜면 과거의 크론 트리거 시점(Point-in-time)들을 계산해서 1월 1일, 1월 2일, 1월 3일... 순서대로 실행해 줍니다.
> - 다만 `data_interval_start`와 `data_interval_end`를 모두 사용해 **시작~끝 범위**로 파티션을 처리하려면, 이전 챕터에서 다룬 것처럼 `@daily` 대신 `CronDataIntervalTimetable`을 명시하는 것이 안전합니다.

### 흔히 하는 실수들 (Common Pitfalls)

- **Catchup이 스케줄러를 마비시킴 (Catchup floods the scheduler):**

  `start_date`가 몇 년 전으로 되어 있는 DAG에 `catchup=True`를 켜면, 수천 개의 실행(Run)이 즉시 대기열에 쌓이면서 스케줄러와 워커(Worker)가 과부하로 뻗어버릴 수 있습니다. *(팁: 만약 꼭 켜야 한다면* *`@dag(..., max_active_runs=3)`**처럼 동시에 돌 수 있는 DAG Run 개수를 제한하는 옵션을 반드시 함께 걸어주어야 합니다.)*

- **태스크가 멱등성(Idempotent)을 갖추지 못함:**

  Catchup은 각 실행이 안전하게 재처리될 수 있다고 가정합니다. 만약 태스크가 파티션 구분이 없는 테이블에 중복 제거(Deduplication)나 덮어쓰기(`INSERT OVERWRITE` / `MERGE`) 로직 없이 그냥 `INSERT`만 한다면, 재실행 시 데이터가 중복으로 쌓여 오염됩니다.

### 요약: Airflow 2.x vs 3.0 Catchup & Backfill 비교

| **구분** | **Airflow 2.x** | **Airflow 3.0** |
| --- | --- | --- |
| **`catchup`** **기본값** | `True` (실수로 누락 시 과거 작업 대량 실행 위험) | **`False`** (가장 최근 주기의 작업만 안전하게 실행) |
| **과거 데이터 소급(Backfill) 방식** | `catchup=True`를 켜거나, 터미널에서 `airflow dags backfill` CLI 실행 | `catchup=False`로 유지하고, **웹 UI 또는 REST API에서 Backfill을 직접 실행/제어** (스케줄러가 통합 관리) |

## Backfill

### 문제 정의 (The Problem)

![image](/assets/img/posts/airflow-09-catchup-backfill/img-02.png)

파이프라인이 지난 6개월 동안 매일 정상적으로 돌아가고 있었다고 가정해 봅시다. 그런데 어느 날, 지난 3월부터 변환(Transformation) 로직에 버그가 있어서 조용히 잘못된 집계 결과를 만들어내고 있었다는 사실을 발견했습니다. 코드를 수정하긴 했지만, 이제 버그의 영향을 받은 모든 날짜(잠재적으로 100번 이상의 실행)를 다시 처리해야 합니다. 물론 일반적인 실행과 동일한 태스크 의존성 그래프(순서)를 그대로 지키면서 말이죠.

### Airflow의 해결책 (The Airflow Solution)

**Airflow 3에서는 CLI(터미널 명령어)를 쓸 필요 없이, 웹 UI에서 직접 백필(Backfill)을 실행할 수 있습니다.**

웹 UI에서 DAG를 열고 **Backfill 버튼**을 클릭한 뒤, 시작 날짜(Start date)와 종료 날짜(End date)를 선택하기만 하면 됩니다. 그러면 Airflow가 해당 기간 내에 속하는 스케줄 주기마다 실행(Run)을 하나씩 대기열(Queue)에 등록합니다. 각 실행은 자신의 날짜에 맞는 정확한 `data_interval_start`와 `data_interval_end`를 부여받으므로, 태스크들은 정확히 자기가 맡은 날짜 조각(slice)의 데이터만 다시 처리하게 됩니다.

> **irflow 3.0 변경 사항 상세 (AIP-78: Scheduler-managed Backfill)**
>
> 원문에 언급된 대로 이 부분 자체가 Airflow 3.0의 가장 큰 신기능 중 하나입니다. 2.x 버전과 비교하면 다음과 같은 혁신이 이루어졌습니다.
>
> 1. **실행 주체의 변화 (로컬 CLI 프로세스 → 중앙 스케줄러)**:
>    - **Airflow 2.x**: 터미널에 접속해 `airflow dags backfill -s 2024-03-01 -e 2024-06-01 my_dag` 명령어를 쳐야 했고, 이 명령어를 친 터미널 자체가 미니 스케줄러처럼 돌아갔습니다. 터미널 창이 꺼지면 백필도 중단되었고, 웹 UI에서 제어할 수도 없었습니다.
>    - **Airflow 3.0**: 백필이 데이터베이스의 독립된 모델(1급 객체)로 관리되며, **메인 스케줄러(Scheduler)가 일반 스케줄 작업과 함께 백필 작업을 중앙에서 통합 관리**합니다.
> 2. **웹 UI 및 REST API 완벽 지원**: 이제 웹 UI에서 백필을 시작하는 것뿐만 아니라, 진행 중인 백필의 일시정지(Pause), 재개(Resume), 취소(Cancel)를 버튼 하나로 제어할 수 있습니다.
> 3. **재처리 옵션(Reprocess Behavior) 세분화**: Airflow 3.0에서 백필을 실행할 때는 이미 과거에 돌았던 기록을 어떻게 다룰지 3가지 옵션을 선택할 수 있습니다.
>    - `none`: 과거에 실행된 적이 아예 없는 빈 날짜만 채워서 실행
>    - `failed`: 과거에 실패(Failed)했던 실행만 골라서 재실행
>    - `completed`: 과거에 성공했든 실패했든 상관없이 **전부 새로 덮어씌워 재실행** (강의안의 '버그 수정 후 재처리' 상황에 해당)

### 백필에 적합한 DAG 작성하기 (Writing a Backfill-Ready DAG)

백필이 올바른 결과를 만들어내려면, 각각의 실행이 반드시 멱등성(Idempotent, 동일한 구간을 다시 실행해도 항상 똑같은 결과가 나오는 성질)을 가져야 합니다:

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def backfill():

    @task
    def process(data_interval_start=None):
        partition = data_interval_start.date()
        print(f"Processing partition: {partition}")
        # 재실행 시 깔끔하게 덮어쓸 수 있도록(overwrite) 날짜별로 파티셔닝된 목적지에 데이터를 적재합니다.

    process()

backfill()
```

> **💡 ==코드 팁 (이전 챕터 복습)**
>
> 위 예제처럼 `data_interval_start`만 써서 기준 날짜(`partition`) 하나만 뽑아 쓸 때는 `@daily`(`CronTriggerTimetable`)를 써도 각 백필 시점의 날짜가 잘 들어옵니다. 하지만 만약 시작 시각과 종료 시각(`data_interval_start` ~ `data_interval_end`) 두 개를 모두 사용해 `WHERE created_at >= start AND created_at < end` 형태로 쿼리를 짠다면, 앞서 배운 대로 `CronDataIntervalTimetable`을 사용하는 것이 안전합니다.

### Backfill vs Catchup 비교 (Backfill vs Catchup)

| **구분** | **Backfill (백필)** | **Catchup (캣치업)** |
| --- | --- | --- |
| **실행 방식 (How triggered)** | 웹 UI(또는 API/CLI)에서 필요할 때 직접 실행 (On demand) | DAG를 배포하고 켤 때 자동으로 실행 |
| **날짜 범위 (Date range)** | 사용자가 시작일~종료일을 직접 선택 | `start_date`부터 `현재(now)`까지 고정 |
| **주요 용도 (Use case)** | 버그 수정 후 과거 데이터를 다시 고쳐서 적재할 때 | 신규 DAG 생성 시 과거 데이터부터 쭉 채워 넣을 때 |

> **Airflow 3.0 추가 팁: 역순 백필 (****`run_backwards`****)**
>
> - 백필을 할 때 보통은 과거(3월 1일)부터 최신(6월 1일) 순서로 돌지만, 현업에서는 "당장 대시보드를 봐야 하니 어제 데이터부터 먼저 고치고 점점 과거로 내려가자!"라는 요구사항이 많습니다. Airflow 3.0의 백필 UI/API에서는 `run_backwards=True` 옵션을 켜서 **최신 날짜부터 과거 날짜 역순으로** 백필을 돌릴 수 있습니다.

### 흔히 하는 실수들 (Common Pitfalls)

- **멱등성이 없는 태스크 (Non-idempotent tasks):**

  만약 태스크가 특정 날짜 파티션을 덮어쓰기(Overwrite)하지 않고 테이블 끝에 데이터를 단순 추가(Append / `INSERT INTO`)만 한다면, 백필을 돌렸을 때 데이터가 2배로 중복 적재됩니다. 항상 날짜별로 파티셔닝된 테이블에 덮어쓰거나 `MERGE` 문을 사용하도록 설계하세요.

- **`max_active_runs`****가 백필 속도를 제한함 (****`max_active_runs`** **throttles backfill):**

  만약 DAG에 `max_active_runs=1`(동시에 실행 가능한 DAG Run 개수 1개)로 설정되어 있다면, 100일 치 백필도 하루 치씩 순차적으로(직렬로) 실행되어 시간이 엄청나게 오래 걸립니다. DB나 워커 리소스가 감당할 수 있다면 백필 기간 동안 이 값을 늘려주거나, Airflow 3.0 백필 실행 시 제공하는 백필 전용 동시 실행 제한(`max_active_runs` 파라미터)을 별도로 지정해 속도를 높일 수 있습니다.

- **백필은** **`catchup=False`** **설정을 무시함 (Backfill ignores** **`catchup=False`****):**

  `catchup` 파라미터는 오직 '자동 스케줄링'에만 영향을 미칩니다. 코드에 `catchup=False`라고 적혀 있어도, 사용자가 직접 요청한 Backfill은 지정한 기간의 모든 구간을 빠짐없이 실행합니다. (오히려 평소에 `catchup=False`로 두어야 원치 않는 자동 실행을 막고 내가 원할 때만 Backfill을 깔끔하게 돌릴 수 있습니다.)
