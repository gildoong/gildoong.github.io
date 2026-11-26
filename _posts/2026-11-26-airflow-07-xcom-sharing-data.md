---
title: "Apache Airflow 핵심 정리 (7) — XCom과 태스크 간 데이터 공유"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, xcom, taskflow-api, data-engineering]
description: "태스크 간 소규모 메타데이터를 전달하는 XCom의 동작 원리, TaskFlow 자동 XCom, 대용량 데이터 안티패턴을 정리한다."
---

### 문제 정의 (The Problem)

DAG 내의 태스크(Task)들은 서로 격리된 작업 단위입니다. 하지만 데이터 파이프라인의 단계들이 완전히 독립적인 경우는 드뭅니다. 추출(Extract) 태스크가 데이터를 생성하면, 변환(Transform) 태스크가 이를 소비해야 하고, 적재(Load) 태스크는 그 결과물을 필요로 합니다. 그렇다면 태스크들은 어떻게 서로 데이터를 주고받을 수 있을까요?

![image](/assets/img/posts/airflow-07-xcom-sharing-data/img-01.png)

### XCom (Cross-Communication)

Airflow는 태스크 간에 데이터를 공유하기 위해 **XCom**이라는 메커니즘을 제공합니다. XCom을 사용하면 태스크 실행 중에 소량의 데이터를 푸시(push, 저장)하고 풀(pull, 조회)할 수 있습니다.

한 태스크가 값을 반환(TaskFlow API 방식)하거나 명시적으로 `xcom_push`를 호출하여 결과를 밀어 넣으면, 다른 태스크가 `xcom_pull`을 통해 그 값을 가져옵니다.

### 암시적 XCom, TaskFlow API (Implicit XCom, TaskFlow API)

가장 깔끔하고 권장되는 방식입니다. `@task` 데코레이터가 붙은 함수에서 단순히 값을 `return`하고, 이를 다음 태스크의 인자(argument)로 전달하기만 하면 됩니다. Airflow가 내부적으로 push와 pull 과정을 자동으로 처리합니다.

```py
from airflow.sdk import dag, task

@dag(schedule="@daily")
def pipeline():

    @task
    def extract():
        return {"rows": 42, "source": "api"}   # 자동으로 push됨

    @task
    def transform(data):                       # 자동으로 pull됨
        return {**data, "processed": True}

    @task
    def load(data):
        print(f"Loading {data['rows']} rows")

    load(transform(extract()))

pipeline()
```

> **Airflow 3.0 변경 사항**
>
> - **새로운 Task SDK 도입 (****`from airflow.sdk import ...`****)**: 위 예제 코드 첫 줄에 이미 반영되어 있는 부분입니다. Airflow 2.x에서는 `from airflow.decorators import dag, task`를 주로 사용했으나, Airflow 3.0부터는 완전히 분리된 경량 패키지인 `airflow.sdk`에서 `dag`, `task` 등을 임포트하는 것이 새로운 표준이 되었습니다.

### 명시적 XCom, Push와 Pull (Explicit XCom, Push and Pull)

여러 개의 이름(key)으로 데이터를 나누어 저장해야 하거나, 함수의 `return` 문을 사용하지 않고 태스크 내부 코드 중간에서 직접 값을 푸시하고 싶을 때 사용합니다.

```py
from airflow.sdk import dag, task

@dag(schedule="@daily")
def pipeline():

    @task(multiple_outputs=True)
    def task_1(**context):
        # 여러 개의 키를 각각의 이름으로 분리하여 push
        return {"key1": "value1", "key2": "value2"}

    @task
    def task_2(**context):
        key1 = context["ti"].xcom_pull(task_ids="task_1", key="key1")
        key2 = context["ti"].xcom_pull(task_ids="task_1", key="key2")
        all_data = context["ti"].xcom_pull(task_ids="task_1", key="return_value")

    # 주의: 명시적 pull을 사용할 때는 아래와 같이 태스크 실행 순서(의존성)를 직접 연결해 주어야 합니다.
    t1 = task_1()
    t2 = task_2()
    t1 >> t2

pipeline()
```

> **Airflow 3.0 변경 사항 및 강의안 코드 보완**
>
> 1. **Task Execution Interface (내부 아키텍처의 변화)**: 코드 문법(`context["ti"].xcom_pull`)은 2.x와 동일하지만 내부 동작 방식이 완전히 바뀌었습니다. Airflow 3.0부터는 보안과 격리를 위해 **태스크(Worker)가 메타데이터 DB에 직접 접근(Direct DB Access)하는 것이 전면 차단**되었습니다. 따라서 `xcom_pull`이나 `xcom_push`를 호출하면 워커가 DB에 직접 쿼리를 날리는 대신, 새로 도입된 Task Execution API (내부 RPC/HTTP 통신)를 통해 API 서버를 거쳐 안전하게 XCom 데이터를 주고받습니다.
> 2. **컨텍스트(Context) 가져오기**: `*context`를 인자로 받는 대신, `from airflow.sdk import get_current_context`를 임포트하여 함수 내부에서 `context = get_current_context()`로 호출하는 방식도 깔끔하게 사용할 수 있습니다.
> 3. **코드 오류 보완**: 원본 강의안 마지막 줄에는 `task_2()`만 호출되어 있는데, 이 경우 `task_1`이 DAG에 등록되지 않거나 실행 순서가 보장되지 않습니다. 명시적 `xcom_pull`을 쓸 때는 TaskFlow가 의존성을 자동으로 추론하지 못하므로 `task_1() >> task_2()` 형태로 의존성을 명시해 주어야 정상 동작합니다.

### XCom 저장소 (XCom Storage)

XCom 데이터는 기본적으로 Airflow의 메타데이터 데이터베이스(Metadata DB)에 저장됩니다. 이는 다음을 의미합니다.

- 모든 XCom 값은 push 될 때 직렬화(Serialize)되어 DB에 기록됩니다.
- pull 할 때는 다시 DB로부터 값을 읽어와 역직렬화합니다.
- 메타데이터 DB는 대용량 데이터(Payload)를 처리하도록 설계되지 않았습니다.

더 큰 데이터셋을 다루기 위해, Airflow는 **오브젝트 스토리지 백엔드(S3, GCS, Azure Blob 등)** 설정을 지원합니다. 이를 활용하면 실제 XCom 데이터는 외부 스토리지에 파일 형태로 저장되고, 메타데이터 DB에는 해당 파일의 참조 경로(Reference)만 가볍게 보관됩니다.

> **🔄 Airflow 3.0 변경 사항**
>
> - **Common IO 및 Object Storage (****`ObjectStoragePath`****) 활용**: 예전에는 대용량 데이터를 넘기기 위해 무거운 커스텀 XCom 백엔드(Custom XCom Backend)를 복잡하게 설정해야 했습니다. 하지만 최신 Airflow(2.8+ 도입, 3.0에서 본격 표준화)에서는 내장된 **Airflow Object Storage(****`ObjectStoragePath`****)** 기능을 제공합니다. XCom 설정 자체를 건드리지 않고도, 태스크에서 S3나 GCS 경로 객체(`ObjectStoragePath("s3://my-bucket/data.parquet")`)를 생성해 데이터를 쓴 뒤 그 **경로 객체 자체를 XCom으로 return**하면, 다음 태스크에서 마치 로컬 파일처럼 바로 읽어들일 수 있어 아키텍처가 훨씬 단순해졌습니다.
> - **JSON 직렬화 강제 (Pickle 완전 제거)**: 보안상의 이유로 Airflow 3.0에서는 `enable_xcom_pickling` 옵션이 완전히 삭제되었습니다. 이제 모든 XCom 데이터는 반드시 JSON 직렬화가 가능해야 하며, 커스텀 클래스의 경우 별도의 직렬화 메서드(`serialize`/`deserialize`)나 Pydantic 모델을 활용해야 합니다.

### 흔히 하는 실수들 (Common Pitfalls)

- **XCom을 통해 대용량 데이터 전달하기**: XCom은 ID, 개수(counts), 파일 경로, 상태 문자열 같은 **작은 값**을 위한 것입니다. Pandas DataFrame이나 거대한 JSON 데이터를 직접 넘기면 메타데이터 DB가 비대해지고 스케줄러/API 서버 속도가 느려집니다. 데이터 자체 대신 **파일 경로(또는** **`ObjectStoragePath`****)를 전달**하고, 다음 태스크가 해당 경로에서 파일을 직접 읽도록 설계하세요.
- **잘못된** **`task_ids`****로 Pull 시도하기**: 만약 태스크가 `TaskGroup` 내부에 속해 있다면, 해당 태스크의 전체 `task_ids`에는 그룹 접두사(prefix)가 포함됩니다(예: `"group.task_1"`). 이를 누락하면 값을 가져오지 못하고 `None`이 반환됩니다.
- **`multiple_outputs=True`** **설정 누락하기**: 이 옵션을 켜지 않고 딕셔너리(dict)를 반환하면, 딕셔너리의 각 항목이 개별 키로 나뉘어 저장되는 것이 아니라, 딕셔너리 전체가 `return_value`라는 단일 키 하나에 통째로 저장됩니다.

### 요약: Airflow 3.0 기준 XCom 핵심 변화 한눈에 보기

| **구분** | **Airflow 2.x** | **Airflow 3.0** |
| --- | --- | --- |
| **패키지 임포트** | `from airflow.decorators import dag, task` | `from airflow.sdk import dag, task` (Task SDK 표준화) |
| **DB 접근 방식** | 워커(Worker)가 메타데이터 DB에 직접 연결하여 XCom 읽기/쓰기 | 워커의 직접 DB 접근 차단. **Task Execution API**를 통해 통신 |
| **직렬화 (Serialization)** | JSON 기본, 설정에 따라 Pickle 허용 (`enable_xcom_pickling`) | **Pickle 완전 제거**. JSON 직렬화 및 공식 Serializer만 허용 |
| **대용량 데이터 처리** | 주로 Custom XCom Backend를 구축하여 우회 | **`ObjectStoragePath`** 객체를 직접 반환하거나 Asset(구 Dataset) 기능 활용 권장 |
