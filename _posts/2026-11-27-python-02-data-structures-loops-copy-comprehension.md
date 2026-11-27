---
title: "Python 핵심 정리 (2) — 자료구조, 반복문, 복사(Shallow/Deep)와 컴프리헨션"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, list, dictionary, set, tuple, loop, shallow-copy, deep-copy, comprehension]
description: Python 4대 내장 컬렉션(List, Dict, Set, Tuple)의 차이, for/while 반복문, 대입과 얕은 복사·깊은 복사, List/Dict Comprehension을 정리한다.
---

파이썬에서 데이터를 묶어 다루는 **4대 내장 자료구조(List, Dictionary, Set, Tuple)**와 반복문, 메모리 참조에서 자주 실수하는 **얕은 복사 vs 깊은 복사**, 그리고 파이썬다운 코드 작성의 핵심인 **컴프리헨션(Comprehension)**을 정리한다.

---

## 1. Python 4대 내장 컬렉션 비교

| 자료구조 | 표기 | 가변성(Mutable) | 순서 유지 | 중복 허용 | 특징 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **List** | `[]` | 가변 | O | O | 순서 있는 동적 배열, 인덱싱·슬라이싱 지원 |
| **Dictionary** | `{k: v}` | 가변 | O (3.7+) | 키 중복 불가 | 해시 기반 키-값 매핑, 빠른 조회 |
| **Set** | `{}` / `set()` | 가변 (원소 추가/삭제) | X | X | 중복 제거·집합 연산에 최적, 인덱싱 불가 |
| **Tuple** | `()` | **불변** | O | O | 생성 후 수정 불가, 리스트보다 메모리 효율·생성 속도 우수 |

---

## 2. List와 슬라이싱

리스트는 순서가 있는 요소들을 그룹화할 때 사용한다. 음수 인덱스(`-1`)로 뒤에서부터 접근할 수 있다.

```python
countries = ["South Korea", "USA", "Japan", "China"]
countries[2] = "Vietnam"        # 값 수정
countries.append("Germany")     # 맨 뒤에 추가
countries.insert(0, "France")   # 특정 인덱스에 삽입
last = countries.pop()          # 마지막 요소 제거 후 반환
first = countries.pop(0)        # 첫 번째 요소 제거 후 반환

# 문자열/리스트 뒤집기 (슬라이싱)
value = "Hello World"
print(value[::-1])              # dlroW olleH
```

---

## 3. Dictionary와 중첩 구조 (Nesting)

딕셔너리는 `key: value` 쌍으로 데이터를 저장한다. 키는 문자열뿐 아니라 정수·튜플 등 해시 가능한 불변 객체라면 사용할 수 있다.

```python
dic = {
    "country": "south korea",
    "city": "seoul",
    "age": 35,
}

# 안전한 키 존재 여부 확인 (KeyError 방지)
print("name" in dic)       # False
print(dic.get("name"))     # None

# 순회
for key, value in dic.items():
    print(f"{key}: {value}")
```

실무에서는 JSON 데이터처럼 **리스트 안에 딕셔너리** 또는 **딕셔너리 안에 리스트**를 중첩(Nesting)하는 패턴을 가장 많이 사용한다.

```python
countries = [
    {"name": "USA", "continent": "North America"},
    {"name": "South Korea", "continent": "East Asia"},
]
for country in countries:
    print(country["name"])
```

---

## 4. Set과 Tuple

- **Set**: 리스트의 중복을 빠르게 제거할 때 `list(set(items))` 패턴이 자주 쓰인다.
- **Tuple**: 한 번 생성하면 수정할 수 없으므로, 리스트처럼 여분 메모리를 미리 할당하지 않아 생성 속도와 메모리 효율이 더 좋다.

```python
# Set으로 중복 제거
nums = [1, 2, 3, 4, 1, 2, 3, 4]
unique_nums = list(set(nums))  # [1, 2, 3, 4]

# Tuple
coords = (37.5665, 126.9780)
print(coords[0])
```

---

## 5. 반복문 (`for`, `while`, `range`, `enumerate`)

```python
# range(start, stop, step): stop은 미포함
total = 0
for i in range(1, 11):
    total += i
print(total)  # 55

# FizzBuzz 예시
answer = []
for i in range(1, 16):
    if i % 3 == 0 and i % 5 == 0:
        answer.append("FizzBuzz")
    elif i % 3 == 0:
        answer.append("Fizz")
    elif i % 5 == 0:
        answer.append("Buzz")
    else:
        answer.append(str(i))

# while: 조건이 참인 동안 반복
value = 5
while value > 0:
    print(value)
    value -= 1
```

인덱스와 값을 동시에 꺼낼 때는 `i += 1`을 수동으로 관리하는 대신 `enumerate()`를 쓰는 것이 파이썬답고 안전하다.

```python
for idx, char in enumerate("python"):
    print(idx, char)
```

---

## 6. 대입(`=`) vs 얕은 복사(Shallow Copy) vs 깊은 복사(Deep Copy)

파이썬에서 리스트 같은 가변 객체를 `=`로 대입하면 **복사가 아니라 같은 메모리 주소를 가리키는 참조**가 만들어진다.

### ① 단순 대입 (`=`)
```python
colors = ["red", "blue", "green"]
b = colors
b.append("white")
print(colors)  # ['red', 'blue', 'green', 'white'] — 원본도 함께 변경!
```

### ② 얕은 복사 (`a[:]`, `a.copy()`)
바깥쪽 리스트는 새로 만들지만, **내부에 중첩된 가변 객체는 그대로 참조를 공유**한다.

```python
a = [[1, 2], [2, 4]]
b = a[:]
b.append([3, 6])  # 바깥 리스트 변경 → a에 영향 없음
b[0].append(3)    # 안쪽 리스트 변경 → a[0]도 [1, 2, 3]으로 함께 변경!
```

### ③ 깊은 복사 (`copy.deepcopy()`)
내부에 중첩된 객체까지 재귀적으로 모두 새로 복제해 완전히 독립된 객체를 만든다.

```python
import copy

a = [[1, 2], [2, 4]]
b = copy.deepcopy(a)
b[0].append(4)
print(a)  # [[1, 2], [2, 4]] — 원본 완전히 보존
print(b)  # [[1, 2, 4], [2, 4]]
```

> 1차원 단순 리스트(`a = [1, 2, 3]`)는 내부에 중첩된 가변 객체가 없으므로 얕은 복사와 깊은 복사의 결과가 동일하다.

---

## 7. 컴프리헨션 (List & Dictionary Comprehension)

반복문과 조건문을 한 줄로 간결하게 표현해 새로운 리스트나 딕셔너리를 생성하는 문법이다.

```python
# List Comprehension
countries = ["USA", "South Korea", "Japan"]
lower_countries = [c.lower() for c in countries]

# 조건부 List Comprehension
sampling = [2, 3, 1, 1, 2, 3, 4]
filtered = [x * 2 for x in sampling if x > 1]  # [4, 6, 4, 6, 8]

# Dictionary Comprehension
scores = {"Tom": 80, "Lisa": 75, "Sarah": 90}
boosted = {name: score + 5 for name, score in scores.items() if score < 80}
# {'Lisa': 80}
```
