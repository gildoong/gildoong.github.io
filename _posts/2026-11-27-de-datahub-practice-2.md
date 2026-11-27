---
title: "DataHub 실습 (2) — 리니지 추적, 태그·도메인 거버넌스 적용"
categories: [Data Engineering, 개념 정리]
subcategory: 데이터 거버넌스
subcategory_tag: governance
tags: [datahub, data-catalog, data-governance, metadata, data-engineering]
description: "DataHub UI와 레시피를 활용해 데이터 계보(Lineage), 태그, 도메인 오너십을 관리하는 실습 과정을 정리한다."
---

## 1. 실습 목표

이번 실습의 목표는 다음과 같습니다.

1. `showcase-ecommerce` 데이터를 기준으로 메타데이터 그래프를 더 깊게 읽는다.
2. Dataset, Dashboard, Chart, Data Job, Owner, Tag, Domain, Glossary Term이 어떤 역할을 하는지 구분한다.
3. Lineage를 단순 시각화가 아니라 영향도 분석 도구로 해석한다.
4. 메타데이터를 보강하는 관점에서 Ownership, Tags, Domains, Glossary Terms를 이해한다.
5. DataHub를 카탈로그를 넘어 운영, 거버넌스, 품질 확장 관점으로 바라본다.

이번 실습은 설치보다 활용과 해석에 집중합니다. 실습 1에서 DataHub 설치, `showcase-ecommerce` 적재, Dataset/Dashboard/Lineage의 기본 구조를 이미 확인했다고 가정합니다.

## 2. 이번 실습의 위치

실습 1에서 한 일은 다음과 같습니다.

- DataHub 설치 및 실행
- `showcase-ecommerce` 샘플 메타데이터 적재
- 검색으로 Dataset 찾기
- Dataset 상세 화면 읽기
- Dashboard / Chart 찾기
- Lineage 화면의 기본 구조 이해

이번 실습 2에서는 한 단계 더 나아갑니다.

- 메타데이터 그래프를 “읽는 수준”에서 “해석하는 수준”으로 확장
- 같은 자산을 여러 관점에서 다시 읽기
- Ownership, Tag, Domain, Glossary Term을 통해 의미 계층 이해
- Lineage를 impact analysis, 운영 커뮤니케이션, 거버넌스 관점으로 해석
- DataHub를 실무 운영 플랫폼으로 확장해서 보는 시각 확보

핵심은 DataHub를 화면 모음으로 보지 않고, 하나의 메타데이터 지식 그래프 운영 플랫폼으로 이해하는 것입니다.

## 3. 이번 실습에서 계속 사용할 기준 자산

실습 1과 같은 데이터를 계속 사용합니다. 이번 실습에서도 아래 자산군을 기준으로 진행합니다.

### 3.1 Dataset 계열

다음 키워드로 찾은 Dataset 중 하나씩을 기준 자산으로 사용합니다.

- `orders`
- `customers`
- `products`

가능하면 실습 중에는 아래처럼 역할을 나눠 두고 진행하는 것이 좋습니다.

- 기준 Dataset A: `orders` 계열
- 기준 Dataset B: `customers` 또는 `products` 계열

### 3.2 시각화 자산 계열

Dashboard와 Chart는 검색 키워드보다 아래 방식으로 찾습니다.

1. Platform에서 `Power BI` 또는 `Tableau` 선택
2. Type에서 `Dashboard` 또는 `Chart` 선택
3. 전자상거래 관련 시각화 자산 1개 선택

### 3.3 왜 같은 자산을 반복해서 보는가

이번 실습은 많은 자산을 훑는 것이 목적이 아닙니다. 동일한 Dataset과 Dashboard를 여러 관점에서 반복해서 읽어 보면서, DataHub 안에서 메타데이터가 어떻게 연결되어 있는지 체감하는 것이 목적입니다.

즉 이번 실습은 “새로운 화면 많이 보기”가 아니라 “같은 자산을 더 깊게 읽기”입니다.

## 4. 이번 실습에서 특히 볼 핵심 개념

이번 실습에서는 아래 개념을 중심으로 진행합니다.

![image](/assets/img/posts/de-datahub-practice-2/img-01.png)

### 4.1 Ownership

누가 이 자산의 책임 주체인가를 보여주는 메타데이터입니다. 단순 연락처가 아니라 운영과 변경 책임을 해석하는 단서입니다.

### 4.2 Tag

자산을 빠르게 분류하는 라벨입니다. 민감정보, 핵심지표, 임시, 검토필요 같은 가벼운 분류를 표현할 때 유용합니다.

### 4.3 Domain

자산이 어떤 비즈니스 또는 조직 영역에 속하는지를 나타내는 상위 분류입니다. 예를 들어 Commerce, Marketing, Finance 같은 범주입니다.

### 4.4 Glossary Term

조직이 합의한 비즈니스 용어입니다. 물리적인 테이블 이름과 별개로, “이 자산이 어떤 비즈니스 개념을 구현하는가”를 표현합니다.

![image](/assets/img/posts/de-datahub-practice-2/img-02.png)

### 4.5 Lineage

어디서 왔고, 어디에 영향을 주는가를 보여주는 흐름 그래프입니다. 이번 실습에서는 특히 impact analysis 관점으로 봅니다.

![image](/assets/img/posts/de-datahub-practice-2/img-03.png)

## 5. 메타데이터 그래프를 읽는 순서

이번 실습에서는 아래 순서로 자산을 해석합니다.

1. 이 자산은 무엇인가
2. 누가 책임지는가
3. 어떤 설명과 분류가 붙어 있는가
4. 어디서 왔는가
5. 어디에 쓰이는가
6. 어떤 비즈니스 용어와 연결되는가

이 순서를 익히면 Dataset, Dashboard, Job, User, Term을 따로따로 보는 것이 아니라, 하나의 연결된 메타데이터 그래프로 이해하기 쉬워집니다.

## 6. 실습 1: 기준 Dataset 두 개를 나란히 비교하기

먼저 아래 두 Dataset을 각각 하나씩 선택합니다.

- `orders` 계열 Dataset 1개
- `customers` 또는 `products` 계열 Dataset 1개

이번 단계에서는 “한 자산만 보기”에서 벗어나, 서로 다른 자산 두 개를 비교합니다.

![image](/assets/img/posts/de-datahub-practice-2/img-04.png)

![image](/assets/img/posts/de-datahub-practice-2/img-05.png)

### 6.1 비교할 항목

두 Dataset을 각각 열어 아래 항목을 비교합니다.

1. 설명이 더 잘 적혀 있는 쪽은 어디인가
2. owner가 더 명확한 쪽은 어디인가
3. 스키마 설명이 더 풍부한 쪽은 어디인가
4. 태그 또는 분류 정보가 더 잘 붙은 쪽은 어디인가
5. lineage 연결이 더 풍부한 쪽은 어디인가

### 6.2 이 단계의 의미

이 비교를 통해 수강생은 다음을 이해할 수 있습니다.

- 모든 Dataset이 같은 품질의 메타데이터를 갖고 있지 않다
- DataHub는 데이터를 보여주는 도구가 아니라, 메타데이터의 품질 차이까지 드러내는 도구다
- 메타데이터가 잘 정리된 자산일수록 검색, 이해, 운영이 쉬워진다

## 7. 실습 2: Ownership을 운영 관점에서 읽기

기준 Dataset A를 열고 Owner를 확인합니다.

### 7.1 확인할 것

1. Owner가 존재하는가

![image](/assets/img/posts/de-datahub-practice-2/img-06.png)

2. 개인인지 팀인지 식별 가능한가

![image](/assets/img/posts/de-datahub-practice-2/img-07.png)

3. 여러 명인지 한 명인지 구분되는가
4. 같은 도메인 자산끼리 owner가 유사한가

### 7.2 해석 포인트

Owner는 단순 부가 정보가 아닙니다. Owner는 “문제가 생겼을 때 누구와 이야기해야 하는가”를 연결해 주는 관계입니다.

예를 들어 아래 질문으로 연결할 수 있습니다.

- 이 Dataset 스키마를 바꾸려면 누구와 협의해야 하는가
- 이 Dashboard 수치가 이상하면 누구에게 먼저 확인해야 하는가
- lineage 상 upstream이 깨졌다면 어느 팀이 원인일 가능성이 큰가
  - 현재 상황으론 upstream의 owner가 불분명하기에 채워두거나, Ian Chen에게 연락하는 방법이 있을 것이다.

![image](/assets/img/posts/de-datahub-practice-2/img-08.png)

### 7.3 실습 확장

이번에는 기준 Dataset A와 그것을 소비하는 Dashboard 하나를 선택해서 owner를 각각 비교합니다.

질문:

- 둘의 owner가 같은가, 다른가
- 같다면 생산과 소비가 한 조직 안에서 이루어지는 구조일 수 있음
- 다르다면 cross-team dependency가 존재할 가능성이 큼 - 오너가 다르다, 허나 Onwers 란에 어느 조직인지 나와있지 않아 orders와 같은 팀이 관리하는 중인지 확인이 필요할 것이다.

![image](/assets/img/posts/de-datahub-practice-2/img-09.png)

## 8. 실습 3: Tag와 Domain을 구분해서 읽기

기준 Dataset A 또는 기준 Dashboard를 선택하고 Tag와 Domain을 함께 확인합니다.

### 8.1 먼저 Tag 확인

Tag가 있다면 아래를 봅니다.

- 빠른 분류용 라벨처럼 보이는가
- 운영 상태 또는 민감도 분류처럼 보이는가
- 검색과 필터링에 바로 쓸 수 있어 보이는가

Tag는 가볍고 빠른 분류에 적합합니다.

![image](/assets/img/posts/de-datahub-practice-2/img-10.png)

![image](/assets/img/posts/de-datahub-practice-2/img-11.png)

### 8.2 그 다음 Domain 확인

Domain이 있다면 아래를 봅니다.

- 이 자산이 어떤 큰 업무 영역에 속하는가
- Dataset과 Dashboard가 같은 Domain에 있는가
- 하나의 lineage 경로 안에 서로 다른 Domain이 섞이는가

Domain은 “어느 비즈니스 영역 소속인가”를 보여줍니다.

![image](/assets/img/posts/de-datahub-practice-2/img-12.png)

![image](/assets/img/posts/de-datahub-practice-2/img-13.png)

### 8.3 Tag와 Domain 차이 정리

같은 자산에 둘 다 붙어 있을 수 있지만 의미는 다릅니다.

- Tag: 빠르고 가벼운 라벨
- Domain: 조직 또는 비즈니스 단위의 상위 분류

## 9. 실습 4: Glossary Term을 비즈니스 용어 계층으로 읽기

이번 실습은 Dataset 또는 컬럼 수준에서 Glossary Term이 연결된 자산을 찾는 것을 목표로 합니다. Glossary Term이 바로 보이지 않는다면, 강의 중에는 “용어 계층을 이렇게 읽는다”는 설명과 함께 예시 시연 중심으로 진행해도 됩니다.

![image](/assets/img/posts/de-datahub-practice-2/img-14.png)

### 9.1 Glossary Term이 의미하는 것

Glossary Term은 컬럼 이름의 별칭이 아닙니다. 조직이 합의한 비즈니스 개념을 표준화한 것입니다.

예를 들어 아래 같은 용어가 있을 수 있습니다.

- Gross Merchandise Value
- Active Customer
- First Purchase Date
- Customer Lifetime Value

이 용어는 물리 테이블이나 컬럼과 분리되어 존재하고, 실제 자산과 연결됩니다.

### 9.2 실습 관점에서 확인할 것

1. 이 자산은 어떤 비즈니스 개념과 연결되는가
2. 같은 용어가 여러 자산에 연결될 수 있는가
3. 용어 정의가 있으면 검색과 이해가 더 쉬워지는가

### 9.3 왜 중요한가

물리 데이터셋 이름은 구현 관점 이름일 수 있습니다. 하지만 Glossary Term은 비즈니스 관점 이름입니다.

즉 DataHub는 “테이블을 찾는 시스템”이 아니라 “비즈니스 의미를 따라 자산을 찾는 시스템”으로 확장될 수 있습니다. Glossary Term은 컬럼 이름을 예쁘게 바꾸는 기능이 아니라, 비즈니스 개념과 물리 자산을 연결하는 의미 계층입니다.

## 10. 실습 5: Lineage를 영향도 분석 도구로 읽기

이번에는 기준 Dataset A를 중심으로 lineage를 엽니다. 이번 단계의 목적은 “흐름 보기”가 아니라 “영향도 읽기”입니다.

### 10.1 중심 질문

- 이 Dataset이 바뀌면 어떤 downstream이 영향을 받는가
  - **직접 영향 자산:** `ORDER_DETAILS` 우측에 연결된 4개의 `Custom SQL Query` 기반 View 데이터세트가 직접적인 영향을 받을 수 있다.
  - `ORDER_DETAILS` 수정 전, 리니지 우측에 매핑된 `order_entries_dashboard` 관련 담당자(Owner)에게 사전에 변경 계역을 공유하여 대시보드 장애를 예방해야 한다.
- 이 Dataset의 수치가 이상하면 upstream 어디를 먼저 봐야 하는가
  - **1차 점검 대상 (Data Job):** `ORDER_DETAILS` 바로 왼쪽에 위치한 주황색 아이콘 형태의 데이터 가공 Job(Airflow 배치 등)들의 실시간 실행 로그와 실패 여부를 먼저 확인해야 한다.
  - **2차 점검 대상 (Source Dataset):** 가공 Job에 문제가 없다면, 데이터 재료를 공급하는 좌측 최전방의 원천 데이터셋 수치를 검증한다.
  - 툴팁 내부 원천: `products` (order_entry_db / order_entry)
  - 외부 노출 원천: `PROMOTIONS`, `REGIONS`, `WAREHOUSES`
- 이 Dashboard 수치가 틀렸다면 어떤 Dataset이나 Job을 먼저 의심해야 하는가

![image](/assets/img/posts/de-datahub-practice-2/img-15.png)

### 10.2 읽는 순서

1. 중심 노드를 확인
2. upstream 자산을 확인
3. downstream 자산을 확인
4. Dataset / Job / Dashboard / Chart가 각각 어떤 역할인지 구분
5. owner와 설명을 함께 연결해 운영 맥락까지 읽기

### 10.3 실습 포인트

가능하면 아래 두 방향을 모두 봅니다.

- Dataset 기준으로 downstream Dashboard를 본다
- Dashboard 기준으로 upstream Dataset을 본다

이 두 관점이 모두 가능해야 lineage를 진짜 읽는 것입니다.

## 11. 실습 6: 소비 지점에서 거꾸로 원인 찾기

이제 Dashboard 또는 Chart 하나를 선택해 lineage를 엽니다. 이번에는 소비 지점에서 원인을 거꾸로 찾는 연습을 합니다.

### 11.1 질문

- 이 시각화 자산은 어떤 Dataset에 의존하는가
- 그 Dataset은 어떤 Job에 의해 생성되는가
- 그 Job 앞단에는 어떤 원천 데이터가 있는가
- 즉, 문제가 생기면 어디부터 거슬러 올라가야 하는가

### 11.2 왜 중요한가

실제 운영에서는 문제를 Dashboard에서 먼저 발견하는 경우가 많습니다. 즉 소비 지점에서 upstream을 따라 올라가며 root cause를 찾는 습관이 중요합니다.

## 12. 실습 7: 메타데이터를 직접 보강한다는 관점

이번 실습에서는 실제 수정 작업을 강하게 요구하지는 않지만, DataHub를 어떻게 확장 사용하는지 보여주는 관점이 중요합니다.

### 12.1 Owner 보강

owner가 비어 있는 자산을 보면 “이 자산은 누가 책임지는가”를 추가할 수 있어야 합니다.

### 12.2 Tag 보강

핵심지표, 민감정보, deprecated 같은 태그를 붙이면 검색과 운영이 쉬워집니다.

### 12.3 Domain 보강

도메인을 붙이면 자산을 비즈니스 영역별로 관리하기 쉬워집니다.

### 12.4 Glossary Term 보강

용어를 붙이면 물리 자산이 비즈니스 개념과 연결됩니다.

### 12.5 핵심 메시지

DataHub는 단순 조회 도구가 아니라 메타데이터를 계속 보강해서 그래프를 더 풍부하게 만드는 운영 플랫폼입니다.

## 13. DataHub를 더 확장해서 쓰는 방향

이번 실습에서는 시연 수준으로만 다루되, 아래 방향을 함께 설명하면 좋습니다.

### 13.1 Assertions

freshness, volume, column assertion 같은 데이터 품질 검증 개념을 연결할 수 있습니다. 즉 DataHub는 메타데이터 그래프 위에 품질 상태까지 붙일 수 있습니다.

### 13.2 Data Contracts

생산자와 소비자 사이의 기대사항을 스키마, 의미, 갱신 주기, 품질 규칙 형태로 관리할 수 있습니다.

### 13.3 Logical Models

물리 테이블 위에 비즈니스 개체 관점의 논리 모델을 둘 수 있습니다. 즉 DataHub는 단순 카탈로그를 넘어 조직이 데이터를 해석하는 방식을 모델링할 수 있습니다.

### 13.4 Structured Properties

설명/태그보다 더 구조화된 운영 속성을 붙일 수 있습니다. 예를 들어 중요도, 분류 수준, 정책 여부 같은 정보를 체계적으로 관리할 수 있습니다.

### 13.5 강의 포인트

DataHub는 카탈로그 -> 메타데이터 그래프 -> 품질/계약/거버넌스 플랫폼 방향으로 확장될 수 있습니다.

## 14. 이번 실습에서 수강생이 꼭 이해해야 할 것

이번 실습의 핵심은 아래 다섯 가지입니다.

1. DataHub는 메타데이터를 그래프로 연결하는 플랫폼이다.
2. Ownership, Tags, Domains, Glossary Terms는 모두 그래프를 풍부하게 만드는 메타데이터다.
3. Lineage는 단순 시각화가 아니라 영향도 분석 도구다.
4. Dataset, Dashboard, Job, User, Glossary Term은 분리된 객체가 아니라 연결된 메타데이터 그래프의 일부다.
5. DataHub는 카탈로그를 넘어 품질, 계약, 논리 모델, 거버넌스까지 확장될 수 있다.

## 15. 마무리

실습 1이 보여지는 구조를 익히는 단계였다면 이번 실습 2는 그 구조에 의미를 더하고 운영 관점으로 확장하는 단계였습니다.

- Dataset은 데이터 노드
- Job은 가공 노드
- Dashboard는 소비 노드
- Owner는 책임 관계
- Tag / Domain / Glossary Term은 의미 계층
- Lineage는 흐름과 영향도 관계

즉 이번 실습의 목적은 DataHub 화면을 익히는 것이 아니라 메타데이터 지식 그래프를 운영 관점에서 읽고 해석하는 힘을 기르는 것입니다.
