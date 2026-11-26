---
title: "Apache Airflow 핵심 정리 (17) — 동시성·리소스 제어와 Pools, Pool Slots"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, concurrency, pools, pool-slots, data-engineering]
description: "전역·DAG·태스크 단위의 동시성 제어 레버와 외부 공유 리소스 보호를 위한 Pools 및 pool_slots 활용법을 정리한다."
---

## 동시성 및 리소스 제어: 문제 상황 (The Problem)

평소에 10개의 태스크가 동시에 실행되는 일일(Daily) 배치는 아무 문제가 없습니다. 그러다 어느 날 90일 치 과거 데이터를 재처리하는 백필(Backfill)을 실행했다고 해봅시다. 갑자기 900개의 태스크가 한꺼번에 실행되려고 몰려듭니다. 스케줄러는 과부하에 걸리고, 워커들은 리소스가 고갈됩니다. 동시 쿼리 10개 수준으로 맞춰진 운영 데이터베이스(Production DB)는 커넥션 에러를 뱉어내기 시작합니다. 결국 시스템이 느려지거나 뻗어버립니다.

게다가 동시 실행 개수만의 문제도 아닙니다. 적당한 수의 태스크가 돌고 있더라도 태스크들은 종종 외부 리소스를 공유합니다. 어떤 태스크는 동시 접속 제한이 있는 운영 DB를 찌르고, 다른 태스크들은 엄격한 호출 제한(Rate limit)이 있는 동일한 외부 API 엔드포인트를 호출합니다.

따라서 우선순위(Priority)와 안전장치(Guardrails)가 반드시 필요합니다.

> **[Airflow 3.0 핵심 변경 사항: First-class Backfill 도입]**
>
> - 과거 2.x에서는 CLI로 백필을 돌리거나 `catchup=True`로 한꺼번에 과거 런이 생성될 때 스케줄러 부하 제어가 까다로웠습니다.
> - **Airflow 3.0**에서는 백필(Backfill)이 스케줄러와 UI/API가 직접 관리하는 1급 객체(First-class citizen)로 완전히 재설계되었습니다. 이제 UI나 CLI에서 백필을 실행할 때 백필 자체에 **`max_active_runs`** **옵션**을 직접 지정하여, 기존 일일 스케줄에 영향을 주지 않고 안전하게 속도를 조절하며 백필을 수행할 수 있습니다.

## 제어 설정값들 (The Knobs)

### 전역 설정 (Global Settings)

환경 변수(`AIRFLOW__CORE__PARAMETER_NAME`)를 통해 설정합니다:

- **`parallelism`****:** 전체 Airflow 환경의 모든 DAG를 통틀어 동시에 실행될 수 있는 최대 태스크 인스턴스 수입니다.

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-01.png)

- **`max_active_runs_per_dag`****:** 개별 DAG 하나당 동시에 활성화될 수 있는 DAG Run의 기본 최대 개수입니다.

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-02.png)

- **`max_active_tasks_per_dag`****:** *단일 DAG Run 내부에서 동시에 실행될 수 있는 최대 태스크 인스턴스 수입니다.*

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-03.png)

> ### Task Instance
>
> ```py
> (열 = DAG Run)
> 10/01  10/02  10/03
> extract   [🟢]   [🟢]   [🟢]   <-- 이 네모 칸 하나하나가 모두 'Task Instance (TI)'
> transform [🟢]   [🔴]   [🔄]
> load      [🟢]   [🟠]   [⚪]
> (행 = Task)
> ```
>
> 이제 이 DAG를 **10월 1일, 10월 2일, 10월 3일** 총 3일 동안 돌렸습니다. 그러면 Airflow 메타데이터 DB에는 다음과 같이 인스턴스들이 생성됩니다.
>
> ```txt
> [설계도: daily_sales_dag (1개)]
>  │
>  ├─► [DAG Run 1] (10월 1일 자 실행분)
>  │     ├── Task Instance: extract   (10월 1일 자, 상태: Success)
>  │     ├── Task Instance: transform (10월 1일 자, 상태: Success)
>  │     └── Task Instance: load      (10월 1일 자, 상태: Success)
>  │
>  ├─► [DAG Run 2] (10월 2일 자 실행분)
>  │     ├── Task Instance: extract   (10월 2일 자, 상태: Success)
>  │     ├── Task Instance: transform (10월 2일 자, 상태: Failed ❌)
>  │     └── Task Instance: load      (10월 2일 자, 상태: Upstream_failed)
>  │
>  └─► [DAG Run 3] (10월 3일 자 실행분)
>        ├── Task Instance: extract   (10월 3일 자, 상태: Success)
>        ├── Task Instance: transform (10월 3일 자, 상태: Running 🔄)
>        └── Task Instance: load      (10월 3일 자, 상태: Queued)
> ```
>
> - **DAG**는 여전히 **1개**지만, **DAG Run**은 3일 치가 실행되었으므로 **3개**가 생겼습니다.
> - **Task**는 코드상 **3개**지만, 3번의 DAG Run마다 각각 3개씩 생성되었으므로 Task Instance는 총 9개(3 × 3)가 생성되었습니다.
> - **"성공했다(Success), 실패했다(Failed), 실행 중이다(Running)"** 같은 상태(State)를 가지는 것은 설계도(DAG, Task)가 아니라 오직 인스턴스(DAG Run, Task Instance)뿐입니다.

### DAG 레벨 설정 (DAG-Level Settings)

특정 DAG에 대해 전역 기본값을 덮어씁니다(Override):

```py
@dag(
    schedule="@daily",
    max_active_runs=2,      # 동시에 2개의 DAG Run만 실행 허용 (예: 백필 수행 시)
    max_active_tasks=8,     # 이 DAG에서 동시에 실행될 수 있는 최대 태스크 수는 8개)
def dag_1():
    ...
```

### 태스크 레벨 설정 (Task-Level Settings)

```py
@task(
    pool="production_db",   # 이름이 지정된 리소스 풀(Pool)에 할당
    pool_slots=2,           # 이 태스크는 기본 1개가 아닌 2개의 슬롯을 소모함
    priority_weight=10,     # 숫자가 높을수록 대기열(Queue)에서 더 높은 우선순위를 가짐
    queue="high_memory",    # 특정 Celery 워커 그룹으로 라우팅)
def extract_critical():
    ...
```

> **[원문 오류 교정 & Airflow 3.0 체크 (매우 중요!)]**
>
> 강의안의 Global Settings 설명에 **두 가지 잘못된 사실**이 적혀 있습니다. 실무에서 튜닝할 때 가장 많이 헷갈리는 부분이니 정확히 바로잡아 드립니다.
>
> **1. 오류 교정 —** **`parallelism`****은 스케줄러 대수와 곱해지지 않습니다:**
>
> - 과거 Airflow 1.x 시절에는 스케줄러마다 `parallelism`을 따로 계산했던 적이 있었으나, **Airflow 2.x 및 3.0의 HA(고가용성) 스케줄러 구조에서는** **`parallelism=20`****으로 설정하면 스케줄러가 1대든 3대든 클러스터 전체에서 딱 20개의 태스크만 동시에 실행**됩니다.
>
> **2. 오류 교정 —** **`max_active_tasks_per_dag`** **(및** **`max_active_tasks`****)의 적용 범위:**
>
> - 원문에서는 "단일 DAG Run 내부에서의 최대 동시 태스크 수"라고 설명했지만 **틀렸습니다.**
> - 정확한 의미는 "해당 DAG의 모든 활성화된 DAG Run들을 전부 합쳐서 동시에 실행될 수 있는 최대 태스크 수"입니다. 예를 들어 `max_active_runs=2`이고 `max_active_tasks=8`이면, 2개의 DAG Run이 동시에 돌 때 각 Run당 8개씩(총 16개) 도는 게 아니라, **2개의 Run을 합쳐서 총 8개의 태스크만** 동시에 돕니다.
>
> **3. 추가 팁 — 태스크 자체의 동시 실행 제한 (****`max_active_tis_per_dag`****):**
>
> - 만약 백필을 돌릴 때 특정 태스크 하나(예: `extract_critical`)만 여러 날짜의 DAG Run에서 동시에 실행되는 개수를 제한하고 싶다면, `@task(max_active_tis_per_dag=1)`(또는 DAG Run당 매핑된 태스크 제한인 `max_active_tis_per_dagrun`) 파라미터를 사용하면 됩니다.

## 풀 (Pools)과 슬롯 (Pool Slots)

### Pools (풀)

풀(Pool)은 고정된 개수의 슬롯(Slot)을 가진 논리적인 바구니입니다. 태스크를 특정 풀에 할당하면, Airflow는 해당 풀에 속한 실행 중인 태스크들의 슬롯 총합이 절대 한도를 넘지 않도록 보장합니다. (태스크에 아무 풀도 지정하지 않으면 기본적으로 128개 슬롯을 가진 `default_pool`에 배정됩니다.)

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-04.png)

CLI 또는 UI를 통해 풀을 생성합니다:

```bash
airflow pools set production_db 5 "운영 DB에 대한 동시 쿼리 수를 5개로 제한"
airflow pools set vendor_api   3 "초당 3회 요청(3 req/s)인 외부 API 속도 제한 준수"
```

```py
@task(pool="production_db")
def query_prod():
    ...

@task(pool="vendor_api")
def call_api():
    ...
```

만약 풀의 모든 슬롯이 사용 중이라면, 해당 풀에 할당된 새로운 태스크들은 빈 슬롯이 생길 때까지 대기열(Queue)에서 기다립니다.

### Pool Slots (풀 슬롯)

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-05.png)

하나의 태스크가 1개 이상의 슬롯을 소모하도록 설정할 수도 있습니다. `pool_slots` 파라미터(기본값 1)를 사용하면 "이 태스크는 무거우니 슬롯을 2개 차지한다"라고 선언할 수 있습니다:

```py
# 주석 설명: 3슬롯짜리 vendor_api 풀에서 무거운 태스크가 2슬롯을 차지하므로, 가벼운 태스크는 최대 1개만 동시에 같이 돌 수 있음
@task(pool="vendor_api", pool_slots=2)
def fetch_large():
    ...

@task(pool="vendor_api")# 기본값으로 pool_slots=1
def fetch_small():
    ...
```

따라서 만약 5개의 슬롯을 가진 풀이 있고 무거운 태스크가 2개의 슬롯을 차지한다면, 가벼운 태스크는 동시에 최대 3개까지만 함께 실행될 수 있습니다. 같은 풀을 공유하더라도 태스크마다 리소스 소모량이 다를 때 매우 유용합니다.

> **[Airflow 3.0 & 최신 실무 팁:** **`include_deferred`** **옵션]**
>
> - 앞서 배운 Deferrable Operator (`deferrable=True`)를 사용할 때, 태스크가 Triggerer로 넘어가 대기(`deferred` 상태)하는 동안에도 Pool 슬롯을 계속 차지하고 있을지 결정할 수 있습니다.
> - 풀을 생성할 때 `include_deferred=False`(기본값)로 두면 태스크가 대기 상태에 들어가는 즉시 슬롯을 반납하여 다른 태스크가 쓸 수 있게 해주고, DB 커넥션 등을 물고 대기하는 경우라면 `-include-deferred`를 켜서 대기 중에도 슬롯을 유지하게 할 수 있습니다.

## 4. 우선순위 가중치 (Priority Weight)

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-06.png)

풀(Pool)은 Airflow에게 '몇 개의 태스크가 동시에 돌 수 있는지'를 알려줍니다. 하지만 대기열이 생겼을 때 '어떤 태스크를 먼저 실행할지'는 알려주지 않습니다. 바로 이때 `priority_weight`를 사용합니다. 풀이 가득 차서 여러 태스크가 대기 중일 때, Airflow는 유효 우선순위(Effective priority)가 가장 높은 태스크를 먼저 선택합니다. 숫자가 클수록 이기며, 기본값은 `1`입니다.

```py
@task(pool="production_db", priority_weight=10)# 대기열에서 새치기(우선 실행)함
def extract_critical():
    ...

@task(pool="production_db")# priority_weight=1 (기본값)
def extract_normal():
    ...
```

실제 계산되는 유효 우선순위는 `weight_rule`(가중치 계산 규칙)에 따라 달라집니다:

- **`downstream`** **(기본값):** 태스크의 유효 가중치는 '자신의 가중치 + 자신의 하류(Downstream)에 연결된 모든 후속 태스크들의 가중치 합'이 됩니다. DAG 초반부에 있는 태스크일수록 뒤에 딸린 태스크가 많으므로 점수가 높아져 공격적으로 먼저 스케줄링됩니다. 후속 작업들의 막힌 길을 빨리 뚫어주어 전체 파이프라인을 앞으로 진전시키고 싶을 때 사용합니다.

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-07.png)

- **`upstream`****:** 반대 개념입니다. 자신의 상류(Upstream) 태스크들의 가중치를 합산하므로, **DAG 후반부에 있는 태스크일수록 우선순위가 높아집니다.** 여러 개의 DAG Run이 밀려 있을 때, 새로운 Run을 벌려놓기보다 **이미 시작한 DAG Run을 빨리 끝마치고(마무리 짓고) 싶을 때** 사용합니다.

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-08.png)

- **`absolute`****:** 그래프 탐색(상/하류 합산) 없이 **내가 적어준 숫자 그대로를 우선순위로 사용**합니다. 어떤 태스크가 중요한지 정확히 알고 있고 완벽하게 직접 통제하고 싶을 때 사용합니다.

![image](/assets/img/posts/airflow-17-concurrency-resource-control-pools/img-09.png)

> **[Airflow 3.0 추가 기능: Custom Priority Strategy]**
>
> - 기본 제공되는 `downstream`, `upstream`, `absolute` 3가지 규칙 외에도, `WeightRule` 추상 클래스를 상속받아 비즈니스 로직(예: 특정 시간대나 DAG 태그에 따라 동적으로 가중치 부여)을 담은 **커스텀 가중치 계산 규칙**을 직접 플러그인으로 만들어 넣을 수 있습니다.

## 종합 예제 (Putting It All Together)

```py
# 환경 변수를 통한 전역 설정
# AIRFLOW__CORE__PARALLELISM=30
# AIRFLOW__CORE__MAX_ACTIVE_RUNS_PER_DAG=4

# 1. 'production_db'라는 이름의 방(Pool)을 만들고, 정원(Slot)을 5명으로 제한함
airflow pools set production_db 5 "Limit concurrent queries to prod DB."

# 2. 'vendor_api'라는 이름의 방(Pool)을 만들고, 정원(Slot)을 3명으로 제한함
airflow pools set vendor_api   3 "Respect API rate limit of 3 req/s."

@dag(
    schedule="@daily",
    max_active_runs=2,
    max_active_tasks=8,)
def dag_1():

    @task(pool="production_db", priority_weight=10)
    def extract_critical():
        ...

    @task(pool="production_db")
    def extract_normal():
        ...

    @task(pool="vendor_api", pool_slots=2, priority_weight=5)
    def fetch_large():
        ...

    @task(pool="vendor_api")
    def fetch_small():
        ...

    # 실행 결과 요약:
    # - 운영 DB(production_db)는 절대 5개 이상의 동시 쿼리를 받지 않음
    # - 외부 API(vendor_api)는 절대 3개 이상의 동시 호출을 받지 않음
    # - 운영 DB 풀이 꽉 찼을 때 extract_critical이 대기열 선두로 새치기함 (weight=10)
    # - fetch_large는 슬롯 2개를 차지하므로, 실행 중일 때 fetch_small은 딱 1개만 합류 가능함
```

## 흔히 하는 실수 (Common Pitfalls)

- **백필 실행 전 Pool 미지정:** 풀을 설정하지 않고 90일 치 백필을 돌리면 수백 개의 DB 조회 태스크가 동시에 생성되어 실행(`default_pool`은 기본 슬롯이 128개로 매우 큼)됩니다. 대규모 백필을 트리거하기 전에는 반드시 외부 시스템을 찌르는 태스크들을 전용 풀에 할당하세요.
- **Pool 설정 없이** **`priority_weight`****만 사용하는 경우:** 우선순위는 태스크들이 **제한된 동일한 리소스(슬롯)를 두고 경쟁할 때만** 의미가 있습니다. 별도의 풀 제한이 없고 워커 여유가 충분하다면 모든 태스크가 대기 없이 즉시 실행되므로 우선순위 설정은 아무런 효과를 발휘하지 못합니다. *(참고: 엄밀히는 모든 태스크가* *`default_pool`**(128슬롯) 안에서 경쟁하므로 128개가 넘어가면 작동하긴 하지만, 세밀한 우선순위 제어를 원한다면 작은 규모의 전용 Pool과 함께 써야 효과가 바로 나타납니다.)*
- **순차 실행을 위한 꼼수로** **`max_active_runs=1`****을 남발하는 경우:** 이 값을 1로 설정하면 동시에 두 개의 런이 도는 것을 막아주지만, **과거 데이터를 병렬로 백필(Backfill)하는 것까지 원천 봉쇄**해 버립니다. 또한 이전 시간대의 런에서 특정 태스크 하나가 지연되면 다음 시간대의 런 전체가 아예 시작조차 못 하고 밀리게 됩니다. 무조건 기본값처럼 쓰지 말고, 정말로 전체 DAG가 순차 실행되어야 할 때만 의도적으로 사용하세요. (특정 태스크만 이전 날짜 런이 끝난 뒤에 돌아야 한다면 DAG 전체를 막는 대신 태스크에 `depends_on_past=True`나 `max_active_tis_per_dag=1`을 주는 것이 훨씬 현명합니다.)

## Pools: 문제 상황 (The Problem)

10개의 태스크가 동시에 운영 데이터베이스(Production DB)에 쿼리를 날립니다. 그런데 해당 데이터베이스는 동시 접속(Concurrent connections)을 딱 5개까지만 허용합니다. (운 좋게 빨리 끝난 것들을 제외하고) 결국 커넥션 풀이 터지면서 태스크가 에러를 뱉고 실패합니다.

풀(Pools)은 동일한 리소스를 공유하는 태스크들이 **한 번에 몇 개까지 동시에 실행될 수 있는지 제한**함으로써 이 문제를 해결합니다.

## 풀(Pool)이란 무엇인가? (What Is a Pool?)

풀은 고정된 개수의 슬롯(Slot, 자리)을 가진 이름이 붙여진 바구니입니다. 특정 풀에 할당된 태스크는 실행을 시작할 때 슬롯 1개를 차지(Consume)하고, 실행이 끝나면 그 슬롯을 반납(Release)합니다. 만약 모든 슬롯이 이미 차 있다면, 새로운 태스크는 빈자리가 날 때까지 대기열(Queue)에서 기다립니다.

```txt
limited_pool (총 2 슬롯)
┌──────────┐
│ task_a   │  ← 실행 중 (running - 슬롯 1 차지)
│ task_b   │  ← 실행 중 (running - 슬롯 2 차지)
└──────────┘
  task_c     ← 대기 중 (queued - 빈 슬롯이 나기를 기다림)
```

## 풀 생성하기 (Creating a Pool)

- **Airflow UI를 통한 생성:** 상단 또는 좌측 메뉴의 **Admin → Pools →** **`+`** **(Add Pool)** 버튼 클릭
- **CLI 명령어를 통한 생성:**

```bash
# 형식: airflow pools set <풀_이름> <슬롯_개수> "<설명>"
airflow pools set limited_pool 2 "Limit to 2 concurrent tasks"
```

> **[Airflow 3.0 변경 사항 및 실무 팁]**
>
> - **새로운 React UI에서의 위치:** Airflow 3.0에서는 UI가 전면 개편되면서 좌측 네비게이션 바(또는 상단 Admin 메뉴)의 **Pools** 탭에서 직관적으로 현재 사용 중인 슬롯(`Used Slots`), 대기 중인 슬롯(`Queued Slots`), 실행 중인 슬롯(`Running Slots`) 현황을 실시간으로 모니터링할 수 있습니다.
> - **`-include-deferred`** **플래그 지원:** CLI로 풀을 만들 때 `airflow pools set limited_pool 2 "설명" --include-deferred` 옵션을 줄 수 있습니다. 기본값은 `False`여서 Deferrable 오퍼레이터가 Triggerer로 넘어가 대기(`deferred`)할 때는 슬롯을 반납하지만, 이 옵션을 켜면 대기하는 동안에도 슬롯을 계속 점유합니다.
> - **환경 변수를 통한 선언적 생성 (GitOps):** 매번 UI나 CLI로 수동 생성하는 대신, `docker-compose.yaml` 등에 **`AIRFLOW_POOL_LIMITED_POOL=2`**(또는 JSON 형태)처럼 환경 변수를 주거나 `airflow pools import pools.json` 명령어를 초기화 스크립트에 넣어 코드로 관리하는 것이 실무 표준입니다.

## 태스크를 풀에 할당하기 (Assigning Tasks to a Pool)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def pools():

    @task(pool="limited_pool")
    def task_a():
        print("Task A running in limited_pool")

    @task(pool="limited_pool")
    def task_b():
        print("Task B running in limited_pool")

    @task(pool="limited_pool")
    def task_c():
        print("Task C running in limited_pool")

    # 리스트로 묶기만 하고 화살표(>>)를 연결하지 않았으므로 3개의 태스크가 동시에 시작됨
    [task_a(), task_b(), task_c()]

pools()
```

`limited_pool`의 한도가 2슬롯으로 제한되어 있으므로, 3개의 태스크 중 **단 2개만 동시에 실행**됩니다. 세 번째 태스크는 앞선 두 개 중 하나가 끝나서 슬롯이 비워질 때까지 대기합니다.

## 5. 기본 풀 (The Default Pool)

Airflow를 설치하면 기본적으로 `default_pool` (기본 128 슬롯)이 내장되어 있습니다. 코드에서 `pool` 파라미터를 별도로 지정하지 않은 모든 태스크는 자동으로 이 `default_pool`을 사용합니다. `default_pool`의 슬롯 개수를 줄여서 시스템 전체의 병렬 실행 한도를 낮출 수도 있습니다. (단, `default_pool`은 이름을 바꾸거나 삭제할 수 없습니다.)

## 6. 흔히 하는 실수 (Common Pitfalls)

- **DAG가 실행되기 전에 풀이 반드시 먼저 생성되어 있어야 합니다:**
  - *(원문 해석: 만약 풀이 존재하지 않으면 Airflow는 조용히* *`default_pool`**을 대신 사용합니다. 트리거하기 전에 UI나 CLI로 풀을 먼저 생성하세요.)*
- **풀 슬롯은 전역(Global)으로 공유됩니다:**
  - 슬롯은 특정 DAG 안이 아니라 **Airflow 내의 모든 DAG에 걸쳐 공유**됩니다. 운영 DB를 보호하기 위해 만든 풀은, 그 DB에 쿼리를 날리는 **모든 DAG의 태스크들이 빠짐없이 해당 풀을 사용하도록 지정했을 때만** 완벽한 보호 효과를 발휘합니다.
- **슬롯을** **`0`****으로 설정하는 경우:**
  - 슬롯이 0개인 풀은 해당 풀에 할당된 모든 태스크의 실행을 무기한으로 막아둡니다(블로킹). 하지만 이를 역이용하여, **운영 DB 정기 점검(Maintenance window) 시간 동안 DB에 접근하는 모든 태스크들을 일시 정지시키는 용도**로 아주 유용하게 사용할 수 있습니다. (코드 수정이나 DAG Pause 없이 풀 슬롯만 `0`으로 바꾸면 관련된 모든 태스크가 알아서 대기 상태에 머무르다가, 점검이 끝난 후 다시 숫자를 올리면 즉시 재개됩니다.)

> **[원문 오류 교정: 존재하지 않는 풀(Pool)을 지정했을 때의 실제 동작]**
>
> 강의안의 첫 번째 Pitfall에서 "만약 풀이 존재하지 않으면 Airflow가 조용히 `default_pool`을 대신 사용한다"고 설명되어 있지만, **이것은 완전히 틀린 설명입니다.**
>
> - **실제 Airflow(2.x 및 3.0)의 동작:** 코드에 `@task(pool="non_existent_pool")`처럼 아직 생성하지 않은 풀 이름을 적고 DAG를 실행하면, `default_pool`로 넘어가는 것이 아니라 **해당 태스크가** **`scheduled`** **상태에서 영원히 멈춰버립니다(절대 실행되지 않음).**
> - 스케줄러 로그를 열어보면 `"Tasks using non-existent pool 'non_existent_pool' will not be scheduled"`라는 경고 메시지가 계속 찍히게 됩니다.
> - **왜 이렇게 설계되었을까요?** 만약 오타를 내거나 풀 생성을 깜빡했다고 해서 128슬롯짜리 `default_pool`로 태스크들을 그냥 통과시켜 버리면, 보호하려던 운영 DB가 즉시 뻗어버리는 대형 참사가 발생하기 때문입니다(Fail-safe 원칙).
> - 따라서 지금 실습을 진행하실 때도 **`docker compose exec airflow-apiserver airflow pools set limited_pool 2 "..."`** **(또는 UI)로 풀을 먼저 생성하지 않고 검증(****`v:verify`****)을 돌리면 태스크가 영원히 돌지 않으니 꼭 풀부터 생성**하셔야 합니다!

## 1. Pool Slots : Not All Tasks Are Equal

5개의 슬롯을 가진 풀(Pool)이 있다면, 보통 5개의 태스크가 동시에 실행될 수 있다고 생각하기 쉽습니다. 하지만 만약 그중 하나의 태스크가 다른 것들보다 훨씬 무겁다면 어떨까요? 예를 들어 혼자서 API로부터 10GB의 데이터를 받아오느라 네트워크 대역폭을 전부 포화(Saturate)시켜서, 동시에 실행되는 다른 데이터 수집 작업들을 무용지물로 만들거나 위험에 빠뜨린다면 말입니다.

`pool_slots`는 단일 태스크가 1개 이상의 슬롯을 소모하도록 설정하여, **실제 리소스 비용(무게)에 비례하는 만큼의 공간을 예약**할 수 있게 해줍니다.

## 2. `pool_slots` 파라미터 사용법 (pool_slots Parameter)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def pool_slots():

    @task(pool="limited_pool", pool_slots=2)
    def heavy_task():
        print("Heavy task, consuming 2 of the pool's slots")

    @task(pool="limited_pool", pool_slots=1)
    def light_task():
        print("Light task, consuming 1 slot")

    # 두 태스크가 동시에 시작되도록 병렬 배치
    [heavy_task(), light_task()]

pool_slots()
```

앞선 실습에서 만든 `limited_pool`의 전체 크기가 **2 슬롯**일 때의 동작:

- **`heavy_task`****는 2개의 슬롯을 소모합니다** → 혼자서 풀 전체(2자리)를 다 차지합니다.
- **`light_task`****는 1개의 슬롯을 소모합니다** → `heavy_task`가 실행 중이지 않을 때만 실행될 수 있습니다.

따라서 풀 자체는 이론적으로 2개의 태스크가 동시에 도는 것을 허용하지만, 실제로는 **`heavy_task`****와** **`light_task`****가 절대 동시에 실행되지 않습니다.** (둘 중 하나가 먼저 들어가면 남은 자리가 부족해서 다른 하나는 무조건 대기하게 됩니다.)

## 3. 왜 이것이 중요할까요? (Why This Matters)

`pool_slots` 설정이 없다면, 5슬롯짜리 풀은 각 태스크의 무거운 정도와 상관없이 무조건 5개의 태스크를 동시에 실행시킵니다. 하지만 `pool_slots`를 활용하면 "리소스 계획 관점에서 이 무거운 태스크 하나는 일반 태스크 3개분으로 계산해야 한다"라고 표현할 수 있으며, 남는 여유 공간(2슬롯)에만 가벼운 태스크들이 합류하여 안전하게 함께 실행되도록 조절할 수 있습니다.

## 4. 흔히 하는 실수 (Common Pitfalls)

- **`pool_slots`****는 반드시 풀의 전체 크기(Pool size) 이하여야 합니다 (****`pool_slots ≤ pool size`****):**
  - 만약 태스크에 `pool_slots=3`을 설정했는데 정작 해당 풀의 전체 슬롯이 2개뿐이라면, 그 태스크는 영원히 실행될 수 없습니다. Airflow는 해당 태스크를 무기한 대기(`scheduled` 또는 `queued`) 상태로 남겨둡니다.
- **`pool_slots`****의 기본값은** **`1`****입니다:**
  - 모든 태스크에 일일이 `pool_slots=1`을 적을 필요는 없습니다. 같은 풀을 쓰는 평균적인 태스크들보다 유독 더 무거운 태스크에만 이 값을 지정하면 됩니다.
- **워커의 실제 CPU나 메모리를 물리적으로 제한하지는 않습니다:**
  - `pool_slots`는 스케줄러가 계산하는 논리적인 자리 예약(Logical reservation)일 뿐입니다. 태스크가 실제로 사용하는 메모리나 CPU 양을 강제로 막아주지는 않습니다. 따라서 하드웨어를 강제 통제하는 도구(Enforcer - 이 역할은 앞서 배운 `KubernetesPodOperator`나 Docker가 담당)가 아니라, 스케줄링 힌트(Scheduling hint)로 사용해야 합니다.

> **[Airflow 3.0 변경 사항 및 실무 심화 팁]**
>
> **1. Airflow 3.0에서의 엄격한 타입 검증:**
>
> - `pool_slots`에는 반드시 `1` 이상의 정수(Integer)만 들어갈 수 있습니다. `0`이나 음수, 혹은 소수점(`0.5`)을 넣으면 DAG 파싱 단계(`dag-processor`)에서 즉시 `ValueError: pool_slots cannot be less than 1` 에러를 뱉으며 차단됩니다. (만약 0.5개 분량의 가벼운 태스크를 표현하고 싶다면, 반대로 전체 풀 사이즈를 2배로 늘리고 일반 태스크를 2슬롯, 가벼운 태스크를 1슬롯으로 잡아야 합니다.)
>
> **2. 실무 주의사항 — '기아 현상(Starvation)'과** **`priority_weight`****의 결합:**
>
> - **문제 상황:** 총 2슬롯짜리 풀에서 `heavy_task(pool_slots=2)` 1개와 `light_task(pool_slots=1)` 100개가 동시에 대기 중이라고 해봅시다. 만약 1슬롯짜리 `light_task`가 먼저 실행 중이고 나머지 1슬롯이 비었다면, `heavy_task`는 빈자리가 2개가 될 때까지 들어가지 못합니다. 이때 빈 1자리에 다른 `light_task`들이 계속 치고 들어오면 `heavy_task`는 순서가 계속 밀리는 기아 현상(Starvation)을 겪을 수 있습니다.
> - **Airflow 스케줄러의 해결 방식:** Airflow 스케줄러는 우선순위(`priority_weight`) 순서대로 큐를 정렬한 뒤, 1등인 `heavy_task`가 자리가 부족해 못 들어가면 그 자리가 날 때까지 뒤 순위 태스크들의 진입을 조절하거나 우선순위를 기반으로 슬롯을 배분합니다. 따라서 **`pool_slots`****가 큰 무거운 태스크일수록 앞서 배운** **`priority_weight`** **값도 함께 높여주는 것(****`priority_weight=10`** **등)이 실무에서의 정석 패턴**입니다.
>
> **3. Dynamic Task Mapping (****`.expand()`****)과 함께 쓸 때:**
>
> - Airflow의 동적 태스크 매핑 기능으로 태스크를 복제할 때 `@task(pool="limited_pool", pool_slots=2)`가 걸려 있다면, 복제된 **각각의 매핑된 태스크 인스턴스(Mapped TI) 하나하나가 모두 2슬롯씩** 소모하게 됩니다. 개수가 많을수록 풀을 순식간에 점유하므로 슬롯 계산에 주의해야 합니다.
