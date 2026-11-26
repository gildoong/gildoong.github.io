---
title: "Apache Airflow 핵심 정리 (5) — 내장 Operator, Hook, Custom Hook"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, operator, hook, custom-hook, data-engineering]
description: "Bash·Python 등 내장 오퍼레이터와 외부 시스템 연결을 추상화하는 Hook 및 Custom Hook 작성법을 정리한다."
---

## 오퍼레이터란 무엇인가

오퍼레이터는 태스크가 **무엇을 하는지**를 정의합니다. 태스크의 로직을 담은 파이썬 클래스이고, `execute()` 메서드를 구현합니다. 워커가 태스크를 실행할 때 호출하는 진입점이 바로 이 메서드입니다.

```py
# 내부적으로 모든 @task는 PythonOperator입니다
from airflow.sdk import BaseOperator

class MyOperator(BaseOperator):
    def execute(self, context):
        print("Running task")
```

> **버전 업데이트 (Airflow 3.x)**
>
> `BaseOperator`의 위치가 바뀌었습니다. 2.x의 `from airflow.models.baseoperator import BaseOperator`(또는 `from airflow.models import BaseOperator`) 대신 `from airflow.sdk import BaseOperator`를 씁니다. 원문 예제에는 import 줄이 없어서 위에 추가해 두었습니다.
>
> 옛 경로도 아직 동작하며 실제로는 `airflow.sdk.bases.operator`를 가리킵니다. `execute(self, context)` 구조 자체는 그대로입니다.

오퍼레이터는 세 종류로 나뉩니다.

- **액션 오퍼레이터** — 특정 동작을 수행합니다. 파이썬 함수 실행, Bash 명령 실행, API 호출 같은 것들입니다. 예: `PythonOperator`, `BashOperator`.
- **트랜스퍼 오퍼레이터** — 시스템 사이에서 데이터를 옮깁니다. 예: `S3ToGCSOperator`.
- **센서 오퍼레이터** — 외부 조건이 충족될 때까지 기다립니다. 예: `FileSensor`, `ExternalTaskSensor`.

> **버전 업데이트 (Airflow 3.x)**
>
> 분류 자체는 그대로지만, 예시로 든 오퍼레이터들의 위치가 전부 바뀌었습니다. 3.x에서는 기본 오퍼레이터가 코어에서 빠져 provider 패키지로 옮겨 갔습니다.
>
> | 오퍼레이터 | 2.x 경로 | 3.x 경로 |
> | --- | --- | --- |
> | `PythonOperator` | `airflow.operators.python` | `airflow.providers.standard.operators.python` |
> | `BashOperator` | `airflow.operators.bash` | `airflow.providers.standard.operators.bash` |
> | `EmptyOperator` | `airflow.operators.empty` | `airflow.providers.standard.operators.empty` |
> | `FileSensor` | `airflow.sensors.filesystem` | `airflow.providers.standard.sensors.filesystem` |
> | `ExternalTaskSensor` | `airflow.sensors.external_task` | `airflow.providers.standard.sensors.external_task` |
>
> 트랜스퍼 오퍼레이터는 원래부터 provider 패키지에 있었으므로 달라진 게 없습니다. 해당 provider를 설치해야 쓸 수 있다는 점도 같습니다.

## `BashOperator`

Bash 명령을 서브프로세스로 실행합니다.

```py
from airflow.providers.standard.operators.bash import BashOperator
from airflow.sdk import dag
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    run_script = BashOperator(
        task_id="run_script",
        bash_command="echo 'Hello from Bash' && date",
    )

pipeline()
```

이 예제는 이미 3.x 경로(`airflow.providers.standard.operators.bash`)를 쓰고 있어서 그대로 두면 됩니다.

## `PythonOperator`

파이썬 호출 가능 객체를 실행합니다. `@task`가 결국 이것으로 변환됩니다.

```py
from airflow.providers.standard.operators.python import PythonOperator

def my_function():
    print("Hello from Python")

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    run_python = PythonOperator(
        task_id="run_python",
        python_callable=my_function,
    )

pipeline()
```

> **버전 업데이트 (Airflow 3.x)**
>
> 원문의 `from airflow.operators.python import PythonOperator`를 provider 경로로 고쳤습니다. 같은 파일 안에서 `BashOperator`는 3.x 경로를, `PythonOperator`는 2.x 경로를 쓰고 있어서 둘이 어긋나 있던 부분입니다.

## `@task`는 `PythonOperator`에 입힌 설탕

아래 두 형태는 기능상 같습니다. `@task`가 요즘 쓰는 방식이고 권장됩니다.

```py
# 요즘 방식 — TaskFlow API
@task
def process():
    print("Processing")

# 고전적인 방식 — PythonOperator
PythonOperator(task_id="process", python_callable=lambda: print("Processing"))
```

새로 만드는 DAG라면 `@task`를 쓰세요. `@task`가 노출하지 않는 파라미터를 세밀하게 조정해야 하거나, TaskFlow 대응이 없는 provider 오퍼레이터를 쓸 때는 고전적인 오퍼레이터를 쓰면 됩니다.

> **버전 업데이트 (Airflow 3.x) — 본문에 없는 내용**
>
> 마지막 문단의 "TaskFlow 대응이 없을 때" 기준이 예전보다 느슨해졌습니다. 자주 쓰는 오퍼레이터는 `@task`의 변형으로도 제공되기 때문입니다. 설치된 3.3.2에서 쓸 수 있는 것들입니다.
>
> ```py
> @task.bash              # BashOperator 대신, 반환한 문자열이 실행됩니다
> def run_script():
>     return "echo 'Hello from Bash' && date"
>
> @task.branch            # BranchPythonOperator
> @task.short_circuit     # ShortCircuitOperator
> @task.virtualenv        # PythonVirtualenvOperator
> @task.external_python   # ExternalPythonOperator
> @task.sensor            # 센서를 함수로 작성
> ```
>
> 3.x에서 추가된 `@task.run_if` / `@task.skip_if`도 있습니다. 조건을 붙여 태스크 실행 여부를 결정하는 데코레이터로, 이것만을 위해 분기 태스크를 따로 만들 필요가 없어집니다.

---

## 실습

```py
from datetime import datetime
from airflow.sdk import dag
from airflow.providers.standard.operators.bash import BashOperator
from airflow.providers.standard.operators.python import PythonOperator

def say_hello():
    print("Hello from Python")

@dag(
    schedule="@daily",
    start_date=datetime(2024, 1, 1),
    catchup=False,
)
def builtin_operators():
    bash_task = BashOperator(task_id="bash_task", bash_command='echo "Hello from Bash"')

    python_task = PythonOperator(task_id="python_task", python_callable=say_hello)

    bash_task >> python_task
    # Note: classic operators are already instances — use >> directly,
    # not bash_task() >> python_task() like with @task decorators.

builtin_operators()
```

# Built-in Hooks

## 훅이란 무엇인가

훅은 외부 시스템과의 연결을 관리하는 인터페이스입니다. 인증, 세션 관리, 그 밖의 연결 관련 처리를 맡습니다. 주로 오퍼레이터 안에서 쓰여서 데이터베이스나 API 같은 서비스와의 연동을 간단하게 만들어 줍니다.

```txt
오퍼레이터 (무엇을 할지) → 훅 (어떻게 연결할지) → 외부 시스템
```

핵심은 이겁니다. 자격 증명은 DAG 코드에 하드코딩하지 않고 Airflow 커넥션에 저장합니다(UI의 Admin → Connections). 훅은 `conn_id`로 커넥션을 읽어 와서 나머지를 알아서 처리합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 훅이 커넥션을 가져오는 경로가 바뀌었습니다. 2.x에서는 훅이 메타데이터 DB를 직접 조회했지만, 3.x에서는 Task SDK가 API 서버를 거칩니다(`BaseHook.get_connection` → `Connection.get` → Execution API). 워커에 DB 접속 정보를 둘 필요가 없어졌습니다.
>
> 코드에서 쓰는 방식은 똑같아서 `conn_id`를 넘기는 패턴은 그대로입니다.

## 내장 훅 예시

- **데이터베이스 훅:** `PostgresHook`, `MySqlHook`, `MongoHook`
- **클라우드 훅:** `S3Hook`, `GCSHook`, `AzureBlobStorageHook`
- **API 훅:** `HttpHook` — REST API에 HTTP 요청을 보낼 때 씁니다

> **버전 업데이트 (Airflow 3.x)**
>
> 여기 나열된 훅들은 원래부터 provider 패키지에 있었으므로 경로가 달라지지 않았습니다. 다만 3.x에서는 provider를 설치하지 않으면 쓸 수 없다는 점이 더 분명해졌습니다. 이 코스에는 `apache-airflow-providers-http`와 `apache-airflow-providers-cncf-kubernetes`가 설치되어 있고, `PostgresHook`이나 `S3Hook`을 쓰려면 각각 `apache-airflow-providers-postgres`, `apache-airflow-providers-amazon`을 따로 설치해야 합니다.
>
> 한편 `BaseHook`을 상속해 직접 훅을 만들 때의 import 경로는 바뀌었습니다. `from airflow.hooks.base import BaseHook` 대신 `from airflow.sdk import BaseHook`을 씁니다.

## HttpHook 예제

```py
from airflow.providers.http.hooks.http import HttpHook
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    @task
    def fetch():
        hook = HttpHook(http_conn_id="http_example", method="GET")
        response = hook.run("/get")   # 커넥션에 저장된 기본 URL 뒤에 붙습니다
        print(f"Status: {response.status_code}")
        return response.json()

    fetch()

pipeline()
```

`HttpHook`은 UI에서 정의한 `http_example` 커넥션에서 기본 URL, 스키마, 인증 헤더를 읽어 옵니다. DAG 파일에 URL이나 자격 증명을 적을 일이 없습니다.

이 예제는 3.3.2에 설치된 `apache-airflow-providers-http` 6.2.0에서 그대로 동작합니다. import 경로와 `hook.run()` 사용법 모두 바뀌지 않았습니다.

## 커넥션 설정하기

Airflow UI에서: Admin → Connections → +

| 필드 | 예시 값 |
| --- | --- |
| Connection Id | `http_example` |
| Connection Type | HTTP |
| Host | `httpbin.org` |
| Schema | `https` |

DAG 코드의 `conn_id` 문자열은 Connection Id와 정확히 일치해야 합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> UI가 React로 새로 만들어져서 화면 생김새가 2.x와 다릅니다. 메뉴 위치(Admin → Connections)와 입력 필드 구성은 같습니다.
>
> UI 대신 CLI로 만들어도 됩니다. 이쪽이 재현하기 편합니다.
>
> ```bash
> airflow connections add http_example \
>     --conn-type http \
>     --conn-host httpbin.org \
>     --conn-schema https
> ```

## 흔한 함정

- **URL이나 자격 증명을 하드코딩하는 것** — 훅을 쓰는 의미가 없어집니다. `conn_id`를 쓰고 비밀값은 커넥션에 저장하세요.
- **커넥션을 만들지 않고 실행하는 것** — 태스크가 실패합니다. DAG를 트리거하기 전에 커넥션을 먼저 만들어 두세요.
- **`conn_id`** **문자열이 틀린 경우** — 대소문자를 구분합니다. `Http_Example`과 `http_example`은 다릅니다.

> **버전과 무관한 정정**
>
> 두 번째 항목의 "`ConnectionNotFound` 에러"라는 이름은 실제와 다릅니다. 커넥션이 없을 때 발생하는 예외는 `AirflowNotFoundException`이고, 메시지는 `The conn_id `http_example` isn't defined`입니다. 2.x와 3.x 모두 같습니다. 예외를 잡아서 처리할 코드를 쓰신다면 이 이름으로 잡아야 합니다.
>
> ```py
> from airflow.exceptions import AirflowNotFoundException
> ```

> **버전 업데이트 (Airflow 3.x) — 본문에 없는 내용**
>
> `BaseHook.get_connection(conn_id)`으로 커넥션을 직접 읽을 때, 없는 `conn_id`를 넘기면 위와 같은 `AirflowNotFoundException`이 납니다. 반면 Jinja 템플릿의 {% raw %}`{{ conn.xxx }}`{% endraw %} 접근자는 없는 커넥션에 대해 예외 대신 기본값(`None`)을 돌려줍니다. 둘의 동작이 다르다는 점만 기억해 두시면 됩니다.

---

# Custom Hooks

## 커스텀 훅은 왜 만드는가

Airflow는 흔히 쓰는 시스템용 훅(Postgres, S3, HTTP)을 기본으로 제공하지만, 조직 내부 API나 널리 쓰이지 않는 데이터베이스는 다루지 못합니다. 커스텀 훅을 만들면 연결 로직을 한 번만 작성해 두고 여러 오퍼레이터와 DAG에서 재사용할 수 있습니다. 연결용 상용구를 곳곳에 반복해 쓰지 않아도 됩니다.

내장 훅과 마찬가지로 커스텀 훅도 Airflow 커넥션에서 자격 증명을 읽어 오므로, 비밀값이 DAG 코드에 드러나지 않습니다.

## 커스텀 훅 작성하기

`BaseHook`을 상속하고 연결 인터페이스를 구현합니다.

```py
from airflow.sdk import BaseHook

class MyApiHook(BaseHook):
    conn_name_attr = "my_api_conn_id"
    default_conn_name = "my_api_default"

    def __init__(self, my_api_conn_id: str = default_conn_name):
        super().__init__()
        self.my_api_conn_id = my_api_conn_id

    def get_conn(self):
        """외부 시스템에 쓸 클라이언트나 세션을 설정해서 돌려줍니다."""
        conn = self.get_connection(self.my_api_conn_id)
        import requests
        session = requests.Session()
        session.headers["Authorization"] = f"Bearer {conn.password}"
        session.base_url = f"https://{conn.host}"
        return session

    def get_data(self, endpoint: str) -> dict:
        """태스크가 실제로 호출하는 상위 수준 메서드입니다."""
        session = self.get_conn()
        response = session.get(endpoint)
        response.raise_for_status()
        return response.json()
```

> **버전 업데이트 (Airflow 3.x)**
>
> import 경로를 `from airflow.hooks.base import BaseHook`에서 `from airflow.sdk import BaseHook`으로 고쳤습니다. 옛 경로도 import는 되지만 `airflow.sdk.bases.hook`을 가리키는 deprecated 통로입니다.
>
> 나머지 구조는 그대로입니다. `super().__init__()` 호출, `get_conn()` 패턴, `self.get_connection(conn_id)` 모두 3.x에서 동일하게 동작합니다. `get_connection`은 내부적으로 API 서버를 거쳐 커넥션을 가져옵니다.
>
> `conn_name_attr`과 `default_conn_name`도 그대로 쓸 수 있는 관례입니다. `BaseHook` 자체가 강제하는 속성은 아니고, provider 등록 정보나 UI 커넥션 폼에서 참조하는 값입니다. 커스텀 훅을 provider로 패키징하지 않고 DAG 폴더에만 둘 거라면 없어도 동작합니다.

## 태스크에서 훅 사용하기

```py
from airflow.sdk import dag, task
from datetime import datetime
from hooks.my_api_hook import MyApiHook

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    @task
    def fetch():
        hook = MyApiHook(my_api_conn_id="my_api_conn")
        data = hook.get_data("/v1/records")
        print(f"Fetched {len(data)} records")
        return data

    fetch()

pipeline()
```

> **버전 업데이트 (Airflow 3.x)**
>
> `from hooks.my_api_hook import MyApiHook`처럼 DAG 폴더 안의 모듈을 import하는 방식은 3.x에서도 동작합니다. DAG 번들 경로가 `sys.path`에 추가되기 때문입니다(`dagbag.py`에서 `sys.path.append(bundle_path)`).
>
> 다만 3.x에서는 파싱 프로세스와 태스크 실행 프로세스가 완전히 분리되어 있다는 점을 기억해야 합니다. 두 곳 모두에서 이 모듈을 import할 수 있어야 하므로, 워커(특히 KubernetesExecutor의 파드나 원격 워커)에도 같은 파일이 배포되어 있어야 합니다. 로컬 실습 환경에서는 같은 디렉터리를 쓰니 문제가 없습니다.
>
> 커스텀 훅을 여러 환경에서 공유할 계획이라면 DAG 폴더에 두는 대신 별도 파이썬 패키지로 만들어 설치하는 쪽이 3.x 구조에 더 맞습니다.

## 설계할 때 지킬 것

- **자격 증명은** **`get_connection()`****에서** — 비밀값을 하드코딩하지 마세요. `BaseHook.get_connection(conn_id)`이 Airflow 커넥션 저장소(UI, 환경 변수, 시크릿 백엔드)에서 값을 가져옵니다.
- **`get_conn()`****은 세션이나 클라이언트를 반환** — 저수준 연결 객체를 돌려줍니다. `get_data()` 같은 상위 메서드가 내부에서 `get_conn()`을 호출합니다.
- **훅은 상태를 갖지 않게** — 호출마다, 또는 태스크 실행마다 새 세션을 만드세요. 혹이 상태를 가져봤자 다음 태스크에서는 받아서 사용하지 않으니 낭비에 가깝습니다. 태스크 사이에 세션을 인스턴스 속성으로 들고 있지 마세요.

> **버전 업데이트 (Airflow 3.x)**
>
> 세 번째 원칙이 3.x에서 더 중요해졌습니다. 태스크마다 별도 프로세스에서 돌고 메모리를 공유하지 않으므로, 세션을 들고 있어 봐야 다음 태스크에 전달되지 않습니다. 직렬화도 되지 않아서 XCom으로 넘길 수도 없습니다.

## 흔한 함정

- **`super().__init__()`****을 호출하지 않는 것** — `BaseHook`이 로깅과 커넥션 관련 설정을 합니다. 건너뛰면 원인을 찾기 어려운 문제가 생깁니다.
- **훅 안에 호스트 URL을 하드코딩하는 것** — 커넥션의 host 필드에 넣고 훅에서 `conn.host`로 읽으세요.
- **훅에 비즈니스 로직을 넣는 것** — 훅은 연결을 담당하지 변환을 담당하지 않습니다. 데이터 처리 로직은 오퍼레이터나 태스크에 두세요.

> **버전 업데이트 (Airflow 3.x)**
>
> 첫 번째 항목이 구체적으로 무엇을 뜻하는지 3.3.2 기준으로 보면 이렇습니다. `BaseHook.__init__`은 `_log_config_logger_name`을 `"airflow.task.hooks"`로 설정하고 `_logger_name`을 초기화합니다. 이걸 건너뛰면 `self.log`를 쓸 때 속성이 없어 실패하거나 로그가 태스크 로그로 수집되지 않습니다. 3.x에서는 태스크 로그가 API 서버를 거쳐 전달되므로, 로거 설정이 어긋나면 UI에서 로그가 아예 보이지 않을 수 있습니다.

---
