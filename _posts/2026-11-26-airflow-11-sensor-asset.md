---
title: "Apache Airflow 핵심 정리 (11) — Sensor와 Asset 기반 데이터 주도 스케줄링"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, sensor, asset, dataset, data-engineering]
description: "외부 조건을 대기하는 Sensor(poke/reschedule)와 시간 대신 데이터 갱신에 반응하는 Asset(구 Dataset) 스케줄링을 정리한다."
---

## Sensor (센서): 센서를 활용한 능동적 대기 (Active Waiting)

Cron(크론) 기반의 스케줄링은 실제 데이터가 준비되었는지 여부를 알지 못합니다. 오전 6시에 실행되도록 설정된 일일 DAG라도 상위(Upstream) 파일이 아직 도착하지 않았다면 실패할 수 있습니다.

![image](/assets/img/posts/airflow-11-sensor-asset/img-01.png)

센서(Sensor)는 특정 조건이 참(True)이 될 때까지 기다리는 것만이 유일한 목적인 특수 오퍼레이터(Operator)입니다. 조건이 충족되거나 타임아웃(제한 시간)에 도달할 때까지 주기적으로 상태를 확인(폴링, Polling)하며, 조건이 만족되면 스스로를 성공(Success) 상태로 표시하고 하위(Downstream) 태스크들의 실행을 허용합니다.

- **실행 흐름:** 오퍼레이터 (무엇을 할지 정의) → 센서 (준비될 때까지 대기) → 하위 태스크 실행

> **[Airflow 3.0 변경점 및 트렌드: 이벤트 기반 스케줄링과 에셋(Assets)]**
>
> - **능동적 대기(Polling)에서 이벤트 기반(Event-Driven)으로 패러다임 전환:** Airflow 2.4에서 도입된 `Dataset`이 Airflow 3.0에서는 `Asset`(에셋)이라는 개념으로 확장 및 개편되었습니다.
> - 과거에는 외부 파일이나 데이터를 기다릴 때 무조건 Sensor를 사용해 주기적으로 찔러보는(Polling) 방식을 썼지만, Airflow 3.0에서는 외부 시스템(S3, Kafka 등)의 이벤트나 API 웹훅, 또는 에셋 업데이트를 통해 DAG를 즉시 트리거하는 **이벤트 기반 스케줄링**이 훨씬 강력해졌습니다. 불필요한 센서 대기를 줄이고 Asset 기반 트리거로 대체하는 것이 3.0의 권장 아키텍처입니다.

## 예제: FileSensor

`FileSensor`는 지정된 경로에 파일이나 디렉토리가 나타날 때까지 대기합니다.

```py
from airflow.providers.standard.sensors.filesystem import FileSensor
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def file_sensor():

    wait = FileSensor(
        task_id="wait_for_file",
        filepath="/tmp/trigger.txt",
        poke_interval=10,       # 10초마다 확인
        timeout=300,            # 5분(300초) 후 포기
        mode="poke",            # 대기하는 동안 워커 슬롯(Worker slot)을 계속 점유
    )

    @task
    def process():
        print("File found, processing...")

    wait >> process()

file_sensor()
```

> **[Airflow 3.0 코드 변경점 분석 — 가장 많이 바뀐 부분]**
>
> 강의안의 코드는 이미 **Airflow 3.0 문법**으로 작성되어 있습니다. Airflow 2 버전과 비교했을 때 다음 세 가지가 크게 바뀌었습니다.
>
> 1. **Task SDK 도입 (****`from airflow.sdk import dag, task`****):**
>    - **Airflow 2.x:** `from airflow.decorators import dag, task`를 사용했습니다.
>    - **Airflow 3.0:** DAG 작성 인터페이스가 코어 엔진에서 분리되어 독립적인 **Task SDK(`airflow.sdk`)**로 통합되었습니다. 이제 `@dag`, `@task`, `Asset` 등 핵심 구성 요소는 모두 `airflow.sdk`에서 임포트합니다.
> 2. **Standard Provider 분리 (****`airflow.providers.standard...`****):**
>    - **Airflow 2.x:** `from airflow.sensors.filesystem import FileSensor`처럼 Airflow 코어 패키지 내부에 기본 센서와 오퍼레이터(`BashOperator`, `PythonOperator` 등)가 내장되어 있었습니다.
>    - **Airflow 3.0:** Airflow 코어를 가볍게 유지하기 위해 기본 오퍼레이터와 센서들이 `apache-airflow-providers-standard`라는 별도 프로바이더 패키지로 분리되었습니다. 따라서 임포트 경로가 `airflow.providers.standard.sensors.filesystem`으로 변경되었습니다.

## Sensor Modes (센서 모드)

| **모드 (Mode)** | **동작 방식 (Behaviour)** |
| --- | --- |
| **poke (기본값)** | 폴링(확인)하는 동안 워커 슬롯을 계속 붙잡고 있습니다. 구조가 단순하지만, 대기 시간 내내 슬롯을 지속적으로 소비합니다. |
| **reschedule** | 확인과 확인 사이에 워커 슬롯을 반환(해제)합니다. 긴 대기 시간 동안 리소스를 훨씬 효율적으로 사용합니다. |

- 몇 시간 동안 대기해야 하는 센서에는 `reschedule`을 사용하세요. 몇 초에서 몇 분 정도 대기하는 센서에는 `poke`를 사용하세요.

> **[Airflow 3.0 추가 개념: 제3의 옵션** **`deferrable`** **(지연 가능 모드)]**
>
> 강의안에는 전통적인 두 가지 모드(`poke`, `reschedule`)만 나와 있지만, 최신 Airflow(2.2 도입 ~ 3.0 고도화)에서는 실무적으로 **`deferrable=True`** **(Deferrable Operators & Sensors)** 옵션을 매우 중요하게 다룹니다.
>
> - **동작 방식:** 센서가 대기 상태에 들어가면 워커(Worker) 슬롯을 완전히 반납하고, 비동기(Asyncio) 기반의 경량 프로세스인 Triggerer(트리거러)에게 대기 작업을 위임합니다.
> - **`reschedule`****과의 차이점:** `reschedule`은 깨어날 때마다 스케줄러와 워커의 리소스를 소모하지만, `deferrable=True`는 하나의 Triggerer 프로세스가 수천 개의 센서 대기를 동시에 처리할 수 있어 대규모 환경에서 압도적으로 효율적입니다. (`FileSensor(..., deferrable=True)` 형태로 사용 가능)

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **센서 타임아웃 (Sensor timeout):** 조건이 끝내 충족되지 않으면 센서는 `timeout` 초가 지난 후 실패 처리됩니다. 상위 데이터가 최대 얼마나 늦게 도착할 수 있는지를 고려하여 현실적인 타임아웃을 설정하세요. *(참고: Airflow의 기본 타임아웃은 7일(**`60 * 60 * 24 * 7`**초)로 매우 길기 때문에 반드시 직접 지정하는 것이 좋습니다.)*
- **너무 짧은** **`poke_interval`****:** 매초마다 상태를 확인(폴링)하는 것은 리소스 낭비입니다. 배치(Batch) 데이터를 기다리는 파일 센서의 경우 30~60초 간격을 사용하세요.
- **`poke`** **모드로 인한 워커 풀 고갈 (Starvation):** 수많은 `poke` 모드 센서가 동시에 실행되면, 단지 기다리고만 있는 상태임에도 모든 워커 슬롯을 점유해 버립니다(데드락 발생 위험). 센서가 오랜 시간 대기할 가능성이 있다면 반드시 `reschedule` 모드(또는 `deferrable=True`)를 사용하세요.

> **[Airflow 3.0 아키텍처 변경점: Task Execution Interface와 보안]**
>
> - **워커(Worker)의 DB 직접 접근 차단:** Airflow 2.x에서는 센서가 돌아가는 워커가 메타데이터 DB에 직접 연결해 상태를 업데이트했습니다. 하지만 **Airflow 3.0**에서는 보안과 확장성을 위해 워커가 DB에 직접 접근하지 못하고 API Server (Internal API)를 통해서만 통신하도록 아키텍처가 완전히 바뀌었습니다.
> - 따라서 `poke_interval`을 1초처럼 너무 짧게 설정하거나 무분별하게 많은 센서를 돌리면, 워커 슬롯 고갈뿐만 아니라 API 서버나 외부 스토리지에 불필요한 네트워크 트래픽 부하를 줄 수 있으므로 적절한 간격 설정과 `reschedule` / `deferrable` 활용이 더욱 중요해졌습니다.

## Asset

## Assets (에셋): 에셋을 활용한 이벤트 기반 스케줄링

센서(Sensor)는 조건이 맞는지 능동적으로 계속 확인(폴링, Polling)합니다. 반면 에셋(Asset)은 다릅니다. 에셋은 DAG 간에 수동적(Passive)이고 이벤트 기반(Event-driven)인 스케줄링을 가능하게 합니다. 데이터를 생성하는 생산자(Producer) 태스크가 작업을 마치고 특정 에셋이 업데이트되었다고 표시하면, Airflow는 해당 에셋에 의존성을 선언한 모든 소비자(Consumer) DAG를 자동으로 트리거합니다.

폴링도 없고, 크론(Cron)도 필요 없습니다. 소비자 DAG는 데이터가 준비된 바로 그 순간에 정확히 실행됩니다.

> **[Airflow 3.0 핵심 변경점:** **`Dataset`****에서** **`Asset`****으로의 진화]**
>
> - **명칭 및 개념 통합 (Dataset → Asset):** Airflow 2.4부터 2.10까지는 이 기능을 `Dataset`이라고 불렀습니다(`from airflow.datasets import Dataset`). 하지만 **Airflow 3.0**부터는 단순한 데이터 파일뿐만 아니라 머신러닝 모델, 테이블, 가상 이벤트 등 더 넓은 범위의 데이터 자산을 포괄하기 위해 이름이 `Asset`으로 공식 변경되었습니다.
> - **외부 이벤트 연동 강화:** Airflow 2.x의 Dataset은 주로 Airflow 내부의 태스크가 끝나야만 트리거되었지만, Airflow 3.0의 Asset은 외부 메시지 큐(Kafka, SQS 등)나 클라우드 스토리지 이벤트를 감지하는 트리거(Watcher)와 직접 결합하여 **완전한 이벤트 드리븐 아키텍처**를 구현할 수 있도록 확장되었습니다.

## Defining an Asset (에셋 정의하기)

에셋은 하나의 데이터 조각을 나타내는 이름이 지정된 URI(고유 식별자 문자열)입니다.

```py
from airflow.sdk import Asset

orders_asset = Asset("s3://my-bucket/orders/")
```

> **[Airflow 3.0 코드 변경점:** **`airflow.sdk`****와** **`@asset`** **데코레이터]**
>
> 1. **임포트 경로 변경:**
>    - **Airflow 2.x:** `from airflow.datasets import Dataset`
>    - **Airflow 3.0:** `from airflow.sdk import Asset`으로 변경되어 Task SDK 내부로 통합되었습니다.
> 2. **주의할 점:** 에셋 안에 적는 `"s3://my-bucket/orders/"`는 Airflow가 실제로 저 S3 경로에 접속해서 파일을 감시한다는 뜻이 아닙니다. Airflow 메타데이터 DB 내에서 생산자와 소비자를 연결해 주는 **논리적인 식별자(이름표)** 역할을 합니다.
> 3. **Airflow 3.0의 신기능 (****`@asset`** **데코레이터):** 위처럼 URI 객체만 선언하는 방식 외에, Airflow 3.0에서는 아예 함수 자체를 에셋으로 정의하는 선언형 문법(`from airflow.sdk import asset` 후 `@asset` 데코레이터 사용)도 새롭게 추가되었습니다.

## Producer DAG (생산자 DAG)

태스크는 `outlets`(출력 통로) 파라미터를 통해 자신이 특정 에셋을 업데이트한다는 사실을 선언합니다.

```py
from airflow.sdk import dag, task, Asset
from datetime import datetime

orders_asset = Asset("s3://my-bucket/orders/")

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def asset_producer():

    @task(outlets=[orders_asset])
    def write_orders():
        # ... S3에 데이터를 쓰는 작업 수행 ...
        print("Orders written")

    write_orders()

asset_producer()
```

## Consumer DAG (소비자 DAG)

DAG는 `schedule` 파라미터에 에셋 리스트를 전달함으로써, 해당 에셋이 업데이트될 때 실행되겠다고 선언합니다.

```py
@dag(schedule=[orders_asset], start_date=datetime(2024, 1, 1), catchup=False)
def asset_consumer():

    @task
    def read_orders():
        print("Reading updated orders...")

    read_orders()

asset_consumer()
```

`write_orders` 태스크가 성공적으로 완료되면, Airflow는 `orders_asset`을 업데이트된 상태로 표시하고 `asset_consumer` DAG를 자동으로 트리거합니다.

> **[Airflow 3.0 스케줄링 기능 참고사항: 복합 조건과** **`AssetAlias`****]**
>
> - **AND / OR 조건 조합:** 만약 소비자 DAG의 스케줄에 `schedule=[asset_1, asset_2]`처럼 여러 개를 넣으면 **두 에셋이 모두 업데이트되었을 때(AND 조건)** 실행됩니다. `schedule=(asset_1 | asset_2)`처럼 비트 연산자를 사용하면 **둘 중 하나만 업데이트되어도(OR 조건)** 실행되도록 정교하게 구성할 수 있습니다.
> - **동적 에셋 (****`AssetAlias`****):** Airflow 3.0에서는 런타임에 어떤 에셋이 업데이트될지 결정되는 경우를 위해 `AssetAlias`(에셋 별칭) 기능도 정식 지원합니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **에셋 URI는 정확히 일치해야 합니다:** `Asset("s3://bucket/orders/")`와 `Asset("s3://bucket/orders")`는 완전히 서로 다른 에셋으로 취급됩니다. 끝에 붙는 슬래시(`/`) 하나도 엄격하게 구분되므로 오타가 없도록 변수로 분리해 공유하는 것이 좋습니다.
- **생산자 태스크가 실패하면 소비자 DAG는 실행되지 않습니다:** 에셋은 오직 생산자 태스크가 성공(Success)했을 때만 업데이트된 것으로 표시됩니다. 실패한 생산자 태스크는 소비자를 트리거하지 않습니다.
- **오직 DAG 단위로만 에셋에 의해 트리거될 수 있습니다:** DAG 내부에 있는 개별 태스크 하나만 특정 에셋 업데이트에 반응하여 실행되도록 만들 수는 없습니다. (에셋 스케줄링은 항상 DAG의 `schedule` 수준에서 동작합니다.)

## Asset Shortcut (`@asset` 단축 문법)

![image](/assets/img/posts/airflow-11-sensor-asset/img-02.png)

### `@asset` 데코레이터

`@asset` 데코레이터는 '단 하나의 태스크를 가지면서 특정 에셋을 생성해 내는 DAG'라는 매우 흔한 패턴을 간단히 작성할 수 있게 해주는 단축 문법(Shortcut)입니다. `@dag`와 `@task(outlets=[...])`를 모두 사용하여 전체 DAG 보일러플레이트 코드를 길게 작성하는 대신, 데코레이터가 붙은 함수 하나만 작성하면 됩니다.

```py
from airflow.sdk import asset

@asset(schedule="@daily")
def stage_one():
    print("Stage one complete")
```

위 코드는 아래의 전통적인 작성 방식과 완전히 동일하게 동작합니다:

```py
my_asset = Asset("stage_one")

@dag(schedule="@daily", ...)
def stage_one_dag():
    @task(outlets=[my_asset])
    def stage_one():
        print("Stage one complete")
    stage_one()
```

> **[Airflow 3.0 변경점 및 도입 배경: 작업(Task) 중심에서 데이터(Asset) 중심으로]**
>
> - **Airflow 2.x와의 차이:** Airflow 2.x에서는 에셋(당시 `Dataset`)을 업데이트하려면 무조건 `@dag` 함수를 만들고, 그 안에 `@task(outlets=[Dataset(...)])`를 중첩해서 선언해야만 했습니다.
> - **Airflow 3.0의 철학 변화 (Dagster / dbt 스타일 수용):** 기존의 Airflow가 "어떤 순서로 작업(Task)을 실행할까?"에 집중했다면, Airflow 3.0의 `@asset`은 "어떤 데이터(Asset)가 만들어져야 하는가?"에 집중합니다. 함수 자체가 곧 데이터의 이름이자, 그 데이터를 갱신하는 DAG, 그리고 하위 파이프라인을 깨우는 트리거 역할을 동시에 수행합니다.

## Chaining Asset DAGs (에셋 DAG 체이닝 / 연결하기)

`@asset`으로 데코레이팅된 여러 함수를 사슬처럼 연결(Chaining)하여 하나의 파이프라인을 구축할 수 있습니다. 각 함수의 `schedule` 파라미터에 이전 단계의 `@asset` 함수를 그대로 입력값으로 전달하면 됩니다.

```py
from airflow.sdk import asset

@asset(schedule="@daily")
def stage_one():
    print("Extracting raw data...")

@asset(schedule=stage_one)
def stage_two(context):
    print("Transforming data...")

@asset(schedule=stage_two)
def stage_three(context):
    print("Loading to warehouse...")
```

`stage_one`이 성공적으로 완료되면 `stage_two`가 자동으로 실행되고, `stage_two`가 완료되면 `stage_three`가 자동으로 실행됩니다. 결과적으로 각 단계가 독립적인 DAG로 구성된 3단계 파이프라인이 만들어집니다.

## Key Point: `@asset` 함수는 태스크가 아니라 'DAG'입니다

`@asset` 데코레이터가 붙은 각각의 함수는 단일 DAG 내부의 태스크(Task)가 되는 것이 아니라, **Airflow 웹 UI 상에서 각각 독립된 별개의 DAG**로 생성됩니다. 이들은 에셋 이벤트를 통해 서로 연결된 독립적인 DAG들로 표시됩니다.

> **[Airflow 3.0 실무 팁: UI에서의 확인 방법]**
>
> - 웹 UI의 **DAGs** 목록에 들어가 보면 `stage_one`, `stage_two`, `stage_three`라는 **3개의 개별 DAG**가 생성된 것을 볼 수 있습니다 (각 DAG 안에는 동일한 이름의 태스크가 1개씩 들어 있습니다).
> - Airflow 3.0 UI의 **Assets (또는 Asset Graph)** 메뉴를 열면, 이 3개의 에셋과 DAG들이 화살표로 어떻게 연결되어 있는지 전체 데이터 계보(Lineage)를 한눈에 확인할 수 있습니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **`context`** **파라미터는 선택 사항입니다:** 실행 컨텍스트(Context) 정보가 필요 없는 `@asset` 함수는 매개변수에 `context`를 선언하지 않아도 됩니다(예: 위의 `stage_one()`). 하지만 함수 내부에서 `dag_run.conf`나 `data_interval_start`(또는 Airflow 3.0의 `logical_date`) 같은 실행 메타데이터를 읽어야 한다면 매개변수에 `context`를 포함하세요.
- **명시적인** **`start_date`****가 없습니다:** `@asset`은 합리적인 기본 `start_date`를 자체적으로 설정합니다. 만약 특정 `start_date`나 세밀한 DAG 레벨 설정이 반드시 필요하다면 `@asset` 단축 문법 대신 기존의 `@dag + @task(outlets=...)` 전체 패턴을 사용하세요.
- **에셋의 기본 이름은 함수의 이름을 따릅니다:** `@asset`은 함수 이름을 기반으로 에셋 URI를 자동 생성합니다(예: 함수가 `def stage_one():`이면 에셋 이름은 `"stage_one"`). 만약 `"s3://my-bucket/..."` 같은 특정 URI 문자열이 필요하다면, 명시적으로 `Asset("s3://...")` 객체를 생성하고 `outlets`에 넣는 방식을 사용하세요. *(참고: Airflow 3.0에서는* *`@asset(uri="s3://...", schedule=...)`* *형태로 URI를 직접 지정하는 옵션도 지원하지만, 실습 환경의 요구사항에 맞춰 기본 규칙을 따르는 것이 안전합니다.)*
