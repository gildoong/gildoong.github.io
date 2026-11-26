---
title: "dbt 시작하기 (1) — 버전 확인, dbt init, profiles.yml 설정"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-init, profiles-yml, duckdb, data-engineering]
description: "dbt 프로젝트 초기화(dbt init), 디렉터리 구조, 그리고 웨어하우스 연결을 담당하는 profiles.yml 설정 방법을 정리한다."
---

Stage 0에서는 개념만 다루었습니다. 이제부터는 실제 웨어하우스를 대상으로 **진짜 코드**를 작성합니다. 이번 스테이지를 마칠 때쯤이면 DuckDB에 원시 시드(Seed) 데이터가 적재되어 있고, 첫 번째 dbt 모델이 뷰(View) 형태로 실체화(Materialize)된 완전한 dbt 프로젝트를 갖추게 됩니다.

### 이미 설치되어 있는 패키지들

초기 설정 과정에서 `uv pip install -e .` 명령어를 실행했을 때, 이번 단계에 필요한 세 가지 패키지가 이미 설치되었습니다.

| **패키지** | **역할** |
| --- | --- |
| **`dbt-core`** | dbt CLI 도구 본체. `dbt` 명령어를 제공하며 프로젝트 구문 분석(Parsing) 엔진 역할을 합니다. |
| **`dbt-duckdb`** | dbt가 DuckDB와 통신할 수 있게 돕는 어댑터(Adapter). 웨어하우스마다 고유한 어댑터 패키지(`dbt-snowflake`, `dbt-bigquery` 등)가 존재하며, 사용하는 웨어하우스에 맞춰 설치합니다. |
| **`duckdb`** | DuckDB 엔진 자체. 어댑터가 내부적으로 의존하며, 본 강의의 검증기(Verifier)에서도 여러분의 웨어하우스를 직접 검사하는 데 사용됩니다. |

모든 연결이 정상인지 확인하려면 `dbt --version`을 실행하세요 (자세한 명령어와 출력 결과는 아래 실습 가이드에 나와 있습니다). 출력 결과에서 두 가지를 확인해야 합니다.

1. `dbt-core`가 정상 설치되었음을 나타내는 **Core** 섹션
2. 어댑터가 정상 로드되었음을 나타내는 **Plugins** 아래의 **duckdb** 라인

![image](/assets/img/posts/dbt-04-dbt-init-profiles-yaml/img-01.png)

> 만약 `dbt` 명령어를 찾을 수 없다는 오류가 발생한다면 가상환경이 활성화되지 않은 상태입니다. 저장소 루트 경로에서 `source .venv/bin/activate`를 실행한 후 다시 시도하세요.

### 이번 스테이지에서 진행할 실습 내용

총 6개의 연습문제로 구성되며, 이전 단계의 결과물 위에 순차적으로 진행됩니다.

### 1. `dbt init dbt_project` 실행

- **하는 일:** dbt 프로젝트의 기본 디렉터리 구조를 생성합니다.
- **이유:** dbt는 정해진 폴더 구조(`models/`, `tests/`, `seeds/` 등)를 기준으로 작동합니다. 이 명령어를 실행하면 필요한 폴더와 기본 설정 파일(`dbt_project.yml`)을 자동으로 구성해 줍니다.

### 2. `profiles.yml` 작성

- **하는 일:** dbt가 어떤 데이터베이스에 어떻게 접속할지 연결 정보를 적어줍니다.
- **이유:** dbt는 자체 저장소가 없는 CLI 도구이므로, 쿼리를 던질 대상 웨어하우스의 위치와 인증 정보가 필요합니다. 여기서는 로컬 파일로 존재하는 DuckDB(`database/dev.duckdb`) 경로를 지정해 연결합니다.

### 3. `scripts/ingest_raw.py` 실행

- **하는 일:** 샘플 데이터(CSV 파일 3개)를 DuckDB 데이터베이스에 테이블 형태로 밀어 넣습니다.
- **이유:** dbt는 데이터 변환(T)만 담당하므로 변환할 원본 데이터(E/L)가 데이터베이스에 먼저 들어가 있어야 합니다. 실무에서는 Airbyte나 Fivetran 같은 도구가 하는 일이지만, 이 실습에서는 파이썬 스크립트로 원시 테이블(`raw_customers` 등)을 생성해 적재합니다.

### 4. 첫 번째 모델 작성 (`stg__customers.sql`)

- **하는 일:** 원시 테이블에서 데이터를 조회하여 컬럼명을 정리하는 SELECT 쿼리 파일을 만듭니다.
- **이유:** dbt에서 모델은 하나의 `.sql` 파일입니다. 원시 데이터의 스키마를 정돈하고 필요한 컬럼만 추출하는 쿼리를 작성하여, 첫 번째 변환 모델(Staging 레이어)을 정의하는 단계입니다.

### 5. `_sources.yml` 소스 선언 추가

- **하는 일:** SQL 파일 안에 직접 적어둔 테이블 이름(`FROM main.raw_customers`)을 dbt 소스 참조 문법({% raw %}`{{ source('raw', 'raw_customers') }}`{% endraw %})으로 바꿉니다.
- **이유:** SQL에 테이블 이름을 하드코딩하면 dbt가 데이터의 출처를 추적하지 못합니다. YAML 파일에 원본 테이블을 명시하고 `source()` 함수로 연결해야 dbt가 테이블 간 의존 관계(DAG)를 인식하고 계보를 추적할 수 있습니다.

### 6. `dbt_project.yml` 환경 설정

- **하는 일:** 각 폴더의 모델들을 어떤 형태(View 또는 Table)로 생성할지 실체화(Materialization) 전략을 지정합니다.
- **이유:** 매번 SQL 파일마다 설정을 적지 않고, 설정 파일에서 "staging 폴더 안의 모델들은 모두 View로 생성한다"처럼 디렉터리 단위로 기본 동작 규칙을 한 번에 제어하기 위해 설정합니다.

### 초기화 명령 (`dbt-learn reset`)

- 실습 중 파일 경로나 설정이 꼬였을 때 생성된 `dbt_project/` 폴더를 삭제하고 처음 상태로 되돌리는 초기화 기능입니다. 원본 데이터는 보존되므로 언제든 처음부터 다시 시도할 수 있습니다.

### 최종적으로 DuckDB에 구축될 모습

이번 스테이지가 끝나면 여러분의 DuckDB 웨어하우스에는 3개의 원시 테이블과 1개의 뷰(`stg__customers`, 여러분의 첫 번째 모델)가 존재하게 됩니다. 실제 웨어하우스 브라우저에서 살펴보면 동일한 스키마 아래에 테이블과 뷰가 나란히 놓여 있는 형태로 구성됩니다.

이것이 이번 단계의 최종 목표입니다.

### 흔한 실수 및 문제 해결

- **`dbt: command not found`** **(명령어를 찾을 수 없음):**

  가상환경이 비활성화되어 있습니다. 저장소 루트에서 `source .venv/bin/activate`를 실행하세요.

- **`dbt_project.yml`****과** **`profiles.yml`****의 혼동:**
  - `dbt_project.yml`: 프로젝트 자체를 정의합니다 (파일 경로, 모델 기본 실체화 전략 등). Git 저장소에 함께 커밋됩니다.
  - `profiles.yml`: 데이터베이스 연결 정보를 정의합니다 (어떤 웨어하우스인지, 자격 증명/비밀번호 등). 일반적으로 로컬 머신 환경에 종속됩니다. (본 강의에서는 DuckDB가 로컬 파일이므로 둘 다 `dbt_project/` 내에서 관리합니다.)
- **`target/`** **폴더 내부의 파일 수정:**

  `target/` 내부 파일은 절대 직접 수정하지 마세요. 이 디렉터리는 `dbt run`을 실행할 때마다 완전히 새로 생성됩니다. 여러분이 작업할 코드는 `models/`, `seeds/`, `snapshots/`, `macros/`, `tests/`에 작성해야 합니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 가상환경 활성화 확인

저장소 루트 디렉터리에서 실행합니다.

```bash
source .venv/bin/activate
```

*(초기 환경 설정 시 가상환경 생성을 건너뛰었다면* *`uv venv && source .venv/bin/activate && uv pip install -e .`* *명령어를 먼저 실행하세요.)*

#### 2. 설치 버전 확인

다음 명령어를 실행합니다.

```bash
dbt --version
```

출력 결과가 다음과 유사한 형태로 나와야 합니다.

```txt
Core:
  - installed: 1.8.x
  - latest:    1.8.x

Plugins:
  - duckdb: 1.8.x
```

**확인해야 할 핵심 2가지:**

- **Core 섹션:** dbt CLI 본체가 설치되었는지 확인합니다.
- **Plugins 아래의 duckdb 라인:** `dbt-duckdb` 어댑터가 로드되어 dbt가 DuckDB와 통신할 준비가 되었는지 확인합니다.

#### 3. 검증 실행

터미널에서 **v**를 눌러 검증(Verification)을 진행하세요.

### 검증기(Verifier) 검사 기준

- `dbt --version` 명령어가 정상 종료 코드(`0`)를 반환하는가
- 출력 결과에 `duckdb`가 명시되어 있는가 (어댑터 로드 여부)

![image](/assets/img/posts/dbt-04-dbt-init-profiles-yaml/img-02.png)

### 실패 시 조치 방법

| **에러 상황** | **해결 방법** |
| --- | --- |
| `dbt: command not found` | 가상환경이 켜져 있지 않습니다. 저장소 루트에서 `source .venv/bin/activate`를 실행하세요. |
| Core는 나오지만 Plugins 아래에 `duckdb`가 없음 | 저장소 루트에서 `uv pip install -e .`를 다시 실행해 전체 의존성을 재설치하세요. |
| `dbt-core` 대신 `dbt-fusion`이 표시됨 | 가상환경의 실행 파일 대신 시스템 PATH에 전역 설치된 dbt-fusion이 호출되고 있습니다. 가상환경을 활성화하세요. |

# `dbt init` — 프로젝트 뼈대 생성 (Scaffolding Your Project)

dbt 설치가 완료되었습니다. 이제 dbt가 인식할 수 있는 특정 디렉터리 구조를 갖춘 프로젝트가 필요합니다. `dbt init <프로젝트명>` 명령어는 이러한 표준 구조를 자동으로 생성해 줍니다. 이 명령어는 프로젝트당 **단 한 번만 실행**합니다.

### `dbt init`이 생성하는 디렉터리 구조

```txt
dbt_project/
├── dbt_project.yml      ← 프로젝트 설정: 이름, 버전, 모델 경로, 기본 실체화 전략
├── analyses/            ← 테이블/뷰로 실체화되지 않는 일회성 분석용 SQL 저장소
├── macros/              ← Jinja 템플릿 기반의 재사용 가능한 SQL 스니펫 저장소
├── models/              ← 실제 변환 로직이 위치하는 곳 (대부분의 작업 시간을 보내는 핵심 폴더)
├── seeds/               ← 테이블로 적재할 정적 CSV 파일 (코드 매핑 테이블, jaffle_shop CSV 등)
├── snapshots/           ← SCD Type 2(점진적 변경 차원) 이력 관리 테이블
├── tests/               ← 커스텀 단일 SQL 테스트 파일 저장소
└── README.md
```

각 폴더는 `dbt_project.yml`의 설정 항목과 직접 연결됩니다. 폴더 이름을 변경할 수도 있지만(`model-paths: ["transformations"]` 등), 99%의 프로젝트가 이 기본값을 사용합니다. 표준 규칙을 따르면 다른 dbt 프로젝트를 경험해 본 누구라도 여러분의 저장소를 쉽게 이해할 수 있습니다.

### 의도적으로 빠져 있는 두 가지 파일/폴더

1. **`profiles.yml`** **(데이터베이스 연결 설정):**

   어떤 웨어하우스를 쓸지, 접속 주소와 인증 정보는 무엇인지를 정의합니다. 기본적으로 dbt는 사용자 홈 디렉터리(`~/.dbt/profiles.yml`)에서 이 파일을 찾지만, 본 강의에서는 프로젝트를 독립적으로 완결하기 위해 `dbt_project/` 내부에 직접 보관합니다. 이 파일은 다음 연습문제에서 작성합니다.

2. **`target/`** **(빌드 출력 결과물):**

   컴파일된 순수 SQL, 매니페스트(Manifest), 실행 결과 아티팩트가 생성되는 폴더입니다. 첫 `dbt run` 실행 시 dbt가 자동으로 생성하므로 수동으로 건드릴 필요가 없습니다.

### 터미널 대화형 질문과 권장 답변

터미널에서 `dbt init dbt_project`를 실행하면 구조를 생성하기 전 몇 가지 질문이 출력됩니다. 아래와 같이 답변하세요.

| **질문 (Prompt)** | **권장 답변 (Answer)** |
| --- | --- |
| **Which database would you like to use?** (어떤 데이터베이스를 사용하시겠습니까?) | **`1`** (또는 목록에서 `duckdb` 옆에 표시된 번호 입력) |
| **Profile 관련 질문들** (path, threads, schema 등) | **`Enter`** **키를 눌러 기본값 채택** (다음 연습문제에서 `profiles.yml`을 올바르게 덮어씁니다.) |
| **The profile dbt_project already exists in ~/.dbt/profiles.yml. Continue and overwrite it?** (기존 profile이 존재합니다. 덮어쓰시겠습니까?) | **`n`** (홈 디렉터리가 아닌 프로젝트 내부 폴더에 파일을 보관할 것이므로 덮어쓰지 않습니다.) |

> 만약 어댑터가 하나만 설치되어 있어 dbt가 데이터베이스 선택 질문을 건너뛰더라도 정상 동작이므로 안심하고 진행하세요.

### 진행 전 주의: 기본 예제 모델 삭제

`dbt init`을 실행하면 샘플 모델이 포함된 `models/example/` 폴더(`my_first_dbt_model.sql`, `my_second_dbt_model.sql`, `schema.yml`)가 자동으로 생성됩니다.

이 예제 중 하나에는 `not_null` 테스트를 일부러 실패하도록 만든 `NULL` 값이 포함되어 있어, **이 폴더를 삭제하지 않으면 Stage 2의** **`dbt build`** **실습에서 에러가 발생**합니다. 아래 실습 가이드에 안내된 `rm -rf` 명령어로 반드시 삭제해 주세요.

앞으로 몇 번의 실습을 거치며 `models/staging/`, `models/intermediate/`, `models/marts/` 경로에 여러분만의 모델을 직접 구축하게 됩니다.

### 디렉터리가 생성되는 위치

반드시 저장소 루트(`README.md`와 `curriculum.yaml`이 있는 디렉터리)에서 `dbt init dbt_project`를 실행하세요. 인자로 넘겨준 이름대로 폴더가 생성되므로 `<repo-root>/dbt_project/` 경로에 위치하게 됩니다. 다음 실습의 검증기(Verifier)는 정확히 해당 경로의 `dbt_project/dbt_project.yml` 파일을 확인합니다.

`dbt_project/` 아래의 모든 파일은 `.gitignore` 처리되어 있습니다. 설정이 꼬였다면 언제든 `dbt-learn reset` 명령어를 실행하세요. `dbt_project/` 폴더가 완전히 삭제되어 깨끗한 초기 상태로 돌아갑니다.

### 흔한 실수 및 문제 해결

- **`dbt_project/`** **폴더 안으로 들어가서** **`dbt init`****을 실행한 경우:**

  경로가 `dbt_project/dbt_project/`처럼 중첩됩니다. 항상 저장소 루트 디렉터리에서 실행하세요.

- **어댑터 번호를 잘못 선택한 경우:**

  생성된 설정이 일치하지 않을 수 있습니다. `dbt-learn reset`을 실행하고 다시 시작하세요.

- **`~/.dbt/profiles.yml`** **파일을 직접 수정하는 경우:**

  `dbt init`이 홈 디렉터리에 파일을 생성하더라도 무시하세요. 본 강의에서는 검증기가 자동으로 환경변수(`DBT_PROFILES_DIR`)를 통해 `dbt_project/profiles.yml`을 바라보도록 설정합니다.

- **`models/example/`** **폴더 삭제를 건너뛴 경우:**

  Stage 2의 `dbt build` 단계에서 `not_null_my_first_dbt_model_id` 에러(`ERROR=1`)가 발생합니다. 해당 폴더를 삭제하고 다시 검증(`v`)을 누르세요.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 명령어 실행

저장소 루트에서 다음 명령어를 실행합니다.

```txt
dbt init dbt_project
```

#### 2. 터미널 프롬프트 응답

- **데이터베이스 선택:** `duckdb`에 해당하는 번호(대개 `1`) 입력
- **프로필 세부 설정:** `Enter`를 눌러 기본값 통과
- **기존 홈 디렉터리 프로필 덮어쓰기 여부 질문 시:** `n` 입력

#### 3. 예제 모델 폴더 삭제

생성된 샘플 디렉터리를 삭제합니다.

```bash
rm -rf dbt_project/models/example
```

#### 4. 검증 진행

터미널에서 **v**를 누르면 검증기가 실행됩니다.

검증기는 `dbt_project/dbt_project.yml` 파일이 실제로 존재하며 비어있지 않은지만 확인합니다(내용 검증은 다음 단계에서 진행).

![image](/assets/img/posts/dbt-04-dbt-init-profiles-yaml/img-03.png)

# `profiles.yml` — 연결 설정 (The Connection Config)

이전 실습에서 `dbt init`을 실행하여 프로젝트의 뼈대를 만들었습니다. 이 뼈대는 무엇을 만들지(모델 경로, 프로젝트 이름, 기본값 등)는 정의하지만, 어디에 만들지(어떤 데이터베이스에 연결할지)에 대해서는 아무것도 정의하지 않습니다. 그 역할을 하는 것이 바로 `profiles.yml`입니다.

### 두 개의 파일, 두 개의 책임

| **파일** | **정의하는 내용** | **보관 위치** |
| --- | --- | --- |
| **`dbt_project.yml`** | 프로젝트 자체: 이름, 파일 경로, 모델 기본값, 실체화 방식(테이블/뷰) | **Git 저장소** — 팀원 모두가 동일한 파일을 공유 |
| **`profiles.yml`** | 연결 정보: 대상 웨어하우스 종류, 인증 정보(계정/비밀번호), 스키마 | **개발자 로컬 환경** — 자격 증명은 보안상 Git에 올리지 않음 |

기본적으로 dbt는 사용자 홈 디렉터리(`~/.dbt/profiles.yml`)에서 이 파일을 찾습니다. 하지만 이 강의에서는 프로젝트를 하나의 독립된 패키지로 유지하기 위해 `dbt_project/` 폴더 내부에 직접 보관합니다. 검증기(Verifier)는 여러분 대신 dbt 명령어를 실행할 때 자동으로 `DBT_PROFILES_DIR=dbt_project/` 환경변수를 설정해 줍니다.

> **실무 팁:** 실제 팀 환경에서는 연결 설정을 저장소 외부(환경변수, 비밀 키 관리자, dbt Cloud 등)에 둡니다. 프로젝트 폴더 내부에 번들링하는 것은 학습의 편의를 위한 방식입니다.

### `profiles.yml`의 기본 구조

```yaml
dbt_project:                          # ← dbt_project.yml의 `profile:` 항목 값과 일치해야 함
  target: dev                         # ← 기본으로 사용할 대상 환경(output)
  outputs:
    dev:
      type: duckdb                    # ← 어댑터 종류 (설치된 dbt-<어댑터> 패키지와 일치해야 함)
      path: ../database/dev.duckdb    # ← dbt_project/ 기준 상대 경로 → <저장소 루트>/database/dev.duckdb
      threads: 4                      # ← 병렬로 빌드할 모델의 개수
```

경로는 dbt를 실행하는 위치(일반적으로 `dbt_project/`) 기준 상대 경로이므로, `../database/dev.duckdb`는 저장소 루트의 공유 `database/` 디렉터리를 가리키게 됩니다. 웨어하우스 파일을 프로젝트 폴더 바깥에 두면, 나중에 `dbt-learn reset`으로 `dbt_project/` 폴더를 초기화하더라도 **원시 데이터가 함께 날아가는 것을 방지**할 수 있습니다.

**핵심 확인 사항:**

1. **최상위 키 이름:** `dbt_project.yml` 내부의 `profile:` 필드 값과 반드시 일치해야 합니다. `dbt init`이 둘 다 프로젝트 이름으로 자동 지정해 두었으므로 이름을 임의로 바꾸지 않았다면 기본적으로 일치합니다.
2. **`outputs`** **맵:** 실무 환경에서는 `dev`, `ci`, `prod` 환경을 나란히 선언해 두고 `-target ci` 옵션 등으로 전환하며 사용합니다. 이번 실습에서는 `dev` 하나만 작성합니다.
3. **어댑터별 요구 필드:** Snowflake는 `account`, `user`, `password`, `warehouse`가 필요하고, BigQuery는 `project`, `dataset`, 키 파일 경로가 필요합니다. DuckDB는 로컬 파일이므로 파일 경로(`path`)만 지정하면 됩니다.

### `dbt debug` — 스모크 테스트 (Smoke Test)

`profiles.yml` 작성을 마친 후 `dbt debug` 명령어를 실행하면 다음 5가지가 정상 동작하는지 점검합니다.

1. `dbt_project.yml` 파일을 정상적으로 찾는가
2. `profiles.yml` 파일을 파싱할 수 있는가
3. 프로젝트와 프로필 이름이 일치하는가
4. 웨어하우스에 연결 세션을 열 수 있는가
5. 가벼운 연결 확인용 쿼리(`SELECT 1`)가 정상 실행되는가

이 5가지 점검이 모두 통과하면 `All checks passed!` 메시지가 출력됩니다. 하나라도 실패하면 dbt가 문제가 발생한 정확한 단계를 짚어줍니다. **문제가 생겼을 때 모델 코드를 들여다보거나** **`dbt run`****을 돌리기 전에 가장 먼저 실행해야 하는 명령어가 바로** **`dbt debug`****입니다.**

### 흔한 실수 및 주의사항

- **YAML 들여쓰기 오류:** YAML은 띄어쓰기(공백)에 민감합니다. 탭(Tab) 키 대신 반드시 스페이스(Space) 2칸 들여쓰기를 사용하세요.
- **프로필 이름 불일치:** `dbt_project.yml`에는 `profile: jaffle_shop`이라고 적혀 있는데 `profiles.yml`의 최상위 키가 `dbt_project`라면 `Could not find profile named 'jaffle_shop'` 오류가 발생합니다. 두 파일의 이름을 맞춰주어야 합니다.
- **`type:`** **누락:** 이 필드가 빠지면 dbt가 어떤 어댑터를 로드해야 할지 몰라 불명확한 에러를 냅니다. 모든 output에는 `type:`이 필수입니다.
- **실제 웨어하우스 자격 증명을 저장소에 커밋하는 실수:** DuckDB 실습에서는 문제없지만, 실제 클라우드 환경에서는 패스워드를 파일에 직접 적지 마세요. 환경변수({% raw %}`{{ env_var('DB_PASSWORD') }}`{% endraw %})나 시크릿 관리자를 사용해야 합니다.

### 실습 단계별 가이드 (Exercise Walkthrough)

#### 1. 저장소 루트에서 터미널 열기

`dbt_project/`, `database/`, `curriculum.yaml`이 있는 디렉터리인지 확인합니다.

#### 2. 프로젝트 폴더로 이동

```bash
cd dbt_project
```

#### 3. 빈 `profiles.yml` 파일 생성

```bash
touch profiles.yml
```

`ls profiles.yml` 명령어로 파일이 생성되었는지 확인합니다.

#### 4. 파일 내용 작성

`dbt_project/profiles.yml` 파일을 편집기로 열고 아래 내용을 그대로 붙여넣은 뒤 저장합니다.

```yaml
dbt_project:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ../database/dev.duckdb
      threads: 4
```

- `dbt_project`: `dbt_project.yml`의 profile 필드와 일치시키는 최상위 키
- `target: dev`: 기본 적용 대상
- `type: duckdb`: `dbt-duckdb` 어댑터 사용 명시
- `path: ../database/dev.duckdb`: 데이터베이스 파일이 생성될 상대 경로
- `threads: 4`: 4개 작업을 동시 병렬 빌드

#### 5. 연결 테스트 실행

`dbt_project` 디렉터리 안에서 다음 명령어를 실행합니다.

```bash
dbt debug
```

점검 항목들이 전부 `OK`로 통과하며 마지막에 **`All checks passed!`** 문구가 출력되는지 확인합니다.

![image](/assets/img/posts/dbt-04-dbt-init-profiles-yaml/img-04.png)

#### 6. 실습 검증

`dbt-learn` CLI 터미널 화면으로 돌아가 **v**를 눌러 검증을 진행합니다.

### 검증기(Verifier) 검사 기준

- `dbt debug` 명령어가 정상 종료 코드(`0`)로 끝나는지 확인합니다. (프로젝트 파싱, 프로필 파싱, 프로필 매칭, DuckDB 연결, `SELECT 1` 실행 테스트 포함)

### 주요 오류 증상 및 해결책

| **증상** | **점검 사항** |
| --- | --- |
| `Could not find profile named 'dbt_project'` | `profiles.yml`의 최상위 키 이름과 `dbt_project.yml`의 `profile:` 값이 같은지 확인하세요. |
| `Credentials in profile 'dbt_project', target 'dev' invalid` | 필수 필드 누락이나 오타입니다. `type:`과 `path:`가 올바르게 적혀 있는지 확인하세요. |
| `mapping values are not allowed in this context` | YAML 들여쓰기 오류입니다. 탭 키를 쓰지 말고 스페이스 2칸 간격으로 맞추세요. |
| `IO Error: Cannot open file ".../database/dev.duckdb"` | 저장소 루트에 `database/` 폴더가 존재하는지 확인하세요 (`ls database/`). |

> 검증을 통과했다면 **n**을 누르세요. 다음 실습에서는 DuckDB에 원시 CSV 데이터를 실제로 적재합니다.
