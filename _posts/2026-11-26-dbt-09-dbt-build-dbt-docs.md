---
title: "dbt 모델링 (3) — dbt build와 dbt docs 문서화·리니지"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, dbt-build, dbt-docs, lineage, data-engineering]
description: "모델 실행과 테스트를 DAG 순서대로 한 번에 수행하는 dbt build와 자동 문서화·데이터 리니지를 제공하는 dbt docs를 정리한다."
---

지금까지는 모델을 구체화(Materialize)하기 위해 `dbt run`을 사용해 왔습니다. 하지만 대부분의 실제 실무 프로젝트에서는 "모든 것을 새로고침하고 검증하고 싶다"는 워크플로를 위해 `dbt build`라는 다른 명령어를 사용합니다. 이 명령어는 `dbt seed && dbt run && dbt test && dbt snapshot`이라는 4개의 명령어가 하던 작업을 단 한 번에 끝내며, 명령어 입력 순서가 아니라 **DAG(의존성 그래프) 순서**에 따라 실행합니다.

이번 실습에서는 기존의 습관(`dbt run`)을 보다 견고한 습관(`dbt build`)으로 바꾸는 과정을 다룹니다.

![image](/assets/img/posts/dbt-09-dbt-build-dbt-docs/img-01.png)

### dbt build의 실제 동작 방식

시드(Seeds) + 모델(Models) + 테스트(Tests) + 스냅샷(Snapshots)이 모두 포함된 프로젝트에서 `dbt build`를 한 번 실행하면 리소스들이 의존성 순서에 따라 다음과 같이 실행됩니다:

1. 아직 아무것도 의존하지 않는 시드(Seed) 데이터 로드
2. 해당 시드를 `ref()`로 참조하는 Staging 모델 빌드
3. 해당 Staging 모델에 연결된 테스트(예: `customer_id`의 `not_null` 검사) 실행
4. 방금 실행한 테스트를 통과한 경우에만 해당 Staging 모델을 참조하는 Mart 모델 빌드
5. … 이와 같은 방식으로 레이어별 순차 진행

여기서 핵심 단어는 교차 실행(Interleaved)입니다. `dbt build`는 단순히 모든 모델을 먼저 다 빌드한 뒤 모든 테스트를 몰아서 실행하는 것이 아닙니다. **특정 노드를 빌드하고, 그 노드의 테스트를 실행한 뒤, 테스트를 통과했을 때만 다운스트림(하류)으로 진행**합니다. 이것이 바로 `dbt build`가 프로덕션(운영 환경) 표준 명령어인 이유입니다. 결함이 있는 업스트림 모델의 잘못된 데이터가 다운스트림 모델로 조용히 흘러 들어가는 것을 원천 차단하기 때문입니다.

### 지금 이 시점에 배우는 이유

Stage 2에는 아직 테스트가 포함되어 있지 않으며, 테스트는 Stage 3에서 다룹니다. 따라서 현재 프로젝트에서 `dbt build`는 기능적으로 `dbt run`과 동일합니다(대상 노드, 순서, 출력 결과가 같음).

차이는 어떤 명령어에 손이 먼저 가느냐(습관)입니다. 초기부터 `dbt build`를 연습해 두면 나중에 테스트가 추가되었을 때 기존의 `dbt run` 습관을 굳이 다시 고칠 필요가 없습니다.

`dbt build`는 `dbt run`과 동일한 셀렉터(Selector) 옵션을 지원합니다:

```bash
dbt build                       # 전체 프로젝트 빌드
dbt build --select fct_orders   # 해당 모델만 빌드
dbt build --select +fct_orders  # 해당 모델 및 모든 업스트림 모델 빌드
dbt build --select staging      # staging 폴더 내 모든 리소스 빌드
```

### 실행 결과 화면

`dbt_project/` 디렉터리 내부에서 실행합니다:

```bash
dbt build
```

Stage 2의 모델들이 모두 작성된 상태에서의 출력 결과:

```txt
1 of 6 OK created sql view  model main.stg__customers ...
2 of 6 OK created sql view  model main.stg__orders ...
3 of 6 OK created sql view  model main.stg__payments ...
4 of 6 OK created sql table model main.int_order_payments ...
5 of 6 OK created sql table model main.fct_orders ...
6 of 6 OK created sql table model main.dim_customers ...

Done. PASS=6 WARN=0 ERROR=0 SKIP=0 TOTAL=6
```

총 6개의 초록색 노드가 표시됩니다(3개의 Staging 뷰, 2개의 Mart 테이블, 1개의 Intermediate 모델). 아직 테스트가 없으므로 `PASS=6`은 모두 모델 빌드 성공을 의미합니다.

![image](/assets/img/posts/dbt-09-dbt-build-dbt-docs/img-02.png)

Stage 3에서 테스트가 추가되면 모델 빌드와 테스트 실행 라인이 번갈아 나타나며, 테스트 실패 시 다운스트림 빌드가 즉시 중단되는 차이를 직접 확인할 수 있습니다.

### run vs build — 언제 무엇을 써야 할까?

| **상황 / 목적** | **권장 명령어** |
| --- | --- |
| SQL 쿼리를 수정하며 해당 모델만 빠르게 반복 테스트할 때 | `dbt run --select <model>` |
| 코드를 병합(Merge)하거나 배포하기 전 전체 프로젝트를 최종 검증할 때 | `dbt build` |
| DAG의 특정 경로를 다시 빌드하고 테스트까지 함께 검증할 때 | `dbt build --select +<model>` |
| 프로덕션 정기 스케줄링 배치 작업 | `dbt build` |

> **한 줄 요약:** 내부 개발 루프에서 빠른 코드 수정 시에는 `dbt run`을, 프로젝트가 전체적으로 정상 동작하는지 확인할 때는 항상 `dbt build`를 사용하세요.

### dbt build가 생성하는 아티팩트(Artifacts)

`dbt build`나 `dbt run`을 실행할 때마다 `dbt_project/target/` 아래의 파일들이 갱신됩니다. 특히 중요한 파일 두 가지는 다음과 같습니다:

- **`target/manifest.json`**: 파싱된 전체 그래프 정보입니다. 모든 노드, 설정, 의존성 관계가 기록됩니다. 검증기가 구체화 방식이나 소스 선언을 확인할 때 이 파일을 읽으며, dbt 문서(Docs) 사이트도 이 파일을 기반으로 생성됩니다.
- **`target/run_results.json`**: 직전 실행 결과 기록입니다. 실행 상태(`success`, `error`, `skipped`), 소요 시간, 실제 실행된 SQL 쿼리 등이 노드별로 담겨 있어 느린 모델을 디버깅할 때 유용합니다. 검증기는 모든 노드가 성공했는지 확인할 때 이 파일을 참조합니다.

이 파일들은 직접 수정하거나 Git에 커밋하지 않습니다. dbt가 직전 실행 상태를 기억하기 위해 관리하는 작업용 메모리입니다.

### 자주 발생하는 실수

- **프로젝트 루트에서 실행:** dbt 명령어는 dbt 프로젝트 컨텍스트를 필요로 합니다. 실행 전 `cd dbt_project/`로 이동하거나 `-project-dir` 옵션을 지정해야 합니다.
- **`-select`****와** **`-exclude`** **혼동:** `dbt build --exclude fct_orders`는 팩트 모델만 빌드하는 것이 아니라, 팩트 모델을 제외한 나머지를 전부 빌드합니다.
- **불필요한** **`-full-refresh`** **옵션 남용:** 이 플래그는 증분(Incremental) 모델을 처음부터 강제로 다시 빌드합니다. Stage 2에는 증분 모델이 없어 문제가 되지 않지만, 운영 환경에서 무심코 사용하면 리소스 낭비가 큽니다.

실습을 시작하려면 `n`을 누르세요.

### 단계별 실습 가이드

1. 저장소 루트에서 프로젝트 디렉터리로 이동합니다:
   ```bash
   cd dbt_project
   ```
2. 빌드를 실행합니다:
   ```bash
   dbt build
   ```

   총 6개의 초록색 성공 라인(Staging 뷰 3개, Intermediate / Mart 테이블 2개, Stage 1의 `dim_customers`)이 표시되어야 합니다:

   ```txt
   Done. PASS=6 WARN=0 ERROR=0 SKIP=0 TOTAL=6
   ```
3. dbt가 방금 기록한 실행 결과를 확인합니다:
   ```bash
   cat target/run_results.json | python3 -m json.tool | head -30
   ```

   최상위 `"results"` 배열 내부의 각 노드 항목을 살펴보고, `"status"` 필드가 모두 `"success"`인지 확인합니다.

   ```bash
   ls -la target/manifest.json target/run_results.json
   ```

   두 파일의 수정 시각(mtime)이 방금 전인지 확인하여 최신 빌드로 갱신되었음을 검증합니다.

4. *(선택 점검)* 팩트 테이블 경로로 범위를 좁힌 빌드를 실행해 봅니다:
   ```txt
   dbt build --select +fct_orders
   ```

   셀렉터만 달라졌을 뿐 동일하게 초록색 성공 메시지가 나타납니다. `+` 접두사는 "이 모델과 모든 업스트림 모델"을 의미합니다. 만약 `+` 없이 `dbt build --select fct_orders`만 입력하면 Staging은 건너뛰고 팩트 테이블만 다시 빌드합니다. DAG의 특정 경로만 집중적으로 작업할 때 유용합니다.

5. `v`를 누릅니다.

### 검증기(Verifier) 확인 항목

- 검증기가 직접 실행하는 `dbt build` 명령어가 에러 없이 종료(Exit code 0)되는지 확인
- `target/run_results.json`의 모든 항목 상태가 `status=success`인지 확인 (하나라도 실패한 노드가 있다면 실습 실패 처리되며 어떤 노드가 실패했는지 출력됨)

### 주요 오류 및 해결 방법

| **증상** | **해결 방법** |
| --- | --- |
| **dbt: command not found** | 가상환경을 활성화하세요 (`source .venv/bin/activate`). 활성화 후 `dbt --version`을 입력하면 duckdb 플러그인이 표시되어야 합니다. |
| **Could not find profile named 'dbt_project'** | 현재 위치가 `dbt_project/` 내부인지 확인하세요. dbt는 기본적으로 현재 작업 디렉터리에서 `profiles.yml`을 찾습니다. |
| 특정 모델 에러 (**Compilation Error**) | Stage 2의 이전 실습 파일이 누락되었습니다. 에러 메시지에 표시된 누락 의존성을 확인하고 이전 실습 단계로 돌아가 완성하세요. |
| **PASS=0 WARN=0 ERROR=0 SKIP=0 TOTAL=0** | dbt가 빌드할 대상을 찾지 못했습니다. `models/` 내부에 파일이 정상적으로 있는지, `dbt_project.yml`에 `model-paths: ["models"]`가 올바르게 지정되어 있는지 확인하세요. |

## dbt docs — 프로젝트를 하나의 웹사이트로 시각화하기

dbt는 프로젝트 코드를 기반으로 문서화(Documentation) 웹사이트를 직접 생성합니다. 데이터 소스(Sources), 모델(Models), 컬럼(Columns), 데이터 리니지(Lineage), 그리고 컴파일된 실제 SQL까지 모두 하이퍼링크로 연결되어 웹 브라우저에서 편리하게 탐색할 수 있습니다. 이 사이트는 요청할 때마다 `manifest` 파일로부터 새로 생성되므로 사람이 일일이 수작업으로 관리할 필요가 없습니다.

이번 실습에서는 문서 사이트를 생성하고 로컬 환경에 웹 서버로 띄워 확인합니다.

### `dbt docs generate`의 실제 동작 방식

이 명령어를 실행하면 `dbt_project/target/` 아래에 두 개의 아티팩트가 생성됩니다:

- **`manifest.json`**: 파싱된 전체 그래프 정보입니다. 이미 `dbt run`이나 `dbt build`를 실행할 때마다 업데이트되지만, `dbt docs generate`는 이 파일이 최신 상태인지 다시 한번 보장합니다.
- **`catalog.json`**: 데이터 웨어하우스를 실제로 조회(Introspection)하여 가져온 컬럼 레벨 메타데이터입니다. 데이터 타입, (기재된 경우) 컬럼 설명, 행 수 등이 포함됩니다. dbt가 웨어하우스의 각 테이블 구조를 직접 확인해야 하므로, 이 파일을 만들려면 데이터베이스에 접속할 수 있어야 합니다.

dbt 문서 UI는 dbt 자체에 포함된 정적 웹사이트(HTML + JavaScript)입니다. 서버를 실행하면 브라우저가 `manifest.json`과 `catalog.json`을 불러와 리니지 그래프, 컬럼 명세표, SQL 코드 뷰어를 렌더링합니다.

### 실행 결과 화면

`dbt_project` 디렉터리 내부에서 명령어를 실행합니다:

```bash
cd dbt_project
dbt docs generate
```

정상 실행되면 다음과 같은 메시지로 마무리됩니다:

```bash
Catalog written to target/catalog.json
```

이어서 로컬 웹 서버를 실행합니다:

```bash
dbt docs serve
```

![image](/assets/img/posts/dbt-09-dbt-build-dbt-docs/img-03.png)

로컬 웹 서버(기본값: `http://localhost:8080`)가 구동되며 웹 브라우저가 열립니다. 사이트에서 다음 세 가지를 확인해 보세요:

1. **리니지(Lineage) 탭 (우측 하단 동그라미 아이콘):** 녹색 소스 노드(`raw_customers`, `raw_orders`, `raw_payments`)가 파란색 Staging 모델로, 다시 Intermediate 모델을 거쳐 최종 Fact 모델로 흐르는 Stage 2의 전체 데이터 파이프라인 형태가 시각화되어 나타납니다.

![image](/assets/img/posts/dbt-09-dbt-build-dbt-docs/img-04.png)

2. **소스(Source) 페이지 → 신선도(Freshness) 컬럼:** 현재는 `loaded_at_field`를 설정하지 않아 비어 있지만, 향후 `dbt source freshness` 실행 결과가 표시되는 위치입니다.
3. **모델 페이지 → "Compiled" 탭:** dbt가 {% raw %}`{{ source(...) }}`{% endraw %}와 {% raw %}`{{ ref(...) }}`{% endraw %} 매크로를 실제 테이블/뷰 이름으로 변환하여 DuckDB로 보낸 **실제 SQL 쿼리**입니다. 매크로가 의도대로 치환되었는지 검증할 때 매우 유용합니다.

확인이 끝나면 터미널에서 `Ctrl + C`를 눌러 서버를 종료합니다.

### dbt docs의 장점과 한계

**유용한 경우:**

- **신규 입사자 온보딩:** 새로 합류한 데이터 분석가에게 문서 사이트를 공유하면 어떤 Staging 모델이 어떤 Fact 테이블로 이어지는지 한눈에 파악할 수 있습니다.
- **영향도 분석(Impact Analysis):** 특정 소스를 클릭하면 이에 의존하는 모든 다운스트림 모델을 확인할 수 있습니다. 특정 컬럼을 삭제하거나 수정할 때 어떤 모델에 장애가 발생할지 미리 알 수 있습니다.
- **예상치 못한 의존성 발견:** 목록 뷰에서는 눈에 띄지 않던 비정상적인 조인이나 엉뚱한 테이블 의존성을 리니지 그래프를 통해 직관적으로 발견할 수 있습니다.

**적합하지 않은 경우:**

- **비즈니스 로직의 살아있는 문서화:** 문서 사이트는 dbt가 기술적으로 파악할 수 있는 영역(SQL, 스키마, 컬럼 타입)만 기본 표시합니다. 복잡한 `CASE` 문 뒤에 숨은 '비즈니스적 이유'는 개발자가 YAML 파일에 `description:`을 쓰고 마크다운으로 doc 블록을 남겨두지 않으면 나타나지 않습니다.
- **일반 비즈니스 사용자를 위한 문서:** 이 사이트는 사용자가 dbt의 개념을 이해하고 있다고 가정합니다. 더 넓은 범위의 이해관계자를 대상으로는 dbt의 `manifest` 데이터를 연동해 비즈니스 맥락을 덧입혀 주는 데이터 카탈로그 솔루션(Atlan, Castor 등)을 주로 활용합니다.

설명문(`description`)과 doc 블록 작성법은 Stage 3에서 테스트와 함께 다룹니다. Stage 2의 목표는 `dbt docs generate`가 정상 작동하고 산출물이 제 위치에 생성되는지 확인하는 것입니다.

### 자주 발생하는 실수

- **포트 충돌:** `dbt docs serve` 실행 시 8080 포트가 이미 사용 중이라는 에러가 발생하면 다른 포트를 지정합니다: `dbt docs serve --port 8081`.
- **카탈로그 페이지 데이터 없음("no data"):** `dbt docs generate`는 실행되었지만 `catalog.json`이 갱신되지 않은 경우입니다. `dbt build`를 실행한 후 `dbt docs generate`를 다시 실행해야 방금 빌드된 테이블의 컬럼 타입이 정상 반영됩니다.
- **브라우저가 자동으로 열리지 않음:** 자동으로 열리지 않는다면 브라우저를 열고 직접 `http://localhost:8080`에 접속하면 됩니다.
- **리니지 그래프 누락/왜곡:** `manifest.json`이 과거 상태일 때 발생합니다. `dbt parse` 또는 `dbt build`를 다시 실행해 갱신하세요.

실습을 시작하려면 `n`을 누르세요.

### 단계별 실습 가이드

1. 저장소 루트에서 프로젝트 디렉터리로 이동합니다:
   ```bash
   cd dbt_project
   ```
2. 문서 사이트 메타데이터를 생성합니다:
   ```bash
   dbt docs generate
   ```

   출력 마지막에 다음과 같은 메시지가 나타나야 합니다:

   ```txt
   Catalog written to target/catalog.json
   ```

   이 파일은 DuckDB 테이블 구조를 직접 분석하여 가져온 컬럼 레벨 메타데이터입니다. `target/manifest.json`은 이전 실습의 `dbt build`를 통해 이미 최신 상태로 유지되어 있습니다.

3. *(선택 사항)* 웹 서버를 구동하여 사이트를 확인합니다:
   ```bash
   dbt docs serve --port 8080
   ```

   브라우저가 열리면 다음 항목들을 살펴봅니다:

   - **우측 하단의 리니지(Lineage) 아이콘:** Stage 2 전체 DAG 시각화 확인 (소스 2개 그룹 `jaffle_shop`, `stripe` → 3개 Staging 뷰 → Intermediate → Fact).
   - **`fct_orders`** **모델 페이지:** Details, Columns, Compiled 탭 전환해 보기. Compiled 탭에서 {% raw %}`{{ ref(...) }}`{% endraw %} 매크로가 실제 테이블명으로 치환된 순수 SQL 확인.
   - **`jaffle_shop.raw_customers`** **소스 페이지:** DuckDB에서 가져온 실제 컬럼 데이터 타입 확인.

   확인 후 터미널에서 `Ctrl + C`를 눌러 서버를 종료합니다.

4. 두 핵심 아티팩트 파일이 방금 갱신되었는지 확인합니다:
   ```bash
   ls -la target/manifest.json target/catalog.json
   ```

   두 파일의 수정 시각이 방금 전이어야 합니다.

5. `v`를 누릅니다.

### 검증기(Verifier) 확인 항목

- 검증기가 실행하는 `dbt docs generate` 명령어가 정상 종료(Exit code 0)되는지 확인
- `target/manifest.json` 파일이 존재하며 이번 실행을 통해 최신 시각으로 갱신되었는지 확인
- `target/catalog.json` 파일이 존재하며 이번 실행을 통해 갱신되었는지 확인

파일이 없거나 오래된 상태라면 실습 실패 처리됩니다. 가장 흔한 실패 원인은 웨어하우스 접근 불가(DuckDB 파일이 삭제되었거나 잠김) 또는 YAML 문법 오류로 인한 `dbt parse` 실패입니다.

### 주요 오류 및 해결 방법

| **증상** | **해결 방법** |
| --- | --- |
| **Could not connect to database** | DuckDB 파일이 누락되었거나 다른 프로세스에 의해 잠겨 있습니다. `dbt build`를 먼저 실행해 파일을 다시 생성하고, DB 파일을 열고 있는 다른 툴이나 터미널 프로세스를 종료하세요. |
| **dbt: command not found** | 가상환경을 활성화하세요 (`source .venv/bin/activate`). |
| **Address already in use on dbt docs serve** | 다른 `dbt docs serve` 프로세스가 실행 중이거나 다른 프로그램이 8080 포트를 점유하고 있습니다. `--port 8081`과 같이 다른 포트를 지정하세요. |
| 실행 후 **catalog.json** 파일이 없음 | 테이블 구조를 분석하려면 DB 쿼리 권한이 필요합니다. "Skipping catalog generation" 경고와 함께 스킵되었다면 웨어하우스 연결 상태를 먼저 확인하세요.네이밍 규칙 — src_, stg_, int_, fct_, dim_ |
