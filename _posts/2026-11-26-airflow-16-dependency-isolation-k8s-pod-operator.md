---
title: "Apache Airflow 핵심 정리 (16) — 의존성 격리 문제와 KubernetesPodOperator"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, kubernetes, kubernetes-pod-operator, docker, data-engineering]
description: "파이썬 패키지 충돌(의존성 격리 문제)을 해결하기 위해 태스크별 독립 컨테이너를 실행하는 KubernetesPodOperator를 정리한다."
---

하나의 Celery 워커에서 실행되는 모든 태스크는 동일한 파이썬 환경을 공유합니다. 만약 어떤 태스크는 `pandas==1.5`가 필요하고 다른 태스크는 `pandas==2.0`이 필요하다면, 이 둘은 한 환경에 공존할 수 없습니다. 한쪽을 업그레이드하면 다른 한쪽이 망가지게 됩니다.

`@task.virtualenv`는 단일 태스크만을 위한 새로운 가상환경(Virtual environment)을 생성하고, 지정한 패키지들을 정확히 설치한 뒤, 태스크 코드를 실행하고 나서 환경을 깔끔하게 지우는(Clean up) 방식으로 이 문제를 해결합니다.

## `@task.virtualenv` 사용법

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def virtualenv_task():

    @task.virtualenv(
        requirements=["httpx==0.27.0"],
        system_site_packages=False,)
    def compute():
        import httpx
        response = httpx.get("https://httpbin.org/status/200")
        print(f"Status: {response.status_code}")

    compute()

virtualenv_task()
```

Airflow는 태스크가 실행되는 시점(Execution time)에 가상환경을 생성하고, `httpx==0.27.0`을 설치한 뒤 `compute` 함수를 실행하고, 완료되면 가상환경을 삭제합니다.

> **[Airflow 3.0 변경 사항 및 코드 디테일 체크]**
>
> - **`system_site_packages=False`****와 Airflow 3.0의 변화:**
>   - 과거 Airflow 2.x에서는 워커의 기본 환경에 무거운 Airflow 코어 패키지와 수십 개의 의존성이 깔려 있어서 `system_site_packages=True`로 두면 버전 충돌이 자주 났습니다.
>   - **Airflow 3.0**에서는 워커가 가벼운 `airflow-task-sdk`만 사용하도록 분리되었기 때문에, 기본 환경 자체가 훨씬 깨끗해졌습니다. 하지만 완벽한 격리를 원한다면 예제처럼 `system_site_packages=False`를 명시하는 것이 가장 안전합니다.
> - **참고 (****`schedule="@daily"`****):** 앞서 말씀드렸듯 Airflow 3.0에서는 `@daily` 같은 레거시 프리셋 문자열 대신 크론 표현식(`schedule="0 0 * * *"`)이나 `timedelta`를 사용하는 것이 권장됩니다(호환성 레이어 설정에 따라 동작할 수는 있으나 3.0 표준에서는 지양합니다).

## 주요 파라미터 (Key Parameters)

| **파라미터 (Parameter)** | **역할 및 효과 (Effect)** |
| --- | --- |
| **`requirements`** | `pip`로 설치할 패키지 리스트 (예: `["httpx==0.27.0"]` 또는 `requirements.txt` 경로) |
| **`system_site_packages`** | 워커의 기본 파이썬 환경에 이미 설치된 패키지들을 그대로 물려받을지(상속할지) 여부 (`True` / `False`) |
| **`python_version`** | 가상환경에 사용할 특정 파이썬 버전 지정 (단, 해당 파이썬 버전 실행 파일이 워커 머신에 미리 설치되어 있어야 함) |
| **`venv_cache_path`** | 매번 새로 설치하지 않고 다음 실행에도 재사용할 수 있도록 가상환경을 캐싱(저장)해 둘 워커 내부의 디스크 경로 |

> **[Airflow 3.0 & 최신 실무 팁:** **`uv`****를 통한 속도 혁신]**
>
> - 기본 `@task.virtualenv`는 내부적으로 표준 `virtualenv`와 `pip`를 사용하지만, 워커 컨테이너에 `uv`가 설치되어 있다면 Airflow(최신 Standard Provider)가 이를 감지하거나 설정을 통해 **`uv`****로 가상환경 생성 및 패키지 설치를 수행**할 수 있습니다.
> - 특히 `venv_cache_path`와 `uv`의 글로벌 캐시가 결합되면, 매번 수십 초씩 걸리던 가상환경 생성 시간이 **1~2초 내외**로 단축됩니다.

## 언제 사용해야 할까요? (When to Use It)

- 특정 태스크가 다른 태스크들의 의존성 패키지와 충돌하는 라이브러리를 필요로 할 때
- 특정 태스크만 라이브러리 버전을 독립적으로 고정(Pinning)해야 할 때
- `CeleryExecutor`나 `LocalExecutor`를 사용 중이어서, 태스크마다 아예 별도의 컨테이너를 띄우는 `KubernetesPodOperator`나 `@task.docker`를 사용할 수 없는 환경일 때

## 흔히 하는 실수 (Common Pitfalls)

- **모든** **`import`****는 반드시 함수 내부에 작성해야 합니다:**
  - `@task.virtualenv`는 완전히 격리된 별도의 파이썬 서브프로세스에서 실행됩니다. DAG 파일 최상단(Top-level)에 적어둔 `import` 구문은 가상환경 내부로 전달되지도 않고, 애초에 `dag-processor` 컨테이너에는 `httpx`가 설치되어 있지 않아서 DAG 파싱 에러(`ModuleNotFoundError`)가 발생합니다. **반드시 데코레이터가 붙은 함수 안쪽에** **`import`****를 넣으세요.**
- **가상환경 생성에는 시간이 걸립니다:**
  - 실행할 때마다 환경을 만들고 패키지를 다운로드/설치하므로 지연 시간(Latency)이 추가됩니다. 패키지 목록이 자주 바뀌지 않는다면 **`venv_cache_path`**(예: `venv_cache_path="/tmp/venv_cache"`)를 지정해 가상환경을 캐싱해서 재사용하세요.
- **워커가 인터넷에 연결되어 있어야 합니다:**
  - 런타임에 `pip`를 통해 외부(PyPI)에서 패키지를 받아오므로 워커에 인터넷 연결이 필요합니다. 만약 폐쇄망(Private network)에서 워커를 운영한다면 사내 PyPI 미러 서버(`index_urls` 파라미터 활용)를 지정하거나, 아예 처음부터 가상환경을 이미지에 미리 만들어두고 쓰는 `@task.external_python`을 사용해야 합니다.

> **[추가 주의사항: 직렬화(Serialization)와 함수 인자 전달]**
>
> - `@task.virtualenv`는 외부 워커 프로세스와 가상환경 프로세스 간에 데이터를 주고받기 위해 `pickle`, `cloudpickle`, 또는 `dill`을 사용합니다.
> - 만약 `system_site_packages=False`로 설정한 상태에서 이전 태스크로부터 복잡한 객체(예: 커스텀 클래스나 `pandas.DataFrame`)를 인자로 주고받으려면, 가상환경 내부에도 직렬화 라이브러리(`cloudpickle` 또는 `dill`)가 함께 설치되어야 에러가 나지 않습니다. 가장 좋은 습관은 앞서 배운 것처럼 **태스크 간에는 문자열이나 경로 같은 기본 자료형(Primitive types)만 주고받는 것**입니다.

## KubernetesPodOperator: 격리 문제 (The Isolation Problem)

모든 Airflow 태스크가 똑같지는 않습니다.

어떤 태스크는 10초 만에 끝나는 간단한 SQL 쿼리를 실행합니다. 또 다른 태스크는 50GB짜리 Parquet 파일을 메모리에 올리고 머신러닝 모델을 학습시킵니다. 세 번째 태스크는 Python 3.11과 최신 버전의 Pydantic이 필요한 반면, 네 번째 태스크는 2년 전에 작성되어 구버전 Pydantic에 묶여 있습니다.

만약 이 모든 태스크가 동일한 Celery 워커의 동일한 파이썬 프로세스 환경에서 실행된다면 두 가지 고통을 겪게 됩니다:

- **리소스 경합 (Resource contention):** 50GB 데이터를 로드하는 작업이 모든 RAM을 독차지합니다. 욕심 많은 태스크 하나가 같은 머신에서 도는 다른 모든 태스크를 끌어내립니다(OOM 발생).
- **의존성 지옥 (Dependency hell):** 하나의 파이썬 환경에 같은 라이브러리의 두 가지 버전을 동시에 설치할 수 없습니다. 신규 태스크를 위해 Pydantic을 업그레이드하면 기존 태스크가 망가집니다.

둘 다 **격리(Isolation) 문제**입니다. 우리에게는 "이 태스크는 이 라이브러리들을 가지고, 저 하드웨어 사양 위에서, 독립적으로 실행해라"라고 명령할 방법이 필요합니다.

## 2. 격리를 위한 3가지 접근 방식 (Three Approaches to Isolation)

![image](/assets/img/posts/airflow-16-dependency-isolation-k8s-pod-operator/img-01.png)

| **접근 방식 (Approach)** | **작동 메커니즘 (Mechanism)** | **격리 수준 (Isolation level)** |
| --- | --- | --- |
| **`@task.virtualenv`** | 워커 내부에 태스크별 임시 가상환경 생성 | 파이썬 패키지 의존성만 격리 (하드웨어 공유) |
| **`DockerOperator`** | 별도의 Docker 컨테이너 내부에서 태스크 실행 | 완전한 컨테이너 환경 격리 |
| **`KubernetesPodOperator`** | 태스크마다 전용 Kubernetes Pod를 새로 띄워 실행 | **완전한 컨테이너 격리 + 하드웨어 리소스(CPU/RAM) 독립 할당** |

`KubernetesPodOperator`(줄여서 KPO)는 프로덕션(실무)급 선택지입니다. 설령 여러분의 Airflow 환경이 `CeleryExecutor` 위에서 돌아가고 있더라도, 개별 태스크가 자체적인 커스텀 이미지와 리소스 프로필(사양)을 가진 Kubernetes Pod를 띄워 작업을 수행할 수 있습니다. 각 Pod는 다른 모든 태스크로부터 완벽히 격리됩니다(서로 다른 파이썬 버전, 다른 라이브러리, 독립된 메모리 한도 보장).

> **핵심 요약:** `KubernetesExecutor`를 전체 기본 익스큐터로 쓰지 않더라도, 이 오퍼레이터를 쓰면 개별 태스크만 자체 Pod를 띄워 실행할 수 있습니다. 전체 DAG의 90%는 Celery에서 잘 돌아가지만, 특정 몇 개의 무거운 태스크만 완벽한 격리가 필요할 때 매우 유용합니다.

> **[Airflow 3.0 변경 사항 및 아키텍처 비교]**
>
> - **`@task.kubernetes`** **데코레이터 지원:** 전통적인 `KubernetesPodOperator` 클래스 방식 외에도, TaskFlow API 스타일인 **`@task.kubernetes(image="...", ...)`** 데코레이터를 사용하면 일반 파이썬 함수를 작성하듯 코드를 짜면 Airflow가 알아서 그 함수를 K8s Pod 안으로 밀어 넣어 실행해 줍니다.
> - **`KubernetesPodOperator`** **vs Airflow 3.0** **`Hybrid Execution`****:**
>   - 강의안에서는 "Celery 환경에서 특정 태스크만 K8s에서 돌리려면 `KubernetesPodOperator`를 쓰라"고 설명합니다.
>   - 하지만 앞서 배운 **Airflow 3.0의 멀티 익스큐터(Hybrid Execution)** 기능을 쓰면, 일반 `@task(executor="KubernetesExecutor")`로 지정하는 방법도 있습니다.
>   - **차이점:** `KubernetesExecutor`로 태스크를 보내면 그 Pod 안에도 Airflow 환경(Task SDK)이 깔려 있어야 하지만, **`KubernetesPodOperator`****는 Airflow가 전혀 안 깔린 순수한 이미지(예:** **`python:3.11-slim`****, 심지어 Rust나 Go, R 이미지)도 그대로 실행할 수 있다**는 강력한 장점이 있습니다.

## 3. 작동 원리 (How It Works)

```txt
Airflow scheduler
  └─ 태스크 실행 준비 완료 (task ready)
       └─ (워커에서) KubernetesPodOperator가 Kubernetes API로 요청 전송
            └─ Kubernetes가 새로운 Pod 생성
                 └─ Pod가 Docker 이미지를 다운로드 (Pull)
                      └─ Pod가 지정된 명령어(Command) 실행
                           └─ Pod가 결과 보고 → Airflow가 태스크 성공/실패 마킹
                                └─ Pod 종료 및 삭제 (또는 디버깅을 위해 보존)
```

Pod의 생성부터 삭제까지 전체 생명주기(Lifecycle)는 전적으로 Airflow가 관리합니다. 여러분의 DAG 코드는 그저 사용할 이미지, 실행할 명령어, 필요한 리소스 사양만 선언하면 됩니다.

> **[Airflow 3.0 & 실무 핵심:** **`deferrable=True`** **(비동기 실행) 필수 활용]**
>
> - **기본 동작의 함정:** 위 다이어그램에서 `KubernetesPodOperator`를 실행하는 주체는 결국 **Celery 워커**입니다. 만약 K8s Pod 안에서 모델 학습이 2시간 동안 돌아간다면, Celery 워커 슬롯 하나도 2시간 내내 `get_logs=True`로 그 Pod가 끝날 때까지 멍하니 기다리며 자리를 차지합니다.
> - **해결책 (****`deferrable=True`****):** 파라미터에 `deferrable=True`를 추가하면, Pod를 띄운 직후 Celery 워커는 즉시 손을 떼고 다른 일을 하러 갑니다. 이후 Pod가 끝났는지 감시하는 역할은 가벼운 **`airflow-triggerer`** 컨테이너가 넘겨받습니다. 실무에서 KPO를 쓸 때는 `deferrable=True`를 켜는 것이 표준입니다.

## 4. 오퍼레이터 사용법 및 주요 파라미터 (The Operator)

```py
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator
from airflow.sdk import dag
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def ml_pipeline():

    KubernetesPodOperator(
        task_id="run_in_pod",
        name="airflow-k8s-task",
        namespace="default",
        image="python:3.11-slim",
        cmds=["python", "-c"],
        arguments=["print('Hello from Kubernetes pod!')"],
        get_logs=True,
        is_delete_operator_pod=True,
        kubernetes_conn_id="kubernetes_default",
    )

ml_pipeline()
```

### 주요 파라미터 설명

| **파라미터 (Parameter)** | **역할 및 효과 (Effect)** |
| --- | --- |
| **`image`** | Pod가 실행할 Docker 이미지 — 공개(Docker Hub) 또는 사내 프라이빗 이미지 모두 가능 |
| **`cmds`** **/** **`arguments`** | 컨테이너에 전달할 진입점(`ENTRYPOINT`)과 인자(`CMD`) |
| **`get_logs=True`** | K8s Pod 내부의 표준 출력 로그를 가져와 Airflow UI의 태스크 로그 화면에 스트리밍함 |
| **`is_delete_operator_pod=True`** | 실행 완료 후 Pod를 즉시 삭제함 (디버깅을 위해 Pod를 남겨두려면 `False`로 설정) |
| **`namespace`** | Pod를 생성할 Kubernetes 네임스페이스 이름 |
| **`kubernetes_conn_id`** | 대상 K8s 클러스터의 인증 정보를 담고 있는 Airflow Connection ID |

### 리소스 집약적인 태스크를 위한 CPU/메모리 선언 예시 (원문 코드)

```py
KubernetesPodOperator(
    task_id="train_model",
    name="ml-training-pod",
    image="my-org/ml-trainer:latest",
    cmds=["python", "/app/train.py"],
    container_resources={
        "request_memory": "8Gi",
        "request_cpu": "2",
        "limit_memory": "16Gi",
    },
    kubernetes_conn_id="kubernetes_default",
)
```

> **[최신 Provider & Airflow 3.0 문법 교정]**
>
> 강의안의 위 코드는 두 가지 최신 스펙 변경 사항을 놓치고 있습니다. 실무에서 그대로 복붙하면 에러가 날 수 있으니 아래 내용을 꼭 참고하세요!
>
> **1.** **`container_resources`** **작성 방식 주의 (****`V1ResourceRequirements`** **객체 사용):**
>
> 과거에는 딕셔너리로 리소스를 넘기기도 했으나, 최신 `cncf.kubernetes` 프로바이더에서는 공식 Kubernetes Python 클라이언트의 **`k8s.V1ResourceRequirements`** 객체를 사용하는 것이 정석입니다. (딕셔너리로 넘길 때도 키 구조가 `{"requests": {"memory": "8Gi", "cpu": "2"}, "limits": {"memory": "16Gi"}}` 형태여야 합니다.)
>
> ```py
> from kubernetes.client import models as k8s
>
> container_resources=k8s.V1ResourceRequirements(
>     requests={"memory": "8Gi", "cpu": "2"},
>     limits={"memory": "16Gi", "cpu": "4"},
> )
> ```
>
> **2.** **`is_delete_operator_pod`** **→** **`on_finish_action`****으로 변경됨:**
>
> `is_delete_operator_pod=True/False` 파라미터는 Deprecated(지원 중단 예정)되었고, 최신 버전에서는 **`on_finish_action`** 파라미터를 사용합니다.
>
> - `"delete_pod"`: 무조건 삭제 (구 `True`)
> - `"keep_pod"`: 무조건 보존 (구 `False`)
> - **`"delete_succeeded_pod"`** **(실무 추천):** 성공하면 깔끔하게 지우고, **실패했을 때만 디버깅을 위해 Pod를 남겨두는 옵션**입니다.

## 5. 장단점 (Trade-offs)

### 장점 (Pros)

- **완벽한 파이썬 의존성 격리:** 각 Pod가 자신만의 고유한 Docker 이미지와 독립된 환경을 가집니다.
- **리소스 격리:** 각 Pod의 메모리와 CPU 한도가 K8s 수준에서 보장되므로, 특정 작업이 다른 작업의 리소스를 빼앗아 죽이는(Starve) 현상이 없습니다.
- **`CeleryExecutor`****와 공존 가능:** 전체 Airflow의 Executor를 통째로 바꿀 필요 없이 필요한 태스크에만 부분 적용할 수 있습니다.
- **언어 및 이미지 자유도:** 각 태스크마다 완전히 다른 Docker 이미지(파이썬 버전뿐만 아니라 Java, Spark, R 등)를 사용할 수 있습니다.

### 단점 (Cons)

- **콜드 스타트 (Cold start 지연 시간):** 내 코드가 실행되기 전에 K8s가 노드를 할당하고 Docker 이미지를 다운로드(Pull)하여 컨테이너를 초기화하는 시간이 걸립니다. 새로운 이미지를 처음 실행할 때는 30~60초 이상의 대기 시간이 발생할 수 있습니다.
- **운영 오버헤드 (Operational overhead):** 실행 중인 Kubernetes 클러스터가 따로 있어야 하고, 클러스터 접근 권한 설정 및 Airflow 내에 `apache-airflow-providers-cncf-kubernetes` 패키지 설치가 필요합니다.

> **[실무 팁: KPO에서 XCom으로 데이터 반환하는 법 (****`do_xcom_push=True`****)]**
>
> - 일반 `@task`는 파이썬에서 `return`만 하면 알아서 XCom에 저장되지만, `KubernetesPodOperator`는 완전히 남남인 외부 컨테이너에서 돌기 때문에 그냥 `return`할 수 없습니다.
> - KPO에서 다음 태스크로 결과값(예: 학습된 모델의 S3 경로, 정확도 점수)을 넘기려면, 파라미터에 `do_xcom_push=True`를 켜고, 컨테이너 내부 코드가 종료되기 직전에 **`/airflow/xcom/return.json`** **경로에 JSON 형태로 파일을 쓰도록 작성**해야 합니다. 그러면 Airflow가 사이드카(Sidecar) 컨테이너를 붙여 그 파일을 읽어와 자동으로 XCom에 등록해 줍니다.
