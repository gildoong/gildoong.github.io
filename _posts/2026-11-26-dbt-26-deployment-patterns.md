---
title: "dbt 프로덕션 배포 패턴 — 스케줄링, CI/CD, 환경 분리"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, deployment, ci-cd, production, airflow, data-engineering]
description: "개발·스테이징·프로덕션 환경 분리, Airflow/GitHub Actions 기반 스케줄링과 CI/CD 배포 패턴을 정리한다."
---

![image](/assets/img/posts/dbt-26-deployment-patterns/img-01.png)

소스(sources), 모델(models), 테스트(tests), 스냅샷(snapshots), 매크로(macros), 패키지(packages), 노출(exposures)까지 완전한 dbt 프로젝트를 구축했습니다. 로컬에서 `dbt build`를 실행해 성공하는 것도 확인했습니다. 이제 7단계(Stage 7)에서 다룰 질문은 이것입니다. **내가 키보드를 직접 두드리지 않고도 다른 사람들이 프로덕션 환경에서 이 코드를 실행하게 하려면 어떻게 해야 할까요?**

이것이 바로 배포(Deployment)입니다. 배포는 크게 두 가지 영역으로 나뉩니다:

1. 내 노트북에 있는 코드를 서버로 어떻게 전달할 것인가?
2. 서버는 어떤 버전의 코드를, 어떤 데이터 웨어하우스를 대상으로 실행해야 하는지 어떻게 알 수 있는가?

### 파트 1 — 코드 프로모션: 1-트렁크 vs 2-트렁크

dbt 코드가 Git 저장소에 있고 CI 파이프라인을 통해 배포될 때, 주로 두 가지 패턴이 사용됩니다.

#### 1-트렁크 (직접 프로모션) — 기본 표준

`기능 브랜치(feature-branch) → PR → CI 임시 스키마 빌드 → 코드 리뷰 → main 머지 → 프로덕션 빌드`

**라이프사이클:**

1. 개발자가 `main`에서 브랜치를 따서 변경 작업을 진행합니다.
2. PR(풀 리퀘스트)을 생성합니다. 이에 따라 GitHub Actions, GitLab CI 또는 dbt Cloud CI 같은 CI 작업이 트리거되어 임시 PR 스키마(예: `dbt_pr_142`)를 대상으로 `dbt build`를 실행합니다.
3. 리뷰어가 변경 사항(diff)과 CI 빌드 상태를 확인하고 승인합니다.
4. `main`에 머지합니다. 예약된 스케줄 또는 머지 이벤트로 트리거된 작업이 프로덕션(prod) 스키마를 다시 빌드합니다.

전체 팀의 90%가 이 방식을 사용합니다. 빠르고 단순하며, 변경 사항이 머지된 지 몇 시간 내에 프로덕션에 반영됩니다.

> ### 1. "메인에서 브랜치를 딴다"의 의미
>
> 원본 문서(`main`)를 직접 건드리지 않고, **나만의 작업용 복사본(****`branch`****)을 하나 새로 만들어 작업을 시작하는 것**을 말합니다.
>
> - **`main`** **브랜치**: 실제 서비스에 배포 가능한 기준 코드(원본)가 모여 있는 중심 줄기입니다.
> - **브랜치를 딴다**: `main`의 현재 상태를 그대로 복제한 가상의 작업 공간을 내 컴퓨터에 생성하는 것입니다.
> - 원본에 바로 글을 쓰다가 오타가 나면 사고가 나지만, 복사본에서 작업하면 코드를 마음껏 지우고 고쳐도 원본(`main`)에는 아무런 영향이 없습니다.
>
> ### 2. CI(Continuous Integration) 작업이란?
>
> 내가 작성한 코드를 합치기 전에 서버(컴퓨터)가 자동으로 실행해 주는 '품질 검사 및 빌드 테스트'입니다.
>
> 사람이 일일이 코드를 돌려보지 않아도, 코드가 올라오는 순간 GitHub Actions 같은 CI 서버가 자동으로 다음을 수행합니다:
>
> - **문법 검사**: SQL이나 YAML에 오타나 문법 에러가 없는지 확인
> - **테스트 빌드**: 임시 공간에 실제로 모델을 빌드(`dbt build`)하여 쿼리가 에러 없이 끝까지 돌아가는지 확인
> - **데이터 검증**: dbt 고유키 중복 검사, null 값 검사 등 데이터 무결성 테스트 실행
>
> ### 3. PR(Pull Request)은 정확히 어떤 단계인가?
>
> **"내가 복사본 브랜치에서 작업을 끝냈으니, 검토해 보고 원본(****`main`****)에 합쳐(Pull) 주세요"라고 팀원들에게 공식 요청하는 단계**입니다.
>
> PR 페이지 안에서는 다음과 같은 일이 일어납니다:
>
> 1. **코드 변경 내역(Diff) 확인**: 기존 코드와 비교해 무엇이 추가되고 삭제되었는지 한눈에 봅니다.
> 2. **CI 결과 확인**: 위 2번의 자동 테스트가 통과했는지 초록불/빨간불로 확인합니다.
> 3. **코드 리뷰(Code Review)**: 동료들이 코드를 읽고 "이 쿼리는 효율이 떨어질 것 같아요", "이름을 이렇게 바꾸는 게 좋겠어요" 같은 댓글을 남깁니다.
> 4. **승인(Approve) 및 머지(Merge)**: 리뷰어의 승인을 받으면 비로소 `main`에 코드가 합쳐집니다.
>
> ### 4. 한 사람이 브랜치를 따서 작업하면 다른 사람들은 건들면 안 될까?
>
> **전혀 아닙니다. 얼마든지 여러 명이 동시에 각자의 브랜치를 따서 작업할 수 있습니다.** 이것이 Git을 사용하는 가장 큰 이유입니다.
>
> - A 개발자는 `feature/user-mart` 브랜치를 따서 고객 테이블을 수정하고,
> - B 개발자는 동시에 `feature/sales-report` 브랜치를 따서 매출 테이블을 수정할 수 있습니다.
> - 각 브랜치는 완전히 격리된 독립 공간이기 때문에 서로의 작업에 간섭하지 않습니다.
> - 단, 두 사람이 **우연히 같은 파일의 같은 줄을 동시에 수정**하고 둘 다 `main`에 합치려고 할 때는 충돌(Conflict)이 발생합니다. 이때는 "어느 쪽 코드를 최종으로 채택할 것인가"를 사람이 수동으로 결정해 주면 해결됩니다.
>
> ### 5. 프로덕션 스키마(Production Schema)가 의미하는 것
>
> 데이터 웨어하우스(Snowflake, BigQuery, PostgreSQL 등)에서 실제 현업 담당자, 경영진, BI 대시보드(Tableau, PowerBI 등)가 실시간으로 조회하고 있는 '진짜 공식 데이터 공간'을 뜻합니다.
>
> 데이터베이스 내의 스키마는 윈도우의 '폴더'와 같습니다:
>
> - **개발용 스키마 (****`dbt_alice`****)**: 앨리스가 실험 삼아 테이블을 만들고 지우는 개인 연습용 폴더.
> - **CI 임시 스키마 (****`dbt_pr_142`****)**: PR 142번의 자동 검사를 위해 잠깐 만들었다가 지우는 1회용 폴더.
> - **프로덕션 스키마 (****`analytics`****,** **`prod`****)**: 회사의 공식 지표, 정제된 최종 마트 테이블들이 들어있는 폴더.
>
> 철저한 테스트와 PR 리뷰를 거쳐 `main` 브랜치에 머지된 완성형 코드만이 이 프로덕션 스키마의 테이블을 생성·갱신할 수 있는 권한을 가집니다.

#### 2-트렁크 (간접 프로모션) — 일괄(배치) 릴리스용

`기능 브랜치 → PR → CI 임시 스키마 → 코드 리뷰 → qa 머지 → 일괄 QA 진행 → qa를 main으로 머지 → 프로덕션 빌드`

**라이프사이클:**

1. 코드 관리자(Code owner)가 `main`에서 `qa` 브랜치를 생성합니다.
2. 개발자들은 `qa`에서 브랜치를 따서 작업을 진행하고, `qa`로 PR을 오픈합니다.
3. CI는 PR 단위로 동일하게 임시 스키마 빌드를 수행합니다.
4. 리뷰 후 코드가 `qa`로 머지되면, `qa` 스키마 빌드가 트리거됩니다.
5. 이해관계자(Stakeholder)들이 `qa` 스키마를 대상으로 UAT(사용자 수락 테스트)를 진행하며 검증합니다.
6. 정해진 배포 주기(매주, 격주 등)에 맞춰 코드 관리자가 `qa`를 `main`으로 머지하는 별도의 CI 작업을 실행하여 프로덕션을 다시 빌드합니다.

이 패턴은 배포 지연 시간을 늘리지만 실질적인 스테이징(Staging) 환경을 제공합니다. 이해관계자가 프로덕션 반영 전 UAT를 거쳐야 하거나, 릴리스를 모아서 정기 배포(예: 매주 화요일 배포)해야 할 때 적합합니다.

#### 어떤 방식을 선택해야 할까요?

| **고려 사항** | **1-트렁크** | **2-트렁크** |
| --- | --- | --- |
| **프로덕션 반영 시간** | 수 시간 내 | 수일 ~ 수주일 |
| **UAT 환경** | PR별 임시 스키마 | 상시 유지되는 QA 스키마 |
| **코드 관리자 오버헤드** | 낮음 | 높음 (`qa` → `main` 머지 관리 필요) |
| **신규 팀 기본 권장** | 권장 (✅) | 1-트렁크로 감당하기 어려울 때 도입 |

대부분의 조직은 1-트렁크로 시작하며, 이해관계자의 UAT 과정이 지속적인 병목이 될 때 비로소 2-트렁크를 도입*합니다.*

### 파트 2 — 타깃(Target), 환경(Environment), 그리고 `-target`

타깃(Target)은 `profiles.yml`에 정의된 이름이 지정된 출력 설정입니다. 각 타깃은 dbt가 바라볼 웨어하우스, 스키마, 인증 정보 세트를 지정합니다.

지금까지 사용한 최소 구성의 `profiles.yml`은 로컬 DuckDB 파일을 가리키는 `dev` 타깃 하나만 포함했습니다:

```yaml
dbt_project:
  target: dev          # 별도 지정이 없을 때 기본 타깃
  outputs:
    dev:
      type: duckdb
      path: ../database/dev.duckdb
```

프로덕션 환경에서는 동일한 프로젝트 설정 파일에 여러 타깃을 선언합니다:

```yaml
dbt_project:
  target: dev
  outputs:
    dev: # 내 컴퓨터가 기본으로 보는 곳
      type: snowflake
      account: my_co.snowflakecomputing.com
      database: ANALYTICS_DEV
      schema: dbt_alice
      threads: 4
    prod: # 서버가 --target prod 옵션으로 바라보는 곳
      type: snowflake
      account: my_co.snowflakecomputing.com
      database: ANALYTICS_PROD
      schema: analytics
      threads: 16
```

동일한 코드이지만 두 개의 다른 목적지를 가집니다. CI 서버는 `dbt build --target prod`를 실행하고, 로컬에서는 기본값인 `dbt build`(기본 `dev`)를 실행합니다.

#### `-target` 플래그

```bash
dbt build                  # outputs.target 사용 (기본값 — 주로 dev)
dbt build --target prod    # outputs.prod 사용
dbt build --target qa      # outputs.qa 사용
```

일반적으로 세 가지 패턴이 쓰입니다:

1. **개발자별 dev 스키마**: 각 개발자마다 고유 스키마(`dbt_alice`, `dbt_bob`)를 사용하여 로컬 빌드가 서로 덮어쓰여 충돌하지 않도록 구성.
2. **환경별 타깃**: `dev` / `qa` / `prod`로 나누어 각각 서로 다른 스키마(또는 웨어하우스)를 지정.
3. **CI 임시 스키마**: CI 작업이 PR마다 고유한 스키마(`dbt_pr_142`)를 생성하여 리뷰어가 재빌드 결과를 쿼리해볼 수 있도록 설정.

> **`qa`** **(품질 검증 환경)**: 개발을 마친 기능들을 모아놓은 중간 검증소입니다. 실제 운영 데이터와 유사한 데이터를 넣어두고 전체 시스템이 유기적으로 잘 맞물리는지 확인합니다. 혹은 개발자가 코드를 다 짠 뒤, **기획자, 데이터 분석가, 비즈니스 담당자(현업) 등이 함께 참여해 결과물을 꼼꼼히 뜯어보는 과정**입니다.

#### 실제로 타깃 간에 달라지는 항목은 무엇일까요?

- **database**: 다른 웨어하우스 데이터베이스를 지정합니다 (예: `ANALYTICS_DEV` vs `ANALYTICS_PROD`).
- **schema**: 다른 스키마를 지정합니다 (예: `dbt_alice` vs `analytics`).
- **threads**: dev는 주로 4개 스레드를 쓰고, prod는 속도를 위해 16개 이상의 스레드를 씁니다.
- **인증 정보(Credentials)**: dev는 개발자 개인 계정을 쓰고, prod는 서비스 계정을 사용합니다.
- **vars**: 간혹 타깃별 변수(예: `is_prod: true`)를 두어 모델 내부 동작을 제어합니다.

이 강좌에서 다루는 DuckDB 환경에서는 실질적으로 파일 경로(`path`)만 달라집니다. 하지만 이는 다중 타깃 빌드의 동작 메커니즘을 익히기에 충분하며, 7단계의 첫 번째 실습에서 이를 직접 다룹니다.

### 파트 3 — 상태 기반 선택(State Selection)의 역할

5단계에서는 상태 기반 선택을 다루었습니다: `dbt build --select state:modified+ --state ../state_initial`

이 명령어는 "이전 상태 이후로 변경된 항목과 그 하위 의존성 모델들만 빌드하라"는 의미입니다.

상태 선택은 프로덕션 CI 속도를 극대화하는 가장 핵심적인 기술입니다. 일반적인 CI 파이프라인의 동작 방식은 다음과 같습니다:

1. PR의 매니페스트(`manifest.json`)를 프로덕션의 매니페스트와 비교합니다.
2. `dbt build --select state:modified+ --state ./prod_artifacts` 명령을 실행합니다.
3. 변경된 노드와 그 하위 종속 항목만 빌드 및 테스트됩니다.

이를 통해 전체를 다 빌드하느라 30분 걸리던 CI 작업이 변경 사항만 빌드하는 30초짜리 작업으로 줄어듭니다. 실제 CI 파이프라인은 프로덕션 실행이 성공했을 때 생성된 매니페스트를 `prod_artifacts/` 디렉터리에 유지해 두고, 이를 모든 PR의 비교 기준으로 사용합니다.

### 파트 4 — dbt Cloud vs 자체 호스팅(Self-hosted)

프로덕션에서 dbt를 실행하는 두 가지 방식의 비교입니다:

| **항목** | **dbt Cloud** | **자체 호스팅 (GitHub Actions, Airflow, Dagster 등)** |
| --- | --- | --- |
| **설정 난이도** | 약 30분의 UI 설정 | 수 시간 분량의 YAML 작성 |
| **비용** | 개발자 시트(Seat)당 과금 | 무료 + 자체 CI 실행 시간 비용 |
| **작업 스케줄링** | 기본 제공 크론(Cron) + UI | 러너/오케스트레이터가 지원하는 방식 사용 |
| **상태 기반 선택** | 기본 지원 (First-class) | 아티팩트 업로드/다운로드 파이프라인을 직접 구현 |
| **PR 대상 dbt CI** | 기본 내장 | 직접 워크플로를 작성해야 함 |
| **문서 호스팅** | 기본 제공 (문서 사이트 자동 게시) | `target/` 내 정적 파일을 직접 호스팅/배포 |
| **종속성(Lock-in)** | 있음 (Cloud 전용 기능 존재) | 없음 |

dbt Cloud는 운영(Ops) 역량이 탄탄하지 않은 팀에게 가장 부담 없는 선택지입니다. 반면 자체 호스팅(일반적으로 GitHub Actions에서 `dbt build`를 직접 호출)은 엔지니어링/인프라 운영에 익숙한 팀이 주로 선택합니다. 둘 다 유효한 접근 방식이며, 선택 기준은 팀이 CI YAML 작성 및 인프라 관리에 얼마만큼의 시간을 쓸 의향이 있는지에 달려 있습니다.

### 7단계 실습 내용

프로덕션에서 실행되는 dbt 코드는 이미 학습했습니다. 7단계는 이를 둘러싼 운영 메커니즘을 다룹니다:

- **`multi_target_profile`**: `profiles.yml`에 `prod:` 타깃을 구체적으로 추가하고 `dbt build --target prod`를 실행해 봅니다. 두 타깃 모두 로컬 DuckDB 파일이지만, YAML 설정 메커니즘은 Snowflake나 BigQuery에서 구성하는 방식과 완전히 동일합니다.
- **`analysis_to_model`**: 3단계에서 작성했던 분석(analysis) 쿼리 중 하나를 실제 테스트가 갖춰진 정식 마트(mart) 모델로 승격시킵니다. 이는 실제 업무에서의 "코드 리뷰" 단계에 해당합니다. 분석 쿼리가 자주 사용되면 정식 모델로 승격되어 설명과 테스트가 추가되고, 프로덕션 DAG 그래프의 일원이 됩니다.

7단계의 나머지 항목(`tooling_landscape`, `course_complete`)은 개념 설명 강의입니다.

### 자주 발생하는 실수들 (Common Pitfalls)

- **모델 내에 개발용 스키마 이름을 하드코딩하는 것**: 모델 쿼리에 `FROM analytics_dev.raw_orders`처럼 직접 적으면 프로덕션에서 무조건 실패합니다. **해결책**: 소스({% raw %}`{{ source('jaffle_shop', 'raw_orders') }}`{% endraw %})를 사용하고, 소스 YAML 설정을 통해 타깃별 데이터베이스/스키마를 동적으로 제어해야 합니다.
- **모든 타깃이 동일한 코드를 공유한다는 점을 잊는 것**: `-target dev`로만 테스트하면 YAML 오타 같은 오류는 `-target prod`를 실행할 때까지 드러나지 않습니다. CI는 비록 스키마는 다르더라도 프로덕션 환경의 어댑터 및 조건과 일치하는 타깃을 대상으로 실행해야 합니다.
- **dbt Cloud만을 유일한 프로덕션 배포 경로로 여기는 것**: dbt Cloud는 훌륭한 선택지이지만, 대부분의 팀에게는 일반적인 GitHub Actions에 `dbt build --target prod`를 얹는 것만으로도 충분합니다. 셸(터미널)에서 dbt를 호출할 수만 있다면 무엇이든 프로덕션 배포 수단이 될 수 있습니다.

### **Multi-target profiles —** **`dev`** **vs** **`prod`** **in one config file**

`profiles.yml`은 dbt가 실행될 대상을 지정하는 설정 파일입니다. 지금까지는 로컬 DuckDB 파일을 가리키는 `dev` 타깃 하나만 정의되어 있었습니다. 프로덕션 환경에서는 동일한 프로젝트 파일 안에 여러 타깃을 선언하고, `--target` 플래그를 사용해 실행 대상을 전환합니다.

### dbt에서 "타깃(Target)"이 의미하는 것

타깃은 **이름이 지정된 출력 연결 설정**입니다. 각 타깃은 `outputs:` 하위에 위치하는 YAML 블록이며, 데이터 웨어하우스에 연결하는 데 필요한 모든 정보를 담고 있습니다.

```yaml
dbt_project:
  target: dev          # ← --target을 지정하지 않았을 때 사용할 기본 타깃
  outputs:
    dev:
      type: duckdb
      path: ../database/dev.duckdb
      threads: 4
    prod:
      type: duckdb
      path: ../database/prod.duckdb
      threads: 4
```

맨 위의 `target: dev` 키는 기본값을 지정합니다. 명령어 실행 시 이를 재정의할 수 있습니다.

```bash
dbt build                  # 기본값인 dev 타깃 사용
dbt build --target prod    # prod 타깃 사용
```

두 명령어는 서로 다른 웨어하우스(파일)를 생성합니다. **SQL 코드는 같지만, 결과물이 저장되는 목적지가 다릅니다.**

### 실제 클라우드 웨어하우스에서 타깃 간에 달라지는 항목

DuckDB 환경에서는 파일 경로(`path`) 정도만 달라지지만, Snowflake, BigQuery, Redshift 같은 실제 클라우드 웨어하우스에서는 다음 항목들이 실질적으로 구분됩니다.

| **설정 필드** | **제어하는 대상** |
| --- | --- |
| **database** | 웨어하우스 레벨의 최상위 컨테이너 (예: `ANALYTICS_DEV` vs `ANALYTICS_PROD`) |
| **schema** | 데이터베이스 내부의 스키마. dev는 보통 `dbt_<사용자명>`, prod는 주로 `analytics` |
| **account / host** | 연결할 웨어하우스 인스턴스 주소 (실무에서는 거의 동일) |
| **user / password / keyfile** | 타깃별 인증 정보. dev는 개인 계정, prod는 서비스 계정(Service Account) 사용 |
| **threads** | 병렬 처리 작업 수. dev는 보통 4개, prod는 성능을 위해 16개 이상 지정 |
| **warehouse** (Snowflake 전용) | 사용할 연산용 웨어하우스 크기 (dev는 `WH_DEV_XS`, prod는 `WH_PROD_L`) |

어댑터의 종류와 무관하게 **"이름이 지정된 타깃을 정의하고,** **`--target`****으로 전환한다"는 YAML 메커니즘은 완전히 동일**합니다.

### `-target`이 전체 프로젝트와 상호작용하는 방식

`dbt build --target prod`를 실행하면 다음과 같은 과정이 진행됩니다.

1. dbt가 `profiles.yml`을 읽고 `prod` 블록을 찾아 연결을 맺습니다.
2. 모든 {% raw %}`{{ source(...) }}`{% endraw %} 참조가 여전히 동일한 소스 테이블을 가리키지만, 이제 **prod 데이터베이스/스키마**에 있는 소스를 조회합니다.
3. 모든 모델이 **prod 스키마**에 테이블/뷰로 물리화(Materialize)됩니다.
4. 모든 테스트가 **prod 데이터**를 대상으로 실행됩니다.
5. 모든 스냅샷이 **prod 스냅샷 스키마**(`snapshots/`)에 기록됩니다.

dev와 prod 사이에서 모델의 SQL 코드는 전혀 변경되지 않습니다. **코드가 바뀌는 것이 아니라 연결 대상만 전환되는 것**이며, 이것이 dbt 설정 구조의 핵심입니다.

### `dbt_project.yml`에서의 타깃별 설정 제어

특정 설정(예: 스냅샷을 prod에서만 실행하거나 스키마 접미사를 다르게 적용)을 타깃별로 구분해야 할 때가 있습니다. dbt는 `profiles.yml`의 변수 또는 Jinja 표현식을 통해 이를 지원합니다.

```yaml
outputs:
  dev:
    type: duckdb
    path: ../database/dev.duckdb
    schema: dbt_alice          # 해당 설정이 필요한 웨어하우스에서만 사용
  prod:
    type: duckdb
    path: ../database/prod.duckdb
```

모델 내부에서는 다음과 같이 타깃 정보를 읽어올 수 있습니다.

{% raw %}
```sql
{% if target.name == 'prod' %}
  -- prod 환경에서만 적용할 필터 조건
  where dbt_valid_from < current_date
{% endif %}
```
{% endraw %}

{% raw %}`{{ target.name }}`{% endraw %}, {% raw %}`{{ target.schema }}`{% endraw %}, {% raw %}`{{ target.database }}`{% endraw %} 변수는 Jinja 내에서 언제나 기본 제공됩니다. 단, 타깃에 따라 코드 로직이 분기되면 테스트가 어려워지므로 가급적 제한적으로 사용하는 것이 좋습니다.

### 이번 실습을 통해 확인하는 내용

이번 실습에서는 두 타깃 모두 로컬 DuckDB 파일(단순 파일 경로 차이)이지만, YAML 구성 원리는 Snowflake나 BigQuery에서 작성하는 방식과 일치합니다.

- `outputs:` 하위에 새로운 이름의 타깃 블록 추가
- `-target prod` 옵션으로 실행 대상 전환
- 전체 DAG(의존성 그래프)가 새 목적지에서 빌드되는 과정 확인

DuckDB에서 이 구조를 익히면, Snowflake 환경으로 전환할 때는 `type: duckdb`를 `type: snowflake`로 변경하고 접속 계정 정보를 채워 넣는 것만으로 동일하게 동작합니다.

### 주의해야 할 실수 (Common Pitfalls)

- **`-target prod`****는 전체를 다시 빌드한다는 점 간과**: prod 타깃은 dev 타깃과 상태를 공유하지 않습니다. `-state` 옵션을 병용하지 않는 한, 모든 모델이 prod 웨어하우스에 처음부터 다시 물리화됩니다.
- **모델 쿼리에 개발용 스키마 하드코딩**: `FROM analytics_dev.raw_orders` 같은 SQL은 dev에서는 동작하지만 prod에서는 실패합니다. 원천 데이터는 반드시 {% raw %}`{{ source(...) }}`{% endraw %}로 참조해야 환경에 맞는 스키마가 동적으로 매핑됩니다.
- **타깃 간 인증 정보 공유 및 노출**: 실제 운영용 비밀번호를 Git에 커밋되는 `profiles.yml`에 평문으로 적지 마세요. 반드시 환경 변수를 활용해야 합니다: {% raw %}`password: "{{ env_var('DBT_PROD_PASSWORD') }}"`{% endraw %}

### 실습 진행 단계 (Exercise Walkthrough)

```txt
[1. profiles.yml 수정] ──> [2. 원천 데이터 적재] ──> [3. prod 대상 빌드] ──> [4. 파일 생성 확인]
  prod 블록 추가            ingest_raw.py prod        dbt build --target prod     prod.duckdb 확인
```

#### 1단계: `dbt_project/profiles.yml` 열기

현재 파일 내용은 다음과 같습니다.

```yaml
dbt_project:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ../database/dev.duckdb
      threads: 4
```

#### 2단계: `dev:`의 형제(sibling) 노드로 `prod:` 블록 추가

두 타깃 모두 DuckDB이며, `path:` 경로만 다릅니다. 최종 구성은 다음과 같습니다.

```yaml
dbt_project:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: ../database/dev.duckdb
      threads: 4
    prod:
      type: duckdb
      path: ../database/prod.duckdb
      threads: 4
```

*주의사항:*

- `prod:`의 들여쓰기(Indent)는 `dev:`와 동일해야 합니다 (`outputs:` 하위 항목).
- 맨 위의 `target: dev` 라인은 수정하지 마세요. 기본 타깃을 유지하고, 필요할 때 `-target prod`로 재정의하는 방식입니다.

#### 3단계: prod 웨어하우스에 원천 데이터 수집 실행

`scripts/ingest_raw.py` 스크립트는 타깃명을 인자로 받아 원천 CSV 파일을 `database/<target>.duckdb`로 적재합니다.

```bash
python scripts/ingest_raw.py prod
```

dbt는 인프라 수준에서 웨어하우스에 미리 적재된 원천 데이터만 참조할 수 있습니다. prod 웨어하우스에 원천 테이블이 존재해야 모델 빌드가 가능하므로 이 단계를 반드시 먼저 수행해야 합니다.

#### 4단계: `dbt_project/` 디렉터리 내부에서 prod 타깃 빌드 실행

```bash
cd dbt_project
dbt build --target prod
```

프로젝트의 모든 시드(seed), 모델, 테스트, 스냅샷이 다시 실행되며, 그 결과물은 `dev.duckdb`가 아닌 `database/prod.duckdb`에 생성됩니다. 실행 시간은 일반 빌드와 유사하게 약 30초 정도 소요됩니다.

#### 5단계: 파일 생성 여부 확인

```bash
ls ../database/
# 출력 결과 확인: dev.duckdb  prod.duckdb  README.md
```

![image](/assets/img/posts/dbt-26-deployment-patterns/img-02.png)

#### 6단계: 검증

`v` 키를 눌러 실습 검증을 진행합니다.

### 주요 실패 증상 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| `Credentials in profile "dbt_project", target "prod" invalid: ...` | `prod:` 블록의 들여쓰기 오류입니다. `dbt_project:` 바로 아래가 아니라 `outputs:` 하위에 위치하도록 들여쓰기를 맞추세요. |
| `dbt build --target prod errors with “target not found”` | 타깃 이름에 오타가 있거나 들여쓰기 위치가 잘못되었습니다. `outputs:` 바로 밑에 `prod:`가 오도록 수정하세요. |
| `Catalog Error: Table "raw_customers" does not exist` | 3단계를 건너뛰었습니다. 모델을 빌드하기 전에 `python scripts/ingest_raw.py prod`를 먼저 실행해 원천 테이블을 적재하세요. |
| `path 'database/prod.duckdb' does not exist` | `profiles.yml`만 수정하고 실제 빌드를 돌리지 않은 상태입니다. `dbt_project/` 폴더 안에서 `dbt build --target prod`를 실행하세요. |
| `--target` 없이 실행했는데 prod로 빌드됨 | 최상단의 `target: dev` 라인을 `prod`로 바꾼 경우입니다. 기본값을 유지하려면 다시 `target: dev`로 수정하세요. |
