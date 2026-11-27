---
title: "DataHub 실습 (1) — 로컬 구축과 메타데이터 수집 파이프라인 연동"
categories: [Data Engineering, 개념 정리]
subcategory: 데이터 거버넌스
subcategory_tag: governance
tags: [datahub, data-catalog, data-governance, metadata, data-engineering]
description: "오픈소스 데이터 카탈로그 DataHub를 로컬에 구축하고 메타데이터 수집(Ingestion)을 연동하는 실습 과정을 정리한다."
---

## 1. 실습 목표

이번 실습의 목표는 다음과 같습니다.

1. DataHub를 로컬 환경에 설치하고 실행한다.
2. `showcase-ecommerce` 데모 메타데이터를 적재한다.
3. DataHub UI에서 Dataset, Dashboard, Chart, User, Tag 같은 핵심 엔터티를 확인한다.
4. DataHub를 메타데이터 지식 그래프 관점에서 이해한다.
5. Lineage 화면을 읽는 기본 방법을 익힌다.

> **안내:** 이번 실습은 설치와 기본 탐색에 집중합니다. 다음 실습에서는 lineage를 더 깊게 다룹니다.

## 2. 이번 실습은

앞선 Neo4j 실습에서는 그래프를 직접 만들고 관계를 탐색했습니다. 이번 실습에서는 그래프를 직접 설계하는 대신, DataHub가 관리하는 메타데이터 그래프를 읽고 해석하는 방법을 배웁니다.

즉, 지금부터 다루는 그래프의 대상은 영화나 고객 같은 비즈니스 엔터티가 아니라 아래와 같은 **메타데이터 엔터티**입니다.

- Dataset
- Dashboard
- Chart
- Data Job / Pipeline
- User / Owner
- Tag
- Lineage

> **핵심 포인트:** DataHub를 단순한 “데이터 저장소”가 아니라 **“메타데이터 지식 그래프”**로 이해하는 것입니다.

## 3. 왜 `showcase-ecommerce`를 쓰는가

이번 실습에서는 `showcase-ecommerce` 데모 데이터를 사용합니다. 이 샘플이 적절한 이유는 다음과 같습니다.

- 주문, 상품, 고객, 리포트 같은 비즈니스 맥락이 직관적입니다.
- Dataset, Dashboard, User, Tag, Lineage를 설명하기 좋습니다.
- `raw` → `transformed` → `report` 같은 데이터 플랫폼 흐름을 자연스럽게 보여줄 수 있습니다.
- DataHub UI에서 검색, 상세 화면, lineage 화면을 연습하기에 충분한 샘플이 제공됩니다.

> **주의:** 이번 실습의 목적은 전자상거래 도메인을 배우는 것이 아니라, **메타데이터 그래프와 lineage를 읽는 법**을 배우는 것입니다.

## 4. 사전 준비

실습 전에 아래 환경을 준비합니다.

1. Docker Desktop 또는 Docker Engine
2. Python 3 (3.10 이상 버전)
3. `pip`
4. 터미널 실행 환경

### 🛠️ 권장 환경 안내

- Docker Desktop 메모리 8GB 이상 할당
- 로컬 포트 8080, 9002 사용 가능
- 가능하면 Python 3.11 기준의 가상환경(venv)에서 진행

Bash

```txt
# 1. Python 3.11 버전으로 가상환경(datahub) 생성
uv venv datahub --python 3.11

# 2. 가상환경 활성화
source datahub/bin/activate
```

## 5. DataHub 설치

### 5.1 DataHub CLI 설치

먼저 Python 패키지를 최신 상태로 맞추고 DataHub CLI를 설치합니다.

Bash

```txt
# 1. pip/wheel/setuptools 업데이트 (필요 없음!)
# uv는 자체 엔진을 사용하므로 pip 계열 툴을 미리 업데이트할 필요가 없습니다. 이 단계는 건너뜁니다.

# 2. 바로 DataHub CLI 설치
uv pip install "acryl-datahub==1.5.0.10"
```

### 5.2 로컬 Quickstart 실행

아래 명령으로 DataHub를 로컬 Docker 환경에 올립니다.

Bash

```txt
datahub docker quickstart
```

# 🚨 트러블슈팅: DataHub Quickstart 실행 시 3306 포트 충돌 해결

## 1. 문제 상황

`datahub docker quickstart` 명령어를 수행하여 로컬 도커 환경에 DataHub를 구동하던 중, 아래와 같이 MySQL 컨테이너가 생성되지 못하고 반복적인 포트 충돌 에러가 발생함.

Plaintext

```txt
Error response from daemon: ports are not available: exposing port TCP 0.0.0.0:3306 -> 127.0.0.1:0: listen tcp 0.0.0.0:3306: bind: address already in use
```

## 2. 원인 분석

- DataHub 내부 구성 요소 중 메타데이터를 저장하는 **MySQL 컨테이너가 로컬의** **`3306`** **포트**를 사용해야 함.
- 하지만 이미 Mac 로컬 환경에 Homebrew 등으로 설치된 별도의 `mysqld` 프로세스가 백그라운드에서 구동 중이라 포트 선점(bind)에 실패함.

## 3. 해결 과정

### ① 3306 포트를 점유 중인 프로세스 ID(PID) 확인

터미널에서 현재 `3306` 포트를 쓰고 있는 주체를 조회합니다.

Bash

```txt
lsof -i :3306
```

- **출력 결과:**Plaintext
  ```txt
  COMMAND  PID    USER      FD   TYPE             DEVICE SIZE/OFF NODE NAME
  mysqld   1094   galdoong  21u  IPv6 0xe01c5c6165674cd6      0t0  TCP *:mysql (LISTEN)
  ```

  👉 Homebrew 등으로 설치된 로컬의 `mysqld`가 `1094`번 PID로 포트를 점유하고 있음을 확인.

### ② 점유 중인 로컬 MySQL 서비스 종료

Homebrew 명령어를 이용해 백그라운드에서 실행 중인 로컬 MySQL 서비스를 안전하게 정지시킵니다.

Bash

```txt
brew services stop mysql
```

- **출력 결과:**Plaintext
  ```txt
  Stopping `mysql`... (might take a while)
  ==> Successfully stopped `mysql` (label: homebrew.mxcl.mysql)
  ```

### ③ 포트 상태 재확인 및 도커 정상 구동 확인

다시 포트 상태를 조회하여 도커 컨테이너가 포트를 정상적으로 할당받았는지 확인합니다.

Bash

```txt
lsof -i :3306
```

- **출력 결과:**Plaintext
  ```txt
  COMMAND     PID     USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
  com.docke 37122 galdoong  128u  IPv6 0xde540889c38b50eb      0t0  TCP *:mysql (LISTEN)
  ```

  👉 로컬 MySQL이 꺼지자마자, DataHub의 도커 프로세스(`com.docker`)가 `3306` 포트를 정상적으로 확보하여 작동하기 시작함.

## 4. 최종 결과 및 결론

- **결과:** DataHub를 위한 MySQL 도커 컨테이너가 정상적으로 정상 궤도에 진입함.
- **교훈:** 로컬에서 도커 기반의 인프라(DataHub, Airflow 등)를 퀵스타트로 띄울 때는 기존 로컬 PC에 설치된 DB(MySQL, PostgreSQL) 서비스와 포트가 충돌하지 않는지 반드시 사전 확인이 필요함.

![image](/assets/img/posts/de-datahub-practice-1/img-01.png)

- **사용 중지 시 명령어:**Bash
  ```txt
  datahub docker quickstart --stop
  ```
- **웹 UI 접속 주소 (정상 실행 후):**Plaintext
  ```txt
  http://localhost:9002
  ```

![image](/assets/img/posts/de-datahub-practice-1/img-02.png)

- **기본 로그인 정보:**Plaintext
  ```txt
  username: datahub
  password: datahub
  ```

### 5.3 Quickstart 상태 확인

컨테이너가 제대로 올라왔는지 확인하려면 아래 명령을 실행합니다.

Bash

```txt
docker ps
```

일반적으로 아래 계열 컨테이너가 실행 중이어야 합니다.

- DataHub Frontend
- GMS
- Kafka
- opensearch
- MySQL

![image](/assets/img/posts/de-datahub-practice-1/img-03.png)

> 🔍 **포트 충돌 확인 가이드:**
>
> 포트 충돌이 의심되면 Quickstart에서 사용하는 주요 포트도 함께 확인합니다.
>
> - `9002`: DataHub Web Application
> - `8080`: DataHub GMS
> - `9092`: Kafka broker
> - `8081`: Schema Registry
> - `9200`: opensearch
> - `3306`: MySQL
> - `2181`: ZooKeeper

## 6. `showcase-ecommerce` 데모 데이터 적재

터미널에서 아래 명령어를 순서대로 실행합니다.

Bash

```txt
# datahub initialize
datahub init --username datahub --password datahub

# demodata load
datahub datapack load showcase-ecommerce
```

> ✔️ 적재가 끝나면 브라우저를 새로고침한 뒤 DataHub UI에서 검색이 되는지 확인합니다.

![image](/assets/img/posts/de-datahub-practice-1/img-04.png)

## 7. 이번 실습에서 따라갈 대표 엔터티

`showcase-ecommerce`에는 다양한 자산이 들어 있습니다. 이번 실습에서는 모든 자산을 다 보지 않고, 아래와 같은 대표 엔터티를 중심으로 따라갑니다.

### 7.1 Dataset 계열

먼저 아래 키워드와 관련된 Dataset을 찾습니다.

- `orders`
- `customers`
- `products`

> 💡 이 세 키워드는 전자상거래 도메인에서 가장 이해하기 쉬운 기본 데이터셋 축입니다. 실습에서는 이 중 하나를 선택해 상세 화면과 lineage를 읽습니다.

### 7.2 시각화 자산 계열

Dashboard와 Chart는 검색 키워드보다 플랫폼/엔터티 타입 필터로 찾는 것이 더 안정적입니다. 이번 실습에서는 아래 플랫폼에 속한 시각화 자산을 대상으로 합니다.

- Power BI
- Tableau

> 📌 **주의:** `revenue` 같은 키워드가 Dashboard나 Chart 제목보다 Column 이름이나 Measure 이름에 먼저 매칭될 수 있습니다. 따라서 시각화 자산 실습은 “검색어 하나”보다 **“엔터티 타입 필터”** 중심으로 진행합니다.

## 8. 실습 1: 검색으로 Dataset 찾기

먼저 검색창에서 아래 키워드를 순서대로 검색합니다.

Plaintext

```txt
orders
customers
products
```

검색 결과를 볼 때는 아래를 함께 확인합니다.

### 8.1 검색 결과가 단순 문자열이 아니라 엔터티 단위로 나온다

DataHub의 검색 결과는 파일명이나 테이블명 문자열만 보여주는 것이 아니라, 메타데이터 자산 자체를 보여줍니다. 즉 검색 결과 하나하나를 메타데이터 그래프의 **노드**라고 생각하면 이해하기 쉽습니다.

### 8.2 같은 키워드라도 여러 엔터티 타입이 나올 수 있다

예를 들어 `orders`를 검색했을 때 아래와 같은 자산이 함께 나올 수 있습니다.

- Dataset
- Dashboard
- Chart
- Data Job
- 기타 메타데이터 자산

즉, 같은 키워드라도 “어느 자산에 붙어 있느냐”에 따라 다른 엔터티 타입으로 나타날 수 있습니다.

### 8.3 이 단계에서 해야 하는 일

1. `orders`, `customers`, `products` 각각 검색
2. 검색 결과에서 Dataset 타입 자산을 1개 이상 선택
3. 엔터티 이름, 타입, 플랫폼, owner 유무를 눈으로 확인

> **강의 포인트:**
>
> - DataHub는 데이터를 검색하는 도구가 아니라 **데이터 자산을 검색하는 도구**
> - 검색 결과 하나하나가 메타데이터 그래프의 노드
> - 검색은 단순 목록 조회가 아니라 **그래프 진입점**

![image](/assets/img/posts/de-datahub-practice-1/img-05.png)

## 9. 실습 2: Dataset 상세 화면 읽기

검색 결과에서 Dataset 하나를 클릭해 상세 화면으로 들어갑니다. 가능하면 `orders`, `customers`, `products` 중 하나로 찾은 Dataset을 선택합니다.

### 9.1 먼저 상단 메타데이터를 확인

상세 화면에서 아래 항목을 순서대로 확인합니다.

1. Dataset 이름
2. 플랫폼 또는 소스 시스템
3. 설명 또는 문서화 정보
4. owner 정보
5. 태그 또는 분류 정보

![image](/assets/img/posts/de-datahub-practice-1/img-06.png)

### 9.2 스키마 정보 확인

이제 Schema 또는 Columns 영역으로 이동합니다. 여기서는 아래를 확인합니다.

1. 컬럼 이름이 어떤 식으로 정리되어 있는가
2. 컬럼 타입 정보가 보이는가
3. 설명이 달린 컬럼이 있는가
4. 키(Key)처럼 보이는 컬럼이 있는가

> **이 단계의 핵심 해석:**
>
> 수강생이 Dataset을 단순 테이블로만 보면 안 됩니다. DataHub에서 Dataset은 아래 요소가 결합된 **메타데이터 노드**입니다.
>
> `이름` + `설명` + `owner` + `스키마` + `태그/분류` + `lineage` + `관련 자산 링크`
>
> 즉, Dataset 하나를 클릭하는 것은 작은 메타데이터 그래프의 중심 노드를 열어보는 것과 같습니다.

## 10. 실습 3: Dashboard와 Chart 보기

이번에는 Dataset 검색과 달리, Dashboard와 Chart는 엔터티 타입 필터를 사용해 찾습니다.

### 10.1 찾는 방법

1. 검색 결과 화면에서 상단 필터 또는 왼쪽 Navigate 영역을 사용합니다.
2. Platform에서 `Power BI` 또는 `Tableau`를 선택합니다.
3. Type에서 `Dashboard` 또는 `Chart`를 선택합니다.
4. 표시되는 자산 중 하나를 클릭합니다.

### 10.2 왜 검색어보다 필터를 쓰는가

예를 들어 `revenue`를 검색하면 Dashboard나 Chart보다 Column이나 Measure가 더 먼저 검색될 수 있습니다. 실제 실습 환경에서는 `Revenue by Country`, `Revenue by Category`, `TOTAL_REVENUE` 같은 항목이 Column으로 먼저 보일 수 있습니다.

즉, 시각화 자산을 찾을 때는 검색 키워드 하나에 의존하지 말고, **엔터티 타입과 플랫폼으로 좁히는 편이 더 안정적**입니다.

### 10.3 Dashboard / Chart에서 확인할 것

1. 자산 이름과 설명
2. owner 정보
3. 어떤 Dataset과 연결되어 있는지
4. lineage 화면에서 upstream이 어떻게 나타나는지

> 🎯 **이 단계의 의미:**
>
> 이 단계가 중요한 이유는, 수강생이 “데이터를 만드는 쪽”뿐 아니라 “데이터를 소비하는 쪽”에서도 메타데이터 그래프를 읽을 수 있어야 하기 때문입니다. DataHub의 그래프 노드는 Dataset만이 아니라 Dashboard, Chart, User, Data Job, Pipeline을 모두 포함합니다.

![image](/assets/img/posts/de-datahub-practice-1/img-07.png)

## 11. 실습 4: Lineage 화면 보기

이제 Dataset 또는 Dashboard 상세 화면에서 `Lineage` 탭으로 이동합니다. 이 단계는 DataHub 실습의 핵심입니다. Lineage를 단순 화살표 그림으로 보면 안 되고, 데이터 자산 간 흐름과 영향도를 설명하는 그래프로 읽어야 합니다.

![image](/assets/img/posts/de-datahub-practice-1/img-08.png)

### 11.1 중심 노드

지금 보고 있는 엔터티가 lineage 화면의 중심입니다.

- Dataset에서 lineage를 열면 **Dataset이 중심**
- Dashboard에서 lineage를 열면 **Dashboard이 중심**

> 이 기준이 먼저 잡혀야 upstream/downstream을 헷갈리지 않습니다.

### 11.2 Upstream

Upstream은 현재 자산을 만들거나 구성하는 데 영향을 준 입력입니다.

- **예시:** 원천 Dataset, 중간 가공 Dataset, Data Job, Pipeline
- **강의 포인트:**
  - upstream은 “이 자산이 어디서 왔는가”를 설명한다.
  - 데이터 품질 이슈나 장애 원인을 찾을 때 upstream이 중요하다.

### 11.3 Downstream

Downstream은 현재 자산을 사용하는 출력입니다.

- **예시:** 후속 Dataset, Dashboard, Chart
- **강의 포인트:**
  - downstream은 “이 자산이 어디에 영향을 주는가”를 설명한다.
  - 이것이 영향도 분석(Impact Analysis)의 출발점이다.

![image](/assets/img/posts/de-datahub-practice-1/img-09.png)

### 11.4 엔터티 타입까지 함께 읽기

lineage 화면에서는 Dataset만 보이지 않을 수 있습니다. 상황에 따라 Dataset, Dashboard, Chart, Data Job, Pipeline이 함께 등장합니다.

즉, lineage는 단순 테이블 간 연결이 아니라, **데이터 생산, 가공, 소비 전 과정을 하나의 메타데이터 그래프로 표현한 것**입니다.

## 12. lineage 화면을 해석하는 순서

lineage 화면은 아래 순서로 읽는 것이 가장 쉽습니다.

1. 현재 보고 있는 자산이 **중심 노드**임을 인지한다.
2. 입력 방향을 **upstream**으로 읽는다.
3. 출력 방향을 **downstream**으로 읽는다.
4. Dashboard와 Chart는 **소비 지점**으로 본다.
5. Data Job이나 Pipeline은 **가공 단계**로 본다.
6. **owner와 설명**을 함께 연결해서 운영 맥락까지 읽는다.

> **핵심:** 선(Line)을 보는 것이 아니라, 데이터 자산의 흐름과 영향도를 **그래프 관점으로 해석**하는 것입니다.

## 13. 이번 실습에서 꼭 이해해야 할 것

이번 실습에서 수강생이 꼭 가져가야 하는 메시지는 아래 세 가지입니다.

- **첫째:** DataHub는 데이터를 저장하는 시스템이 아니라, **데이터 자산의 메타데이터와 관계를 저장하는 시스템**이다.
- **둘째:** Lineage는 단순 화살표 그림이 아니라, **데이터 흐름과 영향도를 설명하는 메타데이터 그래프**이다.
- **셋째:** 검색, 상세 화면, lineage 화면은 따로 노는 기능이 아니라, **하나의 메타데이터 지식 그래프를 보는 서로 다른 관점**이다.
