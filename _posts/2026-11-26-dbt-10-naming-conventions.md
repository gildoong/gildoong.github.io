---
title: "dbt 모델링 (4) — 네이밍 컨벤션 (src_, stg_, int_, fct_, dim_)"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, naming-convention, data-modeling, best-practices, data-engineering]
description: "협업과 유지보수를 위한 dbt 표준 네이밍 컨벤션(src_, stg_, int_, fct_, dim_)과 레이어별 책임 경계를 정리한다."
---

## 네이밍 규칙 — src_, stg_, int_, fct_, dim_

명명 규칙(네이밍 규칙)이 없는 dbt 프로젝트는 빠르게 유지보수가 불가능해집니다. 모델 수가 30개만 넘어가도 다음과 같은 기본적인 질문에 아무도 명확히 답하지 못하게 됩니다:

- `customers`가 팩트(Fact)인가요, 디멘션(Dimension)인가요, 아니면 Staging 뷰인가요?
- `orders_final`은 BI 툴로 전달되는 최종 모델인가요, 아니면 중간 단계인가요?
- 왜 프로젝트에 `clean_orders`와 `orders_clean`이 둘 다 존재할까요?

아래의 명명 규칙은 dbt 커뮤니티의 사실상 표준(De-facto standard)입니다. 이 규칙을 한 번만 제대로 정립해 두면, 모델 이름 자체에서 모든 답을 얻을 수 있습니다.

### 5가지 핵심 접두사(Prefix)

| **접두사** | **레이어** | **나타내는 대상** | **데이터 단위 (Grain)** |
| --- | --- | --- | --- |
| **`src_`** | **Sources** (YAML에 정의) | dbt 외부의 원본 테이블 (Fivetran 적재 데이터, 운영 DB 복제본, 수집 스크립트 등) | 소스 시스템 원본 그대로 |
| **`stg_`** | **Staging** | 소스 테이블당 1개의 모델; 단순 컬럼명 변경(Rename) 및 타입 변환(Cast)만 수행 | 소스와 **1:1** 유지 |
| **`int_`** | **Intermediate** | Staging과 Marts 사이의 디딤돌. 집계, 다단계 계산, 재사용 가능한 조인 등 | 새로운 단위로 자주 재그룹화됨 |
| **`fct_`** | **Facts** (Marts) | 비즈니스에서 관리하는 **이벤트(사건)** — 주문, 세션, 금융 거래 등 | **이벤트 1건당 1행** |
| **`dim_`** | **Dimensions** (Marts) | 비즈니스에서 관리하는 **대상(개체/명사)** — 고객, 제품, 매장 위치 등 | **대상 1개당 1행** |

접두사 3~4글자만으로 **위치(DAG 상의 단계)**, **역할(이벤트 vs 대상 vs 중간 작업)**, 예상되는 행 단위(조인 팬아웃 발생 여부 파악용)라는 3가지 핵심 정보를 한눈에 파악할 수 있습니다.

![image](/assets/img/posts/dbt-10-naming-conventions/img-01.png)

### 현재 프로젝트의 모델 구조

Stage 2를 마친 현재 디렉터리 구성입니다:

```txt
models/
├── staging/
│   ├── _sources.yml           ← src_ 선언부 (jaffle_shop, stripe)
│   ├── stg__customers.sql
│   ├── stg__orders.sql
│   └── stg__payments.sql
├── intermediate/
│   └── int_order_payments.sql
└── marts/
    ├── dim_customers.sql
    └── fct_orders.sql
```

위에서 아래로 읽어보면: 두 개의 소스에서 3개의 원본 테이블이 들어오고, 3개의 Staging 모델이 이를 정제하며, 1개의 Intermediate 모델이 결제 데이터를 주문 단위로 집계한 뒤, 최종적으로 Fact와 Dimension 테이블이 이를 받아 BI 툴로 전달합니다.

> **이중 언더스코어(****`__`****)에 대하여:**
>
> 본 실습 과정에서는 `stg__customers`처럼 언더스코어를 2개 사용하고, `dim_customers`와 `fct_orders`는 1개만 사용했습니다. 이는 이 튜토리얼 코스의 고유한 스타일일 뿐 커뮤니티 표준은 아닙니다. dbt Labs의 공식 `jaffle_shop` 참조 프로젝트를 포함한 일반적인 실무 프로젝트에서는 보통 `stg_customers`처럼 일관되게 1개의 언더스코어만 사용합니다.

### 전체 DAG 흐름도

```txt
src.jaffle_shop.raw_customers ──► stg__customers ──┐
src.jaffle_shop.raw_orders    ──► stg__orders    ──┤
                                                   ├──► fct_orders ──► (BI 보고서)
src.stripe.raw_payments      ──► stg__payments ──► int_order_payments ──┘

                              stg__customers ──► dim_customers ──► (BI 보고서)
```

모든 화살표는 이미 작성한 `source()` 또는 `ref()` 호출 관계를 의미합니다. 일관된 네이밍 규칙이 있기에 화이트보드 다이어그램이나 `dbt ls` 터미널 출력 결과만 보더라도 데이터 파이프라인의 구조가 직관적으로 읽힙니다.

### `stg_`를 더 만들지 않고 왜 `int_`로 분리할까?

Staging 모델은 **기존 원본의 데이터 단위(Grain)를 보존**해야 합니다. 쿼리에 `GROUP BY`가 들어가는 순간 단위가 변경되므로 해당 모델은 더 이상 Staging이 아닌 Intermediate 모델입니다.

모델 접두사를 `stg_`에서 `int_`로 올리는 것은 코드를 읽는 동료에게 "이 모델의 행 수는 원본 소스와 일치하지 않습니다"라고 알려주는 명확한 신호입니다.

> **판단 기준:** 원본 소스 테이블과 동일한 기본 키(PK)에 대해 고유성(`unique`) 테스트를 작성할 수 없다면, 이미 Staging 단계를 벗어난 것입니다.

### 그냥 `mart_` 하나로 통일하지 않고 왜 `fct_`와 `dim_`으로 나눌까?

일부 조직에서는 `mart_*` 접두사 하나로 평탄화하여 쓰기도 합니다. 하지만 둘을 명확히 구분하는 것이 훨씬 유리합니다:

1. **조인 구문의 가독성 향상:** `fct_orders JOIN dim_customers`라는 코드는 "이벤트 테이블을 기준으로 대상 속성 테이블을 참조 조인한다"는 의미가 명확합니다. 반면 `mart_orders JOIN mart_customers`는 동등한 두 테이블의 결합처럼 보여, 어느 쪽이 기준(Driving table)인지 분석가가 한 번 더 고민해야 합니다.
2. **데이터 모델링 원칙 유지:** 초기부터 `fct_`와 `dim_`을 분리해 두면 Fact가 답해야 할 영역(이벤트당 집계, 기간별 롤업)과 Dimension이 답해야 할 영역(엔티티별 속성)의 경계가 프로젝트 규모가 커져도 명확하게 유지됩니다.

### 레이어별 허용/금지 작업 요약표

| **레이어** | **허용 작업 (Allowed)** | **금지 작업 (Banned)** |
| --- | --- | --- |
| **`src_`** | YAML 파일 내 데이터 소스 정의 | SQL 변환 작업 |
| **`stg_`** | 컬럼명 변경, 타입 캐스팅, 불필요한 컬럼 제거 | 조인(Join), 단순 쓰레기값 제거 외의 비즈니스 필터링, 비즈니스 로직, 집계(`GROUP BY`) |
| **`int_`** | 집계, 다단계 복잡 계산, 재사용 가능한 공통 조인, Type-2 처리용 블록 | 분석가가 BI 툴에서 직접 조회할 최종 테이블 설계 |
| **`fct_`** | 이벤트당 1행 테이블, 디멘션을 가리키는 외래 키(FK), 가산적(Additive) 측정값 | 과도하게 넓은 무관한 조인, 비정규화된 대량의 디멘션 속성 직접 포함 |
| **`dim_`** | 개체(Thing)당 1행 테이블, 설명적 속성 컬럼, SCD(느리게 변하는 차원) 스냅샷 | 개별 이벤트 측정값, 시계열 트랜잭션 건수 |

### 자주 발생하는 실수

- **`final_orders`****,** **`cleaned_orders`****,** **`orders_v2`** **같은 명명:** 레이어가 아니라 모델의 변경 히스토리를 이름에 담는 방식입니다. 나중에 어떤 모델이 최신 운영용인지 아무도 기억하지 못합니다.
- **`int_`****와** **`stg_`****를 한 폴더에 뒤섞기:** 폴더 구조는 접두사와 정확히 일치해야 합니다(`staging/`에는 `stg_`, `intermediate/`에는 `int_`, `marts/`에는 `fct_`/`dim_`).
- **이름 짓기 귀찮아서** **`int_`****를 남용:** SQL 코드가 짧더라도 BI 툴에 최종 제공할 모델이라면 처음부터 `fct_`나 `dim_`으로 이름을 지정해야 합니다.
- **Staging 레이어 건너뛰기:** Fact 모델에서 `source('stripe', 'raw_payments')`를 직접 조인하면 파일 수는 줄어들지만, 원본 데이터의 거친 형태(센트 단위, 이상한 데이터 타입, 벤더 고유 컬럼명 등)가 비즈니스 로직과 뒤엉키게 됩니다. 항상 `stg_`를 먼저 거치세요.
