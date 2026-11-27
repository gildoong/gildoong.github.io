---
title: "Python 핵심 정리 (4) — 객체지향(클래스·생성자·상속)과 파일·CSV 입출력"
categories: [Python, 개념 정리]
subcategory: Python 핵심
subcategory_tag: python-core
tags: [python, oop, class, inheritance, file-io, csv, with-statement]
description: Python 클래스와 생성자(__init__), 상속과 super(), 인스턴스 메모리 구조, 그리고 with 구문을 활용한 안전한 파일 및 CSV 입출력을 정리한다.
---

데이터와 그 데이터를 다루는 동작을 하나로 묶는 **객체지향 프로그래밍(OOP: 클래스, 생성자, 메서드, 상속)**과 외부 데이터를 읽고 쓰는 **파일 및 CSV 입출력** 핵심 패턴을 정리한다.

---

## 1. 클래스(Class)와 인스턴스(Instance)

- **클래스(Class)**: 객체를 만들기 위한 설계도 (관례상 `PascalCase`로 명명)
- **인스턴스(Instance)**: 클래스를 메모리에 실체화한 객체
- **속성(Attribute)**: 객체가 가진 데이터(상태)
- **메서드(Method)**: 객체가 수행하는 동작(클래스 내부에 정의된 함수)

### 생성자 (`__init__`)와 `self`

`__init__`은 인스턴스가 생성될 때 자동으로 호출되어 초기 상태를 설정한다. `self`는 생성된 인스턴스 자기 자신을 가리킨다.

```python
class Car:
    def __init__(self, color: str, engine_type: str):
        self.color = color
        self.engine_type = engine_type
        self.speed = 0
        self.is_started = False

    def start_engine(self):
        self.speed = 0
        self.is_started = True

    def speed_up(self, amount: int):
        self.speed += amount

    def speed_down(self, amount: int):
        self.speed -= amount

tesla = Car(color="green", engine_type="electric")
print(vars(tesla))  # 인스턴스의 모든 속성을 딕셔너리로 확인
tesla.start_engine()
tesla.speed_up(30)
print(tesla.speed)  # 30
```

---

## 2. 클래스 상속(Inheritance)과 `super()`

공통 속성과 메서드를 부모 클래스에 정의하고, 자식 클래스가 이를 물려받아 필요한 부분만 확장하거나 재정의(Overriding)할 수 있다.

```python
class Car:
    def __init__(self):
        self.wheel_count = 4
        self.door_count = 2

    def start(self):
        print("started...")

    def drive(self):
        print("driving...")


class ElectricCar(Car):
    def __init__(self):
        super().__init__()  # 부모 클래스의 __init__ 호출

    def start(self):
        super().start()     # 부모 메서드 실행 후 기능 확장
        print("No sound ...")


class CombustionEngineCar(Car):
    def start(self):
        super().start()
        print("vroooom...")


ec = ElectricCar()
ec.start()
# started...
# No sound ...

cec1 = CombustionEngineCar()
cec2 = CombustionEngineCar()
print(id(cec1) == id(cec2))  # False — 같은 클래스라도 인스턴스마다 별도 메모리 공간 차지
```

---

## 3. 파일 입출력 (`open`과 `with` 컨텍스트 매니저)

파일을 `open()`으로 열면 사용이 끝난 뒤 반드시 `close()`로 닫아야 메모리와 파일 디스크립터 누수를 막을 수 있다. 파이썬에서는 **`with` 문**을 사용하면 블록을 빠져나갈 때 예외가 발생하더라도 자동으로 파일을 닫아준다.

| 모드 | 설명 |
| :--- | :--- |
| `"r"` | 읽기 전용 (기본값) |
| `"w"` | 쓰기 전용 (기존 파일 내용을 **덮어씀**, 없으면 생성) |
| `"a"` | 이어쓰기 (기존 파일 끝에 **추가**, 없으면 생성) |

```python
# 권장 방식: with 구문 사용 (자동 close)
with open("README.txt", "r", encoding="utf-8") as f:
    content = f.read()

with open("WRITEME.txt", "w", encoding="utf-8") as f:
    f.write("Hello\n")

with open("WRITEME.txt", "a", encoding="utf-8") as f:
    f.write("Appended line\n")
```

---

## 4. CSV 파일 다루기 (`csv` 모듈 vs `pandas`)

CSV 파일은 일반 텍스트처럼 읽을 수도 있지만, 쉼표 파싱과 컬럼 접근을 위해 표준 `csv` 모듈이나 `pandas`를 쓰는 것이 훨씬 편하다.

```python
# 1. 표준 csv 모듈 사용
import csv

with open("sample.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)  # 첫 줄(헤더) 건너뛰기
    for row in reader:
        print(row[0])      # 0번째 컬럼 출력

# 2. pandas 사용 (데이터 분석·엔지니어링 표준)
import pandas as pd

df = pd.read_csv("sample.csv")
print(df["country"])       # 컬럼 이름으로 바로 접근
```
