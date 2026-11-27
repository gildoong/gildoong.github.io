---
title: "Python 핵심 정리 (1) — 기초 문법, 자료형, 연산자와 조건문"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, syntax, data-types, f-string, operators, conditional]
description: Python의 입출력(print/input), 변수와 원시 자료형, 연산자 우선순위(PEMDAS), f-string 포매팅, 조건문과 논리 연산자까지 기초 문법을 정리한다.
---

파이썬을 처음 다루거나 다시 기초를 점검할 때 가장 먼저 익혀야 할 **입출력, 변수, 기본 자료형, 연산자, 문자열 포매팅, 조건문**을 핵심 코드 예시와 함께 정리한다.

---

## 1. 출력(`print`)과 입력(`input`)

`print()`는 문자열뿐 아니라 숫자, 리스트, 튜플, 딕셔너리, 불리언 등 모든 파이썬 객체를 출력할 수 있다. `sep` 인자로 여러 값 사이의 구분자를 지정할 수 있다.

```python
print("Hello World")
print("Hello" + " " + "World")
print("home", "user", "documents", sep="/")  # home/user/documents

print(42)                       # 정수 (int)
print(3.14)                     # 실수 (float)
print(False)                    # 불리언 (bool)
print([1, 2, 3])                # 리스트 (list)
print((1, 2, 3))                # 튜플 (tuple)
print({"name": "Joon", "age": 38})  # 딕셔너리 (dict)
```

`input()`은 사용자로부터 키보드 입력을 받아 **항상 문자열(`str`)**로 반환한다.

```python
name = input("What is your name? ")
print("My name is " + name)
print(len(name))  # 입력 문자열의 길이
```

---

## 2. 변수와 원시 자료형 (Primitive Data Types)

변수는 데이터를 메모리에 저장하고 참조하기 위한 이름표다. 파이썬에서는 여러 변수를 한 번에 할당하거나 같은 값으로 연쇄 할당할 수 있다.

```python
x, y = 1, 2
a = b = 1
```

파이썬의 대표적인 기본 자료형은 4가지다.

| 자료형 | 파이썬 타입 | 예시 | 특징 |
| :--- | :--- | :--- | :--- |
| 정수 | `int` | `2030` | 소수점 없는 숫자 |
| 실수 | `float` | `59.5` | 부동소수점 숫자 |
| 불리언 | `bool` | `True`, `False` | 참/거짓 논리값 |
| 문자열 | `str` | `"Python"`, `"""멀티라인"""` | 문자 시퀀스, 인덱싱 가능 |

```python
teacher_name = "Cisca"
print(teacher_name[-1])     # 'a' (마지막 문자 인덱싱)
print(type(teacher_name))   # <class 'str'>
```

### 타입 에러(`TypeError`)와 형변환

파이썬은 **강타입(Strong Typing)** 언어이기 때문에 문자열과 정수를 `+`로 바로 연결하면 `TypeError`가 발생한다. 명시적으로 `str()`, `int()`, `float()` 등으로 형변환해야 한다.

```python
# print("Hello " + 1 + " World")  # TypeError 발생!
print("Hello " + str(1) + " World")  # 정상 동작
```

---

## 3. 수학 연산자와 우선순위 (PEMDAS)

```python
print(3 + 1)    # 4   (덧셈)
print(3 - 1)    # 2   (뺄셈)
print(3 * 1)    # 3   (곱셈)
print(3 / 2)    # 1.5 (나눗셈 — 항상 float 반환)
print(7 // 2)   # 3   (몫 / Floor Division)
print(60 % 13)  # 8   (나머지)
print(3 ** 3)   # 27  (거듭제곱)
```

연산 우선순위는 **PEMDAS** 순서를 따른다.
1. **P**arentheses (`()`)
2. **E**xponents (`**`) — 단, 거듭제곱만 예외적으로 **오른쪽에서 왼쪽(right-to-left)**으로 결합한다.
   - `2 ** 3 ** 2` → `2 ** (3 ** 2) = 2 ** 9 = 512` (`(2 ** 3) ** 2 = 64`가 아님)
3. **M**ultiplication / **D**ivision (`*`, `/`, `//`, `%`) — 동일 우선순위, 왼쪽에서 오른쪽
4. **A**ddition / **S**ubtraction (`+`, `-`) — 동일 우선순위, 왼쪽에서 오른쪽

복합 대입 연산자(`+=`, `-=`, `*=`, `/=`)로 누적 계산을 간결하게 표현할 수 있다.

```python
total = 10
total += 1  # total = total + 1
total += 2  # 13
```

---

## 4. 문자열 포매팅 (`%`, `.format()`, `f-string`)

파이썬의 문자열 포매팅은 세 단계로 진화해 왔으며, Python 3.6 이후에는 가독성과 성능이 가장 뛰어난 **f-string**을 기본으로 사용한다.

```python
name = "Joon"
age = 30

# 1. 과거 스타일 (% 연산자)
print("Hello, %s. I am %s." % (name, age))

# 2. str.format()
person = {"name": "Joon", "age": 17}
print("Hello, {}. I am {}.".format(name, age))
print("Hello, {name}. I am {age}.".format(**person))

# 3. f-string (Python 3.6+, 권장)
print(f"Hello, {name}. I am {age}.")
print(f"{name.lower()} is cool.")  # 중괄호 안에서 표현식·메서드 직접 실행 가능
```

---

## 5. 조건문(`if / elif / else`)과 논리 연산자

파이썬은 중괄호 `{}` 대신 **들여쓰기(Indentation, 공백 4칸 권장)**로 코드 블록을 구분한다.

### 비교 연산자 & 중첩 조건문

- `>`, `>=`, `<`, `<=`, `==`, `!=`

```python
my_money = 15
if my_money > 0:
    print(f"My money ({my_money}) is greater than 0")
    if my_money > 20:
        print("Over 20")
    elif my_money > 10:
        print("Between 11 and 20")
    else:
        print("10 or less")
```

### 논리 연산자 (`and`, `or`, `not`)와 `isinstance()`

- `A and B`: 둘 다 참일 때 `True`
- `A or B`: 하나라도 참일 때 `True`
- `not A`: 불리언 값 반전

```python
value = 3
if isinstance(value, int) or value > 5:
    print("Correct")

if not isinstance(value, float):
    print(f"{value} is not float")
```

---

## 6. 난수 생성 (`random` 모듈)

표준 라이브러리 `random` 모듈을 사용하면 정수·실수 난수 생성과 리스트 셔플을 간단히 구현할 수 있다.

```python
import random

print(random.randint(1, 100))   # 1 이상 100 이하 정수 (양끝 포함)
print(random.random())          # 0.0 이상 1.0 미만 실수
print(int(random.random() * 10))  # 0 ~ 9 정수

# 동전 던지기 예시
if random.randint(0, 1) == 0:
    print("Head")
else:
    print("Tail")
```
