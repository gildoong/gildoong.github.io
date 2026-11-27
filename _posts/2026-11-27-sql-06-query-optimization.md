---
title: "SQL 핵심 정리 (6) — 쿼리 최적화(Query Optimization)와 실행 계획"
categories: [SQL, 개념 정리]
subcategory: SQL 핵심
subcategory_tag: sql-core
tags: [sql, query-optimization, explain, database, performance]
description: "EXPLAIN 실행 계획 해석, 풀 테이블 스캔 회피, 서브쿼리·조인 튜닝 등 실무 SQL 쿼리 최적화 기법을 정리한다."
---

### **학습 주제**

| **학습 주제** | **세부 주제** | **학습 키워드** |
| --- | --- | --- |
| 쿼리 최적화 | 실행 계획 | EXPLAIN, EXPLAIN ANALYZE |
|  | 계획 노드 | Seq, Index, Bitmap, Join |
|  | 측정 | cost, rows, actual, loops, BUFFERS |
|  | 유지보수 | ANALYZE, VACUUM, autovacuum |

### **학습 목표**

- EXPLAIN과 EXPLAIN ANALYZE의 차이를 설명할 수 있습니다.
- 실행 계획에서 비용·행 수·반복 횟수·버퍼 정보를 읽을 수 있습니다.
- 의미가 같은 쿼리를 측정한 뒤 더 적합한 형태를 선택할 수 있습니다.
- 쿼리 실행 계획에서 병목 구간을 측정하고 개선할 부분을 설명할 수 있습니다.

### **01. EXPLAIN/ EXPLAIN ANALYZE**

#### **학습 컨텐츠**

> Explain Explain Analyze

에너레틱스 엔지니어는 SQL을 작성하는 것뿐만 아니라, 작성한 SQL이 어떤 방식으로 실행되는지 이해해야 합니다.

예를 들어 동일한 결과를 반환하는 두 개의 SQL이 있더라도, 하나는 1초 만에 끝나고 다른 하나는 1분 이상 걸릴 수 있습니다. 이러한 차이는 데이터베이스가 선택한 실행 방식 때문입니다. EXPLAIN과 EXPLAIN ANALYZE는 데이터베이스가 SQL을 어떻게 처리하는지 확인하고, 성능 문제의 원인을 분석하기 위한 핵심 도구입니다.

#### **실행 계획 (Execution Plan)**

- 실행 계획(Execution Plan)은 데이터베이스가 SQL을 실행하기 위해 선택한 작업 순서를 의미합니다.
- 데이터베이스는 SQL을 실행하기 전에 다음과 같은 사항을 결정합니다.
  - 어떤 테이블을 먼저 읽을 것인가?
  - 조회할 때 인덱스를 사용할 것인가?
  - 전체 테이블을 스캔할 것인가?
  - 조인을 어떤 순서로 수행할 것인가?

이러한 판단 결과를 시각적으로 보여주는 것이 실행 계획입니다.

#### **EXPLAIN**

```sql
EXPLAIN
SELECT
    order_id,
    order_date,
    amount
FROM orders
WHERE customer_id = 5002;
```

```sql
                                      QUERY PLAN
---------------------------------------------------------------------------------------
 Bitmap Heap Scan on orders  (cost=4.29..8.07 rows=2 width=36)
   Recheck Cond: (customer_id = '5002'::numeric)
   ->  Bitmap Index Scan on idx_orders_customer_date  (cost=0.00..4.29 rows=2 width=0)
         Index Cond: (customer_id = '5002'::numeric)
(4 rows)
```

#### **EXPLAIN ANALYZE**

EXPLAIN ANALYZE는 실제로 쿼리를 실행한 후 실행 계획과 수행 결과를 함께 보여줍니다. 따라서 플래너가 예상한 행 수(rows)와 실제 처리된 행 수(actual rows)를 비교할 수 있으며, 이를 통해 통계 정보가 정확한지 또는 특정 연산이 병목인지 판단할 수 있습니다.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    order_id,
    order_date,
    amount
FROM orders
WHERE customer_id = 5002;
```

```sql
-----------------------------------------------------------------------------------------------------
 Seq Scan on orders  (cost=0.00..17.38 rows=3 width=36) (actual time=0.003..0.028 rows=3.00 loops=1)
   Filter: (customer_id = '5002'::numeric)
   Rows Removed by Filter: 497  # 위 rows=3을 통해 총 500행이 있음을 알 수 있다.
   Buffers: shared hit=4 # 메모리 버퍼 단 4블록 안에 모두 모여 있다
 Planning Time: 0.022 ms
 Execution Time: 0.032 ms
(6 rows)
```

#### **BEGIN/EXPLAIN ANALYZE/ROLLBACK**

```sql
BEGIN;

EXPLAIN ANALYZE
UPDATE orders
SET status = 'completed'
WHERE order_id = 9001;

ROLLBACK;
```

> EXPLAIN ANALYZE는 쿼리를 실제로 실행하기 때문에, 데이터를 변경하는 INSERT, UPDATE, DELETE, MERGE 문을 사용하면 변경 내용이 그대로 반영됩니다. 따라서 트랜잭션 블록안에서 안전하게 실행한 뒤, 그 결과값을 ROLLBACK해야 합니다.

> 실무에서는 데이터 변경 쿼리의 성능 검증 시 BEGIN → EXPLAIN ANALYZE → ROLLBACK 패턴을 자주 사용합니다.

### **02. 실행 계획 해석**

#### **학습 키워드**

> Execution Plan, EXPLAIN ANALYZE, Cost, Rows, Loops, Buffers

실행 계획(Execution Plan)은 데이터베이스가 SQL을 어떤 방식으로 수행할 것인지를 보여주는 중요한 도구입니다. 인덱스 사용 여부만 확인하는 것이 아니라, 옵티마이저가 해당 실행 계획을 선택한 이유를 이해하는 것이 성능 분석의 핵심입니다.

SQL 튜닝의 시작점은 쿼리 수정이 아니라 실행 계획 분석입니다. 실행 계획을 읽을 수 있다면 다음과 같은 질문에 답할 수 있습니다.

- 왜 인덱스를 사용하지 않았는가?
- 어느 단계에서 가장 많은 시간이 소비되었는가?
- 예상 데이터 건수와 실제 데이터 건수가 왜 다른가?
- 어떤 연산이 병목이 되고 있는가?

실행 계획을 확인할 때 가장 먼저 살펴봐야 할 항목은 예상 행 수(Estimated Rows) 와 실제 행 수(Actual Rows) 입니다. 데이터베이스 옵티마이저는 통계 정보를 기반으로 쿼리가 반환할 행의 개수를 예측하고, 이를 바탕으로 비용(Cost)을 계산하여 실행 계획을 결정합니다.

```sql
1. 옵티마이저는 반환될 데이터 건수를 예측한다.
↓
2. 예상 데이터 건수를 기반으로 실행 계획을 선택한다.
↓
3. 선택된 실행 계획이 실제 수행된다.
↓
4. 예상 값과 실제 값 차이가 크면 비효율이 발생하는 지 확인한다.
```

### **예시 코드**

```sql
-- 실행 계획 확인
EXPLAIN ANALYZE
SELECT
    o.order_id AS order_id,
    o.order_date,
    c.customer_id AS c_id,
    c.customer_name,
    c.city
FROM
    orders o
JOIN
    customers c ON o.customer_id = c.customer_id
WHERE
    o.customer_id = 12345
    AND o.order_date >= '2026-01-01';
```

```sql
-------------------------------------------------------------------------------------------------------------
 Nested Loop  (cost=0.14..27.02 rows=1 width=372) (actual time=0.023..0.023 rows=0.00 loops=1)
 #actual 항목과 비교해본다. 여기서는 어떠한 행도 실행되지 않았다.
   Buffers: shared hit=4
   ->  Seq Scan on orders o  (cost=0.00..18.85 rows=1 width=36) (actual time=0.023..0.023 rows=0.00 loops=1)
         Filter: ((order_date >= '2026-01-01'::date) AND (customer_id = '12345'::numeric))
         Rows Removed by Filter: 500
         Buffers: shared hit=4
   ->  Index Scan using pk_customers on customers c  (cost=0.14..8.16 rows=1 width=352) (never executed)
         Index Cond: (customer_id = '12345'::numeric)
         Index Searches: 0
 Planning Time: 0.045 ms
 Execution Time: 0.031 ms
(11 rows)
```

| 항목 | 질문 |
| --- | --- |
| `cost` | 플래너가 어느 계획을 더 저렴하다고 판단했는가? |
| `rows` | 예상 행 수는 얼마인가? |
| `actual rows` | 실제 반환된 행 수는 얼마인가? |
| `loops` | 해당 노드가 몇 번 반복되었는가? |
| `Buffers` | 캐시·디스크 블록을 얼마나 읽었는가? |
| `Rows Removed by Filter` | 읽은 뒤 조건에서 버린 행이 얼마나 되는가? |
| `actual time` | 이 값은 1회 반복당 시간인가? (`loops`를 곱해야 총 시간) |

> Rows Removed by Filter 값이 크다는 것은 데이터베이스가 많은 행을 읽어온 뒤, WHERE 조건을 만족하지 않아 상당수를 제거했다는 의미입니다. 즉, 조회한 데이터 대비 실제로 필요한 데이터의 비율이 낮아 비효율적인 스캔이 발생하고 있음을 나타낼 수 있습니다. 특히 Nested Loop Join이 사용되는 경우, 내부 테이블(Inner Table)을 반복적으로 탐색하면서 많은 행이 필터링되어 이 값이 크게 나타날 수 있습니다.

### **03. 주요 스캔 방식**

데이터베이스는 조건절의 선택 범위, 데이터의 분포, 인덱스 존재 여부, 테이블 크기 등을 종합적으로 고려하여 가장 효율적인 스캔 방식을 선택합니다.

| **방식** | **설명** |
| --- | --- |
| Seq Scan | 테이블의 모든 행을 처음부터 끝까지 순차적으로 읽는 방식입니다. 테이블 크기가 작거나 조회 대상 비율이 높을 때 유리합니다. |
| Index Scan | 인덱스에서 조건에 맞는 행의 위치를 찾은 후, 실제 테이블에서 해당 행을 조회하는 방식입니다. 적은 수의 행을 조회할 때 유리합니다. |
| Bitmap Index Scan + Bitmap Heap Scan | 인덱스를 이용해 조건에 맞는 행의 위치를 비트맵(Bitmap) 형태로 수집한 뒤, 실제 테이블을 물리적 순서에 가깝게 읽는 방식입니다. 중간 규모의 데이터를 조회하거나 다수의 행을 읽어야 할 때 유리합니다. |

> 인덱스가 있다고 해서 항상 Index Scan이 선택되는 것은 아닙니다. 예를 들어 전체 테이블의 약 80%를 조회해야 한다면, 인덱스를 반복적으로 탐색하는 것보다 테이블 전체를 순차적으로 읽는 Seq Scan이 더 효율적일 수 있습니다. 반대로 특정 주문 번호와 같이 소수의 행만 조회하는 경우에는 Index Scan이 일반적으로 더 빠릅니다.

### **04. 주요 JOIN 방식**

#### **학습 키워드**

> Nested Loop Join, Hash Join, Merge Join, Execution Plan, Optimizer

SQL 문은 동일해 보여도 데이터베이스 내부에서는 다양한 방식으로 JOIN이 수행될 수 있습니다.  쿼리 결과는 동일해보여도 실제 수행 방식은 다음과 같은 상황에 따라 달라질 수 있습니다.

- 데이터가 적은 경우
- 수백만 건의 데이터를 처리하는 경우
- 인덱스가 존재하는 경우
- 이미 정렬된 데이터인 경우

데이터베이스는 두 개 이상의 테이블을 JOIN할 때 데이터의 크기, 인덱스 유무, 통계 정보, 메모리 사용량 등을 고려하여 가장 적합한 JOIN 방식을 선택합니다. 주요 JOIN 방식은 크게 3가지로 이루어져 있습니다.

| **JOIN 방식** | **특징** | **주로 유리한 경우** |
| --- | --- | --- |
| Nested Loop | 반복 탐색 | 소량 조회, 인덱스 존재 |
| Hash Join | 해시 기반 매칭 | 대량 데이터, 동등 JOIN |
| Merge Join | 정렬 기반 병합 | 대량 데이터, 정렬된 입력 |

#### **Nested Loop Join**

Nested Loop Join은 한쪽 테이블(Outer Table)의 각 행에 대해 다른 테이블(Inner Table)을 반복적으로 탐색하며 매칭되는 데이터를 찾는 JOIN 방식입니다.

```text
Outer Table Row 1 → Inner Table 조회
Outer Table Row 2 → Inner Table 조회
Outer Table Row 3 → Inner Table 조회
...
고객 1 → 주문 검색
고객 2 → 주문 검색
고객 3 → 주문 검색
```

즉, 외부 테이블의 행 수만큼 내부 테이블에 대한 조회가 반복적으로 수행됩니다.

**특징**

- 작은 결과 집합을 조회할 때 효율적입니다.
- JOIN 컬럼에 Index가 존재하면 내부 테이블을 빠르게 탐색할 수 있어 성능이 우수합니다.
- **바깥쪽(선행) 테이블에서 꺼내올 행의 개수가 적으면 적을수록, 안쪽 장부를 뒤지러 가는 횟수 자체가 줄어들기 때문에"** 선행 테이블의 데이터 수가 적어야 성능이 좋다.
- 실행 계획에서 Loops 값이 큰 경우 성능 병목의 원인이 될 수 있습니다.

#### **Hash Join**

한쪽 테이블을 기반으로 메모리에 해시 테이블(Hash Table)을 생성한 뒤, 다른 테이블의 JOIN 키를 이용하여 빠르게 매칭하는 방식입니다.

```sql
Table A → Hash Table 생성
Table B → Hash Lookup 수행

원본 테이블 조회:
"고객 ID가 504번인 사람 어디 있지?" 하고 장부를 처음부터 훑거나 디스크를 읽으러 가야 합니다.

해시 테이블 조회:
"고객 ID가 504번이네? 해시 함수 계산해보니 5번 방이네!" 하고 메모리의 5번 방으로 한 번에 다이렉트 점프해서 데이터를 바로 꺼내옵니다.
```

- 동등 조건(=) JOIN에 최적화
- 대량 데이터 처리에 유리
- 충분한 메모리가 필요

> 해시 조인은 양쪽 테이블을 디스크에서 딱 한 번씩만 긁어와, 메모리 안에서 바로 매칭시켜버리기 때문에 대량 데이터 조인에서도 좋은 속도를 낼 수 있다.

#### **Merge Join**

Merge Join은 정렬된 두 입력 데이터를 순차적으로 비교하면서 매칭하는 방식입니다. Merge Join은 이미 정렬되어 있는 두 포인터를 각각 한 칸씩 뒤로 이동시키며 값이 일치하는지 비교하는 방식으로 동작합니다.

**포인터 A** (테이블 A 가리킴): [1, 3, 5, 7]

**포인터 B** (테이블 B 가리킴): [1, 2, 5, 6]

| **단계** | **포인터 A 값** | **포인터 B 값** | **비교 결과 및 액션** | **매칭 결과 (JOIN 성공)** |
| --- | --- | --- | --- | --- |
| **Step 1** | **1** | **1** | **값이 일치합니다.** 
두 값 모두 다음으로 이동합니다. | **1** |
| **Step 2** | **3** | **2** | **B의 값(2)이 더 작습니다.** 
더 작은 값을 가진 포인터 B를 다음으로 이동합니다. | (없음) |
| **Step 3** | **3** | **5** | **A의 값(3)이 더 작습니다.** 
더 작은 값을 가진 포인터 A를 다음으로 이동합니다. | (없음) |
| **Step 4** | **5** | **5** | **값이 일치합니다.** 
두 값 모두 다음으로 이동합니다. | **5** |
| **Step 5** | **7** | **6** | **B의 값(6)이 더 작습니다.** 
더 작은 값을 가진 포인터 B를 다음으로 이동합니다. | (없음) |
| **Step 6** | **7** | 종료 | **B 테이블의 데이터를 모두 읽었습니다.** 
더 이상 비교할 대상이 없으므로 조인을 종료합니다. | (종료) |

두 입력 테이블에서 매칭에 성공한 최종 데이터는 다음과 같습니다.

**1, 5**

예를 들어 수십 건의 데이터를 조회하는 경우에는 Nested Loop Join이 가장 효율적일 수 있지만, 수백만 건의 데이터를 JOIN하는 경우에는 Hash Join 또는 Merge Join이 더 유리할 수 있습니다.

만약 조인 조건이 부등호(`>`, `<`, `BETWEEN` 등 Non-Equi Join)라면 단순히 한 칸씩 전진하면서 일치 여부를 따지는 이 Merge 알고리즘을 그대로 적용하기 어렵습니다. 그래서 Merge Join(Sort Merge Join)은 실무에서 대부분 **`=`** **조건으로 대량 데이터를 조인할 때** 사용됩니다.

✅ Hash Join은 메모리 사용량의 영향을 크게 받습니다.
✅ Nested Loop Join은 인덱스 존재 여부가 매우 중요합니다.
✅ Merge Join은 이미 정렬된 입력일 때 큰 장점을 가집니다.

### **05. 안전한 쿼리 개선 원칙**

쿼리 성능이 느리다고 해서 즉시 SQL 문을 수정하는 것은 바람직하지 않습니다.  데이터베이스에서 먼저 쿼리에 대한 진단을 실행한 후, 원인 분석과 함께 계획(Execution Plan)하는 것이 중요합니다.

```sql
문제 발견
    ↓
실행 계획 확인
    ↓
원인 분석
    ↓
튜닝 적용 여부
```

#### **필요한 컬럼만 조회하기**

```sql
SELECT *
FROM customers;

SELECT
    customer_id,
    customer_name
FROM customers;
```

#### **JOIN/IN/EXISTS로 필터링**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT c.customer_id, c.customer_name
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.customer_id
WHERE o.order_date > '2026-01-01';

EXPLAIN (ANALYZE, BUFFERS)
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE customer_id IN (
    SELECT customer_id FROM orders o WHERE o.order_date > '2026-01-01'
);

EXPLAIN (ANALYZE, BUFFERS)
SELECT c.customer_id, c.customer_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1 FROM orders AS o
    WHERE o.customer_id = c.customer_id AND o.order_date > '2026-01-01'
);
```

```sql
                                                        QUERY PLAN
---------------------------------------------------------------------------------------------------------------------------
 Hash Join  (cost=13.60..31.50 rows=197 width=234) (actual time=0.042..0.078 rows=112.00 loops=1)
   Hash Cond: (o.customer_id = c.customer_id)
   Buffers: shared hit=6
   ->  Seq Scan on orders o  (cost=0.00..17.38 rows=197 width=16) (actual time=0.007..0.027 rows=112.00 loops=1)
         Filter: (order_date > '2026-01-01'::date)
         Rows Removed by Filter: 388
         Buffers: shared hit=4
   ->  Hash  (cost=11.60..11.60 rows=160 width=234) (actual time=0.032..0.032 rows=200.00 loops=1)
         Buckets: 1024  Batches: 1  Memory Usage: 18kB
         Buffers: shared hit=2
         ->  Seq Scan on customers c  (cost=0.00..11.60 rows=160 width=234) (actual time=0.002..0.012 rows=200.00 loops=1)
               Buffers: shared hit=2
 Planning Time: 0.051 ms
 Execution Time: 0.091 ms
(14 rows)

                                                        QUERY PLAN
---------------------------------------------------------------------------------------------------------------------------
 Hash Right Semi Join  (cost=13.60..33.65 rows=158 width=234) (actual time=0.036..0.069 rows=88.00 loops=1)
   Hash Cond: (o.customer_id = c.customer_id)
   Buffers: shared hit=6
   ->  Seq Scan on orders o  (cost=0.00..17.38 rows=197 width=16) (actual time=0.004..0.022 rows=112.00 loops=1)
         Filter: (order_date > '2026-01-01'::date)
         Rows Removed by Filter: 388
         Buffers: shared hit=4
   ->  Hash  (cost=11.60..11.60 rows=160 width=234) (actual time=0.030..0.030 rows=200.00 loops=1)
         Buckets: 1024  Batches: 1  Memory Usage: 18kB
         Buffers: shared hit=2
         ->  Seq Scan on customers c  (cost=0.00..11.60 rows=160 width=234) (actual time=0.002..0.011 rows=200.00 loops=1)
               Buffers: shared hit=2
 Planning Time: 0.051 ms
 Execution Time: 0.079 ms
(14 rows)

                                                        QUERY PLAN
---------------------------------------------------------------------------------------------------------------------------
 Hash Right Semi Join  (cost=13.60..33.65 rows=158 width=234) (actual time=0.036..0.068 rows=88.00 loops=1)
   Hash Cond: (o.customer_id = c.customer_id)
   Buffers: shared hit=6
   ->  Seq Scan on orders o  (cost=0.00..17.38 rows=197 width=16) (actual time=0.005..0.022 rows=112.00 loops=1)
         Filter: (order_date > '2026-01-01'::date)
         Rows Removed by Filter: 388
         Buffers: shared hit=4
   ->  Hash  (cost=11.60..11.60 rows=160 width=234) (actual time=0.030..0.030 rows=200.00 loops=1)
         Buckets: 1024  Batches: 1  Memory Usage: 18kB
         Buffers: shared hit=2
         ->  Seq Scan on customers c  (cost=0.00..11.60 rows=160 width=234) (actual time=0.002..0.011 rows=200.00 loops=1)
               Buffers: shared hit=2
 Planning Time: 0.061 ms
 Execution Time: 0.079 ms
(14 rows)
```

실행 계획을 해석하려면 아래에서 위로 진행됨을 이해해야 한다.

```sql
[1단계] Seq Scan on customers c   (고객 테이블 200건 풀스캔)
   ↓
[2단계] Hash                      (읽어온 고객 200건으로 메모리에 해시 사물함 18kB 생성)
   ↓
[3단계] Seq Scan on orders o      (주문 테이블 500건 풀스캔 후 날짜 조건 필터링 -> 112건 남김)
   ↓
[4단계] Hash Join                 (남은 주문 112건을 들고 해시 사물함에서 짝맞추기 매칭)
```

즉, Hash Join이라는 루트 노드를 완성하기 위해서는 두 개의 자식 노드가 필요로 하다.

### 2. 세 쿼리의 동작 차이

`JOIN` (조인)

- 두 테이블을 물리적으로 이어 붙여 새로운 곱(카디널리티)을 생성합니다.
- 고객 정보 옆에 주문 정보를 함께 보고 싶을 때 쓰는 것이 정석입니다.
- 단순히 "해당하는 고객만 추려내기(필터링)" 위해 쓰면 행이 뻥튀기되므로, 이를 막으려면 억지로 `SELECT DISTINCT`나 `GROUP BY`를 추가해야 하고 이는 불필요한 정렬/중복제거 연산 비용을 유발합니다.

`IN (서브쿼리)`

- 조건에 맞는 `customer_id` 목록(예: `[A, A, A, B]`)을 서브쿼리로 가져온 뒤, `c.customer_id IN (...)` 형태로 대조합니다.
- `orders` 테이블에 A가 100번 등장해도 `IN` 조건은 단지 "A가 목록에 포함되어 있는가?"만 검사하므로 고객 A는 단 **1번만 출력**됩니다.

`EXISTS (상관 서브쿼리)`

- 고객 테이블의 각 행마다 주문 테이블을 확인하며, 조건을 만족하는 주문이 딱 1건이라도 발견되는 즉시 참(True)으로 판단하고 조기 종료(Short-Circuit)합니다.
- A의 주문이 수천 건 있어도 1건만 발견하면 뒤쪽을 더 볼 필요 없이 바로 고객 A를 결과에 포함시키므로 중복이 전혀 발생하지 않습니다.

### 실무 가이드라인

- **"주문 데이터의 컬럼(주문번호, 주문금액 등)도 함께 SELECT 해야 하는가?"**

   `JOIN`을 사용합니다.

- **"주문 테이블은 조건 확인용일 뿐이고, 순수하게 고객 목록만 1인당 1행으로 필요한가?"**

   `EXISTS` 또는 `IN` (Semi-Join)을 사용해야 중복 버그와 불필요한 `DISTINCT` 연산을 방지할 수 있습니다.

JOIN으로 바꾸면 한 고객의 주문 수만큼 고객 행이 반복될 수 있습니다. 따라서 서브쿼리를 무조건 JOIN으로 바꾸지 않고 결과의 의미와 그레인을 먼저 확인합니다.

#### **OR/ IN/ UNION**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, customer_name, country
FROM customers
WHERE country = 'South Korea' or country = 'United States'

EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, customer_name, country
FROM customers
WHERE country IN ('South Korea', 'United States');

EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, customer_name, country
FROM customers
WHERE country ='South Korea'

UNION

SELECT customer_id, customer_name, country
FROM customers
WHERE country ='United States';
```

> OR을 항상 UNION으로 바꾸는 것은 항상 최적화 규칙이 아닙니다. 결과 중복 여부와 실제 실행 계획을 비교해야 합니다.

### 1. 동일 컬럼 조건일 때 (`OR` vs `IN`)

예시는 모두 **`country`****라는 동일한 컬럼**을 대상으로 합니다.

```sql
-- 1. OR
WHERE country = 'South Korea' OR country = 'United States'

-- 2. IN
WHERE country IN ('South Korea', 'United States')
```

- **옵티마이저의 처리**:

  최신 데이터베이스(PostgreSQL 등)는 동일 컬럼에 대한 `OR` 조건을 내부적으로 파싱할 때 `IN`과 동일한 형태로 자동 변환하여 처리합니다.

- **실행 계획**:

  `country`에 인덱스가 있다면 둘 다 **`Bitmap Or`** 또는 `Index Scan (country = ANY(...))`을 사용하여 단 한 번의 테이블 탐색으로 깔끔하게 처리합니다.

### 2. 왜 `UNION`으로 바꾸는 것이 독이 될 수 있을까?

```sql
-- 3. UNION
SELECT customer_id, customer_name, country FROM customers WHERE country = 'South Korea'
UNION
SELECT customer_id, customer_name, country FROM customers WHERE country = 'United States';
```

1. **불필요한 중복 제거 비용 (****`Sort`** **/** **`Hash Unique`****)**
   - `UNION`은 두 결과를 합친 뒤 **중복된 행을 제거**하기 위해 전체 데이터를 메모리/디스크에서 정렬(Sort)하거나 **해시(Hash)** 연산을 수행합니다.
   - `country` 조건은 서로 겹칠 수가 없는데도(한 행의 국가는 한국이면서 동시에 미국일 수 없음), DB는 그것을 모르기 때문에 비싼 중복 제거 작업을 헛되이 수행합니다. (굳이 합치려면 중복 검사를 건너뛰는 `UNION ALL`을 써야 합니다.)
2. **테이블 다중 스캔**
   - `OR`나 `IN`은 테이블/인덱스를 한 번만 훑고 지나가지만, `UNION`은 위 쿼리와 아래 쿼리를 독립적으로 2번 실행하므로 I/O 횟수가 늘어납니다.

### 3. 그렇다면 "OR을 UNION ALL로 바꾸는 튜닝"은 언제 쓰는가?

**서로 다른 인덱스를 타야 하는 복수 컬럼 조건**일 때만 유효합니다.

```sql
-- 나쁜 예: 인덱스가 각각 있어도 OR 때문에 전체 풀스캔(Seq Scan)이 발생할 수 있음
SELECT * FROM customers
WHERE customer_name = 'Lee' OR phone_number = '010-1234-5678';
```

- `customer_name` 인덱스와 `phone_number` 인덱스가 따로 있을 때, 옵티마이저가 두 인덱스를 합치지 못하고 테이블 전체를 읽는 실수를 할 때가 있습니다.
- 이때 아래처럼 `UNION ALL`로 쪼개주면 각각의 인덱스를 완벽하게 탈 수 있습니다.

```sql
-- 튜닝: 각자 인덱스를 확실하게 태우고 합침 (중복 가능성이 없다면 UNION ALL)
SELECT * FROM customers WHERE customer_name = 'Lee'
UNION ALL
SELECT * FROM customers WHERE phone_number = '010-1234-5678' AND customer_name <> 'Lee';
```

### 핵심 정리

- **동일 컬럼 비교**: 가독성과 플래너 처리가 모두 뛰어난 `IN`을 사용하는 것이 가장 이상적입니다.
- **`UNION`** **vs** **`UNION ALL`**: 중복 제거가 필요 없다면 비용이 큰 `UNION` 대신 반드시 `UNION ALL`을 사용해야 합니다.
- **규칙 맹신 금지**: 무조건 `UNION`으로 쪼개기보다, 먼저 `EXPLAIN`을 돌려 옵티마이저가 인덱스를 잘 조합(Bitmap Or 등)하고 있는지 확인하는 것이 우선입니다.

### **06. 통계와 유지보수**

```sql
ANALYZE orders;
```

ANALYZE는 데이터 분포 통계를 수집하여 플래너가 예상 행 수와 비용을 계산하도록 돕습니다.

```sql
VACUUM orders;
```

VACUUM은 PostgreSQL의 업데이트·삭제 과정에서 생긴 불필요한 행 버전을 정리하고 재사용할 수 있도록 합니다. 일반적인 환경에서는 autovacuum이 이를 자동 수행합니다.

실습 환경(OneCompiler 등)에서 데이터를 대량으로 넣고 `EXPLAIN`을 돌렸을 때 플래너의 예상치(`rows`)와 실제 결과(`actual rows`)가 크게 다르다면, 쿼리 직전에 `ANALYZE orders;`를 먼저 실행해 주면 옵티마이저가 현실적인 판단을 내립니다. 보통 두 작업을 묶어 `VACUUM ANALYZE orders;` 형태로 한 번에 실행하기도 합니다.

1. **대량 배치(Batch) 작업 직후**
   - 한 번에 수십만~수백만 건의 데이터를 대량으로 밀어 넣었거나(`INSERT`), 오래된 로그 데이터를 대량 삭제(`DELETE`)한 직후
   - `autovacuum`이 감지하고 돌 때까지 시간 차(Delay)가 발생하므로, 그 틈에 들어오는 일반 쿼리들이 엉뚱한 실행 계획을 타지 않도록 **배치 스크립트 맨 끝에** **`ANALYZE 테이블명;`****을 명시적으로 추가**합니다.
2. **운영 DB 마이그레이션 / 초기 테이블 구축 직후**
   - 서비스 오픈이나 DB 이관 직후, 덤프 데이터를 복원(Restore)한 직후에는 통계 정보가 전혀 없거나 낡아 있으므로 전체 DB를 대상으로 `ANALYZE`를 수동 실행합니다.
3. **테스트/실습 환경 (지금 같은 환경)**
   - OneCompiler나 로컬 테스트 환경에서는 짧은 시간 안에 테이블을 만들고 더미 데이터를 넣은 뒤 바로 `EXPLAIN`을 확인합니다.
   - `autovacuum`이 돌 여유가 없기 때문에 옵티마이저가 갱신된 통계를 바로 알 수 있도록 수동으로 실행해 주는 것이 좋습니다.
