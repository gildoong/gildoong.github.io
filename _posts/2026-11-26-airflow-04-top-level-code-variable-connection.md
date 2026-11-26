---
title: "Apache Airflow 핵심 정리 (4) — 최상위 코드 안티패턴, Variable, Connection"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, variable, connection, best-practices, data-engineering]
description: "DAG 파싱 부하를 유발하는 최상위 코드 안티패턴과 Airflow 3.x 기준 Variable·Connection 안전 사용법을 정리한다."
---

## "최상위 코드"란 무엇인가

Airflow의 DAG Processor는 몇 초에 한 번씩 모든 DAG 파일을 파싱합니다. 파싱한다는 건 파이썬이 그 파일을 모듈로 import한다는 뜻입니다. import 시점에 실행되는 코드, 즉 `@task`나 함수 본문 바깥에 있는 코드는 파싱할 때마다 매번 실행됩니다.

```py
from airflow.sdk import dag, task, Variable

# 주의: 이 세 줄이 파싱할 때마다 실행됩니다
env = Variable.get("environment")         # 메타데이터 DB로 가는 네트워크 호출
conn = get_db_connection("postgres_prod") # DB 커넥션을 엶
data = requests.get("https://api/config") # HTTP 호출

@dag(schedule="@daily")
def my_dag():
    @task
    def process():
        # 태스크가 실행될 때만 돌아갑니다 — 올바른 위치
        ...
```

파일을 파싱할 때마다 메타데이터 DB로 네트워크 호출이 나가고, 데이터베이스 커넥션이 열리고, HTTP 요청이 날아갑니다. DAG 파일이 50개이고 파싱 주기가 몇 초라면 시간당 수천 번의 불필요한 호출이 쌓입니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 파싱 주체는 스케줄러가 아니라 **DAG Processor**입니다. 느려지거나 타임아웃이 나는 쪽도 DAG Processor입니다(`[dag_processor] dag_file_processor_timeout`, 기본 50초). 스케줄링 루프 자체는 영향을 받지 않지만 DAG가 갱신되지 않습니다.

## 해결책: 로직을 태스크 안으로 옮기기

```py
from airflow.sdk import dag, task

@dag(schedule="@daily")
def my_dag():
    @task
    def process():
        # 태스크 실행 중에만 돌아갑니다
        from airflow.sdk import Variable
        env = Variable.get("environment")
        ...
```

또는

{% raw %}
```py
@dag(schedule="@daily")
def my_dag():
    @task
    def process(env=None):
        print(f"Running in: {env}")

    # Jinja는 파싱 시점이 아니라 실행 시점에 값을 채웁니다
    process(env="{{ var.value.environment }}")
```
{% endraw %}

> **버전 업데이트 (Airflow 3.x)**
>
> 첫 번째 예제의 import도 `airflow.models`에서 `airflow.sdk`로 바뀌었습니다(위에 반영했습니다). 태스크 안이라 해도 ORM 경로는 막혀 있어서, 2.x 코드를 그대로 옮기면 런타임에 실패합니다.
>
> {% raw %}`{{ var.value.environment }}`{% endraw %} Jinja 방식은 3.x에서도 그대로 동작합니다. 템플릿은 워커에서 태스크를 실행하기 직전에 평가되고, 값은 API 서버를 거쳐 들어옵니다. 파싱 시점에는 아무 일도 일어나지 않으므로 두 방법 중에서는 이쪽이 더 안전합니다.

## 흔한 함정

- **최상위에서** **`Variable.get()`** — 파싱할 때마다 값을 가지러 나갑니다.
- **최상위에서** **`BaseHook.get_connection()`** — 같은 문제입니다.
- **최상위에서 무거운 import (****`pandas`****,** **`torch`****)** — 파싱이 느려지고 처리량이 떨어집니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 본문에는 없지만 3.x에서는 최상위 코드에서 `datetime.now()`처럼 파싱할 때마다 값이 달라지는 코드를 쓰는 것이 더 위험해졌습니다. DAG 버저닝(`dag_version`)이 들어오면서 파싱 결과가 달라질 때마다 새 버전으로 기록될 수 있기 때문입니다. `[dag_processor] dag_version_inflation_check_level` 설정이 이런 상황을 경고해 줍니다.

---

# Variables and Connections

## 변수 (Variables)

Airflow 변수는 메타데이터 데이터베이스에 저장되는 키-값 쌍입니다. DAG 코드를 다시 배포하지 않고 바꿔야 하는 설정값에 쓰면 좋습니다.

변수는 UI(Admin → Variables)나 CLI로 설정합니다.

```bash
airflow variables set course_env learning
```

태스크 안에서 읽습니다.

```py
from airflow.sdk import Variable

@task
def read_config():
    # 모듈 최상위가 아니라 태스크 안에서
    env = Variable.get("course_env", default="default")
    print(f"Environment: {env}")
```

> **버전 업데이트 (Airflow 3.x)**
>
> 두 가지가 바뀌었습니다.
>
> **1. import 경로** — `from airflow.models import Variable`은 3.x에서 쓸 수 없습니다. `from airflow.sdk import Variable`로 바꿔야 합니다. 태스크 실행 프로세스에서는 ORM 접근이 막혀 있어서 `airflow.models` 쪽을 쓰면 `RuntimeError: Direct database access via the ORM is not allowed in Airflow 3.0`이 납니다.
>
> **2. 기본값 인자 이름** — `default_var`가 **`default`**로 바뀌었습니다. 시그니처가 `Variable.get(key, default=NOTSET, deserialize_json=False)`입니다. 2.x 코드를 그대로 옮기면 `TypeError`가 나므로 호출부를 함께 고쳐야 합니다.
>
> ```py
> # 2.x
> Variable.get("course_env", default_var="default")
>
> # 3.x
> Variable.get("course_env", default="default")
> ```
>
> CLI(`airflow variables set/get/list/delete/import/export`)와 UI 경로는 그대로입니다.

## 커넥션 (Connections)

커넥션은 외부 시스템의 접속 정보를 저장합니다. DAG 코드에 적는 `conn_id`가 저장소에 등록된 커넥션 이름을 가리키므로, 자격 증명이 DAG 코드에 노출되지 않습니다.

커넥션도 UI(Admin → Connections)나 CLI로 설정합니다.

```bash
airflow connections add my_db --conn-type postgres --conn-host localhost
```

태스크 안에서 읽습니다.

```py
from airflow.sdk import BaseHook

@task
def read_conn():
    conn = BaseHook.get_connection("my_db")
    print(f"Host: {conn.host}, Schema: {conn.schema}")
```

> **버전 업데이트 (Airflow 3.x)**
>
> import 경로가 `from airflow.hooks.base import BaseHook`에서 `from airflow.sdk import BaseHook`으로 바뀌었습니다. 옛 경로도 아직 import는 되지만 내부적으로 `airflow.sdk.bases.hook`을 가리키는 deprecated 통로입니다.
>
> 사용법(`BaseHook.get_connection(conn_id)`)과 반환되는 `Connection` 객체의 속성(`host`, `schema`, `login`, `password`, `port`, `extra`)은 그대로입니다. 다만 값을 가져오는 경로가 DB 직접 조회에서 API 서버 경유로 바뀌었습니다.
>
> CLI(`airflow connections add/get/list/test/...`)도 그대로입니다.

## 흔한 함정

- **모듈 최상위에서** **`Variable.get()`** — 파싱할 때마다 조회가 일어납니다. 반드시 태스크 안에 넣으세요.
- **변수가 없으면 예외가 납니다** — `Variable.get("key", default="fallback")`으로 안전한 기본값을 주세요.
- **비밀값을 변수에 저장하는 것** — 자격 증명이나 민감한 정보는 커넥션을 쓰세요.

> **버전 업데이트 (Airflow 3.x)**
>
> 없는 변수를 조회했을 때 나는 예외가 달라졌습니다. 2.x의 `airflow.models.Variable`은 `KeyError`를 던졌지만, 3.x의 `airflow.sdk.Variable`은 `AirflowRuntimeError`(`ErrorType.VARIABLE_NOT_FOUND`)를 던집니다. `except KeyError:`로 감싸 둔 2.x 코드는 3.x에서 예외를 잡지 못합니다.

> **버전과 무관한 정정**
>
> 원문의 "변수는 메타데이터 DB에 평문(plain text)으로 저장된다"는 설명은 정확하지 않습니다. Airflow는 변수 값을 Fernet 키로 암호화해서 저장합니다(`variable` 테이블의 `is_encrypted` 컬럼, `get_val()`에서 복호화). 2.x와 3.x 모두 마찬가지입니다.
>
> 그래도 자격 증명에 커넥션을 쓰라는 결론 자체는 맞습니다. 이유가 다를 뿐입니다. 변수는 UI와 CLI에서 값을 그대로 꺼내 볼 수 있고(키 이름에 `password`, `secret` 같은 단어가 들어갈 때만 마스킹됩니다), 로그에도 쉽게 흘러 나옵니다. 반면 커넥션은 비밀번호 필드를 따로 다루고 외부 시크릿 백엔드와도 연동됩니다.

---

**이 단원의 실습:** 편집할 파일은 `exercises/variables_connections.py`이고, `read_config()` 안의 `raise NotImplementedError`를 지우고 주석에 적힌 세 줄을 살리면 됩니다.

```py
    @task
    def read_config():
        from airflow.sdk import Variable
        value = Variable.get("course_env")
        print(f"Environment: {value}")
```

실습 파일의 주석에는 "스케줄러가 30초마다 이 파일을 파싱한다"고 적혀 있는데, 3.x에서 파싱하는 주체는 DAG Processor입니다. 30초라는 주기(`[dag_processor] min_file_process_interval`)는 맞습니다.
