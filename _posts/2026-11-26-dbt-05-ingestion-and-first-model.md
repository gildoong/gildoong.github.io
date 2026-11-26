---
title: "dbt 시작하기 (2) — 원시 데이터 적재(Ingestion)와 첫 번째 모델"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, ingestion, sql, staging, data-engineering]
description: "원시 데이터를 웨어하우스에 적재하고 첫 번째 dbt SQL 모델을 작성·실행하는 전체 흐름을 정리한다."
---

웨어하우스가 연결되었지만 현재는 비어 있는 상태입니다. 웨어하우스 안에 변환할 데이터가 들어오기 전까지 dbt는 아무런 작업도 수행할 수 없습니다. 이처럼 원시 데이터를 가져와 웨어하우스에 내려놓는 단계를 수집(Ingestion)이라고 부르며, 실제 기업 환경에서 이 작업은 애널리틱스 엔지니어의 담당 업무가 아닙니다.

### 실무에서는 누가 이 일을 담당하는가?

수집(Ingestion)은 데이터 엔지니어(Data Engineer)의 고유 영역입니다. 이들의 일상 업무는 원천 시스템(운영 앱의 Postgres 복제본, Salesforce 추출 데이터, 실시간 이벤트 스트림 등)을 웨어하우스에 연결하여 원시 바이트 단위 데이터가 안정적으로 적재되도록 만드는 것입니다. 이를 위해 다음과 같은 도구를 사용합니다.

- **관리형 커넥터 (Managed connectors):** Fivetran, Airbyte, Stitch, Hevo 등. 증분 동기화(Incremental sync), 스키마 변경 대응(Schema drift), 재시도 로직을 클릭 몇 번으로 해결하는 SaaS 도구.
- **커스텀 Python 또는 Spark 작업:** 기성 커넥터가 없거나 대규모 환경에서 상용 커넥터 비용이 너무 비쌀 때 직접 작성.
- **스트리밍 파이프라인 (Streaming pipelines):** 실시간 처리를 위한 Kafka → Snowpipe / BigQuery 스트리밍 삽입 → 웨어하우스 경로.

수집 메커니즘이 무엇이든 최종 결과물은 항상 동일합니다. 웨어하우스 안에 `raw_customers`, `raw_orders`, `stripe_charges`, `segment_events`와 같이 원천 데이터가 가공되지 않은 채 그대로 복제된 원시 테이블로 안착합니다. 애널리틱스 엔지니어(여러분)는 바로 이 테이블들을 읽으며 하루 업무를 시작합니다.

### 역할 분담 — 실제로 알아야 할 핵심

| **역할** | **담당 업무** |
| --- | --- |
| 애널리틱스 엔지니어 | 이미 웨어하우스에 들어와 있는 데이터를 변환합니다. `raw_*` 테이블이 정상적으로 존재하고 최신 상태라는 전제하에 작업하며, 데이터가 어떻게 들어왔는지까지 깊이 관여하지 않습니다. 최종 목표는 분석가와 대시보드가 조회할 정제되고, 테스트되었으며, 문서화된 마트(Marts)를 만드는 것입니다. |
| **데이터 엔지니어** | 수집을 구동하는 인프라를 총괄합니다(ELT의 **E**와 **L**). 적절한 커넥터를 선택하거나 커스텀 배치를 작성하고, 모니터링하며, 장애 시 복구하고, 웨어하우스 데이터가 최신 상태로 유지되도록 보장합니다. 원시 데이터를 "월간 활성 사용자(MAU)" 같은 비즈니스 지표로 바꾸는 SQL 로직은 작성하지 않습니다. |

작은 조직에서는 한 사람이 두 역할을 겸하기도 하지만, 책임 영역 자체는 명확히 구분됩니다. 본 강의는 전적으로 애널리틱스 엔지니어 영역을 다룹니다. 잠시 후 실행할 파이썬 스크립트는 데이터 엔지니어링 팀의 역할을 대신해 주는 가벼운 도구이며, 이를 통해 수집 인프라 고민 없이 변환(T)에 온전히 집중할 수 있도록 돕습니다.

이 단계가 바로 ELT의 'L(적재)'이며, dbt 모델이 돌기 전에 이미 끝나 있어야 하는 단계입니다.

### 본 강의에서 단순화한 방식

본 강의에서는 Fivetran 유료 구독이나 복잡한 Kafka 클러스터를 사용하지 않습니다. 애널리틱스 엔지니어 관점을 배우는 데 그런 대형 인프라는 불필요하기 때문입니다. 대신 30줄 남짓한 작은 Python 스크립트로 동일한 적재 과정을 구현합니다. `data/` 폴더 안의 CSV 파일을 읽어 DuckDB에 테이블로 저장하는 형태입니다.

| **단계** | **수행 작업** | **세부 내용** |
| --- | --- | --- |
| **1. 원천 CSV 파일** | 로컬 디스크 파일 | `data/raw_customers.csv`, `data/raw_orders.csv`, `data/raw_payments.csv` |
| **2.** **`scripts/ingest_raw.py`** | DuckDB 적재 실행 | `read_csv_auto` 함수 + `CREATE OR REPLACE TABLE` 쿼리 |
| **3.** **`database/dev.duckdb`** | 웨어하우스 테이블 생성 | `main.raw_customers`, `main.raw_orders`, `main.raw_payments` |

dbt 입장에서는 실제 대규모 수집 파이프라인과 아무런 차이가 없습니다. `main` 스키마에 3개의 `raw_*` 테이블이 준비되어 모델링을 기다리는 형태이기 때문입니다. 이 스크립트는 실무 수집 작업에서 골치 아픈 요소들(인증, 재시도, 스키마 변경 감지, 증분 적재, 모니터링)만 걷어낸 상태입니다.

### 왜 `dbt seed`를 쓰지 않는가?

dbt에는 CSV 파일을 웨어하우스로 업로드해 주는 내장 명령어인 `dbt seed`가 있습니다. 기술적으로는 `jaffle_shop` CSV를 시드로 올려도 동작하지만, 다음 두 가지 이유로 일부러 배제했습니다.

1. **잘못된 개념적 모델을 심어줄 수 있기 때문:** 시드(Seed)는 코드 저장소와 함께 관리해야 하는 매우 작고 정적인 기준 테이블(ISO 국가 코드, 요금제 등급 매핑 등)에 적합합니다. 수시로 변하는 대용량 "원시 운영 데이터(`raw_customers` 등)"에는 적합하지 않습니다. 둘을 혼동하면 수 MB만 넘어가도 터지는 CSV를 시드로 밀어 넣는 잘못된 습관이 생깁니다.
2. **`dbt seed`****의 올바른 용도를 뒤에서 배우기 때문:** 이후 스테이지에서 진짜 기준 매핑 테이블을 등록할 때 `dbt seed`를 다룹니다. 두 개념을 처음부터 분리해 두어야 학습 흐름이 꼬이지 않습니다.

### `jaffle_shop` 샘플 데이터셋

저장소 루트의 `data/` 경로(프로젝트 폴더 바깥)에 3개의 CSV 파일이 제공됩니다.

| **파일명** | **행 수** | **데이터 내용** |
| --- | --- | --- |
| **`raw_customers.csv`** | 약 100건 | 고객 식별 정보: `id`, `first_name`, `last_name` |
| **`raw_orders.csv`** | 약 99건 | 주문 정보: `id`, `user_id`, `order_date`, `status` |
| **`raw_payments.csv`** | 약 113건 | 결제 이벤트: `id`, `order_id`, `payment_method`, `amount` |

호주식 샌드위치를 파는 가상의 카페인 `jaffle_shop` 데이터로, dbt 공식 튜토리얼에서 사용하는 표준 벤치마크 데이터셋입니다. 학습 중 머릿속에 전체 스키마를 담고 있을 수 있을 만큼 가볍게 설계되었습니다.

> **참고:** CSV가 `dbt_project/seeds/`가 아닌 최상위 `data/`에 있는 이유는 `dbt_project/` 폴더가 `.gitignore` 처리되어 있기 때문입니다. 만약 프로젝트 폴더 안에 둔다면 `dbt-learn reset` 명령어를 쳤을 때 원본 CSV까지 삭제되므로, 초기화 시 작업물만 지워지고 원천 데이터는 안전하도록 바깥에 두었습니다.

### 적재 스크립트 코드 분석

`scripts/ingest_raw.py`는 몇 줄 안 되는 직관적인 코드입니다.

```py
con = duckdb.connect("database/dev.duckdb")
for csv in ["raw_customers.csv", "raw_orders.csv", "raw_payments.csv"]:
    table = csv[:-4]
    con.execute(
        f"CREATE OR REPLACE TABLE {table} AS "
        f"SELECT * FROM read_csv_auto('data/{csv}')"
    )
```

**코드 핵심 포인트:**

1. **`CREATE OR REPLACE TABLE`** **(멱등성 보장):** 스크립트를 여러 번 다시 실행해도 기존 테이블을 덮어쓰므로 언제든 안전하게 재실행할 수 있습니다.
2. **`read_csv_auto`****:** DuckDB 내장 CSV 파서로, 구분자 자동 감지 및 타입 추론을 수행하며 별도의 중간 복사 없이 테이블로 즉시 적재합니다.
3. **`main`** **스키마에 저장:** DuckDB의 기본 스키마입니다. 이후 dbt 모델을 만들 때는 다른 스키마(예: `main_main` 등)에 실체화되며, {% raw %}`{{ source(...) }}`{% endraw %} 문법을 통해 이 원시 테이블들을 조회하게 됩니다.

### 스크립트 실행 및 결과 확인

이전 실습에서 `cd dbt_project`로 이동해 있었으므로, 먼저 `cd ..`로 저장소 루트로 나온 뒤 실행해야 합니다.

```bash
uv run scripts/ingest_raw.py
```

*(이미 가상환경이 켜져 있다면* *`python scripts/ingest_raw.py`**로 실행해도 동일합니다.)*

정상 실행 시 다음과 같은 행 수 출력과 함께 완료 메시지가 나타납니다.

```bash
Ingesting into database/dev.duckdb
  raw_customers: 100 rows
  raw_orders: 99 rows
  raw_payments: 113 rows
Done.
```

데이터가 잘 들어갔는지 DuckDB CLI로 직접 확인해 볼 수도 있습니다:

```bash
duckdb database/dev.duckdb -c "SELECT count(*) FROM raw_customers;"
```

### 흔한 실수 및 주의사항

- **dbt가 돌아가는 도중 스크립트 실행:** DuckDB는 단일 프로세스 쓰기 잠금(Write-lock) 방식을 취합니다. dbt 프로세스가 파일을 물고 있으면 스크립트가 멈추거나 충돌합니다. 열려 있는 dbt 작업을 종료한 뒤 실행하세요.
- **수집 스크립트에 비즈니스 로직을 넣는 실수:** 절대 하지 마세요. 수집 스크립트는 원시 데이터를 훼손 없이 있는 그대로 적재하기만 해야 합니다. 컬럼명 변경, 형 변환, 조인, 필터링 등은 전부 dbt 모델 안에서 이루어져야 합니다. 수집 단계를 단순하게 유지해야 원천 소스를 다시 건드리지 않고도 dbt 코드 수정만으로 비즈니스 지표를 유연하게 재정의할 수 있습니다.
- **`raw_*`** **테이블을 시드로 착각하는 문제:** 이 테이블들은 dbt가 만든 것이 아니므로 dbt는 아직 존재를 알지 못합니다. 이 외부 테이블을 dbt에 알려주기 위해 뒤에서 {% raw %}`{{ source(...) }}`{% endraw %} 문법을 배우게 됩니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 저장소 루트로 이동 확인

```txt
cd ..        # dbt_project/ 안에 있는 경우에만 실행
pwd          # 현재 경로가 .../learn_dbt로 끝나는지 확인
```

#### 2. 가상환경 활성화

```bash
source .venv/bin/activate
```

#### 3. 수집 스크립트 실행

```bash
python scripts/ingest_raw.py
```

출력 확인:

```bash
Ingesting into database/dev.duckdb
  raw_customers: 100 rows
  raw_orders: 99 rows
  raw_payments: 113 rows
Done.
```

#### 4. (선택사항) 테이블 확인

```bash
duckdb database/dev.duckdb -c "SHOW TABLES;"
duckdb database/dev.duckdb -c "SELECT * FROM raw_customers LIMIT 5;"
```

#### 5. 실습 검증

터미널에서 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `database/dev.duckdb` 내부에 `raw_customers`, `raw_orders`, `raw_payments` 테이블이 정상적으로 존재하는가

### 실패 시 조치 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `ModuleNotFoundError: No module named 'duckdb'` | 가상환경이 꺼져 있습니다. `source .venv/bin/activate` 실행 |
| `python: can't open file 'scripts/ingest_raw.py'` | `dbt_project/` 폴더 안에서 실행하고 있습니다. `cd ..`로 이동하세요. |
| `FileNotFoundError: Missing CSV: data/raw_customers.csv` | 저장소 루트가 아닌 엉뚱한 디렉터리에 있습니다. `data/`, `scripts/`가 있는 루트로 이동하세요. |
| `IO Error: Could not set lock on file ... dev.duckdb` | 다른 프로세스(dbt나 DuckDB 셸)가 DB 파일을 사용 중입니다. 종료 후 재실행하세요. |

# 첫 번째 모델 만들기 (Your First Model)

이전 단계의 `scripts/ingest_raw.py` 실행을 통해 DuckDB 안에 3개의 원시 테이블이 적재되었습니다. 이제 dbt의 존재 이유이자 본질인 모델(Model)을 작성할 차례입니다.

첫 시작을 명확하고 단순하게 유지하기 위해, 소스 선언(`sources`), {% raw %}`{{ source(...) }}`{% endraw %} 문법, 실체화 설정(`materialization`) 같은 심화 개념은 이번 단계에서 잠시 건너뛰고 **가장 단순한 형태의 모델**을 먼저 만들어 봅니다. 바로 다음 실습(`add_sources`)에서 이 모델을 실무 표준 방식으로 리팩터링하게 됩니다.

### 모델(Model)이란 무엇인가?

![image](/assets/img/posts/dbt-05-ingestion-and-first-model/img-01.png)

dbt에서 모델이란 `models/` 디렉터리 아래에 위치하는 **단 하나의** **`SELECT`** **문을 담은** **`.sql`** **파일**을 의미합니다. `CREATE TABLE`, `INSERT`, 그 어떤 DDL 구문도 직접 작성하지 않습니다.

사용자가 쿼리 로직만 작성하면, dbt가 상황에 맞는 적절한 DDL로 감싸 웨어하우스에서 자동으로 실행해 줍니다. 만약 기존에 생성된 뷰가 이미 있다면 dbt가 알아서 삭제(Drop) 후 재생성(Rebuild)합니다.

이번에 작성할 파일은 Jinja 문법 없이 3개의 컬럼을 조회하고 이름을 바꾸는 순수 SQL로 구성되어 있으며, `main.raw_customers`(이전 스크립트로 적재된 실제 DuckDB 테이블)를 직접 조회하도록 하드코딩되어 있습니다.

> **참고:** 실무 dbt 코드에서는 이처럼 스키마와 테이블 이름을 직접 하드코딩하는 일이 거의 없습니다. 실무 모델은 항상 {% raw %}`{{ source(...) }}`{% endraw %}나 {% raw %}`{{ ref(...) }}`{% endraw %} 함수를 거쳐 참조합니다. 여기서 이름을 직접 적은 이유는 첫 모델을 작성할 때의 인지적 부담을 덜기 위함이며, 다음 실습에서 바로 리팩터링합니다.

### `dbt run` 실행 시 내부에서 일어나는 일

`dbt run --select stg__customers` 명령어를 실행하면 dbt는 모든 모델에 대해 동일한 4단계 루프를 순회합니다.

1. **구문 분석 (Parse):** `models/` 아래의 모든 파일을 읽어 프로젝트의 인메모리 구조를 생성합니다.
2. **컴파일 (Compile):** 모델 파일 내부의 모든 Jinja 구문({% raw %}`{{ source(...) }}`{% endraw %}, {% raw %}`{{ ref(...) }}`{% endraw %}, {% raw %}`{{ config(...) }}`{% endraw %}, 매크로 등)을 순수 SQL로 변환합니다. 변환된 SQL은 `target/compiled/` 경로에 기록되며, 이 단계에서는 아직 웨어하우스를 건드리지 않습니다.
3. **실행 (Execute):** 컴파일된 SQL을 적절한 DDL(기본값은 `CREATE OR REPLACE VIEW`)로 감싼 뒤 웨어하우스에 전달하여 실행합니다.
4. **기록 (Record):** 실행 결과, 로그, 매니페스트(Manifest)를 `target/` 폴더에 파일로 기록합니다.

따라서 여러분이 작성한 `stg__customers.sql`은 최종적으로 웨어하우스 내부에서 다음과 같은 형태로 변환되어 실행됩니다.

```sql
create or replace view dev.main_main.stg__customers as (
  select
      id as customer_id,
      first_name,
      last_name
  from main.raw_customers
);
```

*(여기서* *`dev`**는 DuckDB 파일* *`database/dev.duckdb`**를 뜻하며,* *`main_main`**은 dbt가 자체 모델들을 관리하기 위해 생성하는 스키마입니다.)*

사용자는 오직 **데이터 변환 로직**에만 집중하고, 보일러플레이트 코드 생성, 의존성 순서 제어, 스키마 관리, 정리 작업은 dbt가 전담합니다.

### dbt가 생성한 결과물 살펴보기

실행이 끝난 후 아래 두 위치를 확인해 볼 가치가 있습니다.

- **`dbt_project/target/compiled/dbt_project/models/staging/stg__customers.sql`****:** dbt가 컴파일하여 DuckDB에 실제로 전달한 순수 SQL 문장입니다. 지금은 하드코딩된 상태라 원본과 거의 같지만, 추후 `source()`나 `ref()`를 사용하면 동적으로 변환된 결과를 확인할 수 있습니다.
- **`dbt_project/target/run_results.json`****:** 직전 실행에 대한 구조화된 결과 로그(어떤 노드가 성공했는지, 소요 시간, 발생한 에러 메시지 등)입니다.

### `dbt compile` vs `dbt run`

| **명령어** | **동작 내용** |
| --- | --- |
| **`dbt compile`** | 코드를 파싱하고 컴파일만 수행합니다. 웨어하우스에 쿼리를 전송하지 않습니다. 실제로 실행하기 전 dbt가 어떤 SQL을 만들어내는지 미리 확인하고 싶을 때 유용합니다. |
| **`dbt run`** | 코드를 파싱 및 컴파일한 후, 웨어하우스에 직접 전송하여 테이블/뷰를 생성합니다. |

특정 모델이 의도대로 동작하지 않을 때는 **`dbt compile`****을 실행한 후** **`target/compiled/`** **폴더의 SQL 파일을 직접 확인하는 것**이 원인을 파악하는 가장 빠른 방법입니다.

### 흔한 실수 및 주의사항

- **수집(Ingestion) 단계 누락:** `main.raw_customers` 테이블은 이전 단계에서 `python scripts/ingest_raw.py`를 실행했을 때만 존재합니다. `Relation does not exist` 에러가 난다면 이전 수집 단계로 돌아가 실행하세요.
- **{% raw %}`{{ source(...) }}`{% endraw %}****를 너무 일찍 사용하는 경우:** 다음 실습에서 다룹니다. 매핑되는 `_sources.yml` 설정 없이 매크로부터 쓰면 구문 에러가 발생합니다.
- **모델 안에** **`CREATE TABLE`****을 직접 작성하는 경우:** 프레임워크의 규칙과 충돌합니다. DDL은 dbt의 몫이며, 사용자는 순수 `SELECT` 문만 작성해야 합니다.
- **Staging 단계에 복잡한 비즈니스 로직을 넣는 경우:** Staging 레이어는 컬럼명 변경, 타입 캐스팅, 경량 정제만을 위한 공간입니다. 테이블 조인, 행 필터링, 집계 작업은 Stage 2의 마트(Marts) 레이어에서 다룹니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 프로젝트 폴더로 이동

저장소 루트에서 다음 명령어를 실행합니다.

```bash
cd dbt_project
```

#### 2. staging 폴더 및 모델 파일 생성

```bash
mkdir -p models/staging
touch models/staging/stg__customers.sql
```

#### 3. 모델 파일 작성

`dbt_project/models/staging/stg__customers.sql` 파일을 열고 아래 코드를 그대로 붙여넣은 뒤 저장합니다.

```sql
select
    id          as customer_id,
    first_name,
    last_name
from main.raw_customers
```

어떤 복잡한 설정도 없는 순수 SQL입니다. `main.raw_customers`는 수집 스크립트가 만들어 둔 DuckDB 테이블 이름입니다.

#### 4. 모델 빌드 실행

```bash
dbt run --select stg__customers
```

터미널에 `1 of 1 START sql view model ... [OK ...]`와 같은 녹색 성공 메시지가 한 줄 출력되는지 확인합니다.

![image](/assets/img/posts/dbt-05-ingestion-and-first-model/img-02.png)

#### 5. 실습 검증

터미널에서 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `dbt run --select stg__customers` 명령어가 에러 없이 종료되는가 (`0`)
- `database/dev.duckdb` 내부에 `stg__customers` 뷰/테이블이 실제로 존재하는가

### 결과 직접 확인해 보기

저장소 루트에서 다음 명령어로 생성된 뷰를 직접 조회해 볼 수 있습니다:

```bash
duckdb database/dev.duckdb -c "SELECT * FROM stg__customers LIMIT 3;"
```

*(CLI가 없는 경우* *`python -c "import duckdb; print(duckdb.connect('database/dev.duckdb').execute('SELECT * FROM stg__customers LIMIT 3;').fetchall())"`**로 확인 가능합니다.)*

컬럼명이 `customer_id`로 변경되어 데이터가 출력되는 것을 확인할 수 있습니다.

### 주요 실패 원인 및 해결책

| **에러 증상** | **원인 및 해결 방법** |
| --- | --- |
| `Relation "dev"."main"."raw_customers" does not exist` | 데이터 수집을 건너뛰었습니다. 저장소 루트(`cd ..`)로 이동해 `python scripts/ingest_raw.py`를 실행하세요. |
| `Could not find profile named 'dbt_project'` | `dbt_project/profiles.yml` 파일이 누락되었거나 최상위 키 이름이 맞지 않습니다. `profiles.yml` 실습으로 돌아가 확인하세요. |

> 검증을 통과했다면 **n**을 누르세요. 다음 실습에서는 이 모델에 정식 `_sources.yml` 선언과 {% raw %}`{{ source(...) }}`{% endraw %} 함수를 적용하여 dbt의 DAG(의존성 그래프)에 올바르게 편입시키는 작업을 진행합니다.

# 소스(Sources) — dbt에 원시 테이블 알려주기

이전 실습에서 `stg__customers` 모델을 이미 성공적으로 빌드했습니다. 그렇다면 왜 이 작업을 다시 해야 할까요?

SQL에 `FROM main.raw_customers`라고 직접 적는 방식은 dbt 입장에서 '블랙박스(내부를 알 수 없는 미지의 대상)'와 같기 때문입니다. dbt는 해당 테이블이 실제로 존재하는지, DAG(의존성 그래프) 어디에 위치해야 하는지 전혀 알지 못하며, 데이터 계보(Lineage) 추적이나 빌드 순서 제어도 불가능해집니다. 이번 실습의 목적은 바로 이 문제를 해결하는 것입니다.

### 소스(Source)란 무엇인가?

dbt에서 소스(Source)란 Fivetran, Airbyte, 스트리밍 파이프라인, 혹은 앞서 실행한 `scripts/ingest_raw.py`처럼 **dbt 외부에서 웨어하우스로 들어온 원시 테이블에 붙여주는 논리적인 이름**입니다.

소스는 `dbt run` 명령어로 생성하는 대상이 아니며, "이런 원본 테이블이 존재한다"고 선언(Declare)하는 대상입니다. 한 번 선언해 두면 {% raw %}`{{ source(...) }}`{% endraw %} 매크로로 참조할 수 있는 정식 노드(Node)가 되어 데이터 계보도에 명확히 표시됩니다.

| **유형** | **생성 주체** | **참조 문법** |
| --- | --- | --- |
| **Source (소스)** | dbt 외부 시스템 (Airbyte, 수집 스크립트 등) | {% raw %}`{{ source('raw', 'raw_customers') }}`{% endraw %} |
| **Model (모델)** | `dbt run` 실행 시 dbt 자체 | {% raw %}`{{ ref('stg__customers') }}`{% endraw %} |
| **Seed (시드)** | `dbt seed` 실행 시 `seeds/`의 CSV로 dbt가 생성 | {% raw %}`{{ ref('country_codes') }}`{% endraw %} (모델과 동일한 `ref` 사용) |

`source()`와 `ref()` 두 매크로 모두 컴파일되면 실제 물리적 테이블 경로(예: `dev.main.raw_customers`)로 치환됩니다.

차이점은 **업스트림(선행 작업)의 소유권**입니다.

- `source()`: *"이 테이블은 외부에서 이미 들어와 있다고 가정한다."*
- `ref()`: *"이 모델은 dbt가 만든 것이니, 의존성에 따라 선행 모델을 먼저 빌드하라."*

### 왜 이것이 중요한가 — DAG (유향 비순환 그래프)

DAG(Directed Acyclic Graph)라는 단어가 생소할 수 있지만 개념은 단순합니다. 프로젝트 내의 모든 소스, 모델, 시드, 테스트는 점(Node)이고, {% raw %}`{{ source(...) }}`{% endraw %}나 {% raw %}`{{ ref(...) }}`{% endraw %} 호출은 한 점에서 다른 점으로 이어지는 화살표(Arrow)입니다. "비순환(Acyclic)"이란 화살표가 순환(Loop)하지 않고 오직 상류에서 하류로만 흐른다는 뜻입니다.

가장 쉬운 개념 모델은 "데이터의 가계도(족보)"입니다. 부모는 소스나 상위 모델이고, 자식은 하위 변환 모델입니다. dbt는 코드 내의 `source()`와 `ref()` 호출을 분석해 이 가계도를 자동으로 그리며, 이를 바탕으로 다음 작업들을 수행합니다.

- `dbt run` 실행 시 올바른 빌드 순서 결정
- 문서화 사이트(`dbt docs serve`)에서 클릭 가능한 시각적 데이터 계보(Lineage) 그래프 렌더링
- `-select source:raw+`와 같은 선택자(Selector)를 통해 "특정 소스 하류에 있는 모든 모델만 빌드"하도록 제어
- 상류 테이블에서 컬럼을 삭제하거나 변경할 때 영향을 받는 하류 모델 사전 파악

반면 `FROM main.raw_customers`처럼 하드코딩하면 dbt는 이 모든 연결 고리를 놓칩니다. 모델 자체는 빌드될지 몰라도 계보가 끊기고, 선택자 명령어가 작동하지 않으며, 데이터 최신성 검사(Freshness check)를 걸 대상도 없어집니다. 이를 바로잡는 방법은 **YAML 파일 단 하나를 추가하는 것**입니다.

### 소스 선언하기 (`_sources.yml`)

소스 선언은 `models/` 디렉터리 내부의 YAML 파일에 작성합니다. 관례상 `models/staging/` 경로에 `_sources.yml`이라는 파일명으로 둡니다.

```yaml
version: 2

sources:
  - name: raw                              # ← source('raw', ...)의 첫 번째 인자
    description: "Jaffle shop raw tables landed by scripts/ingest_raw.py"
    schema: main                           # ← 테이블이 실제로 위치한 DuckDB 스키마
    tables:
      - name: raw_customers                # ← source(..., 'raw_customers')의 두 번째 인자
      - name: raw_orders
      - name: raw_payments
```

**이 설정의 역할:**

1. dbt에게 DuckDB의 `main` 스키마 안에 `raw`라는 논리적 소스가 존재함을 알립니다.
2. 해당 소스에 포함된 3개의 물리 테이블 목록을 정의합니다.
3. 다른 모든 모델에서 {% raw %}`{{ source('raw', 'raw_customers') }}`{% endraw %} 형태로 참조할 수 있게 합니다.

추가적인 메타데이터 확장:

- **설명 및 담당자(Owner):** 자동 생성되는 문서 사이트에 표시됩니다.
- **데이터 최신성 임계치(Freshness thresholds):** 적재 시간 컬럼(`loaded_at_field`)과 기준 시간(예: 최근 24시간 이내)을 지정하면, `dbt source freshness` 명령어로 데이터 수집이 지연되었을 때 경고나 에러를 발생시킬 수 있습니다.
- **컬럼 단위 문서화 및 유효성 테스트:** 소스 레벨에서 컬럼별 제약 조건을 선언할 수 있습니다. (Stage 3에서 심화 학습)

### 모델 리팩터링

소스 선언을 마쳤다면, 모델의 `FROM` 절을 수정합니다.

{% raw %}
```sql
-- 변경 전 (하드코딩 방식)
from main.raw_customers

-- 변경 후 (소스 참조 방식)
from {{ source('raw', 'raw_customers') }}
```
{% endraw %}

바뀌는 것은 이 한 줄뿐입니다. `dbt run --select stg__customers`를 다시 실행해 보면 이전과 완전히 똑같이 녹색 성공 메시지가 뜨고 뷰가 생성됩니다. 하지만 **dbt가 프로젝트 구조를 바라보는 방식**은 완전히 달라졌습니다. 소스가 정식 노드로 등록되었고, 의존성 화살표가 이어졌으며, DAG가 올바르게 완성되었습니다.

### 흔한 실수 및 주의사항

- **소스 이름 오타:** `source('raw', ...)`의 첫 번째 인자는 `_sources.yml`의 `name:` 필드와 정확히 일치해야 합니다. 오타가 나면 `Found a source … but no matching source declaration` 에러가 발생합니다.
- **스키마 지정 오류:** `scripts/ingest_raw.py`는 DuckDB의 기본 스키마인 `main`에 데이터를 썼습니다. 소스 이름이 `raw`라고 해서 `schema: raw`로 적으면 안 됩니다. `schema:`는 논리적 이름이 아니라 **실제 물리적 위치**를 적는 곳입니다.
- **YAML 들여쓰기:** 스페이스 2칸 간격을 정확히 유지하고 탭(Tab) 키는 사용하지 마세요.
- **파일 위치:** `_sources.yml`은 반드시 `models/` 디렉터리 하위에 있어야 합니다. 프로젝트 루트나 `seeds/` 등에 두면 dbt가 파일을 인식하지 못합니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 프로젝트 폴더 위치 확인

```bash
cd dbt_project   # 아직 dbt_project 내부에 있지 않은 경우 실행
```

#### 2. 소스 설정 파일 생성

`dbt_project/models/staging/_sources.yml` 파일을 생성하고 아래 내용을 입력합니다.

*(파일명 앞의 언더스코어* *`_`**는 파일 정렬 시 폴더 맨 위에 표시되도록 하는 현업 관례입니다.)*

```yaml
version: 2

sources:
  - name: raw
    description: "Jaffle shop raw tables landed by scripts/ingest_raw.py"
    schema: main
    tables:
      - name: raw_customers
      - name: raw_orders
      - name: raw_payments
```

#### 3. 모델 파일 수정

`dbt_project/models/staging/stg__customers.sql` 파일을 열고 `FROM` 절을 수정합니다.

{% raw %}
```sql
select
    id          as customer_id,
    first_name,
    last_name
from {{ source('raw', 'raw_customers') }}
```
{% endraw %}

#### 4. 모델 빌드 실행

```bash
dbt run --select stg__customers
```

동일하게 성공 메시지가 출력되는지 확인합니다.

![image](/assets/img/posts/dbt-05-ingestion-and-first-model/img-03.png)

#### 5. DAG에 소스가 등록되었는지 확인

다음 명령어로 dbt가 인식한 소스 목록을 조회합니다.

```bash
dbt ls --resource-type source
```

출력 결과:

```bash
dbt_project.raw.raw_customers
dbt_project.raw.raw_orders
dbt_project.raw.raw_payments
```

이제 이 3개 테이블은 완전한 1급 DAG 노드로 등록되었습니다.

#### 6. 실습 검증

터미널에서 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `dbt_project/models/staging/_sources.yml` 파일이 존재하며 필수 내용이 올바르게 작성되어 있는가

### 주요 오류 증상 및 해결책

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `Found a source ... but no matching source declaration` | `_sources.yml`이 누락되었거나, `name:` 값이 다르거나, `tables:` 아래에 `raw_customers`가 빠졌습니다. |
| `Relation "dev"."raw"."raw_customers" does not exist` | `_sources.yml`의 `schema:`가 잘못되었습니다. DuckDB 기본값인 `main`으로 설정되어 있는지 확인하세요. |
| `YAML parse error (mapping values are not allowed...)` | YAML 들여쓰기 오류입니다. 탭을 스페이스 2칸으로 수정하세요. |
