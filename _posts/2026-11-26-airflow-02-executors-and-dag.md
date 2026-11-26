---
title: "Apache Airflow 핵심 정리 (2) — Executors와 DAG의 구조"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, executor, dag, data-engineering]
description: "LocalExecutor, CeleryExecutor, KubernetesExecutor 등 실행기 비교와 DAG의 기본 구조 및 정의 방법을 정리한다."
---

![image](/assets/img/posts/airflow-02-executors-and-dag/img-01.png)

Executor는 태스크가 **어디서, 어떻게** 실행되는지를 결정합니다. Airflow를 배포할 때 가장 중요한 인프라 결정 중 하나가 어떤 Executor를 쓸지 고르는 일입니다. Executor마다 확장성, 격리 수준, 운영 복잡도가 다릅니다.

## LocalExecutor

기본 Executor입니다. 스케줄러와 같은 머신에서 태스크를 서브프로세스로 실행합니다.

![image](/assets/img/posts/airflow-02-executors-and-dag/img-02.png)

```txt
스케줄러 머신
├── 스케줄러 프로세스
├── 워커 서브프로세스 (태스크 A)
├── 워커 서브프로세스 (태스크 B)
└── 워커 서브프로세스 (태스크 C)
```

**장점:** 설정이 간단하고 추가 인프라가 필요 없습니다. 개발 환경이나 규모가 작은 배포에 적합합니다.

**단점:** 머신 한 대의 자원에 묶입니다. 태스크 격리가 없어서 모든 태스크가 같은 파이썬 환경을 공유합니다.

**언제 쓰나:** 로컬 개발, 소규모 팀, 부하가 크지 않은 파이프라인에 적합합니다. 이 코스에서는 3단계 전까지 모든 실습에 LocalExecutor를 씁니다.

> **버전 업데이트 (Airflow 3.x)**
>
> Airflow 2.x에서는 `SequentialExecutor`가 기본값이었고 LocalExecutor는 직접 지정해야 했습니다. 3.x에서는 SequentialExecutor가 아예 제거되었고 `[core] executor`의 기본값이 `LocalExecutor`가 되었습니다. 그래서 본문의 "기본 Executor"라는 설명이 3.x 기준으로 맞습니다.

## CeleryExecutor

![image](/assets/img/posts/airflow-02-executors-and-dag/img-03.png)

분산 태스크 큐를 씁니다. 워커가 별도 머신에서 별도 프로세스로 돌고, 메시지 브로커(Redis 또는 RabbitMQ)로 연결됩니다.

**장점:** 수평 확장이 됩니다. 처리할 태스크가 늘면 워커 머신을 더 붙이면 됩니다. 워커가 스케줄러와 분리되어 있습니다.

**단점:** 관리할 구성 요소가 늘어납니다(브로커, 워커). 한 워커 위의 태스크들은 같은 파이썬 환경을 공유하므로 서로 간섭하는 문제(noisy neighbor)가 생깁니다.

**큐 라우팅:** 하드웨어 사양이 다른 워커 그룹을 여러 개 두고, 특정 태스크를 원하는 그룹으로 보낼 수 있습니다.

```py
@task(queue="high_memory")   # 메모리가 큰 워커로
def load_large_parquet(): ...

@task(queue="gpu")           # GPU 워커로
def train_model(): ...
```

**언제 쓰나:** 태스크 양이 중간 이상인 프로덕션 환경입니다. 이 코스 3단계에서 Docker Compose로 CeleryExecutor로 전환합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> CeleryExecutor는 더 이상 Airflow 코어에 들어 있지 않습니다. `apache-airflow-providers-celery` provider 패키지로 빠졌고, 실제 import 경로도 `airflow.providers.celery.executors.celery_executor.CeleryExecutor`입니다. `[core] executor = CeleryExecutor`라고 이름만 적어도 동작하지만, provider를 설치해 두어야 합니다.
>
> Celery 워커도 메타데이터 DB에 직접 붙지 않고 API 서버의 Task Execution API로 통신합니다. 워커 머신에 DB 접속 정보를 뿌릴 필요가 없어진 대신, 워커에서 API 서버로 가는 HTTP 경로가 열려 있어야 합니다(`[core] execution_api_server_url`).
>
> 큐 라우팅용 `@task(queue=...)` 문법은 그대로입니다.

## KubernetesExecutor

![image](/assets/img/posts/airflow-02-executors-and-dag/img-04.png)

태스크마다 쿠버네티스 파드를 새로 만듭니다. 파드가 태스크를 실행하고, 결과를 기록하고, 종료됩니다.

```txt
스케줄러 → Kubernetes API → 파드 (태스크 A) → 종료
                          → 파드 (태스크 B) → 종료
                          → 파드 (태스크 C) → 종료
```

**장점:** 자원 격리가 가장 확실합니다. 태스크마다 자기 파드를 갖고, 도커 이미지와 자원 사양도 따로 지정할 수 있습니다. 서로 간섭하는 문제가 없습니다.

**단점:** 콜드 스타트 비용이 있습니다. 파드를 띄우는 데 수 초가 걸립니다. 운영하려면 쿠버네티스를 다룰 줄 알아야 합니다.

**언제 쓰나:** 규모가 큰 프로덕션, 쿠버네티스 인프라를 이미 갖춘 팀, 태스크마다 요구 자원이 제각각인 워크로드에 적합합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> KubernetesExecutor도 코어에서 빠져 `apache-airflow-providers-cncf-kubernetes` provider로 옮겨 갔습니다(`airflow.providers.cncf.kubernetes.executors.kubernetes_executor.KubernetesExecutor`). 이 코스의 `pyproject.toml`에는 이미 들어 있습니다.
>
> 태스크 파드는 메타데이터 DB가 아니라 API 서버에 접속합니다. 그래서 DB 자격 증명을 파드에 넣을 필요가 없어졌고, 대신 파드에서 API 서버로 가는 네트워크 경로와 토큰 설정이 필요합니다. 클러스터 외부에서 돌리는 경우 이 경로가 뚫려 있는지 먼저 확인해야 합니다.

> **버전 업데이트 (Airflow 3.x) — 본문에 없는 내용**
>
> **1. Executor를 여러 개 동시에 쓸 수 있습니다.**
>
> `[core] executor`에 콤마로 여러 개를 적으면 됩니다. 맨 앞이 기본값입니다.
>
> ```txt
> [core]
> executor = LocalExecutor,CeleryExecutor
> ```
>
> `별칭:모듈경로` 형식으로 이름을 붙일 수도 있습니다(예: `MyCelery:airflow.providers.celery.executors.celery_executor.CeleryExecutor`). 2.x에 있던 `CeleryKubernetesExecutor`, `LocalKubernetesExecutor` 같은 조합 전용 클래스는 이 방식으로 대체되어 사라졌습니다.
>
> 다만 설치된 3.3.2의 Task SDK에서는 태스크 단위로 Executor를 고르는 `executor=` 파라미터가 아직 `NOT YET SUPPORTED`로 표시되어 있습니다. 지금은 Executor 선택이 설정 수준에서만 동작한다고 보면 됩니다.
>
> **2. EdgeExecutor가 추가되었습니다.**
>
> `apache-airflow-providers-edge3` provider로 제공되며, 워커가 브로커 없이 HTTP로 API 서버에 붙습니다. 방화벽 너머나 다른 네트워크, 온프레미스 장비처럼 브로커를 두기 어려운 곳에서 태스크를 돌릴 때 씁니다. 이 코스에는 설치되어 있지 않습니다.
>
> **3. Airflow 3.3부터는 팀(team) 단위로 Executor를 나눠 설정할 수 있습니다.** 한 Airflow 인스턴스를 여러 팀이 공유할 때 팀마다 다른 워커 풀을 쓰게 하는 구성입니다.

## Executor 고르기

| Executor | 확장 범위 | 격리 | 복잡도 |
| --- | --- | --- | --- |
| LocalExecutor | 머신 한 대 | 없음 | 낮음 |
| CeleryExecutor | 여러 머신 | 워커 단위로 환경 공유 | 중간 |
| KubernetesExecutor | 쿠버네티스 클러스터 | 태스크마다 파드 | 높음 |

> **버전 업데이트 (Airflow 3.x)**
>
> 표에 EdgeExecutor를 한 줄 더 넣는다면 이렇게 됩니다.
>
> | Executor | 확장 범위 | 격리 | 복잡도 |
> | --- | --- | --- | --- |
> | EdgeExecutor | 네트워크가 분리된 원격 머신 | 워커 단위로 환경 공유 | 중간 |

---

# Your Fist DAG

## DAG란 무엇인가

![image](/assets/img/posts/airflow-02-executors-and-dag/img-05.png)

Apache Airflow는 워크플로를 방향성 비순환 그래프(Directed Acyclic Graph, DAG)로 표현합니다. DAG는 파이프라인의 지도이고, 두 가지로 이루어집니다.

- **태스크 (노드)** — 작업의 최소 단위입니다. 쿼리 실행, 데이터 복사, API 호출 같은 것들입니다.
- **의존성 (엣지)** — 실행 순서를 정하는 관계입니다.

Airflow는 의존성 순서대로 태스크를 실행하고, 재시도를 알아서 관리하고, 모든 실행을 기록으로 남깁니다.

## DAG 정의하기

Airflow 3에서는 파이썬 함수에 `@dag` 데코레이터를 붙여 DAG를 정의합니다.

```py
from datetime import datetime
from airflow.sdk import dag, task

@dag(
    schedule="@daily",
    start_date=datetime(2024, 1, 1),
    catchup=False,
)
def my_pipeline():
    ...

my_pipeline()   # DAG를 등록하는 줄 — 빠뜨리지 마세요
```

> **버전 업데이트 (Airflow 3.x)**
>
> import 경로가 바뀌었습니다. 2.x에서 쓰던 `from airflow.decorators import dag, task`와 `from airflow import DAG`는 이제 `from airflow.sdk import dag, task, DAG`로 바뀌었습니다. 본문 예제는 이미 3.x 경로를 쓰고 있어서 그대로 두면 됩니다. 옛 경로도 당분간 동작하지만 deprecated 상태이며, 워커에서 돌아가는 태스크 코드는 Task SDK 쪽 경로를 쓰는 것이 맞습니다.

**주요 파라미터**

- `schedule` — 언제 실행할지 정합니다. cron 표현식(`"0 6 * * *"`)이나 프리셋(`"@daily"`, `"@hourly"`)을 받습니다. 수동으로만 트리거할 DAG는 `None`을 씁니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 두 가지가 달라졌습니다.
>
> 첫째, cron 문자열의 해석 방식이 바뀌었습니다. `[scheduler] create_cron_data_intervals`의 기본값이 `False`가 되면서, cron 문자열은 이제 `CronTriggerTimetable`로 해석됩니다. 예약된 시각이 곧 `logical_date`이고, cron 명령 자체의 동작에 가깝습니다. 2.x의 기본값이던 `CronDataIntervalTimetable`은 `logical_date`가 데이터 구간의 시작 시각이고 실제 실행은 구간이 끝나는 시점에 일어났습니다. "어제 날짜로 돌아가는" 그 동작이 3.x 기본값에서는 사라집니다. `timedelta`를 넘길 때도 마찬가지로 `DeltaTriggerTimetable`이 기본입니다. 옛 동작이 필요하면 설정값을 `True`로 되돌리거나 타임테이블을 직접 지정하면 됩니다.
>
> 둘째, `schedule`이 받는 값의 종류가 늘었습니다. cron과 프리셋 외에 `timedelta`, 타임테이블 객체, 그리고 Asset(데이터셋)을 직접 넘길 수 있습니다. `schedule=[my_asset]`처럼 쓰면 해당 Asset이 갱신될 때 DAG가 돕니다. `AssetOrTimeSchedule`로 시간 기반 스케줄과 Asset 조건을 함께 걸 수도 있습니다.

- `start_date` — Airflow가 실행을 예약하기 시작하는 가장 이른 날짜입니다.

> **버전 업데이트 (Airflow 3.x)**
>
> "반드시 과거의 고정된 날짜여야 한다"는 조건이 없어졌습니다. 3.x에서 `start_date`의 기본값은 `None`이고, 생략할 수 있습니다. 생략하면 DAG가 등록된 시점 이후의 스케줄부터 실행됩니다.
>
> `start_date`가 꼭 필요한 경우는 `catchup=True`일 때입니다. 이때 값이 없으면 `ValueError: start_date is required when catchup=True`로 막힙니다.
>
> 값을 넣을 때 "고정된 날짜"여야 한다는 원칙 자체는 그대로입니다. `datetime.now()`처럼 파싱할 때마다 달라지는 값을 넣으면 안 됩니다.

- `catchup` — `True`면 `start_date` 이후 놓친 구간을 모두 채워서 실행합니다. 백필이 필요한 경우가 아니라면 `False`로 둡니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 기본값이 뒤집혔습니다. 2.x에서는 `catchup`의 기본값이 `True`라서 명시적으로 꺼 줘야 했지만, 3.x에서는 `[scheduler] catchup_by_default`의 기본값이 `False`입니다. 이제 `catchup=False`를 적지 않아도 백필이 일어나지 않습니다.
>
> 그래도 예제처럼 명시해 두는 쪽을 권합니다. 설정값은 환경마다 바뀔 수 있고, DAG 파일만 보고 의도를 알 수 있는 편이 낫습니다.

## DAG 등록하기

맨 아래의 `my_pipeline()` 호출이 DAG를 Airflow에 등록합니다. 이 줄이 없으면 파일을 파싱해도 아무것도 찾지 못합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 3.x에서도 `@dag` 데코레이터를 쓸 때는 함수를 호출해야 등록됩니다. 다만 파싱하는 주체는 스케줄러가 아니라 DAG Processor입니다.
>
> 참고로 `with DAG(...) as dag:` 형태로 작성하면 `auto_register=True`(기본값)가 적용되어 호출 없이도 등록됩니다. 데코레이터 방식에만 호출이 필요합니다.

## 흔한 함정

- **`my_pipeline()`** **호출을 빠뜨리는 경우** — DAG가 파이썬 함수로만 존재하고 등록되지 않습니다. Airflow 쪽에서는 보이지 않습니다.
- **`start_date`****가 미래인 경우** — 그 날짜가 될 때까지 아무 실행도 예약되지 않습니다.
