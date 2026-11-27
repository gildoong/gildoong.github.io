---
title: "Python 핵심 정리 (5) — NumPy와 Pandas 핵심 (배열·Series·DataFrame·입출력)"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, numpy, pandas, dataframe, series, broadcasting, groupby, pivot-table]
description: 데이터 처리의 핵심 라이브러리인 NumPy(배열·브로드캐스팅·집계·뷰/복사)와 Pandas(Series·DataFrame·병합·GroupBy·결측치·입출력)를 정리한다.
---

파이썬 데이터 분석과 엔지니어링의 핵심 도구인 **NumPy**와 **Pandas**의 필수 기능을 실무에서 자주 쓰는 패턴 위주로 정리한다.

---

## 1. NumPy 핵심 — 배열, 브로드캐스팅, 집계, View vs Copy

### 배열 생성과 형태 변환 (`reshape`)

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([(1, 2, 3), (4, 5, 6)])

zeros = np.zeros((2, 3))    # 0으로 채운 2x3 배열
ones = np.ones((2, 3))      # 1로 채운 2x3 배열
empty = np.empty((2, 3))    # 초기화 없는 빈 배열 (메모리 미리 확보)

arr = np.arange(12)
reshaped = arr.reshape(3, 4)
```

### 브로드캐스팅(Broadcasting)과 조건부 필터링

브로드캐스팅은 크기가 다른 배열 간 연산 시 작은 배열을 자동으로 확장해 모양을 맞춰 계산하는 기능이다.

```python
A = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])
B = np.array([1, 2, 3])
print(A + B)  # 각 행에 [1, 2, 3]이 더해짐

# Boolean Indexing
arr = np.arange(10)
filtered = arr[arr > 5]  # array([6, 7, 8, 9])
```

### 축(`axis`) 기준 집계와 View 주의점

- `axis=0`: 열 방향(세로) 집계
- `axis=1`: 행 방향(가로) 집계

```python
arr = np.array([[1, 2, 3],
                [4, 5, 6]])

print(np.prod(arr))           # 전체 곱: 720
print(np.prod(arr, axis=1))   # 행별 곱: [6, 120]
print(np.prod(arr, axis=0))   # 열별 곱: [4, 10, 18]
print(np.cumsum(arr, axis=1)) # 행별 누적합

# 슬라이싱은 View(원본 공유)이므로 독립 복사가 필요하면 .copy() 사용
sub = a[:1]
sub[0] = 10   # 원본 a[0]도 10으로 변경됨!

independent = a.copy()
independent[0] = 99  # 원본 a에 영향 없음
```

---

## 2. Pandas Series와 DataFrame 기본

- **Series**: 인덱스가 붙은 1차원 배열 (테이블의 단일 컬럼)
- **DataFrame**: 인덱스와 컬럼명이 있는 2차원 테이블

```python
import pandas as pd

# Series 생성 및 인덱스 기반 연산
s1 = pd.Series({"a": 1, "b": 2})
s2 = pd.Series({"a": 10, "b": 5, "c": 5})
print(s1 + s2)  # 인덱스 'c'는 한쪽에 없으므로 NaN

# DataFrame 생성 및 조회
df = pd.DataFrame(
    np.random.randn(4, 3),
    index=["a", "b", "c", "d"],
    columns=["x", "y", "z"],
)

df["x"]                    # 단일 컬럼 (Series)
df[["x", "y"]]             # 복수 컬럼 (DataFrame)
df.loc["a", "x"]           # 라벨 기반 접근
df.iloc[0, 0]              # 정수 위치 기반 접근

# 복합 조건 필터링: and/or 대신 &, | 사용하고 괄호로 감싸야 함
df[(df["x"] > 0) | (df["y"] > 0)]

# 컬럼/행 삭제 (inplace=True 또는 재할당 필요)
df = df.drop("d", axis=0)
```

---

## 3. 결합 (`concat`, `merge`, `join`), `groupby`, `MultiIndex`

### DataFrame 결합

- `pd.concat([df1, df2], ignore_index=True)`: 위아래(또는 좌우) 단순 연결
- `pd.merge(df1, df2, how="inner", on="ID")`: SQL JOIN처럼 **특정 컬럼 기준** 병합
- `df1.join(df2, how="inner")`: 기본적으로 **인덱스 기준** 병합 (`how` 기본값은 `left`)

### 그룹화와 집계 (`groupby`)

```python
df = pd.DataFrame({
    "Category": ["A", "A", "B", "B", "A", "B"],
    "Value": [10, 20, 30, 40, 50, 60],
})

grouped = df.groupby("Category").agg({"Value": ["sum", "mean", "std"]})
```

### MultiIndex 슬라이싱 (`xs`)

```python
index = pd.MultiIndex.from_tuples(
    [("A", "one"), ("A", "two"), ("B", "one"), ("B", "two")],
    names=["Letter", "Number"],
)
df = pd.DataFrame({"Value": [1, 2, 3, 4]}, index=index)
df.xs("one", level="Number")  # 특정 레벨 값으로 교차 단면 추출
```

---

## 4. 결측치 처리, `apply`, `pivot_table`

```python
df = pd.DataFrame({
    "A": [1, 2, np.nan, 4],
    "B": [5, np.nan, np.nan, 8],
    "C": [9, 10, 11, 12],
})

df.isna()               # 결측치 여부
df.dropna(thresh=2)     # 정상값이 2개 미만인 행 제거
df.fillna(0)            # 0으로 채우기
df.fillna(df.mean())    # 컬럼 평균으로 채우기
df.ffill()              # 이전 값으로 채우기 (forward fill)
df.bfill()              # 다음 값으로 채우기 (backward fill)

# 고유값 확인
df["A"].unique()
df["A"].nunique()
df["A"].value_counts()

# apply로 행/열 단위 함수 적용
row_avg = df.apply(lambda row: row.mean(), axis=1)

# 피벗 테이블
pivot = sales_df.pivot_table(
    values="Sales", index="Region", columns="Product", aggfunc="sum"
)
```

---

## 5. 다양한 포맷 입출력 (CSV · JSON · DB · Excel · HTML)

```python
import json
import sqlalchemy as sa

# CSV
df = pd.read_csv("sample/random_data.csv")
df.to_csv("sample/output.csv", index=False)

# JSON
df_json = pd.read_json("sample/sample_index.json")

# SQL Database (SQLAlchemy)
engine = sa.create_engine("mysql+mysqlconnector://user:password@127.0.0.1:3306/db")
df_sql = pd.read_sql_query("SELECT customerNumber, customerName FROM customers", engine)

# Excel
df_xls = pd.read_excel("sample/sample.xlsx", sheet_name="Sheet 1")
df_xls.to_excel("sample/output.xlsx", sheet_name="Sheet 1", index=False)

# 웹 페이지의 HTML 테이블 바로 읽기
tables = pd.read_html("https://en.wikipedia.org/wiki/List_of_countries_and_dependencies_by_population")
```
