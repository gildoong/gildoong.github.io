---
title: "dbt 시작하기 (3) — dbt_project.yml 설정 완전 정리"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-project-yml, configuration, data-engineering]
description: "dbt 프로젝트의 전역 설정 파일인 dbt_project.yml의 구조, 모델별 설정 상속 및 머티리얼라이제이션 지정 방법을 정리한다."
---

지금까지 모델을 작성하고, 소스를 선언하고, `dbt run`을 실행해 보았습니다. 하지만 프로젝트의 전체 규칙을 정의하는 근본적인 파일은 바로 `dbt_project.yml`입니다. dbt는 실행될 때마다 매번 이 파일을 가장 먼저 읽어 모델의 위치, 통신할 대상 웨어하우스, 디렉터리별 기본 적용 규칙 등을 파악합니다.

### `dbt_project.yml`이란 무엇인가?

모든 dbt 프로젝트는 프로젝트 루트에 단 하나의 `dbt_project.yml` 파일을 가집니다. 이 파일은 dbt에게 다음 사항들을 알려주는 단일 프로젝트 설정 파일입니다.

- 이 프로젝트의 이름
- `profiles.yml`에서 어떤 연결 프로필을 사용할지
- 모델, 시드, 테스트, 매크로, 스냅샷 파일을 어디서 찾아야 하는지
- 각 폴더별로 어떤 기본 설정(실체화 방식, 스키마, 태그 등)을 적용할지

이 파일이 없으면 dbt는 프로젝트의 기준점을 잡지 못하며, 파일이 없는 폴더에서 `dbt run`을 실행하면 즉시 오류가 발생합니다. 프로젝트 전반의 동작 방식을 바꿀 때 항상 수정하게 되는 핵심 파일입니다.

### 파일 구조 하나씩 뜯어보기

`dbt init` 실행 시 자동 생성된 전체 파일의 구조는 다음과 같습니다.

#### 1. 식별 정보 (Identity)

```yaml
name: 'dbt_project'
version: '1.0.0'
```

프로젝트의 이름과 버전입니다. 여기서 `name`은 매우 중요합니다. 파일 하단의 `models:` 블록 바로 아래에 최상위 키로 사용되며, dbt가 컴파일된 SQL에서 모델의 소속을 식별하는 기준이 됩니다. `version`은 단순 메타데이터입니다.

#### 2. 프로필 연결 (Profile)

```yaml
profile: 'dbt_project'
```

`profiles.yml`에 작성된 여러 프로필 중 어떤 설정을 가져와 사용할지 지정합니다.

#### 3. 리소스 경로 설정 (Path configs)

```yaml
model-paths:    ["models"]
analysis-paths: ["analyses"]
test-paths:     ["tests"]
seed-paths:     ["seeds"]
macro-paths:    ["macros"]
snapshot-paths: ["snapshots"]
```

각 리소스 종류별 디렉터리 위치를 정의합니다. 기본적으로 `dbt init`이 생성한 폴더 구조와 정확히 일치하며 거의 변경할 일이 없습니다. (예: 시드 경로를 `data/`로 바꾸고 싶을 때 수정할 수 있습니다.)

#### 4. 정리 대상 (`clean-targets`)

```yaml
clean-targets:
  - "target"
  - "dbt_packages"
```

`dbt clean` 명령어를 실행했을 때 삭제할 대상을 정의합니다. 빌드 산출물이 저장되는 `target/`과 외부 패키지가 설치되는 `dbt_packages/` 폴더가 초기화됩니다.

#### 5. `models:` 블록 — 핵심 설정 공간

```yaml
models:
  dbt_project:                # ← 상단의 name: 값과 반드시 일치해야 함
    example:
      +materialized: view
```

폴더 단위의 기본값을 설정하는 가장 중요한 영역입니다. 계층 구조는 다음과 같이 해석됩니다.

- `models:`: "지금부터 모델에 적용할 설정을 작성한다."
- `dbt_project:`: 프로젝트 이름. 상단의 `name:`과 반드시 같아야 함.
- `example:`: `models/` 아래의 폴더 이름. `models/example/*.sql` 안의 모든 모델에 하위 설정이 상속됨.
- `+materialized: view`: 실제 적용할 설정. **접두사** **`+`****는 이것이 하위 폴더 이름이 아니라 dbt '설정(Config)'임을 알리는 핵심 기호**입니다. `+`가 없으면 dbt는 `models/example/materialized/view.sql`이라는 파일 경로를 찾아 헤매게 됩니다.

### 실체화(Materialization) 전략 요약

실체화란 **여러분이 작성한 SELECT 쿼리 결과를 웨어하우스 안에 어떤 형태의 데이터베이스 객체로 물리화할 것인가**를 결정하는 전략입니다.

| **실체화 전략** | **dbt가 발행하는 실제 DDL** | **특징 및 추천 용도** |
| --- | --- | --- |
| **`view`** (기본값) | `CREATE OR REPLACE VIEW` | 빌드 비용이 거의 안 듦. 대신 읽을 때마다 매번 쿼리를 재연산함. **Staging 모델, 가벼운 가공**에 적합. |
| **`table`** | `CREATE OR REPLACE TABLE` | 빌드할 때 연산 비용이 들지만, 저장된 결과를 바로 읽으므로 조회 속도가 빠름. **Marts 모델, 대시보드 조회용**에 최적. |
| **`incremental`** | 새 행에 대해 `INSERT` / `MERGE` | 대용량 추가 전용 테이블(이벤트 로그 등). 매번 전체를 만들지 않고 새로 들어온 데이터만 점진적으로 적재. |
| **`ephemeral`** | 하류 모델 내의 CTE로 삽입 | 웨어하우스에 객체를 남기지 않고 순수 SQL 스니펫으로만 재사용할 때 사용. |

대부분의 실무에서는 Staging용 `view`와 **Marts용** **`table`** 두 가지가 95% 이상을 차지합니다.

> ```yaml
> models:
> 	dbt_project:
> 		staging:
> 			+materialized: view         # staging 폴더 안의 모든 모델은 view
> 		intermediate:
> 			+materialized: ephemeral    # intermediate 폴더는 ephemeral (CTE로 인라인 삽입)
> 		marts:
> 			+materialized: table        # marts 폴더 안의 모든 모델은 table
> ```

### 폴더 단위 설정의 실무적 가치

`dbt_project.yml`에서 폴더 단위로 설정을 제어할 수 있는 덕분에, 모델이 수백 개에 달하는 대규모 프로젝트에서도 파일마다 {% raw %}`{{ config(...) }}`{% endraw %} 구문을 복사해 붙여넣을 필요 없이 "staging 폴더는 전부 뷰로, marts 폴더는 전부 테이블로 만든다"는 표준을 단 몇 줄로 끝낼 수 있습니다.

이번 실습에서는 `models/marts/dim_customers.sql` 파일을 만들고, 파일 내부에 아무런 config 설정을 적지 않아도 `dbt_project.yml`의 규칙에 따라 자동으로 테이블로 생성되는 과정을 직접 확인합니다.

### 실체화 설정 우선순위 (가장 구체적인 것이 우선)

1. **프로젝트 전역 설정 (****`dbt_project.yml`****):** `models: { +materialized: view }`
2. **폴더 단위 설정 (****`dbt_project.yml`****):** `staging: { +materialized: view }` (가장 널리 쓰임)
3. **개별 모델 파일 내부 설정 (****`.sql`****):** {% raw %}`{{ config(materialized='incremental') }}`{% endraw %} (특수한 예외 처리 시 사용)

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 프로젝트 디렉터리 확인

```bash
cd dbt_project   # 아직 dbt_project 내부에 있지 않은 경우 실행
```

#### 2. marts 디렉터리 및 모델 파일 생성

```bash
mkdir -p models/marts
touch models/marts/dim_customers.sql
```

#### 3. `dim_customers.sql` 코드 작성

파일을 열고 아래 코드를 그대로 붙여넣습니다.

{% raw %}
```sql
select
    customer_id,
    first_name,
    last_name
from {{ ref('stg__customers') }}
```
{% endraw %}

- 상단에 {% raw %}`{{ config(materialized='table') }}`{% endraw %}를 적지 않았습니다.
- {% raw %}`{{ ref('stg__customers') }}`{% endraw %}: staging 모델을 참조하므로, dbt는 `stg__customers`를 먼저 만들고 그 다음에 `dim_customers`를 빌드합니다.

#### 4. `dbt_project.yml` 설정 수정

파일 맨 아래로 스크롤하여 기존의 `example:` 블록을 찾아 아래와 같이 `staging`과 `marts` 설정으로 교체합니다.

```yaml
models:
  dbt_project:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

> **주의:** `+materialized:` 앞의 `+` 기호를 빠뜨리지 마세요. 들여쓰기는 스페이스 2칸입니다.

#### 5. 전체 모델 빌드

```bash
dbt run
```

터미널 출력 로그에서 두 모델이 각각 어떤 형태로 만들어지는지 확인합니다.

```txt
1 of 2 OK created sql view  model main.stg__customers ...
2 of 2 OK created sql table model main.dim_customers ...
```

`stg__customers`는 **view**, `dim_customers`는 **table**로 실체화된 것을 확인할 수 있습니다.

![image](/assets/img/posts/dbt-06-configuring-dbt-project-yml/img-01.png)

#### 6. 웨어하우스 객체 형태 검증 (선택 확인)

DuckDB CLI가 있다면 다음 쿼리로 실제 물리적 객체 타입을 확인할 수 있습니다:

```bash
duckdb ../database/dev.duckdb -c "
  select table_name, table_type
  from information_schema.tables
  where table_schema = 'main'
  order by table_name;
"
```

*(CLI가 없다면* *`python -c "import duckdb; print(duckdb.connect('../database/dev.duckdb').execute(\"select table_name, table_type from information_schema.tables where table_schema = 'main' order by table_name;\").fetchall())"`* *로 확인 가능합니다.)*

- `dim_customers`: `BASE TABLE`
- `stg__customers`: `VIEW`

### 주요 오류 증상 및 해결책

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `Model 'dim_customers' depends on a node named 'stg__customers' which was not found` | staging 모델이 아직 빌드되지 않았습니다. 특정 선택자 없이 `dbt run`을 전체 실행하세요. |
| `dim_customers`가 여전히 `VIEW`로 생성됨 | `marts:` 블록의 `materialized` 앞에 `+` 기호가 빠졌거나, 상단 프로젝트 `name:`과 블록 이름이 일치하지 않는 경우입니다. |
| YAML 파싱 에러 | 들여쓰기 공백 수 오류입니다. 탭 키를 쓰지 말고 2칸 간격으로 맞추세요. |
