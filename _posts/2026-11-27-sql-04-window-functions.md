---
title: "SQL 핵심 정리 (4) — 윈도우 함수 (Window Functions)"
categories: [SQL, 개념 정리]
subcategory: SQL 핵심
subcategory_tag: sql-core
tags: [sql, window-function, partition-by, rank, query]
description: "ROW_NUMBER, RANK, DENSE_RANK, LAG/LEAD, 이동 집계 등 분석 쿼리의 핵심인 윈도우 함수를 정리한다."
---

### **학습 주제**

| **학습 주제** | **세부 주제** | **학습 키워드** |
| --- | --- | --- |
| 윈도우 함수 | 윈도우 함수 기초 | OVER, PARTITION BY, ORDER BY |
|  | 그룹 내 순위 비교 | ROW_NUMBER, RANK, DENSE_RANK, NTILE |
|  | 이전·다음 값 | LAG, LEAD |
|  | 누적·이동 계산 | SUM() OVER, AVG() OVER, ROWS BETWEEN |

### **학습 목표**

```py
1. GROUP BY와 WINDOW함수의 결과 차이를 설명할 수 있습니다.

2. 그룹별 순위 및 순서를 WINDOW함수를 통해 계산할 수 있습니다.

3. 이전 주문·이전 달 매출을 LAG로 가져올 수 있습니다.

4. 월별 누적 매출과 3개월 이동평균을 WINDOW함수로 계산할 수 있습니다.
```

### **00. 학습 콘텐츠**

> 01. WINDOW 함수란?
02. GROUP BY vs WINDOW 함수
03. 순위 함수
04. LAG와 LEAD
05. 월별 누적·이동 계산
06. 연습 문제
07. 문제 해설
08. 실습 과제

### **01. WINDOW 함수란?**

#### **학습 키워드**

> WINDOW함수

WINDOW함수는 원본 데이터의 각 행을 유지한 상태에서, 다른 행들을 함께 참조하여 집계, 순위 계산, 전후 행 비교 등의 분석을 수행하는 함수입니다. 집계 결과를 얻을수 있으면서도 원본 데이터를 동시에 확인할 수 있어 분석 업무에서 매우 자주 활용됩니다.

일반적인 문법 구조는 다음과 같습니다.

```sql
SELECT
	함수명(인자) OVER (
		[PARTITION BY 파티션 기준 컬럼]
		[ORDER BY 정렬 기준 컬럼]
		[ROWS 또는 RANGE 범위 지정] ) AS 별칭
FROM 테이블명;
```

각 함수에서 쓰이는 구문은 다음과 같은 의미를 가집니다.

- OVER: 윈도우 함수를 사용하기 위한 핵심 구문으로, 함수가 어떤 데이터 범위를 기준으로 계산할지 정의합니다. 그냥 사용할 수도 있지만,PARTITION BY, ORDER BY, 윈도우 프레임 등을 OVER 안에 지정할 수 있습니다.
- PARTITION BY: 데이터를 특정 기준으로 그룹처럼 나누는 역할을 합니다. GROUP BY와 비슷하지만, 여러 행을 하나로 합치지 않고 원본 행을 유지한 상태에서 그룹을 구분한다는 차이가 있습니다.
- ORDER BY: 각 파티션 내부에서 행의 순서를 지정합니다. RANK, ROW_NUMBER와 같은 순위 함수나 누적 합계처럼 순서가 중요한 계산에서 사용됩니다.
- ROWS / RANGE: 현재 행을 기준으로 실제 계산에 포함할 행의 범위를 지정합니다. 예를 들어 현재 행까지의 누적 합계나 앞뒤 일정 범위의 이동 평균을 계산할 때 사용할 수 있습니다.

### **02. GROUP BY vs WINDOW**

#### **학습 키워드**

> OVER, PARTITION BY, ORDER BY

GROUP BY는 여러 행을 하나의 그룹으로 묶어 결과 행 수를 줄이는 반면, WINDOW 함수는 기존 행을 유지한 상태에서 그룹별 계산 결과를 각 행에 추가할 수 있다는 점이 가장 큰 특징입니다.

#### **OVER**

OVER 절은 윈도우 함수의 계산 범위를 정의하는 핵심 구문입니다. 윈도우 함수는 반드시 OVER와 함께 사용되며, PARTITION BY, ORDER BY, 윈도우 프레임(ROWS, RANGE) 등을 조합하여 어떤 행 집합을 기준으로 계산할지 지정할 수 있습니다.

#### **예시 코드**

```sql
-- 전체 합계
SELECT
    order_id,
    amount,
    SUM(amount) OVER() AS total_sales
FROM orders;

-- 누적 합계
SELECT
    order_id,
    amount,
    SUM(amount) OVER(ORDER BY order_date) AS total_sales
FROM orders
ORDER BY order_date;
-- 윈도우 함수에서 SUM(...) OVER (ORDER BY ...)처럼 ORDER BY만 작성하고
-- 프레임 범위(ROWS BETWEEN ...)를 생략하면, SQL 표준에 따라 기본 프레임이 자동으로 적용됩니다.
-- RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW

-- 싱태 그룹별 누적 합계
SELECT
    order_id,
    status,
    amount,
    SUM(amount) OVER(PARTITION BY status ORDER BY order_date) AS total_sales
FROM orders
ORDER BY status, order_date;

```

#### **GROUP BY vs WINDOW**

WINDOW 함수는 집계 테이블을 만들 때 각 행의 순위·누적·이동 평균과 같은 정보를 원본 행을 유지한 채 계산할수 있다는 점이 GROUP BY와의 가장 큰 차이입니다. GROUP BY는 여러 행을 그룹별 하나의 행으로 집계하는 반면, WINDOW 함수는 원본 행을 유지하면서 집계 결과를 덧붙이는 방식을 사용합니다.

GROUP BY는 여러 개의 행을 특정 기준으로 묶은 뒤, 각 그룹을 하나의 행으로 축약합니다. 예를 들어 고객별 총 주문 금액을 계산한다면, 한 고객에게 여러 주문이 있더라도 결과에는 고객당 한 행만 남습니다.

WINDOW 함수는 그룹별 계산을 수행하면서도 원본 데이터의 각 행을 그대로 유지합니다. 예를 들어 각 주문 행을 유지하면서 해당 고객의 총 주문 금액을 함께 표시할 수 있습니다.

#### **예시 코드**

```sql
-- GROUP BY 사용할 때의 쿼리
SELECT
	  status,
	  -- 각 주문 상태(status)별 주문 금액 총합
    SUM(amount) as stat_total_amount
FROM orders
GROUP BY status;

-- WINDOW 함수 사용할 때의 쿼리
SELECT
    status,
    -- 각 행별 주문 금액
    amount,
    -- 각 주문 상태(status)별 주문 금액 총합 (개별 행 유지)
    SUM(amount) OVER (
        PARTITION BY status
    ) AS stat_total_amount
FROM orders
ORDER BY status;
```

### **03. 순위 함수**

#### **학습 키워드**

> ROW_NUMBER, RANK, DENSE_RANK, NTILE

순위 함수(Ranking Function)는 특정 집합 또는 그룹 내에서 행의 상대적인 위치를 알려주는 윈도우 함수입니다. 일반적으로 ORDER BY를 사용하여 정렬 기준을 지정하며, 필요에 따라 PARTITION BY를 함께 사용하여 그룹별 순위를 독립적으로 계산할 수 있습니다.

대표적인 순위 함수로는 ROW_NUMBER(), RANK(), DENSE_RANK()가 있습니다. 세 함수 모두 행에 순서를 부여하지만, 동일한 정렬값이 존재할 때 순위를 처리하는 방식이 서로 다릅니다.

| 함수 | 동점 처리 |
| --- | --- |
| `ROW_NUMBER` | 모든 행에 고유한 순번을 부여함 (1,2,3..) |
| `RANK` | 동점 후 다음 순위를 건너뜀 |
| `DENSE_RANK` | 동점 후에도 순위를 연속으로 부여 (1,2,2,3) |
| `NTILE(n)` | 정렬 결과를 약 n개 그룹으로 분할 (1,2,3,4) |
| `PERCENT_RANK` |  |

### ROW NUMBER

`ROW NUMBER`는 동일한 값이 있더라도 각 행에 서로 다른 연속 번호를 부여합니다. (1,2,3..)

### 예시 코드

```sql
SELECT
    product_id,
    product_name,
    category,
    price,
    ROW_NUMBER() OVER (
        PARTITION BY category
        ORDER BY price DESC
    ) AS price_rank
FROM products;
```

### Subquery vs ROW NUMBER

```sql
SELECT o.*
FROM (SELECT *,
				ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY amount DESC) as rn
			FROM orders) o
WHERE o.rn = 1;
```

```sql
SELECT *
FROM orders
QUALIFY ROW_NUMBER() OVER(
    PARTITION BY customer_id
    ORDER BY amount DESC
) =1;
```

> 동일한 결과는 WINDOW 함수 및 QUALIFY 함수를 활용하여도 구현할 수 있습니다. 특히 Snowflake에서는 QUALIFY를 사용하면 서브쿼리 없이 보다 간결하게 작성할 수 있습니다.

#### **RANK**

RANK는 동일한 값에는 같은 순위를 부여하고, 다음 순위는 중복된 개수만큼 건너뜁니다. (1,2,2,4)

#### **예시 코드**

```sql
SELECT
    product_id,
    product_name,
    category,
    price,
    RANK() OVER (
        PARTITION BY category
        ORDER BY price DESC
    ) AS price_rank
FROM products;
```

> 그룹별 상위 N개를 추출할 때는 윈도우 함수(ROW_NUMBER)를 포함한 서브쿼리(또는 CTE) 구조가 필수적입니다. SQL의 WHERE 절은 윈도우 함수보다 먼저 실행되므로, ROW_NUMBER() 결과를 곧바로 WHERE 절에서 필터링할 수 없기 때문입니다.

#### **DENSE_RANK**

**DENSE_RANK**는 동일한 값에는 같은 순위를 부여하지만, 다음 순위는 건너뛰지 않고 연속해서 부여합니다.  (1,2,2,3)

#### **예시 코드**

```sql
- 네 함수의 차이를 같은 데이터에서 한 번에 비교합니다.
SELECT
	product_name,
	price,
	ROW_NUMBER() OVER (ORDER BY price DESC) AS row_number,
	RANK() OVER (ORDER BY price DESC) AS rank,
	DENSE_RANK() OVER (ORDER BY price DESC) AS dense_rank,
	NTILE(2) OVER (ORDER BY price DESC) AS ntile_2
FROM products
WHERE category = 'Furniture';
```

### **NTILE**

NTILE() 함수는 데이터를 일정한 개수의 그룹으로 나누고 각 행이 어느 그룹에 속하는지를 반환합니다.

#### **예시 코드**

```sql
SELECT
    sales_id,
    amount,
    NTILE(10) OVER (
        ORDER BY amount DESC
    ) AS sales_decile
FROM sales;
```

> NTILE(10) OVER (ORDER BY amount DESC ROWS BETWEEN...)과 같이 쿼리를 작성하면 SQL 문법 오류(Syntax Error)가 발생합니다. NTILE은 동점자가 있더라도 개의치 않고, 전체 행 개수를 지정한 숫자로 딱 떨어지게 등분합니다. NTILE(n)에서 지정한 그룹 수가 전체 행 수보다 크더라도 오류는 발생하지 않지만,  데이터가 할당되지 않을 수 있습니다.

> 데이터 개수가 10으로 딱 나누어떨어지지 않을 때, 총 데이터가 23개라면 앞쪽 그룹부터 1개씩 더 배분됩니다.(23개의 데이터라면 3,3,3,2,2,2,2,2,2,2)

```sql
-- 각 순위 기준마다 숫자가 달라짐
WITH ranked_employees AS (
    SELECT
        emp_id,
        emp_name,
        salary,
        ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
        RANK() OVER (ORDER BY salary DESC) AS rank,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
    FROM employees
)
SELECT
    row_num,
    rank,
    dense_rank,
    emp_id,
    emp_name,
    salary,
FROM ranked_employees
WHERE row_num <= 20;
```

### **04. LAG/LEAD**

#### **학습 키워드**

> LAG, LEAD

LAG()와 LEAD() 함수는 현재 행을 기준으로 이전 또는 이후 행의 데이터를 참조할 수 있도록 지원합니다. 데이터의 흐름과 변화를 확인해야 하는 업무에서 매우 유용하게 활용됩니다.

일반적인 집계 함수는 여러 행을 하나의 결과로 집계하지만, LAG()와 LEAD()는 각 행을 유지한 상태에서 다른 행의 값을 함께 조회할 수 있다는 장점이 있습니다.

#### **LAG**

LAG() 함수는 현재 행보다 이전에 위치한 행의 값을 반환합니다. 이를 통해 현재 데이터와 직전 데이터 간의 차이를 비교하거나, 이전 상태를 확인하는 분석을 수행할 수 있습니다.

#### **예시 코드**

```sql
SELECT
    customer_id,
    order_date,
    LAG(amount, 2) OVER (ORDER BY order_date) AS previous_2_amount,
    LAG(amount, 1) OVER (ORDER BY order_date) AS previous_amount,
    amount
FROM orders;
```

> 첫번째 주문에는 이전 행이 없으므로 LAG는 NULL을 반환합니다.

#### **LEAD**

LEAD() 함수는 LAG()와 반대로 현재 행보다 이후에 위치한 행의 값을 반환합니다.

#### **예시 코드**

```sql
- LAG는 이전 행, LEAD는 다음 행을 가져옵니다.
SELECT
		order_date,
		LAG(order_date) OVER ( ORDER BY order_date ) AS prev_order_date,
		LEAD(order_date) OVER ( ORDER BY order_date ) AS next_order_date
FROM orders
ORDER BY order_date;
```

> 마지막 주문에는 다음 행이 없으므로 LEAD는 NULL을 반환합니다.

#### **LEAD/LAG NULL 방지**

```sql
SELECT
    order_date,
    LAG(order_date) IGNORE NULLS OVER (
        ORDER BY order_date
    ) AS prev_order_date,
    LEAD(order_date) IGNORE NULLS OVER (
        ORDER BY order_date
    ) AS next_order_date
FROM orders
ORDER BY order_date;
```

- **IGNORE NULLS**: 이전(LAG) 또는 이후(LEAD) 행의 값이 NULL인 경우 이를 건너뛰고, 그다음으로 유효한(NULL이 아닌) 값을 가져옵니다.
- **RESPECT NULLS**: NULL 값도 그대로 존중(포함)하여 연산합니다. 즉, 바로 앞/뒤 행이 NULL이면 결과로 NULL을 반환합니다.
- 허나 맨 LAG의 경우에 맨 앞의 값와 Lead의 경우에 맨 뒤의 값은 무조건 NULL이 나올 수 밖에 없다.

```sql
SELECT
    order_date,
    LAG(order_date, 1, order_date) OVER (
        ORDER BY order_date
    ) AS prev_order_date,
    LEAD(order_date, 1, order_date) OVER (
        ORDER BY order_date
    ) AS next_order_date
FROM orders
ORDER BY order_date;

or

SELECT
    order_date,
    -- order_date를 문자열로 변환하여 'blank' 사용
    LAG(TO_VARCHAR(order_date), 1, 'blank') OVER (
        ORDER BY order_date
    ) AS prev_order_date,

    LEAD(TO_VARCHAR(order_date), 1, 'blank') OVER (
        ORDER BY order_date
    ) AS next_order_date
FROM orders
ORDER BY order_date;
```

> LEAD(컬럼, 오프셋, 기본값) 구조를 사용하여 다음 행이 없을 때 반환할 값을 직접 지정할 수 있습니다.
만일, order_date가 아니라 임의의 값을 넣고 싶으면 order_date의 값을 문자열로 바꾸거나 order_date타입에 맞는 값을 넣어야 합니다.

### **05. 월별 누적·이동 계산**

데이터 분석 업무에서 매출, 비용, 주문 건수와 같은 지표가 시간의 흐름에 따라 어떻게 변화하는지를 파악하려면 누적 계산(Cumulative Calculation)과 이동 계산(Moving Calculation)을 활용해야 합니다. 이러한 분석 기법은 추세를 확인하고 변동성을 완화하여 보다 현실적인 흐름을 파악할 수 있습니다.

#### **누적 합계(Running Total)**

누적 합계(Running Total)는 특정 시점까지의 데이터를 지속적으로 합산하여 보여주는 방식입니다. 이를 통해 연간 매출 진행 상황이나 누적 비용 현황을 확인할 수 있습니다.

#### **예시 코드**

```sql
-- 월별 누적 주합계를 조회하는 쿼리
SELECT month, sales, SUM(sales) OVER ( ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW ) AS cumulative_sales
FROM monthly_sales;
```

#### **이동 평균(Moving Average)**

이동 평균(Moving Average)은 특정 기간의 평균값을 계산하여 데이터의 단기 변동성을 완화하는 분석 기법입니다. 특히 월별 매출이나 주문량이 큰 폭으로 변동하는 경우 전체적인 추세를 파악하는 데 효과적입니다.

만약 어느 쇼핑몰의 월별 매출이 다음과 같다고 가정해 보겠습니다.
• 1월: 100만 원 / 2월: 150만 원 / 3월: 80만 원 / 4월: 200만 원 / 5월: 220만 원

**1. 일반 평균을 구하는 경우**
• **계산:** (100 + 150 + 80 + 200 + 220) ÷ 5개월 = **150만 원**

이 쇼핑몰의 5개월간 월평균 매출은 **150만 원이라는 단 하나의 고정된 수치**로 나타납니다. 3월에 매출이 폭락했거나 4, 5월에 급상승했다는 흐름은 이 숫자 하나만으로 알 수 없습니다.

**2. 3개월 이동 평균(3-Month Moving Average)을 구하는 경우**

시간의 흐름에 따라 3개월씩 묶어서 평균이 이동합니다.
• **3월 시점 (1~3월 평균):** (100 + 150 + 80) ÷ 3 = **110만 원**
• **4월 시점 (2~4월 평균):** (150 + 80 + 200) ÷ 3 = **143만 원** (1월 데이터 탈락, 4월 데이터 합류)
• **5월 시점 (3~5월 평균):** (80 + 200 + 220) ÷ 3 = **166만 원** (2월 데이터 탈락, 5월 데이터 합류)

110만 원 ➡️ 143만 원 ➡️ 166만 원으로 **점점 증가하는 연속된 추세**를 보여줍니다. 3월의 일시적인 하락(80만 원)에 흔들리지 않고, 매출이 전반적으로 우상향하고 있음을 파악할 수 있습니다.

#### **예시 코드**

```sql
SELECT
    month,
    sales,
    AVG(sales) OVER (
        ORDER BY month
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3m
FROM monthly_sales;

이동 합계(Moving Sum)
```

#### **이동 합계(Moving Sum)**

이동 합계(Moving Sum)는 일정 기간 동안의 총합을 계산하여 최근 실적의 규모를 확인하는 데 활용됩니다. 이 방식은 최근 몇 개월 동안의 실적 규모를 파악하거나 계절적 패턴을 확인할 때 자주 사용됩니다.

#### **RANGE VS ROWS**

ROWS는 물리적인 행의 개수를 기준으로 삼고, RANGE는 정렬 기준(ORDER BY) 칼럼의 논리적인 값을 기준으로 삼습니다. 이 차이는 정렬 기준 칼럼에 중복된 값(동일한 값)이 존재할 때 결과의 차이를 만들어냅니다.

RANGE는 ORDER BY에 지정된 정렬값을 기준으로 계산 범위를 판단합니다. 예를 들어 다음과 같이 작성하면 현재 행까지의 범위를 계산할 때, 현재 행과 동일한 정렬값을 가진 행들도 함께 포함될 수 있습니다.

```sql
-- 처음부터 현재 행까지
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

ROWS는 실제 행의 위치를 기준으로 범위를 지정합니다.

```sql
-- 현재 행과 바로 앞의 2개 행까지 3개의 행을 계산에 포함
ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
```

즉, ORDER BY에 사용된 값이 같더라도 각 행을 별도의 행으로 구분해 계산합니다.

예를 들어 주문 금액을 기준으로 정렬했을 때 같은 amount 값을 가진 여러 행이 있다면, RANGE에서는 이 행을 묶어 한꺼번에 합산한 동일한 결과를 부여합니다.

```sql
2. RANGE 방식 (값의 크기 기준)
"현재 행과 값이 같은 행들(동점자)은 한 묶음(동일 위치의 그룹)으로 취급해 한 번에 처리해라."

1행(A, 50원): 50

2행(B, 100원): B를 계산하려는데 C도 똑같이 100원입니다. RANGE는 둘을 같은 그룹으로 보아 100원짜리들을 전부 포함한 값까지 한 번에 더해버립니다.
누적합: 50 + (100 + 100) = 250

3행(C, 100원): 여전히 100원 그룹이므로 결과가 동일하게 250으로 찍힙니다.

4행(D, 200원): 250 + 200 = 450
```

#### **예시 코드**

```sql
-- RANGE vs ROWS 적용
WITH summary AS (
		SELECT order_date,
				amount,
				-- ROWS: 물리적 행 단위로 누적 (현재 행 포함 앞의 2개 행)
				SUM(amount) OVER ( ORDER BY order_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW ) AS rows_total,
				-- RANGE: 값의 범위 단위로 누적 (현재 order_date 값 기준 -2일/값 범위)
				SUM(amount) OVER ( ORDER BY order_date RANGE BETWEEN 2 PRECEDING AND CURRENT ROW ) AS range_total
		FROM orders
)
SELECT
		order_date,
		amount,
		rows_total,
		range_total,
		CASE WHEN rows_total = range_total THEN TRUE ELSE FALSE END AS is_same
FROM summary
ORDER BY order_date;
```

> OVER (ORDER BY ...)에서 프레임을 생략하면 기본값은 RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW입니다. 실행하면 두가지 결과값이 같게 나오지만 누적 합계를 계산할 때는 ROWS를 명시하는 편이 의도를 분명히 합니다.

#### **예시 코드**

```sql
-- 행 기준으로 이동 평균 계산
WITH monthly_sales AS (
		SELECT
				DATE_TRUNC('month', order_date) AS order_month,
				SUM(amount) AS total_amount
		FROM orders
		GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
		order_month,
		SUM(total_amount) OVER ( ORDER BY order_month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW ) AS moving_sum_3m
FROM monthly_sales;

-- 월 기준으로 이동 평균 계산
WITH monthly_sales AS (
		SELECT
				DATE_TRUNC('month', order_date) AS order_month,
				SUM(amount) AS total_amount
		FROM orders
		GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
		order_month,
		sales_amount,
		-- 현재 월 기준 정확히 '2달 전'부터 '현재 월'까지의 달력 기준 평균 계산
		AVG(sales_amount) OVER ( ORDER BY order_month RANGE BETWEEN INTERVAL '2 MONTH' PRECEDING AND CURRENT ROW ) AS rolling_3_month_avg
FROM monthly_sales;
```

여기서 중요한 점은 rows 구문이 달력상 3개월이 아니라 결과 데이터의 3개 행을 기준으로 한다는 것입니다. 예를 들어 monthly_sales 테이블에 6월 주문 데이터가 없어 6월 행 자체가 존재하지 않는다면, 7월의 이동평균은 5·6·7월이 아니라 4·5·7월의 세 행을 기준으로 계산될 수 있습니다.

```sql
WITH monthly_sales AS (
    SELECT
        DATE_TRUNC('month', order_date) AS order_month,
        SUM(amount) AS total_amount
    FROM orders
    GROUP BY DATE_TRUNC('month', order_date)
)
SELECT
    order_month,
    LAG(total_amount, 2) OVER (
    ORDER BY order_month
    ) AS second_previous_month_amount,
    LAG(total_amount) OVER (
        ORDER BY order_month
    ) AS previous_month_amount,
    total_amount,
    SUM(total_amount) OVER (
        ORDER BY order_month
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_total_3_months,
    AVG(total_amount) OVER (
        ORDER BY order_month
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3_months
FROM monthly_sales
ORDER BY order_month;
```

ROWS BETWEEN 2 PRECEDING AND CURRENT ROW는 현재 행을 포함해 앞의 2개 행, 즉 총 3개의 행을 계산 범위로 지정합니다.
