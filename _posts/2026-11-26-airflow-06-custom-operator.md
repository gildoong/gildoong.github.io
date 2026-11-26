---
title: "Apache Airflow 핵심 정리 (6) — Custom Operator 설계와 구현"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, custom-operator, base-operator, data-engineering]
description: "BaseOperator를 상속해 재사용 가능한 Custom Operator를 구현하는 방법, template_fields와 Airflow 3.x 주의사항을 정리한다."
---

## 커스텀 오퍼레이터는 왜 만드는가

Airflow의 내장 오퍼레이터는 흔한 동작을 대부분 덮지만, 파이프라인에는 도메인에 특화된 로직이 필요할 때가 많습니다. warehouse 스키마에 맞춘 데이터 품질 검사, 내부 API 전용 수집 패턴, `PythonOperator`에 깔끔하게 담기지 않는 변환 단계 같은 것들입니다.

커스텀 오퍼레이터는 그런 로직을 재사용 가능하고 테스트 가능한 클래스로 묶어 줍니다. 한 번 만들어 두면 내장 오퍼레이터처럼 어느 DAG에서든 쓸 수 있습니다.

## 커스텀 오퍼레이터 작성하기

`BaseOperator`를 상속하고 `execute()` 메서드를 구현합니다.

```py
from airflow.sdk import BaseOperator, BaseHook

class DataQualityOperator(BaseOperator):

    def __init__(self, table: str, conn_id: str, min_rows: int = 1, **kwargs):
        super().__init__(**kwargs)
        self.table = table
        self.conn_id = conn_id
        self.min_rows = min_rows

    def execute(self, context):
        hook = BaseHook.get_hook(self.conn_id)    # 연결은 훅에 맡깁니다
        result = hook.get_first(f"SELECT COUNT(*) FROM {self.table}")
        row_count = result[0]
        self.log.info(f"Table '{self.table}' has {row_count} rows")
        if row_count < self.min_rows:
            raise ValueError(
                f"Data quality failed: '{self.table}' has {row_count} rows, expected >= {self.min_rows}"
            )
```

> **버전 업데이트 (Airflow 3.x)**
>
> import 두 줄을 고쳤습니다. `from airflow.models import BaseOperator`와 `from airflow.hooks.base import BaseHook`은 모두 `from airflow.sdk import BaseOperator, BaseHook`으로 바뀝니다. 옛 경로도 아직 import는 되지만 둘 다 `airflow.sdk` 구현을 가리키는 deprecated 통로입니다.
>
> 나머지는 그대로입니다. `BaseHook.get_hook(conn_id)`은 3.3.2에도 있고, 내부적으로 커넥션을 가져온 뒤 `connection.get_hook()`을 호출합니다. `execute(self, context)` 구조와 `self.log`도 변함이 없습니다.

## DAG에서 오퍼레이터 사용하기

```py
from airflow.sdk import dag
from datetime import datetime
from operators.data_quality import DataQualityOperator

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def pipeline():

    check = DataQualityOperator(
        task_id="check_orders",
        table="orders",
        conn_id="postgres_prod",
        min_rows=100,
    )

pipeline()
```

이 예제는 3.x에서 그대로 동작합니다. DAG 폴더 안의 `operators/` 디렉터리에서 import하는 방식은 앞의 커스텀 훅 단원과 같습니다.

## 설계할 때 지킬 것

- **`**kwargs`****를 반드시** **`super().__init__(**kwargs)`****로 넘길 것** — `task_id`, `retries`, `on_failure_callback` 같은 표준 Airflow 파라미터가 부모 클래스로 전달됩니다. 빠뜨리면 기본적인 태스크 설정이 먹히지 않습니다.
- **외부 연결은 훅으로** — `execute()` 안에서 직접 연결을 열지 마세요. 훅을 써야 자격 증명이 커넥션 저장소에 남습니다.
- **`self.log`****를 쓸 것** — `BaseOperator`가 로거를 제공합니다. `print()` 대신 `self.log.info(...)`를 써야 Airflow 태스크 로그에 출력이 남습니다.
- **실패하면 예외를 던질 것** — `execute()`가 예외를 던져야 태스크가 실패합니다. 정상적으로 반환하면 성공으로 처리됩니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 세 번째 항목이 3.x에서 더 중요해졌습니다. 태스크 로그는 이제 API 서버를 거쳐 수집됩니다. `self.log`를 쓰면 정상적으로 전달되지만, `print()` 출력은 수집 경로가 달라 UI에서 보이지 않거나 뒤섞여 보일 수 있습니다.
>
> 네 번째 항목도 그대로 유효합니다. 덧붙이면 `execute()`의 반환값은 자동으로 XCom에 저장되고(`return_value` 키), 이 값도 API 서버를 거칩니다. 큰 객체를 반환하지 않도록 주의하세요.

## 흔한 함정

- **`__init__`****에** **`**kwargs`****가 없는 경우** — `retries=3` 같은 표준 파라미터를 받지 못합니다. 항상 `**kwargs`를 받아 `super().__init__(**kwargs)`로 넘기세요.
- **`execute()`** **안의 SQL 인젝션** — `self.table`이 외부 입력에서 온다면 검증하세요. 신뢰할 수 없는 문자열을 SQL에 그대로 끼워 넣지 마세요. 자칫하다가는 잘못된 쿼리로 테이블을 날려버리는 실수를 범할 수 있습니다.
- **실행 사이에** **`self`****에 상태를 저장하는 것** —  실행에 대한 정보는 context에 이미 들어있습니다. 만일 `execute()` 메서드에서 self에 상태를 저장하더라도 다음 실행에는 남아 있지 않고 교체되니 남긴다면 외부에 남겨야 합니다.

```py
def execute(self, context):
    row_count = ...
    return row_count              # XCom에 저장됨 → 같은 실행 안의 다른 태스크가 읽음

    # 실행 사이에 값을 넘기려면
    Variable.set("last_row_count", row_count)   # 또는 DB, 파일 등 외부 저장소
```

> **버전 업데이트 (Airflow 3.x)**
>
> 세 번째 항목의 이유가 더 분명해졌습니다. 3.x에서 워커는 DAG 파일을 직접 실행하는 게 아니라 직렬화된 DAG에서 오퍼레이터를 매번 새로 복원합니다. 인스턴스에 저장한 값은 애초에 다음 실행으로 넘어가지 않습니다. 저장해 봐야 효과가 없는 구조입니다.
>
> `context`의 키 구성도 바뀌었습니다. 2.x에서 쓰던 `execution_date`, `next_ds`, `prev_ds`, `yesterday_ds`, `tomorrow_ds`는 3.x에서 제거되었습니다. 설치된 3.3.2의 `Context` 정의에 들어 있는 주요 키는 다음과 같습니다.
>
> ```txt
> dag, dag_run, task, task_instance(ti), run_id, logical_date,
> data_interval_start, data_interval_end, ds, ds_nodash, ts, ts_nodash,
> params, conn, macros, try_number, test_mode,
> prev_start_date_success, prev_data_interval_start_success, ...
> ```
>
> `execution_date`를 쓰던 코드는 `logical_date`로 바꿔야 합니다.

> **버전 업데이트 (Airflow 3.x) — 본문에 없는 내용**
>
> 커스텀 오퍼레이터를 만들 때 거의 항상 같이 쓰게 되는 `template_fields`를 본문이 다루지 않습니다. 이 속성에 파라미터 이름을 적어 두면 해당 값에 Jinja 템플릿을 쓸 수 있습니다.
>
> ```py
> class DataQualityOperator(BaseOperator):
>     template_fields = ("table",)
> ```
>
> 이렇게 해 두면 {% raw %}`table="orders_{{ ds_nodash }}"`{% endraw %}처럼 쓸 수 있고, 값은 파싱 시점이 아니라 태스크 실행 직전에 채워집니다. 3.x에서도 2.x와 동일하게 동작하며, 기본값은 빈 튜플입니다.

---

## 실습

```py
from datetime import datetime
from airflow.sdk import dag
from airflow.models import BaseOperator
from exercises.custom_hook import WordCountHook

class WordCountOperator(BaseOperator):

    def __init__(self, url_path: str, conn_id: str = "http_example", **kwargs):
        super().__init__(**kwargs)
        self.url_path = url_path
        self.conn_id = conn_id

    def execute(self, context):
        hook = WordCountHook(conn_id=self.conn_id)
        count = hook.get_word_count(self.url_path)
        print(f"Word count for {self.url_path}: {count}")
        return count

@dag(
    schedule=None,
    start_date=datetime(2024, 1, 1),
    catchup=False,
)
def custom_operator():
    WordCountOperator(task_id="count_words", url_path="/get", conn_id="http_example")
    pass

custom_operator()
```
