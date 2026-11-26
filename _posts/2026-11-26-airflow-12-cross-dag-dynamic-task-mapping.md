---
title: "Apache Airflow 핵심 정리 (12) — Cross-DAG 의존성과 Dynamic Task Mapping"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, dynamic-task-mapping, cross-dag, expand, data-engineering]
description: "여러 DAG 간 의존성 연결 패턴과 런타임 데이터에 따라 태스크를 동적으로 복제하는 Dynamic Task Mapping(.expand)을 정리한다."
---

### The Problem (문제 상황)

![image](/assets/img/posts/airflow-12-cross-dag-dynamic-task-mapping/img-01.png)

일부 파이프라인은 여러 개의 DAG에 걸쳐 구성됩니다. 예를 들어, 전체 흐름을 제어하는 오케스트레이션(Orchestration) DAG가 실제 데이터를 처리하는 프로세싱(Processing) DAG를 실행(Trigger)시키고, 그 작업이 끝날 때까지 기다렸다가 다음 후속 작업을 이어가야 하는 경우가 있습니다. 센서(`ExternalTaskSensor` 등)를 사용해 외부 태스크의 상태를 기다릴 수도 있지만, 태스크 내부에서 다른 DAG를 직접 실행시키는 가장 직관적인 방법은 `TriggerDagRunOperator`를 사용하는 것입니다.

> **[Airflow 3.0 아키텍처 트렌드:** **`TriggerDagRunOperator`** **vs** **`Asset`****]**
>
> - **언제 무엇을 써야 할까?** 이전 강의에서 배운 `Asset`(에셋)과 `TriggerDagRunOperator`는 모두 DAG 간 의존성을 연결하지만 목적이 정반대입니다.
>   - **Asset (데이터 중심 / 느슨한 결합):** 생산자 DAG는 "나 데이터 만들었어"라고만 선언하고 누가 가져다 쓰는지 신경 쓰지 않습니다(Pub/Sub 구조). 일반적인 데이터 파이프라인 연결에 **Airflow 3.0이 가장 권장하는 방식**입니다.
>   - **TriggerDagRunOperator (제어 중심 / 강한 결합):** 부모 DAG가 자식 DAG의 이름을 명확히 지정해서 호출하고(`conf`로 파라미터도 넘기고), 끝날 때까지 기다린 뒤 다음 태스크를 이어가야 하는 **마스터-서브(Master-Sub) 워크플로우 제어** 상황에서 여전히 필수적으로 사용됩니다.

## TriggerDagRunOperator

`TriggerDagRunOperator`는 대상(Target) DAG를 트리거하고, 선택적으로 해당 DAG가 완료될 때까지 대기합니다.

```py
from airflow.providers.standard.operators.trigger_dagrun import TriggerDagRunOperator
from airflow.sdk import dag
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def cross_dag_dependency():

    TriggerDagRunOperator(
        task_id="trigger_target",
        trigger_dag_id="trigger_target_dag",
        wait_for_completion=True,    # 트리거된 대상 DAG가 끝날 때까지 대기(블로킹)
        reset_dag_run=True,          # 동일한 논리적 날짜(logical date)에 이미 실행 이력이 있다면 초기화 후 재실행
    )

cross_dag_dependency()
```

`wait_for_completion=True`로 설정하면, 대상 DAG의 실행(Run)이 최종 상태(성공 또는 실패)에 도달할 때까지 이 태스크는 실행 중(`running`) 상태를 유지합니다. 만약 대상 DAG가 실패하면, 이 트리거 태스크도 함께 실패 처리됩니다.

> **[Airflow 3.0 코드 및 기능 변경점 분석 — 핵심 변경 사항]**
>
> 1. **Standard Provider로 패키지 이동:**
>    - **Airflow 2.x:** `from airflow.operators.trigger_dagrun import TriggerDagRunOperator` (코어 내장)
>    - **Airflow 3.0:** 코어 경량화 정책에 따라 기본 오퍼레이터들이 분리되면서 `from airflow.providers.standard.operators.trigger_dagrun import TriggerDagRunOperator`로 임포트 경로가 변경되었습니다.
> 2. **`execution_date`** **파라미터 완전 삭제 →** **`logical_date`** **사용:**
>    - **Airflow 2.x:** 트리거할 대상 DAG의 실행 날짜를 지정할 때 `execution_date` 파라미터를 썼고, 이후 `logical_date`와 혼용되었습니다.
>    - **Airflow 3.0:** 레거시 용어인 `execution_date`가 완전히 제거(Removed)되었습니다. 이제 대상 DAG의 논리적 날짜를 지정할 때는 반드시 **`logical_date`** 파라미터를 사용해야 합니다.
> 3. **Logical Date 선택적(Optional) 구조로의 변화:**
>    - Airflow 3.0에서는 수동/외부 트리거 실행 시 반드시 고유한 `logical_date`를 강제하던 제약이 완화되어, `logical_date=None`인 상태에서도 여러 번 자유롭게 DAG Run을 생성할 수 있도록 내부 메타데이터 모델이 개선되었습니다(따라서 과거보다 `reset_dag_run=True` 충돌 이슈가 훨씬 줄어들었습니다).
> 4. **`deferrable=True`****를 통한 워커 슬롯 절약:**
>    - `wait_for_completion=True`를 쓰면 내부적으로 대상 DAG가 끝났는지 계속 폴링(기본 60초 간격, `poke_interval`로 조정 가능)하며 워커 슬롯을 점유합니다. 앞서 배운 센서와 마찬가지로, 대기 시간이 길다면 **`deferrable=True`** 옵션을 추가해 대기 작업을 Triggerer 프로세스에 위임하는 것이 Airflow 3.0의 모범 사례입니다.

## The Target DAG (호출 대상 DAG)

대상 DAG는 일반적인 DAG와 동일합니다. 필요할 때만(On-demand) 호출되어 실행되도록 하려면 `schedule=None`으로 설정합니다.

```py
@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def trigger_target_dag():

    @task
    def run():
        print("Triggered by cross_dag_dependency")

    run()

trigger_target_dag()
```

## Passing Configuration (설정값 및 파라미터 전달하기)

`conf` 파라미터를 통해 트리거되는 대상 DAG에 데이터를 딕셔너리 형태로 전달할 수 있습니다.

{% raw %}
```py
TriggerDagRunOperator(
    task_id="trigger_target",
    trigger_dag_id="trigger_target_dag",
    conf={"batch_date": "{{ ds }}"},   # Jinja 템플릿 사용 가능 (실행 날짜 문자열 전달)
    wait_for_completion=True,
)
```
{% endraw %}

호출된 대상 DAG에서는 `context["dag_run"].conf`를 통해 이 값을 읽어올 수 있습니다.

> **[Airflow 3.0 실무 팁: Target DAG에서** **`conf`** **읽는 방법과 주의점]**
>
> - 대상 DAG의 `@task` 함수 안에서 값을 꺼내 쓸 때는 다음과 같이 작성합니다:
>   ```py
>   from airflow.sdk import get_current_context
>
>   @task
>   def run():
>       context = get_current_context()
>       batch_date = context["dag_run"].conf.get("batch_date")
>       print(f"전달받은 날짜: {batch_date}")
>   ```
>
>

>   *(또는 함수 인자로* *`def run(**context):`**나* *`def run(dag_run=None):`**을 선언해 바로 꺼낼 수도 있습니다.)*
>

> - **Airflow 3.0의** **{% raw %}`{{ ds }}`{% endraw %}** **주의사항:** Airflow 3.0에서는 이벤트 기반 트리거나 수동 트리거의 경우 `logical_date`가 기본으로 설정되지 않을 수(`None`) 있습니다. 만약 부모 DAG가 스케줄 없이 수동 실행된 상태에서 {% raw %}`{{ ds }}`{% endraw %}를 참조하면 값이 비어 있을 수 있으므로, 스케줄이 있는 배치 DAG에서 실행하거나 {% raw %}`{{ dag_run.run_id }}`{% endraw %} 등을 함께 활용하는 것이 안전합니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **트리거가 실행되기 전에 대상 DAG가 반드시 존재해야 합니다:** 만약 대상 DAG 파일이 아직 스케줄러/DAG 파서에 의해 파싱되지 않았거나 오타가 있다면, 트리거 태스크는 `DagNotFound` 에러를 내며 실패합니다. 트리거를 실행하기 전에 두 DAG를 모두 먼저 배포(등록)하세요. *(또한 대상 DAG가 UI에서* ***Unpause(활성화)*** *상태여야 트리거된 후 실제로 태스크가 돌아갑니다!)*
- **`wait_for_completion=False`****(기본값)는 '실행 요청 후 즉시 종료(Fire-and-forget)' 방식입니다:** 대상 DAG가 이후에 성공하든 실패하든 상관없이, 대상 DAG의 실행(Run)이 생성되자마자 트리거 오퍼레이터는 즉시 성공(`success`)을 반환하고 끝나버립니다. 순차적 보장이 필요하다면 반드시 `wait_for_completion=True`를 명시해야 합니다.
- **순환 트리거(Circular triggers)는 무한 루프를 유발합니다:** DAG A가 DAG B를 트리거하고, 다시 DAG B가 DAG A를 트리거하도록 잘못 설계하면 무한 연쇄 실행에 빠집니다. 구현하기 전에 항상 전체 트리거 호출 그래프를 먼저 그려보고 확인하세요.

## Dynamic Task Mapping (동적 태스크 매핑)

### The Problem (문제 상황)

때로는 DAG 내에서 실행해야 할 태스크의 개수를 실제로 실행되는 시점(Runtime)이 되기 전까지는 알 수 없는 경우가 있습니다. 예를 들어, 외부 API에서 가져온 목록의 항목마다 파일 하나씩을 처리해야 하거나, 쿼리 결과로 반환된 파티션(Partition)마다 각각의 데이터 변환 작업을 실행해야 할 수 있습니다. 항목마다 태스크를 일일이 하드코딩(고정)해 두는 방식은 목록의 개수가 바뀔 때마다 동작하지 않거나 코드를 수정해야 하는 한계가 있습니다.

> **[배경 지식: 과거(Airflow 1.x ~ 2.2) 방식과의 차이점]**
>
> - Dynamic Task Mapping이 없던 시절에는 DAG 파일 최상단(Top-level)에서 DB를 조회하거나 API를 호출해 파이썬 `for` 루프로 태스크를 생성하는 안티패턴이 흔했습니다. 하지만 Airflow는 몇 초마다 DAG 파일을 파싱(Parsing)하기 때문에, 이렇게 작성하면 스케줄러에 엄청난 부하가 걸렸습니다.
> - 반면 `.expand()`를 사용하는 동적 태스크 매핑은 파싱 시점이 아니라 **앞선 태스크가 실행을 마친 런타임 시점**에 XCom 결과를 보고 태스크를 복제하므로 스케줄러 부하 없이 안전하게 병렬 처리가 가능합니다.

## `expand()` 사용하기

동적 태스크 매핑을 사용하면 단일 `@task` 함수가 런타임에 여러 개의 병렬 태스크 인스턴스(Task Instances)로 확장(복제)될 수 있습니다. 태스크 함수를 직접 호출(`process_item(...)`)하는 대신 **`.expand()`** 메서드를 사용하세요.

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def dynamic_task_mapping():

    @task
    def get_items():
        return ["item_a", "item_b", "item_c"]

    @task
    def process_item(item):
        print(f"Processing: {item}")

    # get_items()가 반환한 리스트의 원소 개수만큼 process_item 태스크가 복제됨
    process_item.expand(item=get_items())

dynamic_task_mapping()
```

이 코드는 런타임에 `get_items`가 반환한 요소마다 하나씩, 총 3개의 태스크 인스턴스(`process_item[0]`, `process_item[1]`, `process_item[2]`)를 동적으로 생성합니다.

> **[Airflow 3.0 코드 변경점 및 핵심 확장 문법:** **`.partial()`****]**
>
> 1. **Task SDK 임포트 (****`from airflow.sdk import dag, task`****):**
>    - 이전 강의들과 마찬가지로 Airflow 2.x의 `airflow.decorators` 대신 Airflow 3.0의 `airflow.sdk`에서 `dag`와 `task`를 가져옵니다.
> 2. **고정 인자와 동적 인자를 함께 쓸 때는** **`.partial()`** **결합:**
>    - 강의안에는 인자가 `item` 하나뿐이지만, 실무에서는 모든 복제본에 똑같이 들어갈 고정값(예: 환경 설정, 공통 경로)과 각각 다르게 들어갈 리스트 값(`item`)을 함께 넘겨야 할 때가 많습니다. 이때는 `.partial()`과 `.expand()`를 체이닝해서 사용합니다.
>
>    ```py
>    @task
>    def process_item(env, item):
>        print(f"[{env}] Processing: {item}")
>
>    # env="prod"는 모든 태스크에 고정, item만 리스트 원소별로 매핑
>    process_item.partial(env="prod").expand(item=get_items())
>    ```
> 3. **TaskGroup 단위 매핑 및 필터링 (****`.map()`****):**
>    - 단일 `@task`뿐만 아니라 여러 태스크를 묶은 `@task_group` 전체에도 `.expand()`를 적용해 서브 파이프라인 통째로 병렬 복제할 수 있으며, 중간에 데이터를 변환하거나 건너뛸(`AirflowSkipException`) 때는 `get_items().map(변환함수)`를 체이닝하여 워커 슬롯 낭비 없이 전처리할 수 있습니다.

## How It Works (동작 원리)

- `get_items()`가 리스트(List)를 반환하면, Airflow는 이를 "매핑된 값(Mapped value)"이라고 부릅니다.
- `.expand(item=...)`는 리스트의 각 요소(Element)마다 `process_item`을 한 번씩 호출하라고 Airflow에게 지시합니다.
- 매핑되어 생성된 인스턴스들은 병렬로 동시에 실행됩니다 (단, 워커 및 Pool 리소스 제한 범위 내에서 동작).
- 각 태스크 인스턴스는 리스트의 요소 하나를 자신의 `item` 인자(Argument)로 전달받습니다.

## Viewing Mapped Tasks in the UI (UI에서 매핑된 태스크 확인하기)

Airflow 웹 UI에서 매핑된 태스크는 `process_item [3]`과 같이 대괄호 안에 숫자가 적힌 하나의 요약 행(Summary row)으로 표시됩니다. 이를 클릭하여 펼치면 각각의 인덱스(`[0]`, `[1]` 등)가 붙은 개별 인스턴스 상태와 개별 실행 로그(Log)를 확인할 수 있습니다.

> **[Airflow 3.0 UI 개선 및** **`map_index_template`** **활용 팁]**
>
> - **Airflow 3.0 (React 기반 신규 UI):** 기존의 Grid 뷰와 Graph 뷰가 통합 및 개편되면서, 수백 개의 매핑된 태스크 인스턴스가 생성되더라도 상태별(Success, Failed, Running) 필터링과 로그 탐색 속도가 Airflow 2.x 대비 훨씬 빨라졌습니다.
> - **인덱스 숫자 대신 의미 있는 이름 붙이기 (****`map_index_template`****):** UI에서 `process_item[0]`, `process_item[1]`처럼 숫자로만 보이면 어떤 아이템에서 에러가 났는지 한눈에 알기 어렵습니다. {% raw %}`@task(map_index_template="{{ my_custom_name }}")`{% endraw %} 옵션을 사용하면 UI 목록에 `[0]`, `[1]` 대신 `item_a`, `item_b`처럼 실제 처리 중인 데이터 이름이 직접 표시되도록 지정할 수 있습니다.

## Common Pitfalls (자주 발생하는 실수 및 주의사항)

- **반환되는 리스트는 반드시 직렬화 가능(Serializable)해야 합니다:** 상위 태스크(`get_items`)의 반환값은 메타데이터 DB의 **XCom**에 저장됩니다. 따라서 문자열(String), 숫자(Number), 딕셔너리(Dict)로 구성된 리스트는 정상 작동하지만, 커스텀 파이썬 클래스 객체나 DB 커넥션 객체 등은 XCom에 직렬화할 수 없어 에러가 발생합니다.
- **너무 큰 리스트는 과도한 태스크 인스턴스를 생성합니다:** 한 번에 10,000개의 매핑된 인스턴스를 생성하면 스케줄러(와 Airflow 3.0의 API 서버)에 과부하가 걸립니다. *(참고: Airflow는 안전을 위해* *`max_map_length`* *설정값으로 최대 매핑 개수를 기본* ***1,024개****로 제한하고 있습니다. 이를 초과하면* *`UnmappableXComLengthPushed`* *에러가 발생합니다.)* 대용량 데이터셋을 처리해야 한다면 먼저 입력 리스트를 적당한 크기(Chunk/Batch)로 묶어서 매핑하세요.
- **`expand()`****는 반드시 키워드 인자(Keyword arguments)를 받습니다:** `process_item.expand(item=...)`가 동작하는 이유는 `item=`이라는 키워드가 `def process_item(item):` 함수 정의의 파라미터 이름과 정확히 일치하기 때문입니다. 위치 인자(`process_item.expand(get_items())`)로 넣으면 에러가 발생하며, 파라미터 이름이 정확히 일치해야 합니다.
