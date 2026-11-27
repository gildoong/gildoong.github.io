---
title: "Python 핵심 정리 (6) — Pydantic으로 데이터 검증과 스키마 관리하기"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, pydantic, validation, serialization, json-schema, typing]
description: Pydantic v2의 BaseModel 정의, 자동 타입 변환, 직렬화·역직렬화(model_validate/model_dump), Optional vs Nullable 필드 차이, 필드 스키마 검사를 정리한다.
---

파이썬은 동적 타이핑 언어이기 때문에 외부 API 응답이나 JSON 파이프라인에서 잘못된 타입의 데이터가 들어와도 런타임 깊은 곳에서야 에러가 터지기 쉽다. **Pydantic**은 파이썬 타입 힌트를 기반으로 **런타임 데이터 검증, 자동 타입 변환, 직렬화/역직렬화**를 깔끔하게 처리해 주는 표준 라이브러리다.

---

## 1. `BaseModel` 정의와 검증

`BaseModel`을 상속해 스키마를 선언하면, 인스턴스 생성 시 필수 필드 누락 여부와 타입을 자동으로 검증한다.

```python
from pydantic import BaseModel

class Car(BaseModel):
    id: int
    maker: str
    model: str
    year: int

car = Car(id=1, maker="Tesla", model="Model X", year=2024)
print(f"{car.id}, {car.maker}, {car.model}, {car.year}")

# 필수 필드 누락 또는 변환 불가능한 타입 전달 시 ValidationError 발생
# Car(id=2)                                              # ValidationError
# Car(id=1, maker="Tesla", model="Model X", year="white") # ValidationError
```

---

## 2. 역직렬화(Deserialization)와 직렬화(Serialization)

Pydantic v2에서는 `model_validate` / `model_dump` 계열 메서드를 사용한다.

```python
car_dict = {
    "id": 2,
    "maker": "Tesla",
    "model": "Model S",
    "year": 2024,
}

# 역직렬화 (dict / JSON 문자열 -> Pydantic 객체)
car = Car.model_validate(car_dict)
car_from_json = Car.model_validate_json('{"id": 2, "maker": "Tesla", "model": "Model S", "year": 2024}')

# 직렬화 (Pydantic 객체 -> dict / JSON 문자열)
print(car.model_dump())
print(car.model_dump_json(indent=4, exclude={"maker"}))
print(car.model_dump_json(include={"model", "year"}))
```

> `model_validate_json()`에는 파이썬 `dict`가 아니라 **JSON 문자열(`'{"id": 4, ...}'`)**을 전달해야 한다.

---

## 3. 자동 타입 변환 (Type Coercion)

외부 JSON에서 숫자나 날짜가 문자열로 들어오는 경우가 흔하다. Pydantic은 안전한 범위에서 이를 선언된 파이썬 타입으로 자동 변환한다.

```python
from datetime import datetime
from pydantic import BaseModel

class User(BaseModel):
    id: int
    signup_ts: datetime

input_data = {
    "id": "123",                        # str -> int로 자동 변환
    "signup_ts": "2021-01-01T12:34:56", # ISO 8601 str -> datetime으로 자동 변환
}

user = User(**input_data)
print(user.id, type(user.id))               # 123 <class 'int'>
print(user.signup_ts, type(user.signup_ts)) # 2021-01-01 12:34:56 <class 'datetime.datetime'>
```

---

## 4. Optional vs Nullable 필드의 핵심 차이

실무에서 가장 자주 헷갈리는 부분이 **기본값이 있는 선택 필드(Optional)**와 **`None`을 허용하지만 필수 입력인 필드(Nullable Required)**의 차이다.

```python
from typing import Optional
from pydantic import BaseModel

# ① 기본값이 있는 선택 필드 (생략 가능, required=False)
class User(BaseModel):
    id: int
    name: str
    email: Optional[str] = None
    age: Optional[int] = 0

u1 = User(id=1, name="John Doe")  # email=None, age=0으로 정상 생성

# ② Nullable이지만 기본값이 없는 필수 필드 (생략 불가!)
class Person(BaseModel):
    age: int | None               # None 값은 허용하지만, 필드 자체를 생략하면 에러!
    bio: Optional[str] = None

# Person()                        # ValidationError: age 필드 누락
p = Person(age=None)              # 정상 동작 (명시적으로 None 전달)
print(p.model_dump_json())        # {"age":null,"bio":null} (JSON에서는 null로 직렬화)
```

| 선언 방식 | `None` 전달 가능? | 필드 생략 가능? |
| :--- | :---: | :---: |
| `age: int` | X | X |
| `age: int \| None` | O | **X (필수)** |
| `age: Optional[int] = None` | O | **O (선택)** |

---

## 5. 모델 필드와 JSON Schema 검사

`model_fields`로 각 필드의 타입·필수 여부·기본값을 코드로 검사할 수 있고, `model_json_schema()`로 OpenAPI나 LLM Structured Output 등에 바로 넘길 수 있는 JSON Schema를 생성할 수 있다.

```python
print(User.model_fields)       # 필드별 FieldInfo(annotation, required, default 등)
print(User.model_json_schema()) # 표준 JSON Schema 딕셔너리 반환
```
