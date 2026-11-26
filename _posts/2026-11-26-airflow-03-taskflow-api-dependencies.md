---
title: "Apache Airflow 핵심 정리 (3) — TaskFlow API와 태스크 의존성"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, taskflow-api, dependencies, data-engineering]
description: "@dag·@task 데코레이터 기반의 TaskFlow API 작성법과 비트시프트(>>) 및 chain을 통한 태스크 의존성 설정을 정리한다."
---

## 태스크란 무엇인가

태스크 하나하나가 파이프라인 안의 구체적인 작업을 나타냅니다. 쿼리를 돌리고, 데이터를 복사하고, 스크립트를 실행하고, API를 호출하는 식의 개별 작업 단위입니다.

Airflow 3에서 태스크를 정의하는 가장 깔끔한 방법은 `@task` 데코레이터를 쓰는 TaskFlow API입니다.

```py
from datetime import datetime
from airflow.sdk import dag, task

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def my_pipeline():

    @task
    def extract():
        return {"rows": 100}

    @task
    def transform(data):
        return {**data, "processed": True}

    @task
    def load(data):
        print(f"Loading {data}")

    load(transform(extract()))

my_pipeline()
```

## TaskFlow가 동작하는 방식

`transform(extract())`라고 쓰면 Airflow가 두 가지를 처리합니다.

1. **의존성을 추론합니다** — `transform`은 `extract` 다음에 실행됩니다.
2. **XCom으로 데이터를 넘깁니다** — `extract`의 반환값이 XCom에 저장되고, `transform`이 인자로 꺼내 씁니다.

XCom은 같은 DAG 실행 안에서 태스크끼리 데이터를 주고받는 수단입니다. XCom은 뒤에서 더 자세히 다룹니다.

> **버전 업데이트 (Airflow 3.x)**
>
> XCom을 주고받는 경로가 달라졌습니다. 2.x에서는 태스크가 메타데이터 DB에 직접 읽고 썼지만, 3.x에서는 Task SDK가 API 서버의 Task Execution API를 거칩니다(`xcoms/{dag_id}/{run_id}/{task_id}/{key}`). 코드에서 보이는 사용법은 똑같아서 위 예제는 그대로 쓰면 됩니다. 다만 큰 값을 넘기면 DB 부하에 더해 직렬화와 HTTP 전송 비용까지 붙는다는 점이 2.x와 다릅니다.

## `@task`는 내부에서 무슨 일을 하나

`@task`는 `PythonOperator`에 설탕을 입힌 문법입니다. Airflow의 모든 태스크는 결국 오퍼레이터입니다. 워커가 호출하는 `execute()` 메서드를 가진 파이썬 클래스죠. `@task`는 여러분이 쓴 함수를 그 클래스로 자동으로 감싸 줍니다.

```py
# 아래 둘은 같은 뜻입니다.

@task
def my_task():
    print("Hello")

# vs. PythonOperator를 직접 쓰는 형태, 2버전 경로이다.
from airflow.providers.standard.operators.python import PythonOperator
PythonOperator(task_id="my_task", python_callable=lambda: print("Hello"))
```

> **버전 업데이트 (Airflow 3.x)**
>
> `PythonOperator`의 import 경로가 바뀌었습니다. 2.x의 `from airflow.operators.python import PythonOperator`는 이제 `from airflow.providers.standard.operators.python import PythonOperator`입니다. `BashOperator`, `BranchPythonOperator`, `ShortCircuitOperator`, `PythonVirtualenvOperator`, `EmptyOperator` 같은 기본 오퍼레이터가 전부 코어에서 `apache-airflow-providers-standard` provider로 옮겨 갔습니다.
>
> 옛 경로도 아직 동작하기는 합니다. `airflow/operators/__init__.py`에 새 경로로 넘겨주는 매핑이 남아 있어서 import 자체는 성공하지만 deprecated 상태이고, 언젠가 제거될 예정입니다. 새로 쓰는 코드라면 provider 경로를 쓰세요.
>
> `@task`가 `PythonOperator`를 감싼다는 설명은 3.x에서도 맞습니다. 실제로 생성되는 클래스는 `_PythonDecoratedOperator`이고, `DecoratedOperator`와 `PythonOperator`를 함께 상속합니다.
>
> 데코레이터 자체의 import 경로도 바뀌었습니다. 2.x의 `from airflow.decorators import task` 대신 `from airflow.sdk import task`를 씁니다. 본문 예제는 이미 `airflow.sdk`를 쓰고 있습니다.

## `>>`로 태스크 이어 붙이기

태스크 사이에 주고받을 데이터가 없다면 `>>` 연산자로 순서만 지정하면 됩니다.

```py
@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    @task
    def a():
        print("A")

    @task
    def b():
        print("B")

    @task
    def c():
        print("C")

    a() >> b() >> c()

pipeline()
```

> **버전 업데이트 (Airflow 3.x)**
>
> `>>` 문법은 그대로입니다. 태스크가 많아져서 `>>`를 길게 이어 붙이기 불편해지면 `from airflow.sdk import chain`을 써서 `chain(a(), b(), c())`처럼 쓸 수도 있습니다. 이 함수도 2.x의 `airflow.models.baseoperator`에서 `airflow.sdk`로 옮겨 왔습니다.

---

# Task Dependencies

![image](/assets/img/posts/airflow-03-taskflow-api-dependencies/img-01.png)

## 문제 상황

실무 파이프라인은 일직선이 아닙니다. 그래프 모양이죠. 그리고 그래프에는 상황에 따라 다른 의존성 패턴이 필요합니다.

- **일대일(One-to-one)**: 태스크 X가 끝나면 태스크 Y가 돕니다.
- **팬아웃(Fan-out)**: 태스크 A가 데이터를 추출합니다. 태스크 B와 C가 서로 다른 부분을 병렬로 변환합니다.
- **팬인(Fan-in)**: 태스크 D는 B와 C가 모두 끝나기를 기다렸다가 최종 결과를 적재합니다.
- **조합(Combined)**: 팬아웃 다음에 팬인이 오는, ETL에서 흔히 보는 형태입니다.

## `>>`로 의존성 정의하기

DAG 안에서 `>>` 연산자로 태스크 의존성을 정의합니다.

```py
# 일대일
task_X >> task_Y

# 팬아웃: A가 끝나면 B와 C가 병렬로 실행
task_A >> [task_B, task_C]

# 팬인: D는 B와 C를 모두 기다림
[task_B, task_C] >> task_D

# 조합: 팬아웃 후 팬인
task_A >> [task_B, task_C] >> task_D
```

> **버전 업데이트 (Airflow 3.x)**
>
> `>>` 문법과 리스트 표기는 3.x에서도 그대로입니다. 바뀐 것은 보조 함수들의 import 경로입니다. 2.x에서 `airflow.models.baseoperator`나 `airflow.utils.edgemodifier`에 있던 것들이 전부 `airflow.sdk`로 모였습니다.
>
> ```py
> from airflow.sdk import chain, chain_linear, cross_downstream, Label
> ```
>
> - `chain(a, b, c)` — `a >> b >> c`와 같습니다. 태스크가 많아 `>>`를 길게 잇기 불편할 때 씁니다.
> - `cross_downstream([a, b], [c, d])` — 앞쪽 전부를 뒤쪽 전부에 연결합니다.
> - `chain_linear(...)` — 리스트 단위를 순서대로 이어 붙입니다.
> - `Label("조건 충족")` — 엣지에 설명을 붙여 UI 그래프에 표시합니다. 분기(branching)가 있는 DAG에서 유용합니다.
>
> 옛 경로(`from airflow.models.baseoperator import chain`)도 아직 동작하지만 내부적으로 `airflow.sdk` 구현으로 넘어가며, deprecated 상태입니다.

## TaskFlow와 `>>` 중 무엇을 쓸까

태스크끼리 데이터를 주고받을 때는 TaskFlow(`transform(extract())`)가 더 깔끔합니다. 의존성과 데이터 흐름을 한 번에 선언하니까요. 데이터를 주고받지 않는다면 `>>`를 씁니다. 한 DAG 안에서는 방식을 일관되게 유지하고, 가능하면 두 방식을 섞지 마세요.

```py
# 데이터 교환 없음 — >> 사용
check() >> load() >> notify()

# 데이터 교환 있음 — TaskFlow 사용
load(transform(extract()))
```

> **버전 업데이트 (Airflow 3.x) — 본문에 없는 내용**
>
> **1. 셋업/티어다운(setup/teardown) 태스크**
>
> 2.7에서 들어왔고 3.x에서는 `airflow.sdk`에서 바로 가져다 씁니다. 일반 의존성과 다르게 동작하는 특수한 관계입니다.
>
> ```py
> from airflow.sdk import setup, teardown
>
> @setup
> def create_cluster(): ...
>
> @teardown
> def delete_cluster(): ...
> ```
>
> **Setup - Teardown 관계라면**: `create`(Setup) 과정 중에 에러가 발생해도 짝지어진 `delete`(Teardown)가 실행되어 생성되다 만 잔여 리소스를 안전하게 청소합니다. (단, Setup 자체가 업스트림 조건으로 인해 '스킵'된 경우에는 Teardown도 실행되지 않습니다.)
>
> **2.** **`.as_teardown()`** **/** **`.as_setup()`**
>
> 데코레이터 대신 기존 태스크 객체에 역할을 붙이는 방식도 있습니다.
>
> ```py
> create = create_cluster()
> delete = delete_cluster()
> create >> run_job() >> delete.as_teardown(setups=create)
> ```

---
