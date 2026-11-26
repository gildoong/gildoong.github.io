---
title: "Apache Airflow 핵심 정리 (8) — Cron 스케줄링과 Data Intervals"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, scheduling, cron, data-interval, data-engineering]
description: "Airflow의 Cron 표현식, Data Interval과 Logical Date 개념, 그리고 Airflow 3.x에서의 스케줄링 변화를 정리한다."
---

### 왜 Cron인가? (Why Cron?)

![image](/assets/img/posts/airflow-08-cron-scheduling-data-intervals/img-01.png)

대부분의 데이터 파이프라인은 시간 기반(Time-based)으로 동작합니다. "매일 오전 6시에 일일 매출 리포트 실행하기", "매시간 유저 활동 테이블 갱신하기" 같은 작업들입니다. Cron은 이러한 주기적 작업을 깔끔하게 처리하며, 대다수의 파이프라인은 Cron만으로도 충분합니다.

### Cron 스케줄 정의하기 (Defining a Cron Schedule)

`@dag` 데코레이터의 `schedule` 파라미터에 Cron 표현식(또는 프리셋)을 전달합니다:

```py
from airflow.sdk import dag
from datetime import datetime

@dag(schedule="0 6 * * *", start_date=datetime(2024, 1, 1), catchup=False)
def daily_report():
    ...

@dag(schedule="@daily", start_date=datetime(2024, 1, 1), catchup=False)
def also_daily():
    ...
```

> **🔄 Airflow 3.0 변경 사항**
>
> 1. **`schedule`****의 기본값 변경 (****`None`****)**: Airflow 2.x에서는 `@dag()`에 `schedule`을 생략하면 기본값이 `timedelta(days=1)`(하루에 한 번 실행)이었습니다. 하지만 **Airflow 3.0부터는** **`schedule`****의 기본값이** **`None`****(수동 실행 전용)으로 변경**되었습니다.
> 2. **`catchup`****의 기본값 변경 (****`False`****)**: 위 예제에서는 `catchup=False`를 명시적으로 적어주었지만, **Airflow 3.0부터는 시스템 기본 설정(****`catchup_by_default`****) 자체가** **`False`****로 변경**되었습니다. 따라서 이제 `catchup=False`를 굳이 적지 않아도 과거 구간을 한꺼번에 실행하지 않습니다.

### Cron 표현식 레퍼런스 (Cron Expression Reference)

```txt
┌───────────── 분 (minute: 0–59)
│ ┌─────────── 시 (hour: 0–23)
│ │ ┌───────── 일 (day of month: 1–31)
│ │ │ ┌─────── 월 (month: 1–12)
│ │ │ │ ┌───── 요일 (day of week: 0–6, 일요일=0)
* * * * *
```

**자주 쓰이는 프리셋 (Common presets):**

| **프리셋 (Preset)** | **동일한 Cron 표현식 (Equivalent)** | **의미** |
| --- | --- | --- |
| `@hourly` | `0 * * * *` | 매시간 정각마다 |
| `@daily` | `0 0 * * *` | 매일 자정(00:00)마다 |
| `@weekly` | `0 0 * * 0` | 매주 일요일 자정마다 |
| `@monthly` | `0 0 1 * *` | 매월 1일 자정마다 |

### 흔히 하는 실수들 (Common Pitfalls) — Airflow 3.0에서 가장 크게 바뀐 부분!

- **`start_date`****는 첫 실행 날짜가 아닙니다 :**

  첫 실행은 `start_date + schedule_interval(스케줄 주기)` 시점에 트리거됩니다. 예를 들어 `start_date`가 `2024-01-01`이고 스케줄이 `@daily`라면, 첫 번째 실행은 하루라는 수집 구간이 끝나는 `2024-01-02 00:00`에 시작됩니다.

- **`catchup=False`****를 깜빡하는 것 :**

  `start_date`를 과거 날짜로 설정하고 `catchup=True`(2.x 기본값)로 두면, Airflow는 `start_date` 이후부터 현재까지 놓친 모든 주기(interval)에 대해 즉시 실행 큐를 생성하여 한꺼번에 돌립니다.

- **Cron은 기본적으로 UTC 기준입니다 :**

  Airflow는 DAG에 별도의 타임존(`timezone`)을 설정하거나 전역 설정을 바꾸지 않는 한, 모든 Cron 시간을 **UTC(협정 세계시)** 기준으로 해석합니다. (한국 시간 KST로 맞추려면 `pendulum.timezone("Asia/Seoul")` 등을 설정해야 합니다.)

### [필독] Airflow 3.0에서의 스케줄링 패러다임 변화

위 Common Pitfalls의 첫 번째, 두 번째 항목은 **Airflow 3.0으로 넘어오면서 기본 동작이 완전히 뒤바뀌었습니다.** 데이터 엔지니어들이 2.x에서 3.0으로 마이그레이션할 때 가장 많이 겪는 함정이니 꼭 알아두세요.

#### 1. Cron의 기본 동작 변화: `CronDataIntervalTimetable` → `CronTriggerTimetable`

- **Airflow 2.x (구간 끝난 후 실행):** `schedule="0 0 * * *"`을 쓰면 **데이터 구간(Data Interval)** 개념이 적용되었습니다. 1월 1일 하루 치 데이터를 처리하기 위해 구간이 끝나는 **1월 2일 00:00에 첫 실행**이 돌았고, 이때 컨텍스트의 실행 기준일(`logical_date`, `ds`)은 `2024-01-01`이었습니다.
- **Airflow 3.0 (정각 즉시 트리거):** Airflow 3.0부터는 `create_cron_data_intervals` 설정의 기본값이 `False`로 바뀌면서, 일반 Cron 표현식을 쓰면 `CronTriggerTimetable`로 동작합니다. 즉, 일반적인 리눅스 crontab처럼 "지정한 시간 정각에 대기 없이 바로 실행"되며, `logical_date`(`ds`) 역시 실행된 그 시점 날짜가 됩니다.
  - 예: 1월 2일 00:00에 실행된 작업의 `ds` 값이 Airflow 2에서는 `2024-01-01`이었지만, **Airflow 3에서는** **`2024-01-02`****가 됩니다.**
  - 만약 Airflow 3.0에서도 예전처럼 "어제 하루 치 데이터 구간(`data_interval_start` ~ `data_interval_end`)이 끝난 뒤에 실행"되는 방식을 유지하고 싶다면, 단순 문자열 대신 명시적으로 타임테이블 클래스를 지정해야 합니다.

```py
# Airflow 3.0에서 2.x 방식(구간 종료 후 실행)을 명시적으로 사용하는 법
from airflow.sdk import dag
from airflow.timetables.interval import CronDataIntervalTimetable
import pendulum

@dag(
    schedule=CronDataIntervalTimetable("0 0 * * *", timezone=pendulum.timezone("Asia/Seoul")),
    start_date=pendulum.datetime(2024, 1, 1, tz="Asia/Seoul"),)
def daily_batch_with_interval():
    ...
```

#### 2. `catchup` 기본값이 `False`로 변경됨

- **Airflow 2.x:** 기본값이 `catchup=True`여서 실수로 빼먹으면 수백 개의 과거 작업이 동시에 폭주하는 사고가 잦았습니다.
- **Airflow 3.0:** 기본값이 `catchup=False`로 변경되었습니다. 이제 `catchup=False`를 생략해도 안전하며, 과거 데이터를 소급 적재해야 할 때는 UI나 CLI의 **Backfill(백필)** 기능을 명시적으로 실행하는 것이 표준입니다.

#### 3. `execution_date` 완전 삭제

- 과거 1.x~2.x 시절부터 관성적으로 쓰던 `execution_date` 변수와 파라미터가 Airflow 3.0에서 완전히 제거(Removed)되었습니다. 이제는 반드시 **`logical_date`** 또는 구간 변수인 `data_interval_start`, `data_interval_end`를 사용해야 합니다.

## **Data Intervals**

### "Execution Date(실행 날짜)"의 문제점 (The Problem with "Execution Date")

Airflow는 원래 DAG가 실행된 시점을 나타내기 위해 `execution_date`라는 용어를 사용했습니다. 하지만 4월 5일에 실행되는 일일(daily) DAG는 4월 5일의 데이터를 처리하는 것이 아니라, 이미 하루가 온전히 끝난 **4월 4일의 데이터**를 처리합니다. 즉, `execution_date`는 '데이터 범위(window)'가 아니라 '트리거된 시간'처럼 들려서 사람들을 매우 혼란스럽게 만들었습니다.

따라서 Airflow 2.2 버전부터 `execution_date`는 사용 중단(deprecated)되었고, 이를 대체하기 위해 **`data_interval_start`**(데이터 구간 시작)와 **`data_interval_end`**(데이터 구간 끝)가 도입되었습니다.

> **🔄 Airflow 3.0 변경 사항**
>
> - **`execution_date`** **완전 삭제**: Airflow 2.2에서 사용 중단(Deprecated) 경고가 떴던 `execution_date`는 Airflow 3.0에서 완전히 삭제(Removed)되었습니다. 이제 코드나 진자 템플릿({% raw %}`{{ execution_date }}`{% endraw %})에서 이 이름을 쓰면 즉시 에러가 발생합니다.

### 데이터 구간이란 무엇인가? (What Is a Data Interval?)

모든 DAG 실행(DAG Run)은 자신이 책임지고 처리해야 할 시간의 창(window), 즉 데이터 구간(Data Interval)을 가집니다.

```txt
스케줄: 매일 오전 06:00 (daily at 06:00)

2026-04-05 06:00에 트리거된 실행(Run)의 경우:
  data_interval_start = 2026-04-04 06:00:00
  data_interval_end   = 2026-04-05 06:00:00
```

4월 5일에 실행된 작업은 전날(4월 4일 06시 ~ 4월 5일 06시)의 데이터를 처리합니다. 이 작업을 내일 다시 재실행(Re-run)하더라도 똑같은 구간의 데이터를 조회하므로 항상 동일한 결과를 만들어냅니다. 이를 멱등성(Idempotency)이라고 합니다.

### 태스크에서 데이터 구간 사용하기 (Using the Interval in a Task)

```py
from airflow.sdk import dag, task
from datetime import datetime

@dag(schedule="0 6 * * *", start_date=datetime(2024, 1, 1), catchup=False)
def data_interval():

    @task
    def process(data_interval_start=None, data_interval_end=None):
        print(f"Interval: {data_interval_start} → {data_interval_end}")
        query = f"""
            SELECT * FROM orders
            WHERE created_at >= '{data_interval_start}'
              AND created_at <  '{data_interval_end}'
        """
        print(f"Query: {query}")

    process()

data_interval()
```

함수의 파라미터 이름을 `data_interval_start`, `data_interval_end`로 정확히 맞춰 적기만 하면, Airflow가 실행 시점에 해당 값들을 자동으로 주입(inject)해 줍니다.

### 위 강의안 코드를 Airflow 3.0에서 그대로 실행하면 생기는 일!

#### 1. 강의안 코드의 문제점 (`schedule="0 6 * * *"`의 함정)

강의안 작성자는 `from airflow.sdk` (Airflow 3.0 문법)를 쓰면서도, 스케줄에는 옛날 방식 그대로 단순 문자열 `schedule="0 6 * * *"`을 넣었습니다.

- 앞서 배웠듯, Airflow 3.0에서 단순 크론 문자열을 넣으면 `CronTriggerTimetable`(구간 없음)로 동작합니다.
- 따라서 `2026-04-05 06:00`에 이 DAG가 실행되면:
  - `data_interval_start` = **`2026-04-05 06:00:00`**
  - `data_interval_end` = **`2026-04-05 06:00:00`** (둘이 똑같아짐!)
- 결국 SQL 쿼리가 아래처럼 만들어집니다:
  ```sql
  SELECT * FROM orders
  WHERE created_at >= '2026-04-05 06:00:00'
    AND created_at <  '2026-04-05 06:00:00'  -- 시작과 끝이 같으므로 결과는 무조건 0건!
  ```

  **아무 데이터도 뽑히지 않는 심각한 버그**가 발생합니다. (강의안 제작자가 Airflow 2.x 교안의 import 구문만 `airflow.sdk`로 바꾸고, 3.0의 스케줄러 변경 사항은 미처 반영하지 못한 전형적인 사례입니다.)

#### 2. Airflow 3.0에서 강의안의 의도대로 작동하게 고치는 법

Airflow 3.0에서 강의안 설명처럼 `2026-04-04 06:00` ~ `2026-04-05 06:00`이라는 **데이터 구간(Data Interval)을 정상적으로 쓰려면**, 반드시 `CronDataIntervalTimetable`을 명시해야 합니다.

```py
from airflow.sdk import dag, task
from airflow.timetables.interval import CronDataIntervalTimetable  # 필수 임포트!
from datetime import datetime

# 문자열 "0 6 * * *" 대신 CronDataIntervalTimetable로 감싸줍니다.
@dag(
    schedule=CronDataIntervalTimetable("0 6 * * *", timezone="UTC"),
    start_date=datetime(2024, 1, 1),
    catchup=False)
def data_interval_fixed_for_v3():

    @task
    def process(data_interval_start=None, data_interval_end=None):
        # 이제 정상적으로 2026-04-04 06:00 → 2026-04-05 06:00 이 출력됩니다!
        print(f"Interval: {data_interval_start} → {data_interval_end}")
...
```

*(또는 Airflow 전체 설정 파일인* *`airflow.cfg`**에서* *`create_cron_data_intervals = True`**로 옵션을 켜두어야만 강의안 코드가 그대로 작동합니다.)*

### 흔히 하는 실수들 (Common Pitfalls)

- **`data_interval_start`** **대신** **`ds`****를 사용하는 것:**

  `ds`는 논리적 날짜 문자열(`YYYY-MM-DD`)일 뿐, 정확한 구간의 경계(시간 포함)를 나타내지 못합니다(예: 오전 6시 기준 스케줄인데 `ds`는 시간 정보 없이 날짜만 나옴). 하위 호환성을 위해 유지되고는 있지만, `data_interval_start`를 쓰는 것이 훨씬 명확합니다.

- **종료 범위(end bound)에서 1초/1일 겹침 실수(Off-by-one error):**

  데이터 구간은 수학적으로 **`[start, end)`** (시작은 포함하고, 끝은 포함하지 않음)입니다. 따라서 SQL 조건문을 짤 때 `<= end`가 아니라 반드시 `>= start AND < end`로 필터링해야, 정각(`06:00:00`)에 생성된 데이터가 오늘 실행과 내일 실행 두 번 중복해서 처리되는 것을 막을 수 있습니다.

- **수동 실행(Manual triggers)에는 자연스러운 구간이 없습니다:**

  UI에서 버튼을 눌러 DAG를 수동으로 실행하면, Airflow는 `start`와 `end` 양쪽 모두를 '버튼을 누른 현재 시각'으로 똑같이 설정해 버립니다. (방금 위에서 설명한 Airflow 3.0의 기본 동작과 똑같은 현상이 벌어집니다!) 따라서 수동 실행을 할 수도 있는 파이프라인이라면 코드에서 이 예외 상황을 안전하게 처리해야 합니다.

> **수동 실행이나 Airflow 3.0 기본 스케줄에서도 안전하게 방어 코드를 짜려면?**
>
> 만약 `data_interval_start == data_interval_end`인 상황(수동 실행 등)이 감지되면, 기준 시각에서 하루(`timedelta(days=1)`)를 강제로 빼서 구간을 만들어주는 방어 로직을 넣기도 합니다.
