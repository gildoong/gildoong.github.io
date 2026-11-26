---
title: "Apache Airflow 핵심 정리 (10) — 수동 트리거와 DAG Params"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, params, dag-run, manual-trigger, data-engineering]
description: "수동 실행 시 dag_run.conf로 설정을 넘기는 방법과 JSON Schema 기반의 타입 검증을 지원하는 DAG Params를 정리한다."
---

### 왜 수동으로 트리거하는가? (Why Trigger Manually?)

모든 DAG 실행이 정해진 스케줄에 따라서만 돌아가는 것은 아닙니다. 때로는 특정 데이터셋을 재처리하거나, 긴급한 비즈니스 요청에 대응하거나, 다음 스케줄 시간을 기다리지 않고 변경된 코드를 즉시 테스트하기 위해 필요할 때(On demand) 파이프라인을 직접 실행해야 할 때가 있습니다.

### 트리거하는 방법 (How to Trigger)

- **웹 UI에서 실행:** DAG 페이지로 들어가서 재생 버튼(**▶**, Trigger)을 클릭하고, "Single Run"(단일 실행)을 선택한 뒤, 필요에 따라 JSON 설정값(Configuration)을 전달합니다. *(참고: Airflow 3.0에서는 재생 버튼을 누르면 방금 전 챕터에서 배운 'Backfill'과 'Single Run' 두 가지 탭 중 하나를 고를 수 있게 UI가 통합되었습니다.)*

![image](/assets/img/posts/airflow-10-manual-trigger-dag-param/img-01.png)

- **CLI(터미널)에서 실행:**
  ```bash
  airflow dags trigger my_dag --conf '{"env": "learning"}'
  ```
- **REST API로 실행:**
  ```bash
  curl -X POST http://localhost:8080/api/v1/dags/my_dag/dagRuns \
    -H "Content-Type: application/json" \
    -d '{"conf": {"env": "learning"}}'
  ```

> **Airflow 3.0 변경 사항 (매우 중요!)**
>
> 1. **REST API 버전 업그레이드 (****`/api/v1`** **➡️** **`/api/v2`****)**:
>    - 강의안에는 `/api/v1/...`으로 적혀 있지만, **Airflow 3.0에서는 기존 Flask 기반 웹서버가 FastAPI 기반의 API 서버로 완전히 교체되면서** **`/api/v2`****가 새로운 표준**이 되었습니다(기존 `v1`은 사용 중단/제거 수순).
>    - 또한 Airflow 3.0에서 API로 DAG를 트리거할 때는 요청 본문(Body)에 `logical_date` 필드가 필수(Required)로 변경되었습니다(특정 시점을 지정하거나, 논리적 날짜 없이 실행하려면 명시적으로 `"logical_date": null`을 넘겨야 합니다)
>
>    ```bash
>    # Airflow 3.0 표준 REST API (v2) 호출 예시
>    curl -X POST http://localhost:8080/api/v2/dags/my_dag/dagRuns \
>      -H "Content-Type: application/json" \
>      -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
>      -d '{"logical_date": null, "conf": {"env": "learning"}}'
>    ```
> 2. **수동 실행 시** **`logical_date = None`** **지원**:
>    - Airflow 2.x에서는 수동 실행을 해도 무조건 '버튼을 누른 현재 시각'이 `logical_date`로 강제 입력되어 스케줄 실행과 헷갈리는 문제가 있었습니다.
>    - **Airflow 3.0부터는 수동 트리거 시** **`logical_date`****를 아예 비워두는(****`None`** **/** **`null`****) 것이 기본 동작**으로 지원되어, 스케줄 실행과 수동(Ad-hoc) 실행을 명확하게 구분할 수 있습니다.

### 트리거 설정값(Configuration) 읽어오기 (Reading the Trigger Configuration)

트리거 시점에 전달한 JSON 데이터(Payload)는 태스크 컨텍스트 내부의 `dag_run.conf`를 통해 접근할 수 있습니다:

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule=None, start_date=datetime(2024, 1, 1), catchup=False)
def manual_trigger():

    @task
    def show_conf(**context):
        conf = context["dag_run"].conf or {}
        env = conf.get("env", "not set")
        print(f"Running in environment: {env}")

    show_conf()

manual_trigger()
```

`schedule=None`은 이 DAG가 자동으로 실행되지 않으며, 오직 수동으로 트리거되었을 때만 실행된다는 뜻입니다.

> **Airflow 3.0 변경 사항 및 코드 작성 팁**
>
> 1. **`schedule=None`****과** **`start_date`** **생략 가능**:
>    - 이전 챕터에서 다뤘듯, **Airflow 3.0에서는 `@dag()`에 아무것도 안 적으면 기본값이 `schedule=None`, `catchup=False`*입니다.
>    - 게다가 수동 전용 DAG(`schedule=None`)의 경우, 이제 굳이 의미 없는 `start_date=datetime(2024, 1, 1)`을 억지로 적어주지 않고 **생략해도 정상 동작**합니다! 즉,  `@dag()`라고만 적어도 위 코드와 똑같이 동작합니다.
> 2. **`dag_run`** **직접 주입받기**:
>    - 앞서 `context["ti"]` 대신 함수 인자에 `ti=None`을 바로 적었던 것처럼, 여기서도 `*context` 대신 `def show_conf(dag_run=None):`이라고 적으면 `dag_run.conf`로 바로 깔끔하게 꺼내 쓸 수 있습니다.

### 흔히 하는 실수들 (Common Pitfalls)

- **설정을 전달하지 않으면** **`dag_run.conf`****가** **`None`****이 될 수 있음:**

  `AttributeError`(`NoneType`에는 `.get`이 없다는 에러)를 방지하려면, `.get()`을 호출하기 전에 항상 `dag_run.conf or {}` 패턴을 사용하여 빈 딕셔너리로 안전하게 초기화하세요.

- **설정값(Conf)은 검증되지 않음:**

  Airflow는 사용자가 입력한 JSON을 있는 그대로 전달할 뿐 값의 유효성을 검사하지 않습니다. 따라서 태스크에 필수 키(Key)가 필요하다면 코드 안에서 직접 존재 여부를 확인하고, 누락되었을 때 명확한 에러를 발생시켜야 합니다.

- **수동 트리거는** **`catchup`****을 무시함:**

  수동 트리거는 `catchup` 설정이나 `start_date`와 관계없이 항상 정확히 단 1개의 실행(Single Run)만 생성합니다.

### "Conf는 검증되지 않는다?" → `Param`을 쓰면 완벽히 해결됩니다!

강의안의 두 번째 주의사항에서는 "Conf는 검증되지 않으니 코드에서 직접 체크하라"고 설명하지만, 사실 최신 Airflow(2.6+ 도입, **Airflow 3.0에서** **`airflow.sdk.Param`****으로 완전 표준화**)에서는 **`params`** **기능**을 사용하는 것이 훨씬 좋습니다.

`Param`을 선언해 두면 두 가지 엄청난 장점이 생깁니다:

1. **자동 유효성 검증 (JSON Schema Validation):** 숫자 자리에 문자를 넣거나 필수 값을 빼먹으면, 태스크가 실행되기도 전에 Airflow가 즉시 에러를 잡아냅니다.
2. **웹 UI 입력 폼(Form) 자동 생성:** 사용자가 웹 UI에서 불편하게 중괄호(`{"env": "learning"}`) JSON을 직접 타이핑할 필요 없이, 드롭다운 메뉴나 텍스트 박스가 예쁘게 자동으로 만들어집니다.

```py
# Airflow 3.0 권장 방식: dag_run.conf 대신 Param 사용하기
from airflow.sdk import dag, task, Param

@dag(
    # schedule=None, catchup=False는 3.0에서 기본값이므로 생략 가능!
    params={
        # 기본값, 데이터 타입(string), 선택 가능한 목록(enum)까지 자동 검증 및 UI 폼 생성!
        "env": Param(default="dev", type="string", enum=["dev", "staging", "prod"]),
        "target_rows": Param(default=100, type="integer", minimum=1),
    })
def manual_trigger_with_params():

    @task
    def show_params(params=None):  # params를 인자로 바로 주입받음
        # CLI나 API에서 --conf '{"env": "prod"}'로 넘긴 값도 자동으로 params에 덮어써집니다!
        print(f"실행 환경: {params['env']}, 처리 행 수: {params['target_rows']}")

    show_params()

manual_trigger_with_params()
```

## DAG 파라미터 (DAG Params)

### Params란 무엇인가? (What Are Params?)

`Params`는 DAG를 트리거(실행)하는 시점에 입력받을 수 있도록 데이터 타입(type)과 설명(documentation)이 지정된 입력값입니다. 날것 그대로의 JSON을 받는 `dag_run.conf`와 달리, `params`는 선언된 데이터 타입, 기본값(default values), 그리고 상세 설명을 가지고 있습니다. 덕분에 Airflow 웹 UI에서 트리거 버튼을 눌렀을 때 별도의 설명서 없이도 누구나 쉽게 입력할 수 있는 **입력 폼(Trigger Form)이 자동으로 생성**됩니다.

### Params 정의하기 (Defining Params)

```py
from airflow.sdk import dag, task
from airflow.models.param import Param  # (주의: Airflow 3.0에서는 airflow.sdk에서 바로 임포트 권장!)
from datetime import datetime

@dag(
    schedule=None,
    start_date=datetime(2024, 1, 1),
    catchup=False,
    params={
        "env": Param("staging", type="string", description="Target environment"),
        "full_refresh": Param(False, type="boolean"),
        "batch_size": Param(1000, type="integer", minimum=1, maximum=10000),
    },)
def dag_params():

    @task
    def show_env(**context):
        env = context["params"]["env"]
        full_refresh = context["params"]["full_refresh"]
        print(f"Running in: {env}, full_refresh={full_refresh}")

    show_env()

dag_params()
```

웹 UI에서 이 DAG를 트리거하면, 트리거 대화상자(팝업창)에 각 파라미터의 이름과 설명이 적힌 입력 폼(텍스트 상자, 체크박스, 숫자 입력칸 등)이 자동으로 나타납니다.

> **Airflow 3.0 변경 사항**
>
> 1. **`Param`** **임포트 경로 통합 (****`airflow.sdk`****)**:
>    - 강의안 코드 두 번째 줄에는 Airflow 2.x 시절의 경로인 `from airflow.models.param import Param`이 적혀 있습니다.
>    - **Airflow 3.0부터는** **`Param`** **역시 Task SDK로 완전히 통합**되었습니다. 따라서 두 줄로 나눌 필요 없이 첫 줄에서 한꺼번에 임포트하는 것이 3.0의 표준 문법입니다.
>      ```py
>      from airflow.sdk import dag, task, Param
>      ```
>
>

>      *(물론 하위 호환성을 위해* *`airflow.models.param`**도 당장 에러가 나진 않지만, 향후 제거될 예정이므로* *`airflow.sdk`**를 쓰는 것이 좋습니다.)*
>

> 2. **오퍼레이터 임포트 경로 변경 (****`BashOperator`** **등)**:
>    - 아래쪽 코드에 나오는 전통적인 오퍼레이터들도 Airflow 3.0에서는 `airflow.operators.bash` 대신 각 프로바이더 패키지(`from airflow.providers.standard.operators.bash import BashOperator`)에서 가져오도록 구조가 개편되었습니다.

### Params 읽어오기 (Reading Params)

태스크 내부에서 `Params` 값을 읽어오는 방법은 크게 두 가지가 있습니다:

{% raw %}
```py
# 1. **context를 통해 읽어오기 (@task 사용 시 권장)
@task
def my_task(**context):
    env = context["params"]["env"]

# 💡 팁: **context 대신 params를 인자로 직접 주입받을 수도 있습니다! (더 깔끔한 방식)
@task
def my_task_clean(params=None):
    env = params["env"]

# 2. Jinja(진자) 템플릿을 통해 읽어오기 (템플릿 필드를 지원하는 일반 Operator 사용 시)
BashOperator(
    task_id="print_env",
    bash_command="echo {{ params.env }}",
)
```
{% endraw %}

### 흔히 하는 실수들 (Common Pitfalls)

- **DAG 파싱(등록) 시점에는 Params의 유효성이 검증되지 않음:**

  타입 검증(Type validation)은 오직 DAG 실행이 **트리거(Trigger)될 때만** 일어납니다. 따라서 필수 파라미터에 기본값이 설정되어 있지 않아도(`Param(type="string")`처럼 기본값 생략), DAG 파일 자체는 에러 없이 정상적으로 등록(Parse)됩니다.

- **기본값은 선언된 타입과 반드시 일치해야 함:**

  예를 들어 `Param("yes", type="boolean")`처럼 불리언 타입에 문자열 기본값을 넣으면 트리거할 때 에러가 발생합니다. 반드시 타입에 맞게 `Param(True, type="boolean")`처럼 작성해야 합니다. *(단, 기본값을 잠시 비워두고 싶을 때는* *`type=["null", "string"]`**처럼* *`null`**을 허용하거나 기본값을* *`None`**으로 두어 트리거 시점에 입력을 강제할 수 있습니다.)*

- **Params는** **`dag_run.conf`****와 별개로 존재하지만 병합됨:**

  만약 트리거할 때 선언된 `params`와 일치하지 않는 임의의 JSON(`dag_run.conf`)을 전달하면, Airflow는 기존 `params` 기본값 위에 `conf`로 들어온 값을 덮어씌워 병합(merge)합니다. 예측 가능한 파이프라인을 유지하려면 일관되게 `params`만 사용하는 것이 좋습니다.

> **Airflow 3.0 변경 사항: 정의되지 않은** **`conf`** **값 차단 옵션 및 스키마 검증 강화**
>
> - **Airflow 2.x**: 세 번째 주의사항 설명처럼, `params`에 `"env"`만 선언해 두었더라도 사용자가 트리거할 때 `{"env": "prod", "wrong_key": 123}`처럼 엉뚱한 키(`wrong_key`)를 끼워 넣으면 아무 경고 없이 통과되어 병합되었습니다.
> - **Airflow 3.0**: JSON Schema 검증이 훨씬 엄격해졌으며, DAG 설정이나 환경 설정에 따라 선언된 `params`에 없는 미등록 키가 `conf`로 들어오면 트리거 단계에서 에러를 발생시켜 차단(Validation Error)하거나 UI 폼과 엄격히 동기화하도록 보안 및 안정성이 강화되었습니다.

### 한눈에 비교: `dag_run.conf` vs `params`

| **특징** | **dag_run.conf (이전 챕터)** | **params (이번 챕터)** |
| --- | --- | --- |
| **데이터 타입/범위 검증** | 없음 (코드에서 직접 `if`문으로 체크해야 함) | **자동 검증** (`type`, `minimum`, `enum` 등 지원) |
| **기본값(Default) 설정** | 없음 (`.get("key", "default")`로 매번 처리) | **선언 시 기본값 지정 가능** |
| **웹 UI 편의성** | 빈 텍스트 창에 `{}` JSON을 직접 타이핑해야 함 | **체크박스, 숫자 입력창, 드롭다운 메뉴 자동 생성** |
| **Jinja 템플릿 문법** | {% raw %}`{{ dag_run.conf.get('env') }}`{% endraw %} | {% raw %}`{{ params.env }}`{% endraw %} |
