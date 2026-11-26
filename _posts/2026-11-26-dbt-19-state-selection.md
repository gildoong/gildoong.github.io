---
title: "dbt State Selection — 변경된 모델만 골라 재빌드하기 (Slim CI)"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, state-selection, slim-ci, manifest, data-engineering]
description: "manifest.json 비교를 통해 수정된 모델과 하위 의존성만 선택 실행하는 state:modified와 Slim CI 패턴을 정리한다."
---

지금까지 실행한 `dbt build`는 프로젝트 전체를 매번 다시 빌드했습니다. 모델이 7개뿐일 때는 즉시 완료되지만, 모델이 500개 이상인 실제 프로덕션 환경에서는 단 하나의 모델만 수정해도 전체를 빌드하는 데 10~30분이 소요되며, 이는 대부분 불필요한 낭비입니다.

`state:modified+`는 이에 대한 dbt의 해결책입니다. 현재 프로젝트 상태를 이전 실행의 상태(이전 실행에서 생성된 `manifest.json`)와 비교하여, **변경된 모델과 그 하류(downstream) 의존 모델들(****`+`****)만 선별하여 빌드**합니다.

### dbt가 상태를 다루는 방식과 아티팩트(Artifacts)

dbt는 기본적으로 멱등성(Idempotent)을 유지하며 무상태(Stateless)로 설계되었습니다. 즉, 동일한 프로젝트에서 `dbt build`를 10번 연속 실행해도 항상 같은 데이터 웨어하우스 상태를 만들며, 프로세스 내부에는 "지난번에 무엇을 실행했는가"에 대한 메모리가 남아있지 않습니다.

대신 dbt는 특정 시점의 상태를 `target/` 폴더 내의 **아티팩트(Artifact) 파일**로 기록합니다:

| **아티팩트 파일** | **기록하는 내용** |
| --- | --- |
| **`target/manifest.json`** | 파싱된 프로젝트 전체 구조 (모든 모델, 소스, 테스트, 매크로, 노출(exposures)의 설정 및 의존성 관계) |
| **`target/run_results.json`** | 가장 최근 실행된 명령어의 결과 (실행된 노드, 소요 시간, 성공/실패 여부) |
| **`target/catalog.json`** | `dbt docs generate` 실행 시 웨어하우스에서 추출한 컬럼 레벨 메타데이터 |

**State Selection**은 두 개의 매니페스트(`target/`에 있는 현재 매니페스트 vs `--state <path>`로 지정한 이전 매니페스트)를 비교하는 방식으로 작동합니다. 현재 매니페스트의 모든 모델을 순회하며 "이전 매니페스트와 비교했을 때 달라졌는가?"를 확인하고, 변경이 확인된 모델을 `state:modified` 대상으로 분류합니다.

### "Modified(수정됨)"의 실제 판단 기준

스냅샷 매니페스트와 비교하여 다음 중 하나라도 다르면 `state:modified`로 간주됩니다:

- 모델의 SQL (파일 내용)
- 모델의 설정 (`materialized`, `unique_key` 등)
- 모델의 스키마 (YAML의 컬럼 레벨 변경 사항)
- 모델의 의존성 (상류 `ref()` 호출 변경)

> SQL에 단순 주석을 추가하거나 공백을 넣는 것만으로도 파일 해시(Hash)가 달라지기 때문에 dbt는 보수적으로 이를 "수정됨"으로 판단합니다.
>
> 접미사 `+`는 대상을 확장하여 "수정된 모델 본인 + 이를 참조하는 하류(downstream)의 모든 모델"까지 포함합니다. 이는 PR(풀 리퀘스트) 검증 CI 파이프라인에서 필수적인 형태입니다.

### 프로덕션 CI 워크플로우

실제 배포 파이프라인(CI)에서는 다음과 같이 동작합니다:

1. 프로덕션 `main` 브랜치가 빌드될 때 생성된 `target/manifest.json`을 원격 저장소(S3, 캐시 등)에 저장합니다.
2. 개발자가 모델을 수정한 PR을 생성합니다.
3. CI가 실행될 때:
   - 프로덕션의 최신 매니페스트를 `prev_target/` 폴더로 다운로드합니다.
   - `dbt build --select state:modified+ --state ./prev_target` 명령을 실행합니다.
   - PR의 격리된 스키마 안에서 **수정된 모델과 그 영향을 받는 하류 모델만 빌드 및 테스트**합니다.
4. PR이 머지되면 해당 실행 결과가 다음 CI의 기준점(Baseline)이 됩니다.

### 이번 실습의 시뮬레이션 방식

실습 환경에는 원격 저장소나 실제 이전 배포 이력이 없으므로, 로컬에서 상태를 인위적으로 생성하여 시뮬레이션합니다:

1. `dbt build`를 실행하여 최신 `target/manifest.json`을 생성합니다.
2. `target/` 폴더를 루트 경로의 `state_initial/`로 복사합니다 (이것이 "이전 빌드 스냅샷" 역할을 합니다).
3. `dim_customers.sql` 파일에 주석을 추가하여 스냅샷과 내용이 달라지도록 수정합니다.
4. `dbt run --select state:modified+ --state ../state_initial`을 실행하여 dbt가 `dim_customers` 하나만 감지하여 빌드하는 것을 확인합니다.

#### 실행 시 예상 출력 로그

전체 7개 모델을 모두 돌리지 않고, 오직 1개 모델만 실행되는 것을 확인할 수 있습니다:

```txt
01:23:45  Found 7 models, 1 snapshot, 1 analysis, 14 data tests, 1 seed, 3 sources, 477 macros
01:23:45  Concurrency: 1 threads (target='dev')
01:23:45  1 of 1 START sql table model main.dim_customers
01:23:45  1 of 1 OK created sql table model main.dim_customers
01:23:45  Finished running 1 table model in 0 hours 0 minutes ...
Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1
```

### 실습 진행 단계 (Step-by-Step)

#### 1단계: 전체 프로젝트 초기 빌드

현재 상태의 매니페스트를 생성하기 위해 빌드를 수행합니다:

```bash
cd dbt_project
dbt build
```

#### 2단계: 기준 매니페스트 스냅샷 생성

`dbt_project` 안이 아니라 프로젝트 루트(상위 디렉터리)에 `state_initial` 폴더로 복사합니다:

```bash
cp -R target ../state_initial
```

*(이제* *`../state_initial/manifest.json`**이 이전 상태의 기준점이 됩니다.)*

#### 3단계: `dim_customers.sql` 파일 수정

dbt가 변경 사항을 감지할 수 있도록 마커 주석을 파일 끝에 추가합니다:

```txt
echo "-- state-selection-marker" >> models/marts/dim_customers.sql
```

*(에디터로 직접 열어서 파일 맨 끝에* *`-- state-selection-marker`**를 추가해도 무방합니다.)*

#### 4단계: 상태 기반 선택 실행

기준 상태와 비교하여 변경된 모델만 실행합니다:

```txt
dbt run --select state:modified+ --state ../state_initial
```

![image](/assets/img/posts/dbt-19-state-selection/img-01.png)

전체 모델이 아닌 `dim_customers` 1개 모델만 빌드되는 것을 확인합니다.

#### 5단계 (선택 비교): 일반 실행 비교

상태 셀렉터 없이 일반 `dbt run`을 실행해 봅니다. 모든 모델이 재빌드되는 비효율적인 패턴을 직접 체감할 수 있습니다.

### 검증기(Verifier) 확인 기준

- 루트 경로에 `state_initial/manifest.json` 파일이 존재하는지 확인합니다 (스냅샷 생성 여부).
- `models/marts/dim_customers.sql` 파일 내에 `state-selection-marker` 문자열이 포함되어 있는지 확인합니다 (파일 수정 여부).
- `dbt run --select state:modified+ --state ../state_initial` 명령이 정상 실행(Exit code 0)되는지 자체 검증합니다.

### 주요 실패 원인 및 해결 방법

| **증상** | **해결 방법** |
| --- | --- |
| **path 'state_initial/manifest.json' does not exist** | 2단계를 건너뛰었거나 경로가 잘못되었습니다. `dbt_project` 내부에서 `cp -R target ../state_initial`을 실행해 상위 폴더에 스냅샷을 생성해야 합니다. |
| **file '...dim_customers.sql' does not contain 'state-selection-marker'** | 파일에 주석이 정상 반영되지 않았습니다. `cat models/marts/dim_customers.sql`로 파일 끝부분을 확인하세요. |
| **`state:modified+`** **selects 0 models** | 변경 사항이 없다고 인식하는 경우입니다. 1) 파일을 먼저 수정한 뒤 스냅샷을 찍어서 기준점과 현재 상태가 동일해진 경우 (스냅샷을 다시 찍고 수정 진행 필요) 2) 추가한 문자열이 이미 기존 스냅샷에 포함되어 있던 경우 |
| **Compilation Error: Could not find state path** | `--state` 경로가 잘못되었습니다. `dbt_project/` 디렉터리 기준 상대 경로는 `../state_initial`입니다. |
| **Encountered an error: state-related selector specified, but no --state flag was passed** | `state:modified+`를 지정하면서 `--state` 옵션을 누락했습니다. 두 옵션이 반드시 함께 들어가야 합니다. |

통과 후 `n`을 누르면 BI 대시보드나 외부 노트북과의 데이터 계보(Lineage)를 연결해 문서화하는 **Exposures** 실습으로 이어집니다.
