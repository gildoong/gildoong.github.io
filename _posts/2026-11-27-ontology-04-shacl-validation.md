---
title: "온톨로지 (4) — SHACL을 통한 지식 그래프 데이터 검증"
categories: [AI/LLM, 개념 정리]
subcategory: 온톨로지
subcategory_tag: ontology
tags: [ontology, shacl, knowledge-graph, data-quality, ai]
description: "RDF 지식 그래프의 구조와 제약 조건을 선언적으로 검증하는 SHACL(Shape, Target, Node/Property Shape)을 정리한다."
---

## SHACL을 통한 검증

### 생성이 아니라 검증의 문제

지금까지 다룬 파이프라인은 원천 데이터를 어떻게 수집하고, 온톨로지와 어떻게 매핑해서, RDF 그래프로 어떻게 만드는가에 집중했다. 그런데 만들어진 그래프가 정말 우리가 기대한 구조와 의미를 만족하는가는 별개의 질문이다. 생성이 아니라 검증의 문제다.

SHACL(Shapes Constraint Language)은 바로 이 질문을 다루는 기술이다.

### SHACL이란

SHACL은 RDF 그래프를 규칙으로 검사하는 언어다. 검증하려는 데이터 그래프(data graph)와, 그 데이터가 지켜야 할 규칙을 담은 shapes graph, 이렇게 두 개의 그래프를 입력으로 받아서 위반 사항을 리포트로 출력한다.

흥미로운 점은 SHACL의 규칙 자체도 RDF 그래프 형태로 표현된다는 것이다. 규칙도 그래프고, 검사 대상도 그래프다. 그래서 SHACL은 그래프용 테스트 코드에 가깝다고 표현하는 게 맞다.

관계형 DB에 익숙하다면 이렇게 비교하면 쉽다. 관계형 DB에서 NOT NULL, datatype check, referential integrity, row-level quality rule 같은 제약을 걸어서 데이터 품질을 관리하는 것처럼, 그래프에서는 SHACL이 같은 역할을 한다.

그래프에서 SHACL로 검사할 수 있는 조건들은 이렇다.

- 노드가 어떤 타입인지 (이 노드가 Order 클래스인가?)
- 필수 속성이 있는지 (Customer에 email이 반드시 있는가?)
- 관계가 몇 개 이상인지 (Order는 최소 하나의 Product와 연결되어 있는가?)
- 값 타입이 맞는지 (price가 숫자인가?)
- 특정 경로가 존재하는지 (Order에서 시작해서 Brand까지 도달할 수 있는가?)

실무적으로는 이 규칙 묶음을 그래프용 데이터 계약처럼 운영할 수 있다. 파이프라인이 새 트리플을 생성할 때마다 SHACL 검증을 실행하고, 위반이 발생하면 적재를 막거나 알림을 보내는 방식이다. 관계형 DB에서 마이그레이션 전에 제약 조건 검사를 돌리는 것과 같은 맥락이다.

온톨로지를 설계하는 것과 SHACL로 그 설계를 검증하는 것은 함께 가야 한다. 온톨로지가 "무엇이 되어야 하는가"를 정의한다면, SHACL은 "실제로 그렇게 되어 있는가"를 확인한다.

---

## SHACL의 핵심 구조

### Shape, Target, Node Shape, Property Shape

SHACL을 구성하는 핵심 개념은 네 가지다.

Shape은 검증 규칙의 묶음이다. 하나의 Shape 안에 여러 규칙을 담을 수 있고, 이 Shape이 shapes graph를 이룬다.

Target은 어떤 노드에 이 규칙을 적용할지 정하는 기준이다. "Customer 타입인 노드 전부에 이 Shape을 적용해라"처럼 대상 범위를 지정한다.

Node Shape은 노드 자체에 대한 규칙이다. 이 노드가 어떤 타입이어야 하는지, 어떤 클래스에 속해야 하는지를 검사한다.

Property Shape은 노드의 특정 속성이나 경로에 대한 규칙이다. email은 문자열이어야 한다, containsProduct는 최소 1개여야 한다 같은 것들이 Property Shape으로 표현된다.

### Turtle: SHACL을 사람이 읽기 쉽게 적는 문법

SHACL 규칙은 RDF 그래프 형태로 표현된다고 했다. 그런데 RDF를 날것으로 쓰면 장황해서 읽기 어렵다. 그래서 실제로는 Turtle이라는 문법으로 작성하는 경우가 많다.

Turtle은 RDF를 텍스트로 짧고 읽기 쉽게 적도록 도와주는 직렬화 문법이다. RDF graph는 triple의 집합이고, Turtle은 이 triple을 간결하게 표현한다. 기억해둘 문법 규칙은 몇 가지 없다.

- `a`는 `rdf:type`의 축약형이다. "이것은 무슨 타입이다"를 뜻한다
- `@prefix`는 접두사 선언이다. 긴 URI를 짧게 쓰기 위해 사용한다
- `;`는 같은 주어(subject)를 반복할 때 쓴다
- `,`는 같은 주어/술어에서 object를 여러 개 적을 때 쓴다
- `.`는 한 triple 문장의 끝을 뜻한다
- `[...]` 대괄호는 이름 없는 임시 노드(blank node)를 뜻한다

### 실제 Shape 예시

앞서 설명한 CustomerShape과 OrderShape을 Turtle로 작성하면 이렇게 된다.

```txt
@prefix ex:  <http://example.com/> .
@prefix sh:  <http://www.w3.org/ns/shacl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

ex:CustomerShape
    a sh:NodeShape ;
    sh:targetClass ex:Customer ;
    sh:property [
        sh:path ex:customerId ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
    ] ;
    sh:property [
        sh:path ex:email ;
        sh:datatype xsd:string ;
        sh:minCount 1 ;
    ] .

ex:OrderShape
    a sh:NodeShape ;
    sh:targetClass ex:Order ;
    sh:property [
        sh:path ex:orderId ;
        sh:minCount 1 ;
    ] ;
    sh:property [
        sh:path ex:createdAt ;
        sh:datatype xsd:dateTime ;
    ] ;
    sh:property [
        sh:path ex:orderedBy ;
        sh:class ex:Customer ;
        sh:minCount 1 ;
    ] .
```

코드를 읽는 법은 이렇다. `ex:CustomerShape a sh:NodeShape`은 "CustomerShape은 NodeShape 타입이다"라는 선언이다. `sh:targetClass ex:Customer`는 "Customer 타입인 노드들에 이 Shape을 적용해라"는 뜻이다. 그 아래 `sh:property [...]` 블록들이 각각 하나의 Property Shape이다. `sh:path`로 어떤 속성을 검사할지 지정하고, `sh:minCount`, `sh:maxCount`, `sh:datatype`, `sh:class`로 그 속성이 지켜야 할 규칙을 명시한다.

OrderShape에서 `sh:path ex:orderedBy`에 `sh:class ex:Customer`가 붙은 것은 "orderedBy로 연결되는 노드는 반드시 Customer 클래스여야 한다"는 뜻이다. 단순히 값이 있는지뿐 아니라 연결되는 개체의 타입까지 검사할 수 있다는 게 SHACL의 강점이다.

온톨로지 설계가 바뀌면 Shape도 함께 업데이트해야 한다. 그 두 가지가 항상 일치하는 상태를 유지하는 것이 그래프 품질관리의 핵심이다.
