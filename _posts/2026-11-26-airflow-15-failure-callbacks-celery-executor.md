---
title: "Apache Airflow 핵심 정리 (15) — 실패 콜백(Failure Callbacks)과 CeleryExecutor 분산 실행"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, callbacks, celery-executor, distributed-system, data-engineering]
description: "태스크·DAG 실패 알림을 위한 on_failure_callback과 메시지 브로커 기반의 CeleryExecutor 분산 아키텍처를 정리한다."
---

### Beyond Retries (재시도를 넘어서)

재시도(Retries)는 일시적인 장애를 해결해 줍니다. 하지만 태스크가 모든 재시도 횟수를 소진하고 최종적으로 실패했을 때는, 엔지니어가 그 사실을 즉시 알아야 합니다. 실패 콜백(Failure callback)을 사용하면 태스크가 실행을 포기하는 바로 그 순간에 알림(Alert)을 트리거하거나, 감사 기록(Audit records)을 남기거나, 정리(Cleanup) 로직을 실행할 수 있습니다.

## `on_failure_callback` 사용하기

`on_failure_callback` 파라미터에 실행할 파이썬 함수를 전달하세요. 태스크가 최종 실패할 때 Airflow가 해당 함수를 자동으로 호출합니다.

```py
import os
from pathlib import Path
from airflow.sdk import dag, task
from datetime import datetime

# 콜백 함수 정의: 반드시 context(실행 컨텍스트 딕셔너리)를 인자로 받아야 함
def notify_failure(context):
    task_id = context["task_instance"].task_id
    exception = context["exception"]
    Path(os.environ["AIRFLOW_HOME"]).joinpath("failure.log").write_text(
        f"Task {task_id} failed: {exception}"
    )

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def failure_callback():

    @task(on_failure_callback=notify_failure)
    def fail_task():
        raise RuntimeError("Simulated failure")

    fail_task()

failure_callback()
```

> **[Airflow 3.0 기능 변경점 및 최신 실무 트렌드]**
>
> 1. **콜백 함수 여러 개를 리스트(List)로 전달 가능:**
>    - 과거에는 `on_failure_callback=notify_failure`처럼 함수 하나만 전달할 수 있어서, 슬랙 알림과 로그 기록을 동시에 하려면 래퍼(Wrapper) 함수를 따로 만들어야 했습니다.
>    - 최신 Airflow(2.6 도입 ~ 3.0 표준화)에서는 `on_failure_callback=[send_slack, write_audit_log]`처럼 **리스트 형태**로 여러 개의 콜백 함수를 한 번에 등록할 수 있습니다.
> 2. **직접 함수를 짜는 대신** **`Notifier`****(알림 객체) 사용 권장:**
>    - 강의안에서는 원리를 설명하기 위해 `def notify_failure(context):` 함수를 직접 작성했지만, 실무에서 Slack, 이메일, Discord, PagerDuty 등으로 알림을 보낼 때는 프로바이더가 제공하는 `Notifier` (`BaseNotifier` 기반 클래스)를 사용하는 것이 표준입니다.
>    - 예를 들어 {% raw %}`on_failure_callback=SlackWebhookNotifier(slack_webhook_conn_id="...", text="실패: {{ ti.task_id }}")`{% endraw %}처럼 선언하면 `context`를 직접 파싱할 필요 없이 Jinja 템플릿({% raw %}`{{ ti.task_id }}`{% endraw %})을 그대로 쓸 수 있습니다.
> 3. **Task SDK 아키텍처와 DB 직접 접근 금지 (Airflow 3.0 핵심):**
>    - Airflow 2.x에서는 콜백 함수 안에서 `from airflow.utils.session import create_session`을 불러와 Airflow 메타데이터 DB에 직접 쿼리를 날리는 코드가 종종 쓰였습니다.
>    - 하지만 **Airflow 3.0**에서는 워커가 DB에 직접 접근하는 것이 차단되었으므로, 콜백 함수 내부에서는 반드시 전달받은 `context` 객체의 정보나 외부 API/파일 시스템만 활용해야 합니다.

## The Context Dictionary (컨텍스트 딕셔너리)

콜백 함수에 인자로 전달되는 `context` 딕셔너리에는 다음과 같은 주요 객체들이 들어 있습니다:

| **키 (Key)** | **값 및 설명 (Value)** |
| --- | --- |
| **`task_instance`** (또는 `ti`) | `TaskInstance` 객체. `.task_id`, `.dag_id`, `.try_number`, `.log_url` 등의 속성을 가짐 |
| **`exception`** | 태스크 실패를 유발한 실제 파이썬 예외(Exception) 객체 |
| **`dag_run`** | 현재 실행 중인 `DagRun` 객체 (`.run_id`, `.conf` 등 포함) |
| **`dag`** | 현재 `DAG` 객체 |

*(참고: Airflow 3.0에서는 과거 버전의* *`execution_date`* *키가 제거되었으므로, 실행 시점 정보가 필요하다면* *`context["logical_date"]`**를 사용해야 합니다.)*

## DAG-Level Callback (DAG 수준의 콜백 설정)

`@dag` 데코레이터에 `on_failure_callback`을 설정하면 전체 DAG 수준에서 실패를 감지할 수 있습니다.

```py
@dag(
    schedule="@daily",
    start_date=datetime(2024, 1, 1),
    catchup=False,
    on_failure_callback=notify_failure,)
def my_dag():
    ...
```

> **[실무 핵심 주의사항:** **`@dag(on_failure_callback=...)`** **vs** **`default_args`****의 결정적 차이]**
>
> 강의안의 설명("모든 태스크에 적용하려면 `@dag`에 설정하라")에는 실무적으로 매우 중요한 함정이 하나 숨어 있습니다! 두 방식은 동작 시점과 실행 주체가 완전히 다릅니다.
>
> 1. **`default_args={"on_failure_callback": notify_failure}`****를 사용한 경우 (태스크마다 실행):**
>    - DAG 안의 **개별 태스크가 실패할 때마다** 워커(Worker)에서 즉시 콜백이 실행됩니다. 태스크 3개가 실패하면 알림도 3번 울립니다. (이 경우 `context["exception"]`에 에러 원인이 정상적으로 들어 있습니다.)
> 2. **`@dag(on_failure_callback=notify_failure)`****를 사용한 경우 (DAG 전체가 끝날 때 1번만 실행):**
>    - 개별 태스크가 실패할 때가 아니라, **전체 DAG Run 자체가 최종적으로** **`failed`** **판정을 받는 순간 단 1번**만 실행됩니다.
>    - 또한 이 DAG 레벨 콜백은 워커가 아니라 DAG Processor(또는 Standalone DagFileProcessor)에서 실행되며, 특정 태스크에 종속된 실행이 아니기 때문에 `context` 안에 `"exception"` 키가 없거나 `None`일 수 있습니다! 만약 위 예제처럼 `context["exception"]`을 무조건 조회하는 함수를 `@dag(on_failure_callback=...)`에 그대로 넣으면 `KeyError`가 발생할 수 있으므로 항상 `context.get("exception")`으로 안전하게 가져와야 합니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **콜백 함수 자체에서 예외(Exception)가 발생하는 경우:** 작성한 콜백 함수 내부에서 에러가 발생해 죽더라도(Crash), Airflow는 로그에 콜백 에러만 남기고 원래 태스크의 상태는 그대로 `failed`로 유지합니다(콜백 에러 때문에 태스크가 재시도되지는 않습니다). 하지만 알림이 누락되는 것을 막기 위해 콜백 코드 내부는 항상 `try / except` 블록으로 감싸 안전하게 방어하세요.
- **태스크 콜백은 워커(Worker) 프로세스에서 실행됩니다:** 태스크에 설정된 콜백 함수는 해당 태스크를 실행했던 바로 그 워커 슬롯 안에서 이어서 실행됩니다. 따라서 콜백 안에서 대용량 파일을 쓰거나 응답이 느린 외부 API를 동기식으로 호출하면, 그 시간 동안 워커 슬롯이 계속 점유(블로킹)됩니다. 콜백 로직은 최대한 가볍고 빠르게 작성하고, 외부 API 호출 시에는 반드시 짧은 `timeout`을 설정하세요.
- **재시도(Retry) 시점의 처리를 위해** **`on_failure_callback`****을 쓰지 마세요:** `on_failure_callback`은 설정된 모든 재시도(`retries`)를 다 소진하고 **최종적으로 실패했을 때 딱 한 번**만 호출됩니다. 매번 재시도가 발생할 때마다(예: 1차 실패 후 재시도 대기 들어갈 때) 실행하고 싶은 로직이 있다면 `on_retry_callback`을 사용하세요.

### 한눈에 보는 Airflow 5대 상태 콜백 정리

실무에서는 실패뿐만 아니라 상황에 따라 아래 5가지 콜백을 조합해서 사용합니다:

- **`on_failure_callback`**: 모든 재시도 소진 후 **최종 실패(****`failed`****)** 시 호출
- **`on_retry_callback`**: 태스크가 실패하여 **재시도 대기(****`up_for_retry`****)** 상태로 들어갈 때마다 호출
- **`on_success_callback`**: 태스크(또는 DAG)가 성공(`success`)했을 때 호출
- **`on_skipped_callback`**: 태스크가 분기나 쇼트 서킷 등에 의해 **건너뜀(****`skipped`****)** 처리될 때 호출
- **`on_execute_callback`**: 태스크가 막 실행을 시작(`running`)하기 직전에 호출

## CeleryExecutor, 분산 태스크 실행 (Distributed Task Execution)

### 왜 Standalone에서 전환해야 할까요? (Why Switch from Standalone)

처음 `.start.sh`를 실행하면 스크립트가 `airflow standalone`을 실행하여 단일 머신에서 `LocalExecutor`로 모든 컴포넌트를 구동합니다. 이 방식은 개발 환경이나 소규모 워크플로우에는 적합하지만 명확한 한계(Hard ceiling)가 있습니다. 단일 머신에 추가할 수 있는 CPU와 RAM 용량에는 물리적 한계가 있기 때문입니다.

`CeleryExecutor`는 태스크를 실행하는 워커(Worker)를 스케줄러 머신으로부터 분리하여 이 한계를 깨뜨립니다. 워커들은 수평 확장이 가능한(Horizontally scalable) 그룹이 됩니다. Celery 워커 프로세스를 실행하는 새 머신을 추가하기만 하면, Airflow는 즉시 해당 머신으로 태스크를 보내기 시작합니다.

> **[Airflow 3.0 변경 사항 체크]**
>
> - **`airflow standalone`** **내부 구성의 변화:** Airflow 2.x에서는 standalone 실행 시 기본적으로 `SequentialExecutor`(SQLite 사용 시)나 `LocalExecutor`와 함께 `webserver`, `scheduler`, `triggerer`만 띄웠습니다. **Airflow 3.0**에서는 standalone 실행 시 **`api-server`**, **`dag-processor`**, **`scheduler`**, `triggerer`가 모두 독립된 프로세스로 구동됩니다.

향후 `CeleryExecutor`(혹은 그 이상의 분산 환경)로 전환할 것을 전제로 `LocalExecutor`에서 개발을 시작한다면, 핵심 원칙은 단 하나입니다. "워커(Worker)를 언제든 버리고 새로 띄울 수 있는 상태 없는(Stateless) 존재로 취급하는 것"입니다.

나중에 `airflow.cfg`에서 Executor 설정만 바꿨을 때 기존 DAG 코드를 단 한 줄도 수정하지 않도록, 초기 세팅 단계부터 **무조건 적용해야 할 6가지 실무 설계 원칙은 아래와 같습니다.**

**1. 데이터 및 파일 경로의 완전한 외부화 (Object Storage First)**

`LocalExecutor`에서 가장 빠지기 쉬운 유혹이 로컬 디스크(`/tmp`, `./data` 등)에 파일을 쓰고 다음 태스크에서 읽는 것입니다.

- **금지 패턴:** 앞 태스크가 `/tmp/extracted.parquet`에 저장하고, 뒤 태스크가 해당 로컬 경로를 읽는 구조.
- **필수 적용 (Airflow Object Storage 활용):**
  - 처음부터 모든 중간 산출물(Parquet, CSV, 모델 가중치 등)은 GCS, S3, 또는 로컬 개발용 MinIO(S3 호환 스토리지)에 저장하도록 짭니다.
  - Airflow 2.8+ 및 3.0에 내장된 `ObjectStoragePath`를 사용하면 로컬 파일 다루듯 클라우드 스토리지를 다룰 수 있고, 태스크 간에 경로 객체 자체를 XCom으로 깔끔하게 넘길 수 있습니다.

```py
from airflow.sdk import dag, task
from airflow.io.path import ObjectStoragePath

# 연결 정보(conn_id)만 바꾸면 로컬 MinIO에서 운영 GCS/S3로 즉시 전환됨
BASE_PATH = ObjectStoragePath("gcs://my-data-bucket/staging/", conn_id="google_cloud_default")

@dag(schedule="0 0 * * *")
def stateless_pipeline():
    @task
    def extract() -> ObjectStoragePath:
        target = BASE_PATH / "user_logs.parquet"
        # 로컬 디스크를 거치지 않고 스토리지로 직접 스트리밍 저장
        with target.open("wb") as f:
            df.to_parquet(f)
        return target  # 파일 자체가 아니라 '경로(참조값)'만 XCom으로 전달

    @task
    def transform(file_path: ObjectStoragePath):
        # 다른 Celery 워커에 배정되어도 동일한 외부 스토리지에서 안전하게 읽음
        with file_path.open("rb") as f:
            df = pd.read_parquet(f)
        ...

    transform(extract())
```

**2. 로컬 상태(State) 의존성 제거 (DuckDB, SQLite, dbt 주의)**

데이터 엔지니어링 도구 중 로컬 파일 기반 엔진을 쓸 때 특히 주의해야 합니다.

- **DuckDB 사용 시:**
  - `duckdb.connect('my_local.db')`처럼 로컬 파일 DB를 생성해 여러 태스크가 공유하려 하면, `CeleryExecutor` 전환 시 워커마다 각자 다른 DB 파일을 바라보게 되거나 파일 락(Lock) 충돌이 납니다.
  - **해결책:** DuckDB는 태스크 내부에서 인메모리 모드(`duckdb.connect(':memory:')`)로만 띄워 S3/GCS의 Parquet 파일을 직접 쿼리(`httpfs` 확장 활용)하고 결과를 다시 스토리지에 적재하거나, 영구 저장이 필요하면 MotherDuck 또는 Postgres/BigQuery 같은 원격 DB로 결과를 밀어내야 합니다.
- **dbt 실행 시:**
  - 로컬에서 `BashOperator`로 `dbt run`을 돌릴 때 생성되는 `target/manifest.json`이나 로그 파일도 워커가 쪼개지면 유실됩니다.
  - **해결책:** `cosmos`(astronomer-cosmos) 라이브러리를 사용해 dbt 모델을 Airflow 태스크로 변환하거나, dbt 실행 후 아티팩트(`target/` 폴더)를 외부 스토리지에 업로드하는 단계를 포함해야 합니다.

**3. 태스크의 멱등성(Idempotency)과 원자성(Atomicity) 확보**

`CeleryExecutor` 환경에서는 네트워크 순단이나 워커 노드의 메모리 부족(OOM)으로 인해 태스크가 죽고 **다른 워커에서 재시도(Retry)되는 일이 훨씬 빈번**합니다.

- **문제 상황:** 태스크가 DB에 데이터를 50%쯤 `INSERT` 하다가 워커가 죽어서 다른 워커에서 재시도되면 데이터가 중복 적재됩니다.
- **필수 적용:**
  - 모든 데이터 적재 로직은 `INSERT` 대신 **`DELETE-INSERT`** **(파티션 덮어쓰기)**, **`MERGE`** **(Upsert)**, 혹은 스테이징 테이블 교체 방식을 사용해야 합니다.
  - 날짜 기준 처리는 절대 파이썬의 `datetime.now()`를 쓰지 말고, Airflow가 주입하는 논리적 시간인 `logical_date` (또는 `data_interval_start`)를 기준으로 작성해야 재실행(Backfill/Retry) 시 정합성이 깨지지 않습니다.

**4. XCom에는 '메타데이터'만 전달 (No Heavy Data in XCom)**

태스크 간에 데이터를 넘길 때 `return df`처럼 DataFrame이나 큰 리스트를 그대로 반환하면, Airflow는 이를 직렬화해서 메타데이터 DB(Postgres)에 저장합니다.

- **Airflow 3.0 환경에서의 영향:** 워커가 `apiserver`의 HTTP API를 통해 XCom을 주고받기 때문에, 큰 데이터를 반환하면 API 서버 병목과 메타데이터 DB 용량 폭발이 동시에 일어납니다.
- **필수 적용:**
  - XCom으로는 **파일 경로(****`s3://...`****), 테이블 파티션 키(****`2026-10-17`****), 처리된 행 수(****`row_count`****)** 같은 가벼운 문자열/숫자만 넘기는 규칙을 철저히 지켜야 합니다.
  - 혹은 처음부터 S3/GCS를 백엔드로 사용하는 Custom XCom Backend (ObjectStorageXComBackend)를 설정해 두는 것도 좋은 방법입니다.

**5. 환경변수 및 시크릿의 중앙 집중화**

`LocalExecutor`에서는 서버 한 대의 `.env` 파일이나 OS 환경변수에 API 키를 넣어두면 끝이지만, 워커가 5대로 늘어나면 모든 서버의 환경변수를 동기화하기가 까다롭습니다.

- **필수 적용:**
  - 코드 내부에서 `os.environ.get("API_KEY")`를 직접 호출하는 대신, **Airflow Connections & Variables** (`BaseHook.get_connection()`, `Variable.get()`)를 사용하거나 AWS Secrets Manager / GCP Secret Manager 같은 외부 시크릿 백엔드(Secret Backend)를 연동해 두어야 합니다.
  - **주의 (Airflow 3.0 / DAG 파싱 최적화):** `Variable.get()`이나 DB 연결 코드는 절대 DAG 파일 최상단(Top-level)에 두면 안 되고, 반드시 `@task` 함수 내부나 진자 템플릿({% raw %}`{{ var.value.my_var }}`{% endraw %})으로 호출해야 `dag-processor`의 부하를 막고 워커 실행 시점에만 안전하게 값을 가져옵니다.

**6. 인프라 구성 (Docker & Logging) 사전 세팅**

처음 `docker-compose.yaml`로 로컬 환경을 구축할 때부터 아래 두 가지는 미리 세팅해 두는 것이 좋습니다.

| **영역** | **초기 세팅 방법** | **나중에 Celery 전환 시 이점** |
| --- | --- | --- |
| **패키지 관리 (****`Dockerfile`****)** | 컨테이너 내부에서 수동으로 `pip install` 하지 않고, `Dockerfile`과 `pyproject.toml`(또는 `requirements.txt`)로 **커스텀 Airflow 이미지를 빌드**해서 사용 | 새로 추가되는 Celery 워커 노드들에 동일한 Docker 이미지만 배포하면 패키지 불일치 문제가 0%가 됨 |
| **원격 로깅 (Remote Logging)** | 초기부터 로그 저장소를 로컬 디스크가 아닌 S3, GCS, 혹은 MinIO로 바라보도록 `AIRFLOW__LOGGING__REMOTE_LOGGING=True` 설정 | 워커가 여러 대로 늘어나도 `apiserver`(UI)가 각 워커 컨테이너를 뒤지지 않고 중앙 스토리지에서 즉시 로그를 읽어옴 |

**체크리스트 요약**

지금 작성하는 DAG 코드가 아래 4가지 질문에 모두 "예"라고 답할 수 있다면, 내일 당장 `CeleryExecutor`로 바꾸더라도 아무 문제 없이 돌아갑니다.

1. **"앞 태스크와 뒤 태스크가 서로 완전히 다른 PC에서 실행되어도 파일/데이터를 주고받는 데 문제가 없는가?"** (로컬 디스크 미사용)
2. **"태스크가 실행 도중 90% 시점에 강제 종료되었다가 다시 실행되어도 결과 데이터가 중복되거나 꼬이지 않는가?"** (멱등성 확보)
3. **"필요한 파이썬 패키지와 인증 정보(Connection)가 특정 서버 환경이 아닌 Docker 이미지와 Airflow 메타데이터에 완전히 정의되어 있는가?"** (환경 독립성)
4. **"DAG 파일 최상단(Top-level)에는 오직 DAG와 태스크의 껍데기 정의만 있고, 실제 무거운 연산과 라이브러리 호출은 모두** **`@task`** **함수 안쪽에 들어있는가?"** (파싱과 실행의 분리)

## CeleryExecutor 작동 방식 (How CeleryExecutor Works)

`CeleryExecutor` 구성에는 다음 요소들이 포함됩니다:

1. **메시지 브로커 (Redis 또는 RabbitMQ):** 스케줄러가 실행할 태스크를 메시지 형태로 이곳에 게시(Post)합니다.
2. **Celery 워커 (Celery workers):** 브로커 큐에서 지속적으로 태스크를 가져와(Pull) 실행하는 장기 실행(Long-running) 프로세스입니다.
3. **결과 백엔드 (Result backend - 일반적으로 Airflow 메타데이터 DB와 동일):** 워커가 태스크 실행 결과를 이곳에 보고합니다.

```txt
Scheduler → [Redis broker] → Celery Worker 1
                           → Celery Worker 2
                           → Celery Worker N
```

Celery 워커는 일반적으로 지속적으로 태스크를 가져오는 장기 실행 프로세스이며, 단일 워커에서 둘 이상의 태스크를 동시에(Concurrently) 실행할 수 있습니다. 태스크 실행 용량을 늘리려면 Celery 워커 프로세스를 실행하는 머신을 더 추가하면 됩니다.

> **[Airflow 3.0 핵심 변경 사항: 워커의 메타데이터 DB 직접 접근 차단 (Task Isolation)]**
>
> - **3번 항목(Result backend 및 통신 방식)의 대격변:** Airflow 2.x까지는 워커가 메타데이터 DB(Postgres 등)에 직접 연결(Direct DB Connection)하여 태스크 상태와 결과를 기록했습니다.
> - **Airflow 3.0 (AIP-72 Task Execution Interface):** 보안 및 확장성을 위해 **Celery 워커는 더 이상 메타데이터 DB에 직접 접근할 수 없습니다.** 대신 워커는 새로 도입된 **Task SDK**를 통해 **`airflow-apiserver`****의 내부 API(Execution API)와 HTTP/gRPC로 통신**하여 상태(하트비트, XCom, 성공/실패 여부 등)를 보고합니다.
> - 즉, Celery 자체의 Result Backend로 DB를 직접 찌르는 구조 비중이 줄어들고, 모든 메타데이터 처리가 `airflow-apiserver`를 경유하도록 아키텍처가 완전히 변경되었습니다.

## 3. 본 강의의 환경 구성 (This Course's Setup)

Stage 3의 실습은 `docker-compose.yaml`에 정의된 전체 `CeleryExecutor` 스택에서 실행됩니다. 다음 명령어로 시작하세요:

```py
docker compose up -d
```

| **컨테이너 (Container)** | **역할 (Role)** | **호스트 포트 (Host port)** |
| --- | --- | --- |
| **airflow-apiserver** | REST API + UI | 8091 |
| **airflow-scheduler** | DAG 스케줄링 | - |
| **airflow-dag-processor** | DAG 파일 파싱 | - |
| **airflow-worker** | Celery 태스크 실행 | - |
| **airflow-triggerer** | Deferrable 오퍼레이터 처리 | - |
| **postgres** | 메타데이터 데이터베이스 | - |
| **redis** | Celery 브로커 | - |

- **UI 접속:** `http://localhost:8091`, 로그인 계정 `admin` / `admin`

> **[Airflow 3.0 핵심 변경 사항: 컴포넌트 이름 및 역할 개편]**
>
> 이 표는 **Airflow 3.0의 변경 사항이 정확히 반영된 표**입니다! 2.x 버전과 비교했을 때 무엇이 바뀌었는지 알아두시면 좋습니다.
>
> 1. **`airflow-webserver`** **→** **`airflow-apiserver`****로 완전 대체:** 2.x의 Flask-AppBuilder(FAB) 기반 웹서버가 사라지고, **FastAPI 기반의 `airflow-apiserver`*와 **React 기반의 새로운 모던 UI**로 완전히 교체되었습니다. 이제 UI 서빙, 외부 REST API, 그리고 워커와의 내부 통신(Task Execution API)을 모두 이 `apiserver`가 담당합니다.
> 2. **`airflow-dag-processor`****의 기본 분리:** 2.x에서는 스케줄러가 DAG 파일 파싱까지 기본으로 담당(옵션으로만 분리 가능)했으나, **Airflow 3.0부터는 보안을 위해 스케줄러가 DAG 파일을 절대 읽지 못하도록 강제 분리**되었습니다. 따라서 `dag-processor` 컨테이너가 필수 기본 컴포넌트로 자리 잡았습니다.
> 3. **Celery 프로바이더 분리 주의:** `CeleryExecutor`를 사용하려면 이미지에 `apache-airflow-providers-celery` 패키지가 반드시 포함되어 있어야 합니다.

## 4. 큐 라우팅 (Queue Routing)

워커 그룹을 여러 개의 큐(Queue)로 설정하고, `queue` 파라미터를 사용해 특정 워커 그룹으로 태스크를 라우팅할 수 있습니다. 예를 들어 무거운 태스크는 고성능 메모리 워커로, 가벼운 태스크는 일반 워커로 보낼 수 있습니다:

```py
@dag(schedule="@daily")
def mixed_workload():
    @task(queue="default")# 일반 워커로 라우팅
    def quick_sql_check():
        ...

    @task(queue="high_memory")# 고성능 RAM 워커로 라우팅
    def load_large_parquet():
        ...

    @task(queue="gpu")# GPU 워커로 라우팅
    def train_model(data):
        ...

    quick_sql_check()
    train_model(load_large_parquet())
```

각 Celery 워커는 시작할 때 `--queues <queue_name>` 옵션을 통해 어떤 큐를구독(Listen)할지 선언합니다. 하나의 워커가 여러 개의 큐를 동시에 구독할 수도 있습니다.

> **[Airflow 3.0 핵심 변경 사항: 매크로 프리셋(****`@daily`** **등) 및 Executor 지정 방식]**
>
> 1. **`schedule="@daily"`** **문법 변경/제거 주의:** Airflow 3.0에서는 레거시 크론 프리셋(`@daily`, `@hourly` 등) 및 `schedule_interval`, `timetable` 등 파편화되어 있던 스케줄 파라미터가 정리되었습니다. `@daily` 대신 표준 크론 표현식(`schedule="0 0 * * *"`)이나 `datetime.timedelta`, 또는 `CronTriggerTimetable` / **Assets (구 Datasets)** 기반 스케줄링을 사용하는 것이 3.0 표준입니다.
> 2. **새로운 Import 경로 (****`airflow.sdk`****):** Airflow 3.0부터는 `@dag`, `@task` 등을 가져올 때 기존의 `from airflow.decorators import dag, task` 대신 새로 도입된 Task SDK 경로인 `from airflow.sdk import dag, task`를 사용하는 것이 권장 표준입니다.
> 3. **참고 - Hybrid Execution (멀티 익스큐터):** 3.0(정확히는 2.10+부터 도입되어 3.0에서 고도화)에서는 같은 DAG 안에서도 큐(Queue)뿐만 아니라 **`executor`** **파라미터를 태스크별로 다르게 지정**할 수 있습니다 (예: 일반 태스크는 `CeleryExecutor`, 무거운 격리 태스크는 `KubernetesExecutor`로 동시 운용).

## 5. `@task.virtualenv`를 활용한 태스크별 의존성 격리 (Per-Task Dependency Isolation)

하나의 파이썬 환경을 공유하는 Celery 워커 내에서도 `@task.virtualenv`를 사용하면 개별 태스크의 패키지 환경을 격리할 수 있습니다. Airflow는 해당 태스크만을 위한 새로운 가상환경(virtualenv)을 생성하고, 지정된 패키지(`requirements`)를 설치한 뒤 태스크를 실행하고 나서 환경을 삭제(Clean up)합니다:

```py
@dag(schedule="@daily")
def legacy_report():
    @task.virtualenv(requirements=["requests==2.31.0"])
    def run_with_isolated_deps():
        import requests              # 외부 환경에는 없으므로 반드시 태스크 함수 내부에서 import 해야 함
        r = requests.get("https://httpbin.org/get")
        print(f"Status: {r.status_code}")

    run_with_isolated_deps()
```

**중요:** `requirements`를 통해 설치된 라이브러리의 `import` 구문은 DAG 파일 최상단이 아니라 **반드시 태스크 함수 본문 내부에 작성**해야 합니다. 가상환경은 태스크가 실제로 실행되는 동안에만 활성화되기 때문입니다 (최상단에 두면 `dag-processor`가 파일을 파싱할 때 `ModuleNotFoundError`가 발생합니다).

> **[Airflow 3.0 변경 사항 및 최신 트렌드]**
>
> - **`uv`** **기반 가상환경 생성 가속화:** `@task.virtualenv`의 가장 큰 단점은 매번 `pip`로 패키지를 설치하느라 발생하는 시작 지연 시간(Startup cost)이었습니다. 최신 Airflow 프로바이더 및 3.0 환경에서는 내부적으로 `uv`가 설치되어 있으면 가상환경 생성 및 패키지 설치 속도를 수십 배 빠르게 처리할 수 있도록 지원하며, 혹은 미리 만들어진 환경을 재사용하는 **`@task.external_python`** 사용을 더 권장합니다.
> - **Task SDK 분리로 인한 의존성 충돌 감소:** 3.0에서는 워커의 코어 의존성과 태스크 실행 환경(Task SDK)이 가벼워져서, 과거 2.x 시절처럼 Airflow 자체 라이브러리와 사용자 라이브러리 간의 의존성 충돌(Dependency Hell)이 훨씬 줄어들었습니다.

## 6. 장단점 및 흔히 하는 실수 (Pros and Cons / Common Pitfalls)

### 장점 (Pros)

- 태스크 실행 역할을 스케줄러로부터 분리(Decouple)합니다.
- Celery 워커 프로세스를 실행하는 머신을 추가함으로써 손쉽게 수평 확장(Horizontal scaling)이 가능합니다.

### 단점 (Cons)

- 로컬 익스큐터에 비해 관리해야 할 컴포넌트(Redis, Worker 등)가 많아져 유지보수 부담(Overhead)이 증가합니다.
- **이웃 간섭 현상 (Noisy neighbor):** 같은 워커 머신을 공유하는 환경에서 하나의 무거운 태스크가 메모리를 과도하게 쓰면 동일한 머신의 다른 태스크에 악영향을 줄 수 있습니다.
- **비효율적인 리소스 활용:** Celery 워커는 실행할 태스크가 없는 유휴(Idle) 시간에도 종료되지 않고 계속 떠 있기 때문에 리소스를 지속적으로 소비합니다.

### 흔히 하는 실수 (Common Pitfalls)

- **Triggerer 시작 누락:** Deferrable 오퍼레이터나 센서를 사용하는 경우, `docker compose up` 시 반드시 `triggerer` 서비스가 포함되어야 합니다.
- **모든 워커가** **`default`** **큐만 바라보는 문제:** 태스크에 `queue="gpu"`를 설정했지만 정작 그 큐를 구독하는 워커가 없다면, 해당 태스크는 영원히 브로커 큐에 대기 상태로 남게 됩니다.
- **무거운 의존성에** **`@task.virtualenv`** **사용:** 태스크가 실행될 때마다 가상환경을 새로 만드는 데는 초기 비용(시간/네트워크/CPU)이 듭니다. 자주 실행되는 태스크라면 의존성 패키지를 아예 워커 Docker 이미지에 미리 구워 넣는(Baking) 것이 좋습니다.

> **[Airflow 3.0 변경 사항 체크]**
>
> - **Edge Executor의 등장:** CeleryExecutor의 단점(유휴 리소스 낭비, 브로커 유지보수 부담)을 보완하고 원격지/엣지 환경에서 브로커 없이 `apiserver`의 HTTP 폴링만으로 워커를 굴릴 수 있는 `EdgeExecutor`가 Airflow 3.0 시대의 새로운 대안 중 하나로 부상하고 있습니다.
> - **워커에서 직접 DB 쿼리 실행 불가 (가장 흔한 3.0 마이그레이션 실수):** 만약 Python 태스크 내부에서 Airflow의 내부 세션(`provide_session` 등)을 불러와 Airflow 메타데이터 DB를 직접 조회하거나 수정하는 코드를 작성했다면, **Airflow 3.0의 Celery 워커에서는 즉시 에러(****`RuntimeError`****)가 발생하며 차단**됩니다. 모든 데이터 전달은 XCom이나 외부 DB Hook을 통해서만 이루어져야 합니다.
