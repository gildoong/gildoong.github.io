---
title: "Apache Airflow 핵심 정리 (21) — DAG 단위 테스트(Unit Testing)와 CI 검증"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, testing, pytest, dagbag, ci-cd, data-engineering]
description: "DagBag 무결성 검증, 순환 의존성·임포트 에러 체크, 태스크 단위 테스트 등 프로덕션 배포 전 DAG 테스트 전략을 정리한다."
---

문법 에러 없이 정상적으로 import 되는 DAG 파일이라도 내부적으로는 미묘한 문제들을 안고 있을 수 있습니다. 예를 들어 태스크 ID가 누락되었거나, 선후 의존성(Dependency) 연결이 끊어졌거나, 순환 참조(Cycle: A → B → A처럼 무한 루프가 도는 구조)가 발생했거나, 존재하지 않는 커넥션을 참조하는 경우 등입니다.

이런 문제들을 운영 환경(Production)에 배포한 뒤 조용히 실패하는 것을 보며 디버깅하는 것보다, 배포 전 **CI(지속적 통합, 예: GitHub Actions) 단계에서 미리 잡아내는 것이 비용과 시간 면에서 훨씬 저렴합니다.**

## 2. 무엇을 테스트해야 할까요? (What to Test)

가장 높은 가치를 제공하는 DAG 레벨 테스트는 다음 3가지 카테고리입니다:

### ① Import 체크 (Import check)

파일이 아무런 예외(Exception)나 문법 오류를 일으키지 않고 정상적으로 불러와지는지 확인합니다:

```py
import importlib
import pytest

def test_dag_imports():
    mod = importlib.import_module("exercises.dag_unit_test")
    assert mod is not None
```

### ② DAG 구조 검증 (DAG structure)

DAG 객체가 정상적으로 생성되며, 우리가 의도한 모양(태스크 개수, 순서 등)을 가지고 있는지 확인합니다:

```py
from exercises.dag_unit_test import dag_unit_test

def test_dag_has_no_cycles():
    dag = dag_unit_test()
    # DAG 객체가 생성될 때 내부적으로 구조(순환 참조 여부 등)를 자동 검증함.
    # 즉, 이 코드가 에러 없이 실행되었다면 순환 참조(Cycle)가 없다는 뜻임.
    assert dag is not None

def test_task_count():
    dag = dag_unit_test()
    assert len(dag.tasks) == 3
```

### ③ 태스크 레벨 속성 검증 (Task-level properties)

특정 태스크들이 회사 표준이나 요구사항에 맞는 올바른 설정(재시도 횟수, 풀, 큐 등)을 가지고 있는지 확인합니다:

```py
def test_retries_configured():
    dag = dag_unit_test()
    task = dag.get_task("my_task")
    assert task.retries >= 1
```

> **[Airflow 3.0 변경 사항 및 실무 핵심 팁]**
>
> **1. 실무 표준:** **`DagBag`****을 활용한 전체 폴더 일괄 테스트**
>
> - 강의안에서는 `importlib`이나 함수 직접 호출(`dag = dag_unit_test()`)로 파일 하나만 테스트했지만, 실무에서는 `dags/` 폴더 안에 있는 수백 개의 파일을 한 번에 검사하기 위해 Airflow의 **`DagBag`** 클래스를 사용합니다.
>
> ```py
> from airflow.models import DagBag
>
> def test_no_import_errors():
>     dag_bag = DagBag(dag_folder="dags/", include_examples=False)
>     # 폴더 내 모든 DAG의 문법 오류, 순환 참조, 중복 task_id를 단 두 줄로 전부 잡아냄!
>     assert len(dag_bag.import_errors) == 0, f"Import errors: {dag_bag.import_errors}"
> ```
>
> **2. 태스크 간 연결 순서(Upstream / Downstream) 검증 추가하기:**
>
> - 태스크 개수(`len(dag.tasks) == 3`)만 맞고 화살표 연결이 빠져있을 수도 있으므로, 실무에서는 아래처럼 연결 관계를 함께 검증합니다.
>
> ```py
> def test_task_dependencies():
>     dag = dag_unit_test()
>     extract_task = dag.get_task("extract")
>     transform_task = dag.get_task("transform")
>
>     # extract의 바로 다음(하류) 태스크 목록에 transform이 있는지 확인
>     assert "transform" in extract_task.downstream_task_ids
>     assert "extract" in transform_task.upstream_task_ids
> ```

## 3. 테스트 가능한 DAG 작성하기 (Writing a Testable DAG)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def dag_unit_test():

    @task(retries=2)
    def extract():
        return {"rows": 100}

    @task
    def transform(data):
        return {**data, "processed": True}

    @task
    def load(data):
        print(f"Loading: {data}")

    load(transform(extract()))

dag_unit_test()
```

## 4. 테스트 실행하기 (Running Tests)

`native_pytest` 방식에서는 무거운 Docker 컨테이너 내부가 아니라, **내 로컬 PC(Host)의 파이썬 환경을 사용해 호스트에서 직접 빠르고 가볍게 테스트를 실행**합니다:

```bash
# 로컬 가상환경(uv 사용 시 uv run pytest ...)에서 바로 실행
pytest exercises/dag_unit_test.py -v
```

> **[Airflow 3.0 최대 혁신 포인트: DB 없이 돌아가는 진짜 로컬** **`pytest`****!]**
>
> 강의안에 적힌 "Docker 안이 아니라 호스트에서 직접 빠르게 실행한다"는 문장은 사실 **Airflow 3.0의 아키텍처 개편 덕분에 비로소 깔끔하게 완성된 기능**입니다.
>
> - **Airflow 2.x 시절의 고통:** 과거에는 로컬에서 단순하게 `pytest`로 DAG 구조만 테스트하려고 해도, Airflow 패키지를 import하는 순간 백그라운드에서 기본 SQLite 메타데이터 DB(`~/airflow/airflow.db`)를 초기화하려고 시도하거나 설정 파일을 찾느라 테스트가 느리고 무거웠습니다.
> - **Airflow 3.0 (****`airflow.sdk`****)의 변화:** 3.0에서는 DAG 정의 계층이 `apache-airflow-task-sdk`로 완전히 분리되었습니다. 이제 `from airflow.sdk import dag, task`로 작성된 코드는 **Airflow 메타데이터 DB나 서버 컴포넌트가 전혀 없어도 순수 파이썬 객체로서 메모리에 0.1초 만에 가볍게 올라옵니다.**
> - 덕분에 CI/CD 파이프라인(GitHub Actions 등)에서 무거운 Airflow Docker 이미지를 띄울 필요 없이, `uv run pytest`만으로 초고속 단위 테스트가 가능해졌습니다.

## 5. 흔히 하는 실수 (Common Pitfalls)

- **실행 중인 Airflow 인스턴스(DB/스케줄러)가 필요한 테스트를 작성하는 경우:**
  - 순수 단위 테스트(Unit test)는 스케줄러나 데이터베이스가 켜져 있지 않아도 언제든 돌아가야 합니다. 만약 테스트 대상 코드가 `Variable.get()`이나 DB Hook을 호출한다면, `unittest.mock`(`monkeypatch`)을 사용해 해당 의존성을 가짜 객체(Mock)로 대체하거나 환경 변수(`AIRFLOW_VAR_...`, `AIRFLOW_CONN_...`)를 주입해 DB 접근을 막아야 합니다.
- **모듈 레벨(Top-level)의 부수 효과(Side effects):**
  - 함수 바깥(모듈 최상단)에 작성된 코드는 테스트 파일이 DAG 파일을 `import`하는 그 즉시 실행되어 버립니다. 최상단에 외부 API 호출이나 DB 쿼리가 있으면 단순히 `import` 테스트만 했는데도 실제 운영 API가 호출되는 대형 사고가 납니다. 모듈 최상단 코드는 무조건 최소화(DAG 정의만 배치)하세요.
- **오퍼레이터 내부 동작까지 구조 테스트에서 검증하려는 경우:**
  - **DAG 레벨 단위 테스트**는 '실행 결과'가 아니라 '구조(Structure)'를 검증하는 곳입니다. `extract()` 함수가 실제로 올바른 딕셔너리 데이터를 반환하는지 확인하는 것은 DAG 레벨 테스트가 아니라 **태스크 레벨(함수 단위) 테스트**에서 다뤄야 합니다.

> **[실무 꿀팁:** **`@task`** **데코레이터가 붙은 파이썬 함수 자체는 어떻게 단위 테스트할까? (****`.function`** **활용)]**
>
> 마지막 Pitfall에서 말한 "태스크 레벨 테스트(`extract()`나 `transform()` 안의 파이썬 로직 검증)"를 하는 방법입니다.
>
> `@task`가 붙은 함수를 그냥 `transform({"rows": 100})`처럼 호출하면 실제 파이썬 함수가 도는 게 아니라 Airflow의 `XComArg`(연결용 객체)가 반환되어 테스트할 수 없습니다. 이때는 **`.function`** **속성**을 붙여 호출하면 데코레이터를 벗겨내고 **순수 파이썬 함수만 쏙 빼내어 즉시 테스트**할 수 있습니다.
>
> ```py
> # @task 데코레이터 내부의 순수 파이썬 비즈니스 로직만 단독으로 테스트하는 법
> def test_transform_logic():
>     # .function을 붙이면 Airflow 없이 일반 파이썬 함수처럼 즉시 실행됨!
>     result = transform.function({"rows": 100})
>     assert result == {"rows": 100, "processed": True}
> ```

## 1관측 가능성 (Observability)

### 문제 상황 (The Problem)

수백 개의 DAG와 수천 개의 태스크가 돌아가기 시작하면 다음과 같은 의문들이 끊임없이 생깁니다:

- 지금 당장 돌고 있는 태스크는 무엇이고, 어젯밤에 실패한 것은 무엇인가?
- 왜 실패했을까?
- 이 DAG가 지난주에 비해 느려지고 있는가?
- SLA(서비스 수준 협약) 시간을 놓치지 않았는가?
- 이 수동 실행은 누가, 어떤 파라미터로 트리거했는가?

### Airflow UI

Airflow는 웹 UI를 기본 제공합니다. 실시간 DAG 상태, 데이터 계보(Lineage), 태스크 소요 시간, 로그, 실행 이력을 한곳에서 확인할 수 있습니다. 워커 머신에 SSH로 접속할 필요 없이 UI에서 곧바로 태스크 로그를 조회할 수 있습니다.

**주요 뷰 (Key views):**

- **Graph view (그래프 뷰):** 특정 실행 건에 대한 DAG 구조 및 태스크 상태
- **DAG Runs view (DAG 런 뷰):** 상태와 소요 시간을 포함한 모든 실행 이력
- **Task Logs (태스크 로그):** 모든 태스크 시도에 대한 전체 표준 출력/에러(`stdout/stderr`) 출력
- **Lineage (계보):** DAG 간의 에셋(Asset, 구 Dataset) 수준 데이터 계보

> **[Airflow 3.0 핵심 변경 사항: 완전히 개편된 모던 UI]**
>
> - Airflow 2.x 시절의 구버전 Flask-AppBuilder 웹서버 UI는 완전히 사라졌습니다. **Airflow 3.0부터는 FastAPI 백엔드와 React 기반의 모던 UI**가 기본 탑재되어 있습니다.
> - 실시간 대시보드 성능이 대폭 향상되었으며, 데이터 계보(Lineage) 및 DAG 상태 변화를 시각적으로 훨씬 매끄럽게 추적할 수 있습니다.

## 2. 마감일 알림 (Deadline Alerts)

> **[참고]** `DeadlineAlert`은 **Airflow 3.x의 실험적(Experimental) 기능**이며, **Triggerer 프로세스가 반드시 실행 중**이어야 합니다.

Airflow를 사용하면 DAG 런에 마감일(Deadline)을 설정할 수 있습니다. 지정된 시간 내에 런이 끝나지 않으면 슬랙(Slack) 알림 같은 콜백이 실행됩니다:

{% raw %}
```py
from datetime import timedelta
from airflow import DAG
from airflow.sdk.definitions.deadline import AsyncCallback, DeadlineAlert, DeadlineReference
from airflow.providers.slack.notifications.slack_webhook import SlackWebhookNotifier

with DAG(
    dag_id="monitored_pipeline",
    schedule="@daily",
    # 큐에 들어간 지 2시간 이내에 DAG가 끝나지 않으면 슬랙 알림 발송
    deadline=DeadlineAlert(
        reference=DeadlineReference.DAGRUN_QUEUED_AT,
        interval=timedelta(hours=2),
        callback=AsyncCallback(
            SlackWebhookNotifier,
            kwargs={
                "text": "DAG {{ dag_run.dag_id }} missed deadline at {{ deadline.deadline_time }}"
            },
        ),
    ),
):
    @task
    def task_1():
        ...
```
{% endraw %}

### Deadline Alerts의 작동 방식과 실무 포인트

- **비동기 감시 (****`Triggerer`** **활용):** 마감일이 지났는지 여부를 스케줄러가 매번 무겁게 체크하는 것이 아니라, 가벼운 비동기 이벤트 루프인 **`triggerer`** **프로세스**가 백그라운드에서 실시간으로 감시합니다.
- **유연한 기준점 (****`DeadlineReference`****):** DAG 런이 큐에 들어간 시점(`DAGRUN_QUEUED_AT`)뿐만 아니라, 논리적 실행 시간(Logical date) 등을 기준으로 마감일을 정밀하게 설정할 수 있습니다.
- **콜백 확장성 (****`AsyncCallback`****):** 슬랙뿐만 아니라 이메일, 페이저듀티(PagerDuty), 웹훅 등 원하는 알림 채널과 연동할 수 있습니다.
