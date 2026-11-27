---
title: "Python 핵심 정리 (3) — 함수, 스코프(LEGB), 고위 함수·데코레이터와 예외 처리"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, function, args-kwargs, scope, legb, decorator, exception, dynamic-typing]
description: 함수 파라미터와 *args/**kwargs, LEGB 스코프 규칙, 일급 객체와 데코레이터, 동적/강타입 특성, try-except-else-finally 및 커스텀 예외 처리를 정리한다.
---

파이썬에서 재사용 가능하고 견고한 코드를 작성하기 위한 핵심 개념인 **함수 파라미터(`*args`, `**kwargs`), 스코프(LEGB), 고위 함수와 데코레이터, 동적 타이핑, 그리고 예외 처리**를 정리한다.

---

## 1. 함수의 매개변수(Parameter)와 인자(Argument)

- **Parameter(매개변수)**: 함수 정의부에 선언된 변수 (`country`, `name`)
- **Argument(인자)**: 함수 호출 시 실제로 전달하는 값 (`"USA"`, `"Joon"`)

```python
def travel_to_country(country: str, name: str):
    print(f"Hello {name}! You are going to travel to {country}.")

# Positional Argument (순서가 중요)
travel_to_country("USA", "Joon")

# Keyword Argument (순서 무관, 가독성·유지보수 유리)
travel_to_country(name="Joon", country="USA")
```

`return`을 만나면 함수는 즉시 종료되며 이후 코드는 실행되지 않는다(Early Return 패턴).

```python
def get_name(first_name: str, last_name: str) -> str:
    """성과 이름을 받아 조합된 문자열을 반환한다."""
    if not first_name:
        return "Your first name is missing"
    if not last_name:
        return "Your last name is missing"
    return f"{first_name}, {last_name}"

print(get_name.__doc__)  # Docstring 조회
```

---

## 2. 가변 인자: 기본값, `*args`, `**kwargs`

```python
# 1. 기본값 인자 (Default Argument)
def write_str_to_file(file: str, content: str, mode: str = "w"):
    with open(file, mode=mode) as f:
        f.write(content)

# 2. *args: 개수 제한 없는 위치 인자를 튜플(tuple)로 수집
def sum_all(*args):
    return sum(args)

print(sum_all(1, 2, 3, 4))  # 10

# 3. **kwargs: 개수 제한 없는 키워드 인자를 딕셔너리(dict)로 수집
def calc(func, **kwargs):
    if func == "add":
        return kwargs["n1"] + kwargs["n2"]

print(calc("add", n1=1, n2=3))  # 4
```

---

## 3. 스코프(Scope)와 LEGB 규칙

파이썬이 변수 이름을 탐색하는 순서는 **LEGB 규칙**을 따른다.

1. **L (Local)**: 현재 함수 내부
2. **E (Enclosing)**: 중첩 함수에서 바깥쪽 함수
3. **G (Global)**: 모듈(파일) 최상위 레벨
4. **B (Built-in)**: 파이썬 내장 네임스페이스 (`len`, `print` 등)

```python
my_score = 50  # Global

def update_score():
    global my_score
    my_score = 80  # Global 변수 직접 수정

def outer():
    x = 10
    def inner():
        nonlocal x  # Enclosing 스코프 변수 수정
        x = 20
    inner()
    print(x)  # 20
```

> **주의**: 파이썬에서 `if`나 `for` 블록은 별도의 Local 스코프를 만들지 않는다. 또한 함수 안에서 전역 리스트에 `country.append("usa")`처럼 메서드를 호출하는 것은 재할당이 아니므로 `global` 없이도 동작하지만, `country = ["usa"]`처럼 대입하면 새로운 Local 변수가 생성된다.

---

## 4. 고위 함수(Higher-Order Function)와 데코레이터(Decorator)

파이썬에서 **함수는 일급 객체(First-Class Object)**다. 변수에 저장하고, 다른 함수의 인자로 넘기고, 함수의 반환값으로 돌려줄 수 있다.

```python
def add(a, b):
    return a + b

def calc(a, b, func):
    return func(a, b)

print(calc(10, 5, add))  # 15
```

이 성질을 활용해 **원본 함수를 수정하지 않고 앞뒤로 기능을 확장**하는 패턴이 바로 **데코레이터(Decorator)**다.

```python
def log_execution(func):
    def wrapper():
        print("start ...")
        func()
        print("end ...")
    return wrapper

@log_execution
def sample():
    print("I am inside")

sample()
# start ...
# I am inside
# end ...
```

---

## 5. 동적 타이핑(Dynamic Typing)과 강타입(Strong Typing)

- **동적 타이핑(Dynamic Typing)**: 변수 자체가 아니라 **런타임에 할당된 값(객체)**이 타입을 가진다. 따라서 같은 변수에 정수를 넣었다가 문자열을 넣어도 문법 오류가 나지 않는다.
- **강타입(Strong Typing)**: 서로 호환되지 않는 타입 간 암묵적 변환을 허용하지 않는다 (`1 + "a"` → `TypeError`).

```python
a = 1
print(type(a))  # <class 'int'>
a = "A"
print(type(a))  # <class 'str'>
```

---

## 6. 예외 처리 (`try / except / else / finally`)와 커스텀 예외

예외가 발생할 수 있는 코드를 `try`로 감싸 프로그램이 비정상 종료되는 것을 막고 안전하게 복구할 수 있다.

- `try`: 예외가 발생할 가능성이 있는 코드
- `except`: 특정 예외를 잡아 처리
- `else`: `try` 블록에서 **예외가 전혀 발생하지 않았을 때만** 실행
- `finally`: 예외 발생 여부와 관계없이 **항상 실행** (리소스 정리 등)

```python
try:
    sample_dict = {"k": "v"}
    print(sample_dict["no"])
except KeyError as e:
    print(f"KeyError 발생: {e}")
except (IndexError, TypeError) as e:
    print(f"다른 에러 발생: {e}")
else:
    print("에러 없이 정상 완료")
finally:
    print("항상 실행되는 정리 블록")
```

### 커스텀 예외 (`raise`)

`Exception` 클래스를 상속해 도메인에 맞는 사용자 정의 예외를 만들고 `raise`로 발생시킬 수 있다.

```python
class GradeOutOfBoundError(Exception):
    def __init__(self, grade, message):
        self.grade = grade
        super().__init__(f"{message} (입력값: {grade})")

def validate_grade(grade: int):
    if grade < 0 or grade > 100:
        raise GradeOutOfBoundError(grade, "점수는 0에서 100 사이여야 합니다.")
```
