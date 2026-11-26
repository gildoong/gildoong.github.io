---
title: "dbt Exposures — 웨어하우스 너머 대시보드·ML까지 리니지 확장하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, exposures, lineage, data-governance, data-engineering]
description: "BI 대시보드, ML 파이프라인 등 다운스트림 소비처를 dbt 리니지 그래프에 연결하는 Exposures를 정리한다."
---

지금까지 구축한 dbt의 DAG(방향성 비순환 그래프)는 마트(Marts) 계층인 `fct_orders`와 `dim_customers`에서 끝납니다. dbt 내부 관점에서는 이들이 트리의 최종 종착지(리프 노드)이지만, 실제 현업에서는 **Tableau/Looker 대시보드, Python 분석 노트북, 고객 서비스 API** 등 다양한 다운스트림(Downstream) 시스템이 이 모델들을 소비합니다.

Exposure(노출)는 dbt 바깥에서 우리 데이터를 사용하는 최종 소비처들을 dbt DAG 메타데이터에 등록하여 연결해 주는 YAML 구성 요소입니다.

### 1. Exposure의 주요 역할

Exposure는 물리적인 SQL 테이블이나 뷰를 생성하지 않는 **순수 메타데이터 노드**이며, 다음 4가지 핵심 역할을 수행합니다:

1. **dbt docs 계보 시각화:** 문서 사이트의 Lineage 그래프에서 "이 대시보드가 `fct_orders`에 의존하고 있음"을 명확히 시각화합니다.
2. **담당자 및 오너십(Ownership) 관리:** 모델에 장애가 발생하거나 로직이 수정될 때 누구(`owner.name`, `owner.email`)에게 연락해야 하는지 즉시 파악할 수 있습니다.
3. **타깃 기반 상류 재빌드:** `dbt run --select +exposure:orders_dashboard` 명령어를 통해 해당 대시보드를 구성하는 데 필요한 모든 상류 모델만 선별하여 한 번에 빌드할 수 있습니다.
4. **영향도 분석(Impact Analysis):** 마트 모델의 컬럼명을 변경하거나 삭제할 때 어떤 대시보드나 노트북이 깨질지 사전에 점검할 수 있습니다.

### 2. Exposure YAML 작성 구조 및 필드 정의

Exposures는 `models/` 디렉터리 내의 `.yml` 파일(관례상 `_exposures.yml`)에 정의합니다:

```yaml
version: 2

exposures:
  - name: orders_dashboard
    label: "Orders Operational Dashboard"
    type: dashboard
    maturity: high
    url: https://example.com/dashboards/orders
    description: "Daily order volume, revenue, and status breakdown."
    depends_on:
      - ref('fct_orders')
      - ref('dim_customers')
    owner:
      name: Data Team
      email: data@example.com
```

| **필드** | **필수 여부** | **설명 및 허용 값** |
| --- | --- | --- |
| **`name`** | **필수** | dbt 내부에서 노드를 식별하는 고유 식별자 (스네이크 케이스 권장) |
| **`owner`** | **필수** | 담당 주체. 하위의 **`owner.name`****은 필수**, `email` 등은 선택 |
| **`label`** | 선택 | dbt docs UI에 표시될 읽기 쉬운 명칭 |
| **`type`** | 선택 | 소비 주체 유형. `dashboard`, `notebook`, `analysis`, `ml`, `application` 중 택1 (docs 아이콘 결정) |
| **`maturity`** | 선택 | 신뢰도/완성도 수준. `high`, `medium`, `low` 중 택1 |
| **`url`** | 선택 | 실제 대시보드 또는 노트북으로 바로 이동하는 링크 (docs에서 클릭 가능) |
| **`description`** | 선택 | 해당 소비처의 비즈니스 목적 및 역할 설명 |
| **`depends_on`** | 선택 | 의존하는 상류 모델 목록. 반드시 **`ref(...)`** **또는** **`source(...)`** 형태로 작성 |

### 3. 일반 모델과의 차이점

- **SQL 파일 부재:** 자체적인 계산 로직이 없으며 dbt 외부 시스템을 기술합니다.
- **웨어하우스 미반영:** DB에 테이블이나 뷰가 만들어지지 않습니다.
- **양방향 셀렉터 활용:**
  - `dbt run --select +exposure:orders_dashboard` : 대시보드에 필요한 상류 모델 전체 빌드
  - `dbt list --select +fct_orders+` : 모델 수정 시 영향을 받는 다운스트림 대시보드까지 일괄 조회

### 4. 실습 진행 단계 (Step-by-Step)

터미널에서 `n`을 눌러 실습을 시작한 후 순서대로 진행합니다.

#### 1단계: 노출 YAML 파일 생성

```bash
touch dbt_project/models/_exposures.yml
```

#### 2단계: 파일 내용 작성

`dbt_project/models/_exposures.yml` 파일에 다음 내용을 작성하고 저장합니다 (들여쓰기에 주의하세요):

```yaml
version: 2

exposures:
  - name: orders_dashboard
    label: "Orders Operational Dashboard"
    type: dashboard
    maturity: high
    url: https://example.com/dashboards/orders
    description: "Daily order volume, revenue, and status breakdown for the operations team."
    depends_on:
      - ref('fct_orders')
      - ref('dim_customers')
    owner:
      name: Data Team
      email: data@example.com
```

> **주의:** `depends_on:` 목록에는 단순 문자열(`'fct_orders'`)이 아닌 **`ref('fct_orders')`** 형태의 Jinja 표현식을 사용해야 DAG 상에 실제 화살표(Edge)가 연결됩니다.

#### 3단계: 문서 메타데이터 갱신

새로운 노출 정보를 `manifest.json`과 `catalog.json`에 반영합니다:

```bash
cd dbt_project
dbt docs generate
```

#### 4단계: Exposure 등록 확인

정상적으로 등록되었는지 CLI로 확인합니다:

```bash
dbt ls --resource-type exposure
```

출력 결과로 `dbt_project.orders_dashboard`가 한 줄 출력되어야 합니다.

![image](/assets/img/posts/dbt-20-exposures/img-01.png)

#### 5단계 (선택 사항): docs 서빙 및 UI 확인

```bash
dbt docs serve
```

브라우저에서 Lineage Graph를 열면 `fct_orders`와 `dim_customers` 우측에 연결된 `orders_dashboard` 노드를 시각적으로 확인할 수 있습니다.

![image](/assets/img/posts/dbt-20-exposures/img-02.png)

### 검증기(Verifier) 확인 기준

- `dbt docs generate` 명령이 성공(Exit code 0)하고 매니페스트 및 카탈로그 파일이 갱신되었는지 확인합니다.
- `target/manifest.json` 내에 `orders_dashboard`라는 Exposure가 정상 등록되어 있는지 확인합니다.
- 해당 노드의 `depends_on.nodes`에 `fct_orders`와 `dim_customers`가 둘 다 포함되어 있는지 검증합니다.

### 주요 실패 원인 및 해결 방법

| **증상** | **원인 및 해결 방법** |
| --- | --- |
| **Exposure 'orders_dashboard' not found in target/manifest.json** | 파일 경로가 잘못되었거나 YAML 파싱에 실패한 경우입니다. 반드시 `dbt_project/models/` 하위에 위치해야 합니다. |
| **Compilation Error: Invalid version 'version' for ...** | YAML 파일 최상단에 `version: 2` 선언이 누락되었습니다. |
| **Exposure '...' does not depend on model 'fct_orders'** | `depends_on:`에 `ref('fct_orders')` 대신 일반 문자열(`'fct_orders'`)을 적은 경우입니다. `ref()` 함수 형태로 변경하세요. |
| **Compilation Error: 'dashboard' must be one of ...** | `type` 값에 오타가 난 경우입니다(`dashboards` 등 복수형 불가). 허용 목록(`dashboard`, `notebook`, `analysis`, `ml`, `application`)을 확인하세요. |
| **Compilation Error: 'owner' must contain a 'name'** | `owner:` 블록 내에 `name:` 필드가 누락되었습니다. |
