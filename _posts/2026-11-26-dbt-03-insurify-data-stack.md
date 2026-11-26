---
title: "dbt 입문 (3) — 실무 데이터 스택 사례 (The Insurify Data Stack)"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, data-stack, data-engineering, architecture]
description: "실제 기업의 데이터 스택 구성 사례를 통해 dbt가 전체 파이프라인에서 어떤 위치와 역할을 담당하는지 살펴본다."
---

Stage 0에서는 핵심 개념들(ELT, 모던 데이터 팀, 클라우드 웨어하우스, dbt 및 dbt의 형태)을 다뤘습니다. 이번 캡스톤에서는 실제 프로덕션 환경에서 Insurify가 이 개념들을 어떻게 하나의 스택으로 연결했는지 보여줍니다. 이를 파악해 두면 Stage 1에서 dbt 프로젝트 구조를 잡을 때 전체 파이프라인 중 어떤 슬롯을 채우고 있는지 명확히 이해할 수 있습니다.

### 한 장으로 보는 전체 아키텍처 다이어그램 구조

![image](/assets/img/posts/dbt-03-insurify-data-stack/img-01.png)

```txt
[SOURCES (원천)]
 ├─ Marketing APIs (Google Ads GAQL, Meta, MS)
 ├─ Operational APIs (리드, 견적, 보험증권)
 ├─ Partner Files (S3 직접 전송)
 ├─ Partner Email (첨부파일)
 └─ RDS Tables (Postgres / MySQL)
          │
[INGESTION (수집)]
 ├─ Custom Python (DE 팀 개발 - API 추출)
 ├─ Email Processor (이메일 파싱 → S3 저장)
 ├─ Airbyte 커넥터
 └─ Redshift 직접 복제 (Zero-ETL / DMS)
          │
[LAKE (데이터 레이크)]
 └─ S3: 원시 데이터 아카이브 (일 단위 파티셔닝)
          │
[LOAD (적재)]
 ├─ Airbyte (S3 → Redshift)
 └─ COPY 명령 (대용량 파일 일괄 적재)
          │
[WAREHOUSE + TRANSFORM (웨어하우스 및 변환)]
 └─ Redshift + dbt (단일 블록으로 동작)
     ├─ Redshift: 원시 스키마(Raw) + 정제된 마트(Marts)
     ├─ dbt 모델: stg → int → marts (Redshift 내부 SQL 실행)
     └─ dbt CI/CD: PR 검증 및 자동 배포
          │
[CONSUMERS (최종 데이터 소비자)]
 ├─ RTB ML 모델 (실시간 입찰 머신러닝)
 ├─ Mode (BI 대시보드)
 └─ Hex (인터랙티브 노트북 및 애드혹 분석)

[전체 오케스트레이션(조율)]
 └─ MWAA 환경의 Apache Airflow (수집 · dbt 실행 · 데이터 품질 검증 전체 스케줄링)
```

- **실선 화살표:** 기본 파이프라인 흐름
- **점선 화살표:** S3 또는 Airbyte를 거치지 않고 Redshift로 직행하는 다이렉트 경로

### 1. 원천(Sources) — 어떤 데이터가 흘러들어오는가

- **운영 API (Operational APIs):**

  비즈니스의 트랜잭션 영역입니다. 웹사이트 유입 리드, 견적 요청, 체결된 보험증권, 설계사 활동, 보상 청구 이벤트 등이 포함됩니다. 자체 내부 서비스뿐 아니라 파트너사(보험사, 가격 비교 사이트)에서 제공하는 데이터도 있습니다. 데이터 스키마와 인증 방식이 제각각이고 표준 커넥터가 없는 경우가 많아 Custom Python(맞춤형 파이썬 스크립트)이 진가를 발휘하는 영역입니다.

- **마케팅 API (Marketing APIs):**

  각 플랫폼의 리포팅 API에서 광고비 지출 데이터를 직접 추출합니다.

  - **Google Ads:** GAQL(Google Ads Query Language)을 통해 수집
  - **Facebook (Meta):** Graph API를 통해 수집
  - **Microsoft Advertising:** MS Advertising API를 통해 수집

    이 커넥터들은 이미 널리 검증되어 있어 Airbyte 기본 기능으로 처리가 가능하며, S3를 건너뛰고 Redshift로 직행(Direct Path)합니다.

- **RDS 테이블 (RDS tables):**

  운영 환경의 부하를 주지 않고 분석하고자 하는 Amazon RDS 상의 관리형 Postgres/MySQL 인스턴스 데이터입니다. 애플리케이션 DB, 내부 도구 데이터, 트랜잭션 상태 등이 포함됩니다. RDS는 연합 쿼리(Federated Queries), AWS DMS, 또는 Redshift Zero-ETL 통합 기능을 통해 Redshift로 바로 복제되므로, S3나 Airbyte를 전혀 거치지 않는 **가장 빠른 직행 경로**를 이용합니다.

- **파트너 전달 파일 (Partner deliveries):**

  API가 아닌 파일 단위 전달 방식이며, 두 가지 형태로 나뉩니다.

  - **S3 직접 업로드:** 파트너사에게 S3 쓰기 권한(SFTP-to-S3, 계정 간 IAM 역할, Pre-signed URL 등)을 부여하여, 정해진 주기마다 특정 경로에 파일이 생성되도록 합니다.
  - **이메일 첨부파일:** 파트너가 공용 이메일 계정으로 파일을 발송하면, 경량 이메일 처리기(Email Processor)가 수신함을 모니터링하여 첨부파일을 추출·검증한 후 S3에 업로드합니다.

    어떤 방식이든 파일이 S3에 저장되면 레이크 내부의 다른 데이터와 동일한 다운스트림 경로를 거칩니다.

### 2. 수집(Ingestion) — Redshift로 도달하는 6가지 경로

데이터 원천의 특성에 따라 다음 6가지 패턴 중 하나를 선택합니다.

1. **API → Custom Python (DE 팀) → S3 → Airbyte → Redshift**

   비표준 원천 데이터를 다루는 기본 패턴입니다. 커스텀 파이썬 코드가 인증, 페이징, 재시도, 적재 전 사전 처리를 담당하고, 추출된 원시 데이터를 S3에 적재(아카이브 확보 목적)한 뒤 Airbyte가 스케줄에 맞춰 Redshift로 로드합니다.

> 에어바이트(Airbyte)는 다양한 데이터 소스에서 데이터를 가져와 데이터 웨어하우스나 데이터 레이크로 옮겨주는 **오픈소스 기반의 데이터 수집(EL, Extract & Load) 도구**입니다.
>
>
> 과거에는 API나 데이터베이스에서 데이터를 가져오기 위해 엔지니어가 직접 Python 스크립트를 작성했습니다. 하지만 소스 API 스펙이 바뀌거나 페이지네이션, 재시도, 인증 방식이 달라질 때마다 코드를 유지보수하는 데 막대한 리소스가 소모되었습니다.
>
> Airbyte는 이러한 파이프라인 코드를 직접 짤 필요 없이, 수백 개의 사전 빌드된 커넥터(Connector)를 통해 클릭 몇 번이나 간단한 설정만으로 데이터 이동을 자동화합니다.

1. **API → Airbyte → Redshift (직통)**

   기성 Airbyte 커넥터가 존재하고 별도의 S3 아카이브가 필요 없을 때 레이크를 거치지 않는 직행 방식입니다. 대부분의 마케팅 소스(Google Ads, Meta, MS)가 이 방식을 따릅니다.

2. **RDS → Redshift (직통, Airbyte 생략)**

   RDS 상의 Postgres/MySQL 트랜잭션 데이터를 연합 쿼리, AWS DMS, 또는 Zero-ETL을 통해 Redshift로 직접 복제합니다. S3 저장, 커넥터, 파이썬 스크립트 없이 데이터베이스 내용이 웨어하우스 테이블에 그대로 동기화됩니다.

3. **S3 → Redshift via COPY**

   Airbyte를 쓰기에 다소 무거운 대용량 파일 작업(과거 데이터 백필, 대규모 덤프 파일, 또는 포맷이 이미 Redshift 테이블과 1:1로 일치하는 경우)에 사용됩니다. Redshift의 `COPY` 명령어를 사용해 S3에서 병렬로 단번에 읽어옵니다.

4. **Partner → S3 직접 저장**

   파트너사가 S3에 직접 업로드한 파일은 1번 또는 4번 경로를 통해 Redshift로 옮겨집니다.

5. **Partner → Email → Email Processor → S3**

   공용 수신함의 첨부파일을 프로세서가 S3로 떨구면, 이후 1번 또는 4번 경로를 통해 처리됩니다.

위 작업들은 기본적으로 일 단위 증분 스케줄(Daily incremental schedule)로 동작합니다. 스트리밍 처리가 아닌, "전날 생성된 데이터 슬라이스"를 하루에 한 번 처리하는 배치 구조입니다.

### 3. 스토리지(Storage) — 데이터 레이크로서의 S3

S3는 영구 보관용 아카이브 역할을 합니다. API에서 수집했거나 파트너로부터 받은 모든 데이터의 사본이 일자별로 파티셔닝되어 안전하게 보관됩니다. 다운스트림의 데이터 변환이 잘못되더라도 원천 시스템에서 다시 추출할 필요 없이 **S3에서 데이터를 즉시 재구축**할 수 있습니다. 또한 파트너 파일과 이메일 추출 파일의 파이프라인 시작점이기도 합니다.

### 4. 웨어하우스 + 변환 — 단일 블록으로 결합된 Redshift와 dbt

아키텍처 다이어그램에서 Redshift와 dbt를 하나의 블록으로 묶어둔 데에는 명확한 이유가 있습니다. **dbt는 다른 곳에서 실행되지 않기 때문입니다.**

별도의 변환 엔진, Spark 클러스터, pandas 배치가 없습니다. dbt 실행 시 생성되는 모든 SQL은 Redshift 내부에서 직접 수행됩니다. 즉, 원시 데이터를 적재했던 연산 자원이 정제된 마트를 만드는 작업까지 동일하게 수행합니다.

- **Redshift의 두 가지 레이어:** 수집 도구가 기록하는 원시 스키마(Raw schemas)와 dbt가 가공하여 분석가가 실제로 조회하는 정제된 마트(Curated marts)로 구성됩니다.
- **dbt 모델 구조:** `staging(stg) → intermediate(int) → marts`의 표준 단계를 거치며 원시 데이터를 읽어 마트로 가공합니다.

> ```sql
> [Raw / Source]      ← E/L 도구(Airbyte 등)가 적재한 진짜 날것의 원시 데이터
> ↓
> [Staging (stg)]     ← 1:1 경량 정제 (컬럼명 통일, 타입 캐스팅, 기본 필터)
> ↓
> [Intermediate (int)]← 복잡한 비즈니스 로직, 조인, 중간 집계 (선택/내부용)
> ↓
> [Marts]             ← 분석가/BI가 최종 쿼리하는 완성형 모델 (Fact & Dim)
> ```

- **dbt CI/CD:** 모든 코드 변경 사항을 검증합니다. PR(Pull Request)이 생성되면 Slim CI를 통해 컴파일, 실행, 테스트를 검증하고, `main` 브랜치에 병합되면 프로덕션 배포가 트리거됩니다. 동일한 `dbt build` 명령어를 기반으로 동작하므로 배포 스크립트와 개발 환경이 어긋날 염려가 없습니다.

> **ELT 관점 요약:**
>
> - E(추출)와 L(적재)은 Redshift의 원시 스키마(Raw schemas)에 도달하면서 완료됩니다.
> - T(변환)는 동일한 웨어하우스 내부에서 실행되는 **dbt**가 전담합니다.

### 5. 오케스트레이션(Orchestration) — MWAA 기반의 Apache Airflow

다이어그램 하단의 긴 보라색 화살표는 MWAA(AWS Managed Workflows for Apache Airflow)를 뜻합니다. 데이터 수집 작업, 마트를 생성하는 dbt 빌드, 최신성 검사(Freshness checks), 데이터 품질 알림, 운영용 배치 작업 등 전체 파이프라인의 시계(Scheduler) 역할을 합니다. dbt가 Airflow 내에서 가장 큰 비중을 차지하지만, 시스템 전체의 엔드투엔드(End-to-End) 흐름을 조율하기 때문에 별도의 컬럼이 아닌 **전체를 관통하는 연속된 화살표**로 표현됩니다.

### 6. 최종 소비자(Consumers) — 마트 데이터를 읽는 주체

정제된 Redshift 마트(Marts)를 소비하는 대표적인 두 그룹입니다.

- **RTB ML 모델 (실시간 입찰 모델):**

  Redshift에서 추출된 마케팅 비용, 전환율, 체결된 보험증권 데이터를 바탕으로 실시간 광고 노출 입찰가를 결정하는 머신러닝 모델입니다. 마트 데이터의 정합성과 최신성이 매우 중요하기 때문에, ML 팀은 dbt 프로젝트 결과물을 가장 까다롭게 소비하는 내부 고객입니다.

- **Mode 및 Hex (BI 분석 도구):**
  - **Mode:** 재무, 마케팅, 프로덕트 팀을 위한 대시보드와 정기 보고서를 호스팅합니다.
  - **Hex:** 애드혹 분석 및 데이터 프로토타이핑을 위한 노트북 스타일의 분석 환경입니다.

    두 도구 모두 Redshift에 직접 쿼리를 날리며, dbt가 생성해 둔 마트 테이블에 전적으로 의존합니다.

### 한 문장 요약: dbt의 위치

> **dbt는 이 ELT 파이프라인의 'T(변환)'입니다.**
>
> Custom Python, Airbyte, COPY, 파트너 전송 파일을 통해 Redshift로 들어온 원시 데이터를 가공하며, MWAA 기반 Airflow로 스케줄링되고, dbt 자체 CI/CD로 배포 품질을 검증받으며, 최종적으로 RTB ML 모델과 Mode, Hex에 정제된 데이터를 제공합니다.
