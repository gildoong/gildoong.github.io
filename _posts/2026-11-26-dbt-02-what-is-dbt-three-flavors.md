---
title: "dbt 입문 (2) — dbt란 무엇인가와 세 가지 버전(Core, Cloud, Fusion)"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-core, dbt-cloud, elt, data-engineering]
description: "dbt의 핵심 개념과 작동 원리, 그리고 dbt Core·dbt Cloud·dbt Fusion 세 가지 버전의 차이를 정리한다."
---

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-01.png)

# dbt란 무엇인가? (What is dbt?)

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-02.png)

### 한 줄 정의

> **dbt(data build tool)는 모델의 유향 비순환 그래프(DAG) 구조를 통해, 내장된 테스트·문서화·데이터 계보 기능을 바탕으로 SQL 데이터 변환을 효율적으로 수행할 수 있게 돕는 CLI 도구입니다.**

이게 전부입니다.

dbt는 Spark 같은 분산 엔진이 아닙니다. Postgres나 Snowflake 같은 데이터베이스도 아닙니다. **SQL 기반의 데이터 변환 작업을 체계적으로 관리해 주는 도구**입니다. 사용자가 `SELECT` 문을 작성하면, 의존성 관계 해결, `CREATE TABLE` / `CREATE VIEW` 래핑, 올바른 순서로 모델 실행하기, 문서 자동 생성, 테스트 실행, 감사 가능한 아티팩트 산출 등 나머지 모든 작업을 dbt가 알아서 처리합니다.

### 핵심 아이디어: 모델은 곧 `SELECT` 문이다

dbt에서 "모델(Model)"은 그저 `SELECT` 쿼리를 담고 있는 하나의 `.sql` 파일일 뿐입니다. `CREATE TABLE`이나 `INSERT INTO` 같은 DDL/DML 구문을 작성할 필요가 없습니다. dbt가 모델 설정값을 바탕으로 이를 대신 처리해 줍니다.

{% raw %}
```sql
-- models/staging/stg__customers.sql
select
    id          as customer_id,
    first_name,
    last_name
from {{ ref('raw_customers') }}
```
{% endraw %}

모델은 SQL 변환 로직에 구체적인 실체를 부여합니다. 각 모델은 데이터 웨어하우스 내부에서 한 가지 데이터 형태를 다른 형태로 변환하는 규칙을 정의합니다. dbt를 실행하면 이 쿼리들을 동작시켜 변환된 데이터를 테이블(Table)이나 뷰(View)의 형태로 실체화(Materialize)합니다.

### 내부 동작 원리: 컴파일러(Compiler)와 실행기(Runner)

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-03.png)

내부적으로 dbt는 **컴파일러**와 **실행기**라는 두 가지 역할을 수행합니다. 사용자가 dbt 모델을 작성하고 터미널에서 몇 가지 명령어를 실행하면, dbt는 모든 모델 코드를 순수 SQL 문장으로 컴파일한 다음, 이를 실제 데이터 웨어하우스(Snowflake, BigQuery, Databricks, DuckDB)나 엔진(Spark, Trino)에 전달하여 실행합니다.

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-04.png)

dbt는 데이터를 직접 로드하지 않으며, 데이터의 실제 내용(스키마와 일부 메타데이터 제외)을 들여다보지도 않습니다. 모든 데이터는 온전히 웨어하우스 내부에 머뭅니다. **dbt가 지휘자(Conductor)라면, 웨어하우스는 오케스트라(Orchestra)입니다.**

### SQL + Jinja: 의존성 파악의 비밀

모델 코드는 순수 SQL로만 이루어져 있지 않습니다. **SQL에 Jinja 템플릿 문법이 결합**되어 있습니다. 이 Jinja 문법이 dbt에 두 가지 강력한 기능(`source()`와 `ref()`)을 부여합니다.

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-05.png)

- {% raw %}`{{ source('jaffle_shop', 'raw_customers') }}`{% endraw %}: dbt가 생성하지 않은 웨어하우스 내의 실제 물리 테이블(Fivetran 같은 업스트림 도구로 로드된 원시 데이터)을 가리킵니다.
- {% raw %}`{{ ref('stg__customers') }}`{% endraw %}: 프로젝트 내의 다른 dbt 모델을 참조합니다. dbt는 컴파일 시점에 이를 올바른 실제 테이블 이름으로 치환하고, 이를 바탕으로 DAG(의존성 그래프)를 생성합니다.

이 두 요소가 결합해 완전한 데이터 변환 계보(Lineage)를 완성합니다. 가장 왼쪽에 있는 모델들은 `source()`를 통해 물리 테이블을 가리키고, 그 이후의 모든 모델은 `ref()`를 사용해 이전 모델의 결과물을 사슬처럼 엮어나갑니다.

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-06.png)

그래프의 각 노드(Node)는 모델이고, 각 화살표(Arrow)는 `ref()` 관계를 뜻합니다. dbt는 런타임에 이 그래프를 순회하며 올바른 순서대로 모델을 빌드합니다. 따라서 사용자가 `CREATE TABLE`을 직접 작성하거나 실행 의존성을 수동으로 스케줄링할 필요가 없습니다.

또한 dbt는 모듈식의 재사용 가능한 모델 구조 설계를 가능하게 하여, 팀이 거대한 변환 작업을 유지보수하기 쉬운 작은 단위로 쪼갤 수 있도록 돕습니다. 프로덕션 배포 전 모델을 테스트하여 예상한 결과가 나오는지 검증할 수 있고, 변환 흐름과 계보를 한눈에 볼 수 있는 문서를 자동으로 생성합니다. dbt 프로젝트는 순수 코드로 관리되므로 소프트웨어 엔지니어링과 마찬가지로 Git을 통한 버전 관리, PR 협업, 롤백, CI/CD 구축이 자연스럽게 가능합니다.

### dbt를 사용하는 이유

| **기능** | **dbt가 없을 때** | **dbt가 있을 때** |
| --- | --- | --- |
| **의존성 관리** | 실행 순서를 수동으로 관리하거나 Airflow 태스크로 직접 지정 | `ref()` 호출을 통해 자동 추론; dbt가 알아서 DAG 구축 |
| **테스트** | 직접 작성한 쿼리를 별도로 스케줄링하여 실행 | YAML 파일에 `not_null`, `unique`, `relationships` 등을 선언하면 dbt가 자동 생성 및 실행 |
| **문서화** | 방치되어 낡아버리는 위키(Wiki) 문서 | YAML과 코드로부터 컬럼 레벨 계보가 포함된 문서를 자동 생성 |
| **재사용성** | 스크립트 간 SQL 복사 & 붙여넣기 | 매크로(Jinja 템플릿 기반 SQL) 및 패키지 활용 |
| **환경 분리** | 개발(Dev)과 운영(Prod) 스키마를 쿼리에서 수동으로 변경 | `profiles.yml` 설정 하나로 여러 대상 환경 손쉽게 전환 |
| **버전 관리** | SQL이 사내 위키나 BI 툴 내부 설정에 파편화되어 존재 | SQL이 Git 저장소에 보관되며, PR 코드 리뷰 및 CI 파이프라인 적용 가능 |

### 모던 데이터 스택에서 dbt의 위치

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-07.png)

| **단계** | **역할/도구** | **대표 예시** |
| --- | --- | --- |
| **소스 (Sources)** | 운영 시스템 및 원천 데이터 | Salesforce, Stripe, Postgres, Kafka, S3 버킷 |
| **E + L** | 수집 / 적재 도구 | Fivetran, Airbyte, 커스텀 Python 스크립트 |
| **웨어하우스 + T** | 스토리지 + dbt(변환) | Snowflake / BigQuery / Databricks / DuckDB — **dbt는 웨어하우스 내부에서 실행되는 T(변환) 레이어 담당** |
| **BI / ML** | 다운스트림 데이터 소비자 | Looker, Tableau, Mode, Hex, Jupyter, ML 모델 |

dbt의 임무는 딱 하나입니다. 웨어하우스로 데이터를 옮겨오지도 않고, 최종 결과를 시각화하지도 않습니다. **이미 웨어하우스에 들어와 있는 데이터를 변환하는 일만 수행합니다.**

### 실제로 작성하게 되는 코드

dbt 프로젝트는 주로 다음 4가지 파일로 구성됩니다.

1. `.sql` 모델: 실제 데이터 변환 로직
2. `.yml` 설정 파일: 소스 정의, 테스트, 문서화, 노출(exposures) 설정
3. `.csv` 시드(Seeds): `dbt seed`로 웨어하우스에 업로드하는 작은 정적 데이터(코드 매핑 테이블 등)
4. `.sql` 매크로(Macros): Jinja 템플릿 기반의 재사용 가능한 SQL 스니펫

이것이 다루게 될 파일의 전부이며, 나머지는 터미널에서 `dbt run`, `dbt test`, `dbt build` 명령어를 실행하는 과정입니다.

### 폭발적으로 성장한 배경

도입 추이를 살펴보면:

- 2016년: 3개 기업 도입으로 시작
- 2017년: 약 100개 기업
- 2018년: 약 280개 기업
- 2019년: 약 280개 기업 (정체기)
- 2021년: 5,000개 기업 돌파
- 2022년: 9,000개 기업 돌파

맥도날드, 나스닥, 디스코드, 쇼피파이 등 수많은 유수 기업이 dbt 위에서 분석 파이프라인을 운영하고 있습니다. dbt가 이토록 안착할 수 있었던 이유를 기술 수용 모델(UTAUT) 관점에서 정리하면 다음과 같습니다.

- **성과 기대치 (Performance expectancy):** SQL 변환의 작성, 테스트, 문서화 방식을 하나로 통일하여 유행이 아닌 '진짜 현업의 고통'을 해결해 주었습니다.
- **노력 기대치 (Effort expectancy):** 데이터 엔지니어, 애널리틱스 엔지니어, 분석가 모두 이미 SQL에 익숙합니다. 30분 정도 Jinja 기초만 익히면 누구나 첫 모델을 배포할 수 있습니다. `pip install`만 하면 바로 실행됩니다.
- **사회적 영향 (Social influence):** 신뢰도 높은 기업들의 도입 사례와 거대해진 커뮤니티가 dbt를 사실상의 표준(Default)으로 굳혔습니다.
- **촉진 조건 (Facilitating conditions):** 필요한 것은 IDE, SQL이 돌아가는 웨어하우스, 그리고 변환 로직을 작성하려는 의지뿐입니다. 별도의 고가 하드웨어나 용량 산정, CPU/RAM 리소스 고민이 필요 없습니다.

여기에 이전 레슨에서 다룬 클라우드 데이터 웨어하우스(종량제 요금, 저렴한 스토리지, 컬럼 기반 처리 기본 탑재)의 급부상이 맞물렸습니다. 별도의 Spark나 ETL 계층을 유지하는 것보다 웨어하우스 내부에서 직접 변환하는 방식의 가성비가 훨씬 높아졌기 때문입니다.

### 저자의 조언 (My take)

처음 dbt를 접했을 때 체득하기까지 꽤 시간이 걸렸던 몇 가지 포인트입니다.

1. **dbt는 데이터 엔지니어를 대체하지 않습니다.**

   데이터 분석가(DA)와 엔지니어(DE)가 효율적으로 협업할 수 있도록 돕는 도구입니다. 분석가는 비즈니스 도메인 지식을 제공하고, 엔지니어는 쿼리 최적화, 재사용 가능한 모듈식 매크로 설계, 조직 차원의 표준 수립 등 엔지니어링의 엄밀함을 더합니다. 두 역할 모두 여전히 중요합니다.

2. **dbt 모델이 곧 데이터 모델링은 아닙니다.**

   데이터 모델링은 데이터가 어떻게 구조화되고 관계를 맺어야 하는지 정의하는 '개념적 작업'이며 도구에 종속되지 않습니다. 반면 dbt 모델은 웨어하우스 내부에서 그 데이터 모델의 일부를 실현하는 'SQL 변환 스크립트'입니다. 원시 데이터를 웨어하우스에 쏟아붓고도 데이터 모델을 제대로 설계하지 않는다면 dbt 도입은 무의미합니다. 도구는 SQL 변환 관리를 도울 뿐, 그 변환이 의미가 있는지는 사람에게 달려 있습니다.

### 흔한 오해들

- **"dbt는 데이터베이스다."**

  → **아닙니다.** dbt 자체에는 데이터 스토리지도, 쿼리 실행 엔진도 없습니다. SQL을 생성하여 웨어하우스에 실행을 요청할 뿐입니다.

- **"dbt는 오케스트레이터(워크플로 관리 도구)다."**

  → 단일 dbt 실행 단위 안에서는 맞지만, 전체 시스템 관점에서는 아닙니다. 전체 일정 예약 및 시스템 간 연계 작업을 조율하려면 Airflow, Dagster, dbt Cloud, Cron 같은 도구가 여전히 필요합니다.

- **"dbt는 분석가를 대체한다."**

  → 분석가의 업무 영역을 바꿀 뿐입니다. 분석가는 매번 임시방편으로 데이터를 가공하는 대신, 이미 모델링되고 검증된 마트 데이터를 바탕으로 분석에 집중합니다. 또한 많은 분석가가 직접 dbt 모델을 작성하며 애널리틱스 엔지니어의 역할을 겸하기도 합니다.

"dbt"는 하나의 프로젝트이지만, 실제로 설치하고 실행할 수 있는 형태는 세 가지로 나뉩니다. 세 형태 모두 동일한 유형의 dbt 프로젝트(동일한 SQL, YAML, DAG 구조)를 실행하지만, **프로젝트를 실행하는 주체, 실행 위치, 제공되는 부가 기능**에서 차이가 납니다.

### 1. dbt Core — 오픈소스 CLI

가장 근본이 되는 원조 버전입니다. Python 패키지(`dbt-core`)와 웨어하우스 전용 어댑터(`dbt-snowflake`, `dbt-bigquery`, `dbt-duckdb` 등)의 조합으로 구성됩니다. 터미널에서 `pip`으로 설치하여 직접 명령어를 실행합니다.

```txt
pip install dbt-core dbt-duckdb
dbt run
dbt test
```

이 프로젝트 전반에서 다루게 될 대상이 바로 dbt Core입니다. 무료이며, DuckDB와 함께 사용하면 오프라인에서도 작동합니다. dbt Cloud나 dbt Fusion의 모든 개념 또한 dbt Core를 기반으로 구축되어 있습니다.

### 2. dbt Cloud — 관리형(SaaS) 제품

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-08.png)

dbt를 만든 기업인 dbt Labs에서 운영하는 dbt Cloud는 dbt Core 위에 **호스팅 UI, 스케줄러, 브라우저 기반 IDE**를 얹은 관리형 플랫폼입니다.

파일 트리, SQL 편집기, 명령어 실행 창, 실시간 데이터 계보(Lineage)가 단일 탭에 통합되어 있어 로컬 환경 설정 없이도 즉시 개발을 시작할 수 있습니다.

**dbt Core 대비 추가로 제공되는 기능:**

- 브라우저 기반 모델 편집 IDE
- 재시도, 알림, SLA 관리를 지원하는 예약 작업(Scheduled Job) 실행
- CI 연동 (모든 Pull Request마다 dbt 자동 검증)
- 호스팅 방식의 문서화 사이트 제공
- 관리형 시맨틱 레이어(Semantic Layer) / MetricFlow 지원
- 엔터프라이즈급 기능: 역할 기반 접근 제어(RBAC), 싱글 사인온(SSO), 감사 로그(Audit Logs)

무료 Developer 티어와 유료 Team / Enterprise 티어로 나뉩니다.

### 3. dbt Fusion — 새로운 Rust 기반 엔진

![image](/assets/img/posts/dbt-02-what-is-dbt-three-flavors/img-09.png)

2025년에 발표된 dbt Fusion은 dbt의 코어 엔진을 Rust 언어로 바닥부터 완전히 다시 작성한 프로젝트입니다. 대규모 프로젝트에서는 Python 기반 dbt-core의 구문 분석(Parsing) 속도가 병목 현상을 유발하곤 했습니다(5,000개 모델 파싱에 수 분 소요). Fusion은 동일한 프로젝트를 단 몇 초 만에 파싱합니다.

**속도 향상 외에 Fusion이 제공하는 주요 기능:**

- **네이티브 SQL 이해도:** SQL을 감싸고 있는 Jinja 템플릿뿐만 아니라, 실행될 SQL 쿼리 자체의 문맥을 깊이 분석합니다.
- **컬럼 레벨 계보(Column-level lineage):** 프로젝트를 실제로 실행하지 않고도 컬럼 단위의 데이터 흐름을 파악합니다.
- **VS Code 전용 확장:** Fusion의 언어 서버 프로토콜(LSP)을 기반으로 자동 완성, 정의로 이동, 실시간 에러 밑줄 표시, 에디터 내 CTE 즉시 미리보기 등을 지원합니다.
- **컴파일 캐시(Compile cache):** 변경된 부분만 선별하여 다시 파싱합니다.

Fusion은 Core와 동일한 프로젝트 구조를 그대로 실행합니다. Core와 나란히 설치한 뒤 필요에 따라 번갈아 가며 사용할 수 있습니다.

### 빠른 비교 (Quick comparison)

| **항목** | **dbt Core** | **dbt Cloud** | **dbt Fusion** |
| --- | --- | --- | --- |
| **구현 언어** | Python | Core / Fusion을 래핑 | Rust |
| **비용** | 무료 (오픈소스) | 무료 티어 + 유료 플랜 | 무료 (2025년 기준 베타) |
| **실행 위치** | 로컬 노트북 / 자체 CI / 사내 서버 | dbt Labs 호스팅 클라우드 | 로컬 노트북 / 자체 CI |
| **스케줄러** | 자체 구축 필요 (cron, Airflow, GitHub Actions 등) | 기본 내장 | 자체 구축 필요 |
| **IDE** | 자체 사용 (VS Code, Cursor 등) | 전용 브라우저 IDE | VS Code 전용 확장 프로그램 |
| **대규모 프로젝트 속도** | 파싱 단계가 상대적으로 느림 | 기반 엔진(Core/Fusion) 속도와 동일 | 파싱 속도 약 30배 향상 |

### 어떤 형태를 선택해야 할까요?

| **사용자의 상황** | **권장 형태** |
| --- | --- |
| 학습 목적, 개인 취미 프로젝트, 사이드 프로젝트 | **Core** (본 강의 채택) |
| 인프라 구축 없이 스케줄러, IDE, 문서화를 한 번에 해결하려는 소규모 팀 | **Cloud** |
| 파싱 지연으로 개발 흐름이 끊기는 대규모 프로젝트, 또는 VS Code 수준의 코드 완성이 필요한 경우 | **Fusion** (2025년 기준 베타; Core와 병행 사용) |
| SSO, RBAC, 감사 로그, 엄격한 SLA가 필수적인 엔터프라이즈 기업 | **Cloud Enterprise** |

### 본 강의에서 Core를 채택한 이유

dbt Cloud와 dbt Fusion의 모든 기능은 dbt Core의 프로젝트 구조를 밑바탕에 두고 있습니다. Core를 탄탄히 익혀두면 향후 어떤 환경을 마주하더라도 첫날부터 막힘없이 다룰 수 있습니다. Fusion에 대해서는 실제 프로젝트 모델이 갖춰지는 Stage 7(도구 생태계 레슨)에서 다시 구체적으로 다룰 예정입니다.

### 흔한 오해들

- **"dbt Cloud만이 '진짜' dbt다."**

  → **아닙니다.** Cloud는 dbt Core에 관리형 스케줄러와 웹 IDE를 덧입힌 형태입니다. 수많은 대규모 기업이 여전히 자체 인프라에서 Airflow나 GitHub Actions를 통해 Core를 운영하고 있습니다.

- **"Fusion이 Core를 완전히 대체했다."**

  → **아직은 아닙니다.** Fusion이 차세대 런타임인 것은 맞지만, 2025년 기준 여전히 베타 단계이며 대다수 프로젝트의 메인 엔진은 Core입니다.

> 이것으로 **Stage 0**이 끝났습니다. 스테이지 퀴즈를 풀 준비가 되셨다면 **n**을 입력해 주세요. 이후 dbt를 실제로 설치하고 실행해 보는 **Stage 1**으로 넘어갑니다.
