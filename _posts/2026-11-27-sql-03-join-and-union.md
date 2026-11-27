---
title: "SQL 핵심 정리 (3) — 테이블 결합 (JOIN과 UNION)"
categories: [SQL, 개념 정리]
subcategory: SQL 핵심
subcategory_tag: sql-core
tags: [sql, join, union, rdbms, query]
description: "INNER/LEFT/RIGHT/FULL/CROSS/SELF JOIN과 UNION·UNION ALL의 동작 차이 및 실무 활용법을 정리한다."
---

### **학습 주제**

| **학습 주제** | **세부 주제** | **학습 키워드** |
| --- | --- | --- |
| 테이블 결합 | 일반 JOIN | INNER, LEFT, RIGHT, FULL OUTER JOIN |
|  | 특수 JOIN | CROSS JOIN, SELF JOIN |
|  |  |  |
|  | 집합 연산 | UNION, UNION ALL, INTERSECT, EXCEPT |

### **학습 목표**

- 분석 목적에 맞는 JOIN의 유형을 이해하고 선택할 수 있습니다.
- 테이블을 연결할 때 중간 테이블이 필요한 이유를 설명할 수 있습니다.
- JOIN 후에 결합한 테이블의 행의 숫자가 증가한/감소한 이유를 진단할 수 있습니다.
- JOIN과 집합 연산의 차이를 구분할 수 있습니다.

### **01. 테이블 관계**

#### **학습 키워드**

> 1:N N:M 1:1 관계

여러 테이블 사이를 결합할 때 가장 중요한 부분은 '테이블 간 관계(Table Relationship)'를 이해하는 것입니다. 데이터베이스에서 테이블은 크게 3가지 관계로 이루어져 있습니다.

![image](/assets/img/posts/sql-03-join-and-union/img-01.png)

그레인(Grain)은 결과 데이터가 표현하는 최소 단위를 의미합니다. 예를 들어 고객 테이블의 그레인은 고객 1명당 1행이고, 주문 테이블의 그레인은 주문 1건당 1행입니다.

- **일대다 관계 (1:N):** 한쪽 테이블의 행 하나가 다른 쪽 테이블의 여러 행와 연결되는 구조입니다. 예를 들어 고객(1)와 주문(N) 관계로 한 명의 고객은 여러 건의 주문을 생성할 수 있습니다.
- **다대다 관계 (N:M)**: 양쪽 테이블의 행이 서로의 테이블의 여러 개 행과 연결될 수 있는 구조입니다. 관계형 데이터베이스에서는 N:M 관계를 직접 연결할 수 없으므로 두 테이블 사이에 연결 테이블을 반드시 두어야 합니다. 예를 들어, 학생(N)과 과목(M) 관계로 학생 한 명은 여러 과목을 수강할 수 있고, 과목 하나에는 여러 학생이 수강할 수 있으므로 중간에 수강이라는 테이블을 만들어서 학생_ID와 과목_ID를 가져와 저장합니다.
- **일대일 관계 (1:1):** 한쪽 테이블의 행 하나가 다른 쪽 테이블의 행 하나와 정확히 연결되는 구조입니다. 이러한 1:1 관계를 만드는 이유는 보안상의 이유로 테이블을 분리하거나 한 테이블의 열(Column)이 너무 많을 때 사용합니다.  예를 들어, 회원 테이블에는 로그인 정보(아이디, 비밀번호)를 두고, 회원 상세정보 테이블에는 주소, 전화번호 등을 따로 격리하여 1:1로 매칭합니다.

```sql
customers 1 ── N orders
orders    1 ── N order_items
products  1 ── N order_items
```

![image](/assets/img/posts/sql-03-join-and-union/img-02.png)

- **다대다(M:N) 해소**:

  하나의 주문에 여러 상품이 들어가고, 하나의 상품이 여러 주문에 들어갈 수 있으므로 본래 **`ORDERS`****와** **`PRODUCTS`****는 N:M 관계**입니다.
이를 관계형 데이터베이스에서 처리하기 위해 중간에 **`ORDER_ITEMS`****라는 교차/매핑 테이블을 두어** **`1:N`** **두 개로 분해**한 형태입니다.

- **외래키(FK) 연결 흐름**:
  - `ORDERS`는 `customer_id`를 외래키로 가집니다.
  - `ORDER_ITEMS`는 복합적인 정보를 담기 위해 `order_id`와 `product_id`를 외래키로 참조합니다.

> 분석 작업을 수행할 때는 단순히 어떤 테이블이 연결되는지만 이해하는 것이 아니라, JOIN 이후 결과 데이터의 그레인(Grain)이 어떻게 변하는지 함께 고려해야 합니다. 특히 1:N 관계에 JOIN을 수행하면 행 수(Row Count)가 증가할 수 있으므로 결과 데이터의 단위를 항상 확인해야 합니다.

방금 보신 다이어그램 속 테이블들을 예로 들면 각 테이블의 그레인은 다음과 같습니다.

- **`CUSTOMERS`** **테이블**: 1줄 = **고객 1명**
- **`ORDERS`** **테이블**: 1줄 = **주문 1건**
- **`ORDER_ITEMS`** **테이블**: 1줄 = **주문서 속 상품 품목 1개**

실제 쇼핑 상황을 떠올려보겠습니다.

- 철수(`customer_id: 1`)라는 고객이 있습니다.
- 철수는 어제 **주문 A**를 했고, 오늘 **주문 B**를 했습니다. (1 : 2 관계)
- 주문 A에서는 **키보드, 마우스** 2개를 샀습니다. (1 : 2 관계)

이 상태에서 테이블들을 그냥 `JOIN`해버리면 데이터가 어떻게 변할까요?

#### 1. `CUSTOMERS` 테이블만 볼 때 (그레인: 고객 1명)

철수

- **결과: 딱 1줄**입니다. 철수 한 사람의 정보만 담겨 있습니다.

#### 2. `CUSTOMERS`와 `ORDERS`를 조인할 때 (그레인: 주문 1건)

```sql
SELECT c.customer_name, o.order_id
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id;
```

| **customer_name** | **order_id** |
| --- | --- |
| 철수 | 주문 A |
| 철수 | 주문 B |

- **결과: 2줄**로 늘어났습니다.
- 이제 이 테이블의 한 줄은 '고객 1명'이 아니라 '철수가 한 주문 1건'으로 그레인이 바뀐 것입니다.

#### 3. 여기에 `ORDER_ITEMS`까지 조인할 때 (그레인: 주문 품목 1개)

```sql
SELECT c.customer_name, o.order_id, i.product_name
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items i ON o.order_id = i.order_id;
```

| **customer_name** | **order_id** | **product_name** |
| --- | --- | --- |
| 철수 | 주문 A | 키보드 |
| 철수 | 주문 A | 마우스 |
| 철수 | 주문 B | 모니터 |

- **결과: 3줄**로 더 늘어났습니다.
- 이제 데이터 1줄은 '주문서에 들어있는 상품 1개'가 되었습니다.

### 왜 분석할 때 그레인을 확인하지 않으면 위험할까?

"철수의 총 결제 금액"을 구해야 하는 상황을 가정해보겠습니다.

- 주문 A의 총금액은 **10만 원**이었습니다.
- 주문 B의 총금액은 **20만 원**이었습니다.
- 정상적인 철수의 총 주문 금액은 **30만 원**이어야 합니다.

그런데 분석가가 상품명도 같이 보고 싶다고 무심코 `ORDER_ITEMS`까지 1:N 조인을 걸어버린 뒤 `SUM(o.total_amount)`을 계산하면 어떻게 될까요?

| **customer_name** | **order_id** | **product_name** | **order.total_amount** |
| --- | --- | --- | --- |
| 철수 | 주문 A | 키보드 | 100,000 |
| 철수 | 주문 A | 마우스 | **100,000 (중복 발생!)** |
| 철수 | 주문 B | 모니터 | 200,000 |

- 주문 A에 상품이 2개 들어있었기 때문에 주문 A의 행이 2개로 복사(증폭)됩니다.
- 이 상태로 합계(`SUM`)를 내면 10만 원이 두 번 더해져서 **40만 원이라는 잘못된 분석 결과**가 도출됩니다.

![image](/assets/img/posts/sql-03-join-and-union/img-03.png)

#### **02. INNER JOIN**

INNER JOIN은 가장 자주 사용하는 조인 중 하나로, 두 테이블에서 공통된 값이 존재하는 행만 결합하여 조회하는 교집합 방식의 JOIN입니다. 예를 들어 고객 정보는 고객 테이블에 저장하고, 주문 정보는 주문 테이블에 저장할 수 있습니다. 이때 고객번호를 기준으로 두 테이블을 연결하면 특정 고객의 주문 내역을 함께 조회할 수 있습니다.

#### **예시 코드**

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    o.order_date,
    o.amount
FROM customers AS c
INNER JOIN orders AS o
    ON o.customer_id = c.customer_id;
```

> 해당 쿼리는 최소 1회 이상 주문한 고객, 즉 order_id가 존재하는 고객만 결과에 포함합니다. 따라서 주문 이력이 없는 고객은 조회 결과에서 제외됩니다. 이때 결과 데이터의 그레인(Grain)은 고객별 주문 1건당 1행입니다. 즉, 한 고객이 여러 번 주문했다면 해당 고객은 주문 건수만큼 여러 행으로 나타납니다.

```sql
SELECT *
FROM orders
JOIN customers
USING (customer_id);
```

> Snowflake는 동일한 이름의 컬럼을 기준으로 JOIN할 경우 USING 구문을 지원합니다. USING을 사용하면 JOIN 키가 결과에 한 번만 표시되어 쿼리를 더 간결하게 작성할 수 있습니다. 만약 서로 다른 이름의 컬럼을 연결해야 하는 경우에는 ON 절을 사용해야 합니다.

### **03. OUTER JOIN**

#### **학습 키워드**

> LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN

OUTER JOIN은 두 테이블을 연결할 때, 매칭되는 조건이 없더라도 한쪽 또는 양쪽 테이블의 모든 행을 보존하여 결과에 포함하는 조인 방식입니다. 매칭되는 데이터가 없는 빈칸은 NULL로 채워집니다. LEFT JOIN 과 RIGHT JOIN 역시 OUTER JOIN의 한 종류입니다.

#### **LEFT JOIN**

#### **예시 코드**

```sql
-- 고객을 기준으로 모든 주문 정보를 조회, 만약 주문 내역이 없으면 NULL로 반환
SELECT c.customer_id, c.customer_name, o.order_id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id;
```

#### **RIGHT JOIN**

#### **예시 코드**

```sql
-- 고객 정보가 존재하지 않는 주문 찾기
SELECT o.order_id, o.customer_id
FROM customers AS c
RIGHT JOIN orders AS o ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

> RIGHT JOIN은 테이블 순서를 바꾼 LEFT JOIN으로 표현할 수 있습니다. 실무에서는 RIGHT JOIN보다 동일한 결과를 LEFT JOIN으로 표현할 수 있기 때문에 SQL  가이드에서도 LEFT JOIN사용을 권장하는 경우가 많습니다.

#### **FULL OUTER JOIN**

#### **예시 코드**

```sql
-- 고객과 주문 정보 모두 존재하는 데이터 조회
SELECT COALESCE(c.customer_id, o.customer_id) AS integrated_customer_id, c.customer_name, o.order_id
FROM customers AS c
FULL OUTER JOIN orders AS o ON c.customer_id = o.customer_id;
```

```sql
-- 고객이 존재하지 않거나 주문이 존재하지 않는 데이터 조회
SELECT COALESCE(c.customer_id, o.customer_id) AS integrated_customer_id, c.customer_name, o.order_id
FROM customers AS c
FULL OUTER JOIN orders AS o ON c.customer_id = o.customer_id
WHERE c.customer_id IS NULL
OR o.customer_id IS NULL
```

> FULL OUTER JOIN은 양쪽의 미매칭 행을 모두 보존합니다.
양쪽 테이블을 대조하면서 **"어느 한쪽에만 누락된 데이터가 있는지 양방향으로 검증할 때"** 주로 사용합니다.

### **04. 다중 JOIN**

#### **학습 키워드**

> customers, orders, order_items, products

다중 JOIN은 하나의 SELECT 문에서 3개 이상의 테이블을 연결하여 데이터를 조회하는 방식입니다.

실무에서는 하나의 테이블만으로 원하는 정보를 모두 조회하기 어려운 경우가 많으며, 완성된 분석 데이터를 만들기 위해 여러 테이블을 순차적으로 JOIN하는 작업이 자주 발생합니다. 이때는 각 테이블이 어떤 키로 연결되는지, 그리고 JOIN을 거칠 때 결과의 행 수와 그레인(Grain)이 어떻게 달라지는지를 함께 확인하는 것이 중요합니다.

#### **예시 코드**

```sql
-- 각 주문별 고객명, 상품명, 수량, 단가 및 항목별 총액(수량*단가)을
-- 주문 ID와 상품 ID 순으로 정렬하여 조회
SELECT o.order_id, c.customer_name, p.product_name, oi.quantity, oi.unit_price, oi.quantity * oi.unit_price AS line_amount
FROM orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
JOIN order_items AS oi ON oi.order_id = o.order_id
JOIN products AS p ON p.product_id = oi.product_id
ORDER BY o.order_id, p.product_id;
```

> 데이터 결과 크기가 작은 테이블을 먼저 조인하는 것이 좋습니다. 조회 대상이 크게 줄어드는 조건을 최대한 이른 단계에서 적용해 처리해야 할 데이터 양을 줄이는 것이 쿼리 성능에 도움이 될 수 있습니다.

Snowflake는 Query Optimizer가 JOIN 순서를 자동으로 최적화합니다. 따라서 사용자가 JOIN 순서를 직접 조정하는 것보다, 불필요한 컬럼을 줄이고 WHERE 조건을 명확하게 작성하는 것이 성능 향상에 더 효과적입니다.

### **05. SELF JOIN**

#### **학습 키워드**

> SELF JOIN

SELF JOIN은 하나의 테이블을 마치 서로 다른 두 개의 테이블처럼 사용하여 각각 별칭(Alias)을 붙여 연결하는 방식입니다.

주로 동일한 테이블 안에서 상하 관계, 선후 관계, 또는 데이터 간 비교가 필요할 때 사용합니다. 대표적으로 직원과 관리자처럼 계층 구조를 표현하는 조직도, 상위·하위 카테고리 관계, 이전·다음 데이터 비교 등에 활용할 수 있습니다.

#### **예시 코드**

```sql
-- 각 사원의 "이름"과 그 사원의 "직속 상사 이름"을 조회, 상사가 없을 경우 NULL로 표시
SELECT e.emp_name AS employee_name, m.emp_name AS manager_name
FROM employees AS e
LEFT JOIN employees AS m ON m.emp_id = e.manager_id;
```

### **06. CROSS JOIN**

#### **학습 키워드**

> CROSS JOIN

CROSS JOIN은 두 테이블의 모든 행을 서로 조합하여 결과를 만드는 JOIN 방식입니다. 예를 들어 A 테이블에 8개의 행, B 테이블에 7개의 행이 있다면 결과는 8 × 7 = 56개의 행이 생성됩니다.

CROSS JOIN은 날짜 테이블(Calendar Table) 생성, 시뮬레이션 데이터 생성, 모든 조합 생성과 같은 특수한 경우에 의도적으로 사용하기도 합니다. 다만 결과 행 수가 급격하게 증가할 수 있으므로 사용 전에 예상 행 수를 계산하는 습관이 중요합니다.

두 테이블의 모든 조합이 만들어지면 결과 행 수는 카테시안 곱(Cartesian Product), 즉 각 테이블의 행 수를 곱한 만큼 증가합니다. 따라서 테이블의 크기가 조금만 커져도 수백만 개 이상의 행이 생성되어 쿼리 성능에 큰 부담을 줄 수 있습니다.

#### **예시 코드**

```sql
-- 모든 고객 × 모든 상품 조합하는 쿼리
SELECT c.customer_id, p.product_id
FROM customers AS c
CROSS JOIN products AS p;
```

### **07. 집합 연산**

#### **학습 키워드**

> UNION, UNION ALL, INTERSECT, EXCEPT

SQL의 집합 연산은 두 개 이상의 SELECT 결과를 하나의 결과로 결합하거나 비교할 때 사용하는 연산입니다. 집합 연산을 사용하려면 각 SELECT문의 컬럼 개수가 같아야 하며, 같은 위치에 있는 컬럼의 데이터 타입도 서로 일치해야 합니다. 대표적인 집합 연산 구문으로는 UNION, UNION ALL, INTERSECT, EXCEPT가 있습니다.

#### **UNION ALL/ UNION**

UNION ALL: 두 조회 결과를 하나로 합치지만, 중복된 행을 제거하지 않고 모두 유지합니다.

UNION: 두 조회 결과를 하나로 합치면서 중복된 행을 제거합니다.

#### **예시 코드**

```sql
-- UNION을 활용한 데이터 결합
SELECT customer_id, customer_name, country
FROM customers
WHERE country = 'South Korea'
UNION
SELECT customer_id, customer_name, country
FROM customers
WHERE country = 'United States';
-- UNION ALL를 활용한 데이터 결합
SELECT customer_id, customer_name, country
FROM customers
WHERE country = 'South Korea'
UNION ALL
SELECT customer_id, customer_name, country
FROM customers
WHERE country = 'United States';
-- IN을 활용한 데이터 결합
SELECT customer_id, customer_name, country
FROM customers
WHERE country IN ('South Korea', 'United States')
```

> 동일한 테이블에서 특정 조건만 결합하는 경우에는 IN이 더 간결할 수 있습니다. 반면 UNION은 서로 다른 조건, 서로 다른 테이블 또는 서로 다른 조회 결과를 결합할 때 적합합니다.

#### 1. 중복 제거 (DISTINCT 자동 수행 여부)

- **`INTERSECT`** **/** **`EXCEPT`**: 기본적으로 결과에서 중복을 완전히 제거(`DISTINCT`)합니다. (중복을 유지하려면 `ALL`을 붙여야 함)
- **`JOIN`**: 1:N 관계인 경우 중복 행이 그대로 늘어납니다(카디널리티 증가). 따라서 `JOIN`으로 집합 연산을 흉내 내려면 `DISTINCT`를 명시적으로 붙여주어야 합니다.

#### 2. `NULL` 값의 처리 방식

- **`JOIN`**: SQL 표준에서 `NULL = NULL`은 거짓(False/Unknown)으로 평가되므로 조인 조건(`ON A.id = B.id`)에서 **NULL끼리는 매칭되지 않고 버려집니다.**
- **`INTERSECT`** **/** **`EXCEPT`**: 집합 연산자는 **NULL과 NULL을 서로 같은 값(동일한 데이터)으로 취급**하여 교집합이나 차집합 연산에 포함시킵니다.

#### 3. 행 전체 비교의 편리함

- 테이블에 컬럼이 수십 개 있을 때 "두 테이블에서 모든 컬럼 값이 완벽하게 일치하는 행" 또는 "조금이라도 값이 바뀐 행"을 찾으려 한다면:
  - **`JOIN`**: `ON A.col1 = B.col1 AND A.col2 = B.col2 AND ...` 처럼 모든 컬럼을 일일이 적어야 하고, 컬럼에 NULL이 있으면 `IS NOT DISTINCT FROM` 같은 복잡한 조건 처리가 필요합니다.
  - **`EXCEPT`**: 그냥 `SELECT * FROM A EXCEPT SELECT * FROM B` 한 줄로 테이블 전체 행 단위 변경 사항(Diff)을 즉시 찾아낼 수 있습니다.
