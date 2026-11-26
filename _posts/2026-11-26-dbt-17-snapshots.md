---
title: "dbt Snapshots — SCD Type 2로 데이터 변경 이력 추적하기"
categories: [Data Engineering, 개념 정리]
subcategory: dbt
subcategory_tag: dbt
tags: [dbt, snapshots, scd-type-2, data-modeling, data-engineering]
description: "원본 테이블의 변경 이력을 자동으로 기록하는 dbt Snapshots(timestamp/check 전략)와 SCD Type 2 구현을 정리한다."
---

## 1. 스냅샷(Snapshots)이란?

주문 상태(`status`)가 `placed`(접수) → `shipped`(배송) → `completed`(완료)로 바뀔 때, 일반적인 테이블이나 Upsert 증분 모델은 최신 상태로 값을 덮어씁니다. 이 경우 **"주문이 접수에서 배송까지 며칠이나 걸렸는가?"** 같은 시계열 분석을 할 수 없습니다. 과거 이력이 유실되었기 때문입니다.

dbt의 **스냅샷**은 이러한 변경 가능한 소스 테이블을 **SCD Type 2 (Slowly Changing Dimension Type 2, 서서히 변하는 차원 유형 2)** 형태로 변환합니다.

- 추적 대상 컬럼이 바뀔 때마다 기존 행을 덮어쓰지 않고, 유효 기간(`valid_from`, `valid_to`)을 기록하며 새로운 행을 추가(Append)합니다.
- 이전 버전 행은 종료 일시(`valid_to`)를 닫고, 현재 유효한 행은 `valid_to`를 `NULL`로 유지합니다.

![image](/assets/img/posts/dbt-17-snapshots/img-01.png)

### 스냅샷의 형태 (What a snapshot looks like)

스냅샷은 `snapshots/` 디렉터리 아래에 위치하는 `.sql` 파일입니다. 일반적인 모델과 달리 형태가 독특한데, `config` 블록과 `SELECT` 쿼리 전체를 {% raw %}`{% snapshot %}`{% endraw %}과 {% raw %}`{% endsnapshot %}`{% endraw %} 태그로 감싸는 구조를 가집니다.

작성할 파일의 `config` 설정 중 주목해야 할 세 가지 핵심 옵션은 다음과 같습니다:

- **`target_schema='snapshots'`**

  스냅샷 결과 테이블이 별도의 스키마(`snapshots`)에 생성되도록 지정합니다(첫 실행 시 dbt가 자동 생성). 기본값은 `profiles.yml`에 정의된 스키마이지만, 일반 모델들과 섞이지 않고 깔끔하게 관리하기 위해 별도의 스냅샷 전용 스키마를 둡니다.

- **`unique_key='order_id'`**

  증분(Incremental) 모델의 `unique_key`와 동일한 개념입니다. 여러 차례 스냅샷을 실행할 때 dbt가 "이 행이 과거의 어떤 행과 동일한 엔티티인가"를 식별하는 기준 키입니다.

- **`strategy='check'`** **+** **`check_cols=['status']`**

  "오직 `status` 컬럼만 감시하라. 특정 `order_id`에 대해 `status` 값이 변경되면 스냅샷에 새 행을 추가(append)하라"는 의미입니다.

  (참고: 또 다른 전략인 `timestamp`는 컬럼 값을 하나씩 대조하는 대신, 원본의 `updated_at` 타임스탬프 컬럼을 기준으로 변경 여부를 판단합니다.)

![image](/assets/img/posts/dbt-17-snapshots/img-02.png)

## 2. dbt가 자동으로 추가해 주는 4가지 메타데이터 컬럼

스냅샷을 실행하면 원본 쿼리의 컬럼 외에 다음 4개 컬럼이 자동으로 생성 및 관리됩니다:

| **컬럼명** | **저장되는 값** |
| --- | --- |
| **`dbt_scd_id`** | 각 행의 버전별 고유 해시(Hash) ID |
| **`dbt_updated_at`** | 해당 버전이 로드된 시점의 타임스탬프 |
| **`dbt_valid_from`** | 해당 버전이 **유효하기 시작한 시점** |
| **`dbt_valid_to`** | 해당 버전의 **유효가 끝난 시점** (현재 활성 버전은 `NULL`) |

### 데이터 적재 예시 (42번 주문이 3번 상태 변경되었을 때)

| **order_id** | **status** | **dbt_valid_from** | **dbt_valid_to** | **비고** |
| --- | --- | --- | --- | --- |
| 42 | placed | 2024-03-15 12:00 | 2024-03-16 09:00 | 과거 이력 (종료됨) |
| 42 | shipped | 2024-03-16 09:00 | 2024-03-18 14:00 | 과거 이력 (종료됨) |
| 42 | completed | 2024-03-18 14:00 | **NULL** | **현재 유효한 최신 상태** |

- **현재 상태 조회 시:** `WHERE dbt_valid_to IS NULL` 조건 사용
- **특정 시점(예: 2024-03-15) 상태 조회 시:**SQL
  ```sql
  WHERE dbt_valid_from <= '2024-03-15'
    AND (dbt_valid_to IS NULL OR dbt_valid_to > '2024-03-15')
  ```

## 3. 변경 감지 전략: `check` vs `timestamp`

| **전략** | **변경 감지 기준** | **필수 설정 옵션** | **적합한 환경** |
| --- | --- | --- | --- |
| **`check`** | `check_cols`에 지정된 컬럼 값이 이전과 다를 때 | `check_cols: [...]` | 원본에 `updated_at` 컬럼이 없거나 특정 컬럼만 추적할 때 (본 실습 채택) |
| **`timestamp`** | 원본 테이블의 수정 일시가 이전보다 최신일 때 | `updated_at: '<column>'` | 원본에 신뢰할 수 있는 최종 수정 일시 컬럼이 있을 때 (연산 비용 절감) |

## 4. 실습 단계별 가이드 (Step-by-Step)

터미널에서 `n`을 눌러 실습을 시작한 후 진행합니다.

### 1단계: 스냅샷 파일 생성

```bash
mkdir -p dbt_project/snapshots
touch dbt_project/snapshots/orders_snapshot.sql
```

### 2단계: 스냅샷 SQL 작성

`dbt_project/snapshots/orders_snapshot.sql` 파일을 열고 다음 코드를 작성합니다:

{% raw %}
```sql
{% snapshot orders_snapshot %}

{{
    config(
        target_schema='snapshots',
        unique_key='order_id',
        strategy='check',
        check_cols=['status']
    )
}}

select * from {{ ref('stg__orders') }}

{% endsnapshot %}
```
{% endraw %}

- 일반 모델과 달리 전체 코드를 {% raw %}`{% snapshot 이름 %}`{% endraw %} ~ {% raw %}`{% endsnapshot %}`{% endraw %} 블록으로 감싸야 합니다.
- `target_schema='snapshots'`로 지정하여 기본 `main` 스키마와 분리된 `snapshots` 스키마에 저장되도록 합니다.
- `check_cols=['status']`를 통해 오직 `status` 값이 변했을 때만 새 행을 쌓도록 제한합니다.

### 3단계: 스냅샷 빌드 실행

```bash
cd dbt_project
dbt snapshot --select orders_snapshot
```

![image](/assets/img/posts/dbt-17-snapshots/img-03.png)

### 4단계: 스키마 및 메타데이터 컬럼 확인

`snapshots` 스키마에 테이블이 생겼는지 확인합니다:

```bash
duckdb ../database/dev.duckdb -c "select table_schema, count(*) from information_schema.tables where table_name='orders_snapshot' group by 1"
```

*(결과:* *`snapshots | 1`**)*

4개의 SCD2 관리 컬럼이 생성되었는지 확인합니다:

```bash
duckdb ../database/dev.duckdb -c "select count(*) from information_schema.columns where table_name='orders_snapshot' and column_name in ('dbt_scd_id','dbt_updated_at','dbt_valid_from','dbt_valid_to')"
```

*(결과:* *`4`**)*

### 5단계: 활성 데이터 건수(99건) 확인

```bash
duckdb ../database/dev.duckdb -c "select count(*) from snapshots.orders_snapshot where dbt_valid_to is null"
```

*(결과: 최초 생성이므로 99건 모두 활성 상태여야 함)*

### 6단계 (선택): 생성 데이터 확인

```bash
duckdb ../database/dev.duckdb -c "select order_id, status, dbt_valid_from, dbt_valid_to from snapshots.orders_snapshot order by order_id limit 5"
```

### 7단계: 검증 제출

터미널에서 `v`{% raw %}를 눌러 검증을 통과합니다.

## 5. 자주 발생하는 오류 및 해결법

- **Compilation Error: Snapshot 'orders_snapshot' must contain a \{% snapshot %\} block:**

  최상단과 최하단의 {% endraw %}{% raw %}`{% snapshot %}`{% endraw %} 및 {% raw %}`{% endsnapshot %}`{% endraw %} 감싸기 태그가 빠졌는지 확인하세요.

- **Catalog Error: Table with name orders_snapshot does not exist!:**

  조회 시 스키마 접두사(`snapshots.orders_snapshot`)를 붙이지 않고 단순 테이블명만 입력한 경우입니다.

- **조회 시 데이터가 0건인 경우:**

  `ref('stg__orders')` 철자가 정확한지(`stg_orders` 등 언더스코어 누락 여부) 확인하세요.
