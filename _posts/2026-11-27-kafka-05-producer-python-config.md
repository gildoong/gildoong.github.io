---
title: "Kafka 프로듀서 실전 — Python 객체 생성과 핵심 설정 완전 정리"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Kafka
subcategory_tag: kafka
tags: [kafka, apache-kafka, producer, python, acks, batch, data-engineering]
description: "Python 클라이언트에서 Kafka Producer를 생성하고 bootstrap.servers, acks, linger.ms, batch.size 등 핵심 옵션을 튜닝하는 방법을 정리한다."
---

### 1. Producer 객체 생성 및 Producer 핵심 설정

# 카프카 프로듀서 객체 생성 및 핵심 설정 (Python)

본 문서는 카프카 강의 4부의 "1. Producer 객체 생성 및 Producer 핵심 설정" 단계를 파이썬 기준으로 정리한 것이다. 사용하는 라이브러리는 `confluent-kafka-python`이며, 프로듀서를 만드는 과정과 이때 지정하는 핵심 설정 두 가지(`bootstrap.servers`, `client.id`)를 세세하게 설명한다.

## 들어가기 전에

백엔드 애플리케이션에서 발생하는 여러 이벤트를 카프카로 전송하려면 먼저 프로듀서라는 객체를 만들어야 한다. 프로듀서는 애플리케이션에서 생성한 데이터를 레코드 형태로 만들어 카프카 클러스터로 보내는 역할을 담당하는 주체이다. 이 프로듀서 객체를 생성할 때 여러 가지 설정값(configuration)을 함께 넘겨 주는데, 이 설정값들이 프로듀서가 어떻게 동작할지를 결정한다.

파이썬에서 프로듀서를 만들려면 `confluent_kafka` 패키지의 `Producer` 클래스를 사용한다. 설정값은 파이썬 딕셔너리(dict)에 담아 이 클래스의 생성자에 전달한다. 딕셔너리의 키(key)가 설정 항목의 이름이고, 값(value)이 그 설정에 부여할 값이다.

설치는 다음과 같이 한다.

```bash
pip install confluent-kafka
```

## 프로듀서 객체 생성

프로듀서를 생성하는 기본 형태는 다음과 같다.

```py
from confluent_kafka import Producer

config = {
    "bootstrap.servers": "broker1.kafka.com:9092,broker2.kafka.com:9092,broker3.kafka.com:9092",
    "client.id": "AD-service-producer",
    # 이후 단계에서 다룰 여러 설정들을 여기에 계속 추가한다.
}

producer = Producer(config)
```

여기서 `config`는 프로듀서의 동작을 정의하는 설정 딕셔너리이다. `Producer(config)`를 호출하는 순간, 이 설정을 바탕으로 프로듀서 객체가 만들어지고 카프카 클러스터와 통신할 준비를 한다.

설정 키는 모두 문자열로 지정한다. 예를 들어 브로커 주소를 지정하는 항목의 이름은 `"bootstrap.servers"`라는 문자열이며, 이 이름은 정확히 일치해야 한다. 철자가 틀리면 해당 설정이 적용되지 않거나 오류가 발생하므로, 설정 키 이름을 정확히 아는 것이 중요하다. 프로듀서에 설정할 수 있는 전체 항목은 confluent-kafka 및 그 기반인 librdkafka의 Configuration 문서에서 확인할 수 있다.

레코드를 실제로 전송할 때는 `produce()` 메서드를 사용한다.

```py
producer.produce(topic="user-update", key="user-123", value="event-payload")
producer.flush()
```

`produce()`는 전송할 토픽, 키, 밸류를 지정하여 레코드를 프로듀서에 넘기는 메서드이다. `flush()`는 프로듀서 내부에 쌓여 있는 레코드들이 모두 브로커로 전송될 때까지 기다리는 메서드이다. 프로듀서의 전송이 어떤 내부 과정을 거치는지는 이후 단계(직렬화, 파티셔닝, 배치, 전송)에서 자세히 다룬다.

## bootstrap.servers

`bootstrap.servers`는 프로듀서가 카프카 클러스터에 처음 연결할 때 접속할 브로커들의 주소 목록을 지정하는 설정이다. 프로듀서가 데이터를 카프카로 보내려면 당연히 클러스터와 연결되어 있어야 하고, 그 연결의 시작점이 되는 브로커 주소를 여기에 적는다.

주소는 `호스트:포트` 형태로 적으며, 여러 개를 적을 때는 콤마(,)로 구분한다. 콜론(:)을 기준으로 앞쪽이 브로커의 호스트 이름, 뒤쪽이 포트 번호이다.

```py
config = {
    "bootstrap.servers": "broker1.kafka.com:9092,broker2.kafka.com:9092,broker3.kafka.com:9092",
}
```

위 예시는 세 개의 브로커를 지정한 것이다. `broker1.kafka.com`이라는 호스트의 `9092` 포트, `broker2.kafka.com`의 `9092` 포트, `broker3.kafka.com`의 `9092` 포트를 콤마로 구분하여 나열했다.

### 모든 브로커를 다 적을 필요는 없다

만약 브로커가 50개인 대규모 환경이라면 50개를 모두 적어야 할까? 그렇지 않다. 이 목록에 적힌 브로커 중 하나만 연결되면, 프로듀서가 그 브로커로부터 클러스터에 속한 전체 브로커 목록을 알아서 받아온다. 즉 `bootstrap.servers`는 클러스터로 들어가는 "입구" 역할을 하는 몇 개의 브로커만 알려 주면 되고, 나머지 브로커 정보는 프로듀서가 내부적으로 자동으로 파악한다. 그래서 이름도 "bootstrap(부트스트랩)", 즉 최초 진입점이라는 의미를 담고 있다.

### 최소 두 개 이상을 지정하는 것이 좋다

하나만 지정해도 전체 목록을 받아올 수는 있다. 하지만 만약 그 하나로 지정한 브로커 서버가 다운되어 있다면, 프로듀서가 클러스터에 처음 연결할 방법이 없어져 전체 브로커 목록을 받아오지 못하는 문제가 생긴다. 이렇게 되면 서비스 안정성에 문제가 발생한다.

그래서 최소 두 개 이상의 브로커를 지정하는 것을 권장한다. 하나가 다운되어 있어도 다른 하나로 진입할 수 있기 때문이다. 다만 두 개도 둘 다 동시에 문제가 생길 가능성을 생각하면 다소 아슬아슬할 수 있으므로, 실무에서는 안정성을 위해 기본적으로 세 개 정도 적어 주는 경우가 많다. 클러스터에 존재하는 모든 브로커를 적을 필요는 없지만, 안정성 측면에서 두세 개 정도는 적어 주는 것이 바람직하다.

## client.id

`client.id`는 프로듀서에 논리적인 이름을 부여하는 설정이다. 이 프로듀서가 어떤 서비스 역할을 담당하는지를 사람이 알아보기 쉬운 이름으로 붙여 주는 것이다.

예를 들어 지금 만드는 프로듀서가 광고 서비스에서 데이터를 카프카로 적재하는 역할을 한다고 하자. 그러면 이 프로듀서가 광고 서비스용임을 나타내기 위해 `"AD-service-producer"`와 같은 이름을 붙일 수 있다. 더 구체적으로 하고 싶다면 프로듀서 이름 뒤에 그 서버의 인스턴스 이름까지 묶어서 지정할 수도 있다.

```py
config = {
    "bootstrap.servers": "broker1.kafka.com:9092,broker2.kafka.com:9092,broker3.kafka.com:9092",
    "client.id": "AD-service-producer",
}
```

`client.id`의 기본값은 빈 문자열("")이다. 즉 지정하지 않아도 프로듀서는 동작하지만, 지정해 두면 아래와 같은 이점이 있다.

### 부여된 이름은 브로커 쪽에 기록된다

프로듀서가 카프카 클러스터로 메시지를 보내면, 그 요청은 브로커 쪽에 기록으로 남는데 이때 `client.id`가 함께 기록된다. 이렇게 이름이 함께 남기 때문에 다음과 같은 목적으로 활용할 수 있다.

첫째, 로깅과 디버깅 목적이다. 프로듀서가 보낸 요청이 로그로 남을 때 `client.id`가 함께 찍히므로, 나중에 로그를 보거나 문제를 추적할 때 "이 요청이 어떤 서비스로부터 온 것인지"를 바로 알 수 있다. 만약 `client.id`를 지정하지 않았다면 요청을 보낸 주체가 IP 주소 같은 형태로만 남게 되는데, 그러면 이게 무슨 서비스에서 온 요청인지 곧바로 파악하기가 어렵다. 이름을 붙여 두면 로그만 봐도 어떤 서비스가 보낸 것인지 즉시 식별할 수 있어 편하다.

둘째, 각종 메트릭(metrics)과 통계 정보를 집계하고 확인하는 용도이다. `client.id` 단위로 지표를 확인할 수 있으므로, 특정 서비스의 프로듀서가 어떻게 동작하고 있는지를 모니터링하기 편하다.

셋째, 쿼터(quota) 설정 용도이다. 카프카를 사용하는 클라이언트의 사용량(쿼터)을 `client.id` 단위로 제한하거나 설정하는 것이 가능하다. 여기서 말하는 클라이언트는 프로듀서뿐 아니라 컨슈머도 포함된다. 특정 클라이언트가 과도하게 자원을 쓰지 않도록 `client.id`를 기준으로 사용량을 관리할 수 있다.

### client.id와 group.id를 혼동하면 안 된다

주의할 점이 있다. `client.id`는 컨슈머 쪽에 존재하는 `group.id`라는 개념과 혼동해서는 안 된다. `group.id`는 컨슈머 측면에서 존재하는 개념으로, 프로듀서의 `client.id`와는 전혀 다른 것이다. 이름이 비슷해 헷갈릴 수 있으나, `client.id`는 클라이언트(프로듀서 또는 컨슈머) 개별에 붙이는 논리적 이름이고, `group.id`는 컨슈머들을 묶는 그룹의 식별자라는 점에서 역할이 다르다. 프로듀서 설정에서는 `group.id`를 사용하지 않는다.

# 카프카 프로듀서 직렬화(Serialization)와 파티셔닝(Partitioning) (Python)

## 2. 직렬화 (Serialization)

### 카프카 브로커는 바이트 배열만 저장한다

카프카 브로커는 레코드의 키(key)와 밸류(value)를 오직 바이트 배열(byte array)로만 저장한다. 브로커 입장에서는 그 데이터가 원래 문자열이었는지 숫자였는지 어떤 객체였는지 전혀 알지 못하며 관심도 없다. 그저 바이트 덩어리로 받아서 바이트 덩어리로 저장할 뿐이다.

따라서 프로듀서(애플리케이션) 쪽에서 파이썬 문자열이든 정수든 딕셔너리든 어떤 타입의 데이터를 다뤘든 간에, 그것을 카프카에 적재하려면 반드시 바이트 배열로 변환해 주어야 한다. 이렇게 어떤 값을 바이트 배열로 바꾸는 과정을 직렬화(serialization)라고 한다.

키와 밸류는 서로 다른 데이터이므로, 키를 바이트로 바꾸는 직렬화기(serializer)와 밸류를 바이트로 바꾸는 직렬화기가 각각 필요하다.

### 파이썬에서 직렬화를 처리하는 두 가지 방식

파이썬 `confluent-kafka`에서 직렬화를 처리하는 방식은 두 가지가 있다.

첫째는 기본 `Producer`를 쓰면서 `produce()`를 호출하기 전에 애플리케이션이 직접 값을 바이트로 인코딩하여 넘기는 방식이다. 이 경우 별도의 직렬화 설정을 하지 않고, 파이썬 문자열을 `.encode("utf-8")`로 바이트로 바꾸어 전달한다.

```py
from confluent_kafka import Producer

producer = Producer({"bootstrap.servers": "localhost:9092"})

# 값을 직접 bytes로 인코딩하여 전달한다.
producer.produce(
    topic="user-update",
    key="user-123".encode("utf-8"),
    value="hello-event".encode("utf-8"),
)
producer.flush()
```

둘째는 `SerializingProducer`를 쓰면서 `key.serializer`와 `value.serializer`를 설정으로 지정하는 방식이다. 이 방식은 직렬화기를 프로듀서에 등록해 두면, `produce()`에 파이썬 객체를 그대로 넘겨도 프로듀서가 내부적으로 바이트로 변환해 준다.
강의에서 설명하는 "키와 밸류를 바이트 배열로 직렬화하는 Serializer 클래스를 지정한다"는 개념에 대응하는 것이 바로 이 방식이다.

```py
from confluent_kafka import SerializingProducer
from confluent_kafka.serialization import StringSerializer

config = {
    "bootstrap.servers": "localhost:9092",
    "key.serializer": StringSerializer("utf_8"),
    "value.serializer": StringSerializer("utf_8"),
}

producer = SerializingProducer(config)

# 파이썬 문자열을 그대로 넘기면 등록된 StringSerializer가 bytes로 변환한다.
producer.produce(topic="user-update", key="user-123", value="hello-event")
producer.flush()
```

위 예제에서는 키와 밸류 모두 문자열이므로 둘 다 `StringSerializer`를 등록했다. 즉 이 프로듀서가 다루는 레코드의 키 타입도 문자열, 밸류 타입도 문자열이라는 것을 이 설정을 통해 알 수 있다.

### 사용할 수 있는 직렬화기의 종류

`SerializingProducer`에서 지정할 수 있는 직렬화기는 크게 세 가지 갈래가 있다.

첫째, 라이브러리가 기본으로 제공하는 직렬화기이다. `confluent_kafka.serialization` 네임스페이스에 `StringSerializer`(문자열), `IntegerSerializer`(정수), `DoubleSerializer`(실수)가 기본 제공된다. 다루려는 키·밸류 타입에 맞춰 이 중 하나를 골라 등록하면 된다.

둘째, 직접 구현한 직렬화기이다. 기본 제공 직렬화기로 충분하지 않다면, `confluent_kafka.serialization.Serializer` 클래스를 상속하여 나만의 직렬화 로직을 구현해 등록할 수 있다. 직렬화기는 값과 컨텍스트를 받아 바이트를 돌려주는 호출 가능한(callable) 객체이면 된다.

셋째, 라이브러리에서 제공하는 스키마 기반 직렬화기이다. 저장하려는 데이터의 구조(스키마)가 시간이 지나며 계속 바뀔 수 있는데, 이런 스키마 변경(버전 관리)을 잘 다뤄 주는 직렬화 방식을 쓰는 것이 가장 좋다. `confluent_kafka.schema_registry` 네임스페이스에는 Confluent Schema Registry와 연동되는 `AvroSerializer`(Avro), `JSONSerializer`(JSON Schema), `ProtobufSerializer`(Protobuf)가 기본 제공된다. Avro 등을 쓰면 스키마가 바뀌더라도 스키마 레지스트리가 버전을 관리해 주므로, 프로듀서와 컨슈머 사이의 데이터 호환성을 안전하게 유지할 수 있다.

### 키를 쓰지 않는 경우

카프카에서 키는 필수가 아니라 옵션이다. 그렇다면 키를 쓰지 않을 때 키 직렬화기는 어떻게 처리해야 할까? 강의에서는 두 가지 접근을 소개한다.

첫째, 키 직렬화기로는 그냥 문자열 직렬화기(`StringSerializer`)를 등록해 두고, 실제 키 값에는 `None`(널)을 전달하는 방식이다. 파이썬의 `StringSerializer`는 `None` 객체를 카프카 Null로 처리하므로 키 없이도 문제없이 동작한다.

```py
producer.produce(topic="user-update", key=None, value="hello-event")
```

둘째, 이 프로듀서는 키를 절대 쓰지 않는다는 것이 확정이라면, "키를 명시적으로 쓰지 않는다"는 의도를 코드로 드러내기 위한 방식을 택할 수 있다. 자바에는 이를 위한 `VoidSerializer`가 있다. 파이썬 `confluent-kafka`에는 동일한 이름의 `VoidSerializer`가 기본 제공되지 않으므로, 키 직렬화기를 등록하지 않거나(또는 명시적으로 `None` 처리), 키를 항상 `None`으로 넘기는 방식으로 같은 의도를 표현한다. *핵심은 키를 쓰지 않더라도 키 직렬화 처리 방식을 명확히 정해 둔다는 점이다.*

## 3. 파티셔닝 (Partitioning)

파티셔닝은 하나의 레코드가 토픽 내의 여러 파티션 중 어느 파티션으로 향해야 하는지, 그 목적지 파티션을 결정하는 과정이다. 직렬화가 끝난 뒤 이 단계에서 각 레코드의 목적지 파티션이 정해진다.

### 파티셔너 지정 (partitioner)

레코드가 어느 파티션으로 프로듀싱되어야 하는지를 결정하는 주체를 파티셔너(partitioner)라고 한다. 파티셔너를 별도로 지정하지 않으면 프로듀서에 내장된 기본 파티셔너가 동작한다.

파이썬 `confluent-kafka`에서는 파티셔너를 `partitioner`라는 설정으로 지정하며, 문자열 값으로 내장 파티셔너의 이름을 넣는다. 지정 가능한 값에는 다음과 같은 것들이 있다.

- `consistent_random`: 기본값. 키가 있으면 키를 해싱하여 파티션을 정하고, 키가 없으면 무작위(random)로 파티션을 정한다.
- `consistent`: 키가 있으면 해싱, 키가 없으면 항상 특정 파티션으로 보낸다.
- `murmur2`, `murmur2_random`: 자바 클라이언트의 기본 파티셔너와 호환되는 해싱 방식이다. 만일 하나의 토픽에 파이썬과 자바 프로듀서가 동시에 데이터를 넣는다면, 파이썬에서 이것을 활용하여 해싱 방식을 맞춰줄 수 있다. 작동 방식은 `consistent_random` 과 같다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "partitioner": "murmur2_random",  # 지정하지 않으면 consistent_random이 기본값
}
```

파이썬 `confluent-kafka`는 자바처럼 임의의 커스텀 파티셔너 클래스를 등록하는 방식을 기본으로 제공하지는 않는다. 대신 위와 같은 내장 파티셔너 중에서 선택하며, 특정 파티션을 강제로 지정하고 싶을 때는 `produce()` 호출 시 `partition` 인자에 파티션 번호를 직접 넘긴다.

### 목적지 파티션이 결정되는 우선순위

레코드의 목적지 파티션은 다음 우선순위대로 결정된다. 위쪽 조건이 적용되지 않으면 아래 조건으로 내려간다.

1. `produce()` 호출 시 파티션 번호를 직접 명시한 경우, 그 번호를 그대로 사용한다. (자바의 ProducerRecord에 partition number를 직접 명시한 경우에 대응한다.)
2. 파티션 번호를 직접 명시하지 않았고, 커스텀(또는 지정된) 파티셔너가 있다면 그 파티셔너가 계산한 파티션 번호를 사용한다.
3. 파티션 번호도 파티셔너 지정도 없지만 키가 있고 키를 무시하라는 설정이 켜져 있지 않다면, 키를 해싱한 결과로 파티션을 결정한다.
4. 키가 없거나 키를 무시하도록 설정된 경우, 스티키 파티셔닝(Sticky Partitioning) 방식으로 동작한다.

파이썬에서 1번은 다음과 같이 `produce()`의 `partition` 인자로 표현된다.

```py
# 1. 파티션을 직접 명시 → 그 파티션으로 전송
producer.produce(topic="user-update", value="event", partition=2)

# 3. 키가 있으면 키 해싱으로 파티션 결정 (기본 partitioner 동작)
producer.produce(topic="user-update", key="user-123", value="event")

# 4. 키가 없으면 스티키/랜덤 방식으로 파티션 결정
producer.produce(topic="user-update", value="event")
```

### 스티키 파티셔닝 (Sticky Partitioning)

스티키 파티셔닝은 카프카 2.4(2019년)부터 도입된 방식이며, 그 이전에는 라운드 로빈(Round Robin) 방식이 쓰였다. 스티키 파티셔닝은 라운드 로빈과 유사하되, 하나의 파티션으로 향하는 배치가 다 채워질 때까지 그 파티션에 레코드를 몰아 넣고, 배치가 채워지면 그 파티션으로 전송한 뒤 다른 파티션 하나를 골라 같은 과정을 반복한다. 이렇게 특정 파티션에 "달라붙어(sticky)" 배치를 채우는 방식이 배치 효율을 높인다.

### 파티셔너를 지정하지 않았을 때의 동작

파티셔너를 따로 지정하지 않았다면 위 우선순위 중 2번(커스텀 파티셔너)은 건너뛰고 1 → 3 → 4 순서로 동작한다. 즉 파티션을 직접 명시하면 그것을 쓰고, 아니면 키가 있을 때 키 해싱, 키가 없으면 스티키 방식으로 파티션이 정해진다.

### 키를 무시하도록 하는 설정

자바에는 `partitioner.ignore.keys`(기본값 false)라는 설정이 있어, true로 바꾸면 키가 있어도 파티션 결정에 키를 사용하지 않게 만들 수 있다.

파이썬 `confluent-kafka`에는 이에 정확히 대응하는 설정이 없다. 앞서 본 내장 파티셔너들은 모두 키가 있으면 키를 해싱하므로, 파티셔너 설정만으로 "키를 무시"할 수는 없다. 파이썬에서 파티션 결정에 키를 반영하지 않으려면, `produce()` 호출 시 키를 넘기지 않거나(`key=None`), `partition` 인자로 파티션을 직접 지정하는 방식을 쓴다. 후자의 경우, 우선순위상 직접 지정한 파티션이 키보다 앞서므로 키가 있어도 파티션 계산이 일어나지 않는다.

## 4. 카프카 프로듀서 어큐뮬레이션(Accumulation)과 압축(Compression) (Python)

직렬화와 파티셔닝이 끝난 레코드가 곧바로 전송되는 것이 아니라, 프로듀서 내부의 버퍼(어큐뮬레이터)에 배치 단위로 모였다가 전송되는 과정과, 이때 적용할 수 있는 배치·버퍼·압축 관련 설정을 세세하게 설명한다.

## 들어가기 전에: 파이썬 클라이언트의 설정 이름

파이썬 `confluent-kafka`는 내부적으로 C 라이브러리인 librdkafka를 사용한다. 배치·압축 관련 설정 중 일부는 이름이 그대로이고, 일부는 librdkafka 고유의 이름을 쓴다. 본 문서에서 다루는 설정의 이름과 기본값은 다음과 같다.

- `batch.size`: 배치 하나의 최대 크기. 기본값 16KB(16384 바이트).
- `linger.ms`: 배치를 채우기 위해 기다리는 시간. 기본값 5ms. (librdkafka에서는 `queue.buffering.max.ms`와 같은 의미이며 `linger.ms`가 그 별칭이다.)
- `queue.buffering.max.kbytes`: 프로듀서 큐(버퍼)에 허용되는 전체 메시지 크기의 상한선. 강의의 `buffer.memory`에 대응한다. 기본값 약 1GB(1048576 KB)이며, 모든 토픽·파티션이 공유한다.
- `compression.type`: 압축 방식. 기본값 none.

여기서 유의할 점은, 강의(자바)의 `buffer.memory`(기본 32MB)와 파이썬의 `queue.buffering.max.kbytes`는 "프로듀서가 버퍼링에 쓸 수 있는 전체 메모리의 상한선"이라는 역할은 같지만 이름과 기본값이 다르다는 것이다. 아래 설명에서는 개념은 강의를 따르되 파이썬 설정 이름으로 서술한다.

## 배치와 버퍼의 기본 개념

직렬화와 목적지 파티션 결정이 끝나면 레코드는 곧바로 전송되지 않고, 프로듀서 내부의 어큐뮬레이터에 각 토픽의 파티션별로 배치(batch) 단위로 모인다. 배치에 모아 한 번에 보내는 것이 개별로 하나씩 보내는 것보다 네트워크 오버헤드가 적어 처리량(throughput)이 좋기 때문이다. 어큐뮬레이터 안에는 각 토픽·파티션에 대응하는 큐가 있고, 각 큐에 배치가 쌓인다.

## batch.size

![image](/assets/img/posts/kafka-05-producer-python-config/img-01.png)

`batch.size`는 처리량 향상을 위해 같은 파티션으로 향하는 레코드들을 모으는 배치 하나의 크기를 결정한다. 기본값은 16KB이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "batch.size": 16384,  # 16KB (기본값)
}
```

배치와 관련하여 반드시 이해해야 할 핵심은 다음과 같다.

첫째, 단일 레코드가 `batch.size`보다 큰 경우이다. 예를 들어 배치 크기가 16KB인데 어떤 레코드 하나의 크기가 24KB라면, 배치를 쪼개어 나누어 담지 않는다. 대신 그 레코드 크기만큼의 특별한 배치를 하나 만들어 그 안에 해당 레코드 하나만 담는다. 이 배치는 곧바로 가득 차므로 즉시 전송 가능한 상태가 된다.

둘째, 배치가 다 차지 않은 경우이다. 더 이상 들어올 레코드가 없더라도 무한정 기다리지 않는다. `linger.ms` 시간만큼만 기다렸다가 처리한다. 즉 `batch.size`는 반드시 꽉 채워야 하는 값이 아니라 상한선(upper bound)이다. 이 안이 꽉 차지 않아도 전송될 수 있는 단위이다.

셋째, 배치는 버퍼풀에서 `batch.size`만큼의 메모리를 할당받아 만들어진다. 이 때문에 메모리 낭비 가능성이 있다. 예를 들어 16KB 배치에 작은 레코드 하나만 담긴 채 `linger.ms`가 지나 전송되면, 나머지 공간은 낭비된다.

튜닝 시 트레이드오프는 다음과 같다. 배치 크기가 작으면 처리량이 낮아지고, 배치 크기가 크면 메모리 낭비 가능성이 커진다. 트래픽이 크지 않은데 배치만 크게 잡으면 매번 빈 공간이 낭비되기 때문이다.

`batch.size`를 0으로 설정하면 배치로 동작하는 것이 비활성화(disable)되어 레코드 단위로 전송된다.

한 가지 유의할 점은, 이러한 배치 동작 방식은 파티셔닝 방식과 전혀 무관하다는 것이다. 스티키(sticky) 방식이든 키 해싱(hashing) 방식이든 커스텀(custom) 파티셔너 방식이든, 어떤 파티셔닝을 쓰더라도 배치는 동일하게 동작한다.

## linger.ms

`linger.ms`는 배치가 다 차지 않았을 때 배치를 채우기 위해 기다리는 시간이다. 기본값은 5ms이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "linger.ms": 5,  # 기본값
}
```

동작 원리는 다음 두 가지로 요약된다.

첫째, 배치가 다 차지 않아도 `linger.ms` 시간만큼만 기다렸다가 처리된다. `batch.size`가 배치 크기의 상한선이라면, `linger.ms`는 그 배치를 채우기 위해 기다리는 최대 시간의 상한선이다.

둘째, `linger.ms` 시간이 지나지 않았더라도 배치가 다 찼으면 곧바로 처리된다. 즉 `linger.ms`는 배칭을 위한 지연의 상한선일 뿐, 이 시간을 무조건 기다린다는 뜻이 아니다.

실시간성이 크게 중요하지 않아 처리량을 더 높이고 싶다면 20ms, 50ms 등으로 늘려 실험해 볼 수 있다.

참고로 카프카 4.0부터 이 값의 기본값이 0ms에서 5ms로 바뀌었다. 링크드인, 넷플릭스 등에서 벤치마크한 결과, 아주 잠깐(5ms)이라도 기다려서 배치로 묶어 보내는 것이 처리량에 훨씬 좋고, 지연(latency)도 0ms일 때와 비슷하거나 오히려 더 좋아지는 결과가 확인되었기 때문이다. 배치로 묶어 왕복 횟수(I/O)가 줄어드는 효과 덕분이다.

## queue.buffering.max.kbytes (자바의 buffer.memory)

이 설정은 프로듀서가 배치들을 위해 할당할 수 있는 메모리의 상한선이다. 강의에서는 `buffer.memory`(기본 32MB)라는 이름으로 다루며, 파이썬 `confluent-kafka`에서는 `queue.buffering.max.kbytes`가 이에 대응한다. 이 값은 프로듀서 내부의 버퍼풀에서 배치들을 할당받을 때 그 총합이 넘을 수 없는 최댓값이다. 모든 토픽과 파티션이 이 버퍼를 공유한다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "queue.buffering.max.kbytes": 32768,  # 32MB 상당으로 제한하고 싶을 때
}
```

버퍼풀 내부에는 재사용 목적으로 배치들을 모아 두는 프리(free) 큐가 존재한다. 다만 모든 배치가 아니라 `batch.size`에 해당하는 크기의 배치들만 이 프리 큐에 모아 둔다. 한번 사용되어 비워진 배치가 재사용을 위해 이 큐로 들어간다.  즉, 배치 크기보다 큰 레코드가 들어와 배치 사이즈보다 큰 큐가 있다면 재사용하지 않는다는 말이다.

![image](/assets/img/posts/kafka-05-producer-python-config/img-02.png)

### 레코드를 어큐뮬레이터에 추가할 때의 동작 원리

레코드를 어큐뮬레이터에 추가(append)할 때의 동작은 다음과 같다. 이는 `produce()`를 호출한 뒤 내부적으로 이어지는 과정이다.

먼저 해당 파티션에 이미 배치가 있고 그 배치에 레코드를 담을 잔여 공간이 있으면, 레코드를 그 배치에 그대로 추가한다.

담을 공간이 없으면 버퍼풀에 새 메모리 할당을 요청하며, 다음 우선순위대로 동작한다.

1. 요청한 크기가 `batch.size`와 동일하고 프리 큐에 재사용 가능한 배치가 있으면, 그 배치를 할당한다.
2. 아니라면, 최대 메모리(`queue.buffering.max.kbytes`, 강의의 buffer.memory) 대비 여유 공간이 있으면 새 배치를 만들어 할당한다.
3. 아니라면, 여유 공간이 생길 때까지 최대 `max.block.ms` 동안 기다린다. 이때 `produce()`를 호출한 스레드가 블락된다.
4. `max.block.ms`만큼 기다려도 여유 공간이 생기지 않으면 예외(exception)가 발생한다.

즉 버퍼풀이 가득 차면 `produce()`(자바의 send())가 블락된다는 점이 핵심이다.

## max.block.ms

`max.block.ms`는 `produce()`(자바의 send())가 최대로 대기(블락)해야 하는 시간이다. 기본값은 60초이다.

해당 시간이 지나도록 프로듀서의 버퍼풀이 가득 차 레코드를 배치에 담을 자리가 나지 않으면 예외가 발생한다.

스레드가 블락된다는 것은 중요한 의미를 갖는다. 트래픽이 아주 많은 환경에서 이런 블락이 크게 늘어나면, 애플리케이션 서버의 스레드 풀이 고갈되어 서비스 불능 상태에 빠질 수도 있기 때문이다. "블락된다"는 지점은 항상 성능·안정성과 관련하여 유심히 봐야 한다.

또한 `max.block.ms`는 `produce()`(send())뿐 아니라 프로듀서의 다른 메서드에서도 최대 블락 시간 용도로 사용된다.

파이썬 `confluent-kafka`에서도 이에 대응하는 개념이 있다. 파티션 정보 조회는 `list_topics()`로 하며, 트랜잭션은 `init_transactions()`, `send_offsets_to_transaction()`, `commit_transaction()`, `abort_transaction()` 메서드로 사용한다. 즉 `max.block.ms`는 버퍼가 가득 찼을 때의 `produce()` 블락뿐 아니라, 이런 메타데이터·트랜잭션 관련 동작에서도 최대 대기 시간으로 쓰인다.

## compression.type

`compression.type`은 레코드를 압축해서 카프카 클러스터에 저장하고 싶을 때 사용하는 설정이다. 기본값은 none(압축 없음)이다.

특히 클라우드 환경에서는 비용이 중요하므로 압축을 고려할 만하다. 압축하면 카프카에 저장되는 디스크 용량을 아낄 수 있고, 브로커 간 데이터 전송 시 네트워크 비용도 아낄 수 있어 인프라 비용 절감에 도움이 된다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "compression.type": "zstd",  # none, gzip, snappy, lz4, zstd 중 선택
}
```

사용 가능한 값과 각각의 특징은 다음과 같다.

- none: 압축하지 않는다.
- zstd: 압축률이 gzip과 비슷한데 압축 속도는 훨씬 빠르다. 디스크·네트워크 비용 절감 효과가 커서 최신 트렌드로 많이 쓰인다.
- lz4: 압축 속도가 최우선인 경우에 적합하다. 압축률 자체는 zstd보다 못하다.
- snappy: 최근 벤치마크에서 속도와 압축률 모두 lz4나 zstd에 점점 밀리는 경향이다.
- gzip: 과거에 압축률이 가장 좋았던 방식이다.

압축은 배치 단위로 이루어진다. 따라서 배칭을 더 많이 할수록 압축 효율이 좋아진다. 구체적으로는 `batch.size`나 `linger.ms`를 더 크게 늘려 줄수록 배치 안에 더 많은 레코드가 담기므로 압축 효율이 더 좋아진다. `batch.size`를 늘리면 한 번에 담을 수 있는 레코드가 많아지고, `linger.ms`를 늘리면 배치가 전송되기 전에 더 채울 수 있기 때문이다. 압축 효율을 높이고 싶다면 이 두 값을 함께 튜닝해 볼 필요가 있다.

## 5. 카프카 프로듀서 전송 요청(Send Requests) (Python)

어큐뮬레이터에 배치로 쌓인 레코드가 실제로 브로커까지 전송되고 응답(ACK)을 받기까지의 과정과, 이때 적용되는 요청 크기·안정성·재시도·타임아웃 관련 설정을 세세하게 설명한다.

## 들어가기 전에: 파이썬 클라이언트의 설정 이름

이 단계는 파이썬 `confluent-kafka`(librdkafka 기반)와 자바의 설정 이름 차이가 가장 큰 구간이다. 본 문서에서 다루는 설정의 파이썬 기준 이름과 기본값은 다음과 같다.

| 자바 설정 | 파이썬(confluent-kafka) 설정 | 파이썬 기본값 |
| --- | --- | --- |
| max.request.size (1MB) | `message.max.bytes` | 1MB |
| send.buffer.bytes (128KB) | `socket.send.buffer.bytes` | 0 (OS 기본값 사용) |
| receive.buffer.bytes (32KB) | `socket.receive.buffer.bytes` | 0 (OS 기본값 사용) |
| acks (all) | `acks` (별칭: `request.required.acks`) | -1 (= all) |
| request.timeout.ms (30초) | `request.timeout.ms` | 30초 |
| retries (2147483647) | `retries` (별칭: `message.send.max.retries`) | 2147483647 |
| retry.backoff.ms (100ms) | `retry.backoff.ms` | 100ms |
| max.in.flight.requests.per.connection (5) | `max.in.flight.requests.per.connection` | 1000000 |
| delivery.timeout.ms (2분) | `message.timeout.ms` (별칭: `delivery.timeout.ms`) | 5분 |

특히 주의할 점이 두 가지 있다. 첫째, 자바의 `max.request.size`에 해당하는 파이썬 설정 이름이 `message.max.bytes`인데, 이 이름은 강의에서 브로커 쪽 설정으로 소개된 것과 같은 이름이다. 파이썬에서는 프로듀서 설정으로도 같은 이름을 쓰므로 문맥을 구분해야 한다. 둘째, `max.in.flight.requests.per.connection`의 기본값이 자바(5)와 파이썬(1000000)이 크게 다르다. 이 차이는 뒤에서 순서 역전을 다룰 때 중요해진다.

![image](/assets/img/posts/kafka-05-producer-python-config/img-03.png)

## message.max.bytes (강의의 max.request.size)

이 설정은 샌더 스레드가 어큐뮬레이터로부터 배치들을 가져와(drain) 각 브로커별로 전송할 때, 하나의 요청에 포함될 배치들의 총합 크기에 대한 상한선이다. 즉 하나의 ProduceRequest(ClientRequest)에 담길 수 있는 배치 총합 크기의 최대치를 결정한다. 파이썬에서의 설정 이름은 `message.max.bytes`이며 기본값은 1MB이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "message.max.bytes": 1048576,  # 1MB (기본값)
}
```

이 값은 사실상 단일 레코드가 될 수 있는 최대 크기를 의미한다고도 볼 수 있다. 이보다 큰 레코드를 보내려 하면 예외가 발생한다. 앞서 배치 단계에서 레코드가 `batch.size`보다 크면 그 레코드 크기만큼의 특별한 배치를 만든다고 했는데, 그렇다면 그 배치가 어디까지 커질 수 있는가에 대한 답이 바로 이 설정이다. 한 번의 요청 크기가 이 값으로 제한되므로, 결국 하나의 레코드가 가질 수 있는 최대 크기도 이 값을 넘을 수 없다.

***따라서 "레코드 사이즈가 너무 크다"는 예외를 받았을 때 ******`batch.size`******만 키우면 된다고 생각해서는 안 되고, 이 설정도 함께 인지하고 있어야 한다.***

### 브로커 쪽 message.max.bytes

브로커에도 같은 이름의 설정이 있다. 이는 브로커가 허용 가능한 최대 레코드 크기를 의미하며, 브로커를 띄울 때 `server.properties`에서 설정한다. 프로듀서 쪽의 요청 크기 상한선과 브로커 쪽의 허용 크기를 동일하게 맞추는 것이 좋다. 프로듀서가 브로커보다 큰 레코드를 보내도록 설정되어 있으면, 브로커가 거부하여 실패하기 때문이다.

## socket.send.buffer.bytes / socket.receive.buffer.bytes

프로듀서가 브로커와 TCP 통신을 할 때 사용하는 소켓의 송신·수신 버퍼 크기를 설정하는 값이다. 이는 OS 레벨에서의 소켓 버퍼 크기(SO_SNDBUF, SO_RCVBUF)를 설정하는 옵션이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "socket.send.buffer.bytes": 0,     # 0이면 OS 기본값 사용
    "socket.receive.buffer.bytes": 0,  # 0이면 OS 기본값 사용
}
```

파이썬 `confluent-kafka`에서 두 값의 기본값은 모두 0이며, 0은 시스템(OS) 기본값을 그대로 사용한다는 의미이다. 브로커와 클라이언트 사이의 네트워크 지연이 큰 환경에서는 오히려 이 값을 0으로 두어 커널이 상황에 맞게 자동 튜닝하도록 하는 것이 성능에 유리하다.

## acks

프로듀서가 전송 요청을 보냈을 때, 몇 개의 레플리카(ISR 기준)까지 복제된 후에 성공 응답(ACK)을 받을지를 설정한다. 내구성(durability)과 직결되는 매우 중요한 값이다. 파이썬 기본값은 -1이며 이는 all과 같다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "acks": "all",  # 0, 1, "all"(= -1) 중 선택. 기본값은 all
}
```

전제로, 프로듀서의 쓰기와 컨슈머의 읽기는 모두 리더 레플리카와만 이루어진다. 팔로어 레플리카는 리더로부터 계속 읽어 와 복제만 한다. 리플리케이션 팩터가 3이면 리더 1개와 팔로어 2개, 총 3개의 레플리카가 존재한다.

설정 가능한 값은 다음과 같다.

- `0`: ACK 응답을 기다리지 않고 바로 성공 처리한다. 브로커도 요청을 처리만 할 뿐 응답하지 않는다. 그러므로 재시도도 없고 `retries` 설정도 의미가 없다.
- `1`: 리더 레플리카에 write되면 바로 ACK 응답을 받는다. 팔로어 레플리카가 write를 완료하기까지 기다리지는 않는다.
- `all` (또는 `1`): 리더를 포함한 모든 ISR(in-sync replicas)의 레플리카에 복제된 후에 ACK 응답을 받는다.

### acks = 1일 때 발생할 수 있는 문제

`acks = 1`로 두면 리더에만 write가 확인되면 곧바로 ACK를 받으므로, 나머지 팔로어 레플리카로 복제되었는지는 그 시점에 보장하지 못한다. 여기서 문제가 생길 수 있다.

리더에는 write가 됐지만 아직 팔로워로 복제되지 않은 찰나에 리더가 죽어 버렸다고 하자. 그러면 팔로워 중 하나가 새 리더가 되는데, 그 새 리더는 아직 복제를 못 한 상태였다.
프로듀서 입장에서는 ACK를 받아 잘 썼다고 확인받았지만, 장애가 터지면서 새 리더에는 그 데이터가 없다. 컨슈머는 이제 새 리더에서 읽어야 하는데, 프로듀서가 썼던 데이터를 받지 못하는 상황이 발생하는 것이다.

### acks = all과 ISR

가장 안정적인 설정이 `all`이며 그래서 기본값이 되었다. 여기서 진짜 중요한 내용은, 이것이 그냥 모든 팔로어 레플리카가 아니라 ISR 기준이라는 점이다.

ISR은 In-Sync Replica의 약자로, 복제를 잘 따라가고 있는 레플리카 그룹을 의미한다. 처음에는 모든 레플리카가 ISR에 소속되어 있었더라도, 어떤 팔로어에 문제가 생겨 복제를 계속 실패하게 되면 그 레플리카는 ISR에서 빠진다.

예를 들어 세 레플리카 중 하나가 문제가 생겨 ISR에서 빠지면, 이제 ISR은 리더와 정상 팔로워 하나로만 구성된다. 이 상태에서 `acks = all`의 동작은 어떻게 될까? ISR에서 빠진 레플리카는 더 이상 관심 대상이 아니므로, ISR에 남은 두 개에만 write되면 다 write된 것으로 판단하고 곧바로 ACK 응답을 돌려준다. 이것을 이해하는 것이 중요하며, 그래서 ISR이라는 개념이 대단히 중요한 설정 요소가 된다.

![image](/assets/img/posts/kafka-05-producer-python-config/img-04.png)

## min.insync.replicas (브로커 쪽 설정)

이는 프로듀서가 아니라 브로커 쪽 설정이며 기본값은 1이다. 프로듀서가 `acks = all`로 설정했을 때 영향을 미친다. 브로커가 프로듀서의 요청을 ACK하기 위해 필요한 최소한의 ISR 레플리카 수를 결정하며, 리더 레플리카도 포함한 숫자이다.

`acks = all`일 때 현재 ISR의 레플리카 수가 `min.insync.replicas`보다 작으면 예외가 발생한다(NotEnoughReplicas 또는 NotEnoughReplicasAfterAppend).

동작을 예로 들면 다음과 같다. `min.insync.replicas`를 3으로 설정하고 세 레플리카가 모두 ISR에 잘 포함되어 있으며 `acks = all`인 상황을 보자. 이때 send를 하면 요청이 리더로 가고, 리더에 write가 발생한 뒤 나머지 두 팔로어에도 차례로 write가 되어 모두 복제될 때까지 응답을 주지 않다가, 전부 write되면 그때 비로소 ACK를 돌려준다. 즉 ISR 안에 있는 모든 레플리카에 write가 되어야 all이 충족된 것으로 판단한다.

***그런데 이 상황에서 한 레플리카에 장애가 발생해 복제를 못 따라가면 결국 그 레플리카는 ISR에서 빠지고, ISR에 들어 있는 레플리카 수가 두 개로 줄어든다. 이는 ******`min.insync.replicas`****** 값인 3보다 작으므로 조건을 만족하지 못하는 상태가 되어, 이때부터 write를 시도하면 예외가 발생한다.***

### 권장 값

강의에서 제시하는 권장 조합은 다음과 같다.

- replication factor: 3
- `min.insync.replicas`: 2
- `acks`: all

`min.insync.replicas`를 기본값인 1로 두면 리더에만 write되어도 조건을 만족하게 된다. 이 설정은 리더 레플리카도 포함하는 개념이기 때문이다. 그러면 앞서 본 것처럼 리더에 장애가 터졌을 때 유실 이슈가 발생할 수 있어 불안정하다. `acks`를 1이나 0으로 쓰는 것은 유실을 어느 정도 감수하더라도 극단적으로 속도를 올리고 싶을 때에 해당하며, 일반적인 백엔드 서비스라면 유실되면 안 되므로 `acks = all`에 `min.insync.replicas = 2` 조합을 쓰는 것이 좋다.

## request.timeout.ms

프로듀서가 요청을 카프카 클러스터(특정 브로커)로 보낸 시점부터 응답(ACK)을 받기까지 기다리는 최대 시간이다. 기본값은 30초이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "request.timeout.ms": 30000,  # 30초 (기본값)
}
```

이 시간까지 응답을 받지 못하면 요청 실패로 간주하고 아래 두 가지 중 하나로 대응한다.

- 재시도: 재시도 횟수가 남아 있고 아직 전체 허용 시간을 초과하지 않아 다시 요청해 볼 시간적 여유가 있다면, `retry.backoff.ms`만큼 대기한 후 같은 메시지를 다시 브로커로 재전송한다.
- 재시도할 조건이 아니라면 예외를 발생시킨다.

기본값 30초가 다소 길게 느껴질 수 있으나, 카프카 클러스터로 요청을 보냈는데 마침 그때 리더가 죽어 새 리더를 선출하고 있다든지 하는, 정상적으로 동작하지 못해 좀 기다려야 하는 상황이 발생할 수 있기 때문에 넉넉하게 잡혀 있는 것으로 보인다. 클라우드 환경이나 클러스터 상황에 따라 튜닝해 볼 수 있는 값이다.

한편 `acks = 0`이면 이 값은 아무런 의미가 없다. `acks = 0`은 응답을 기대하지 않고 브로커도 응답을 보내지 않으므로, 기다리는 시간 자체가 무의미하기 때문이다.

## retries

프로듀서가 보낸 요청이 재시도 가능한 이유로 실패했을 때 재시도할 횟수를 설정한다. 기본값은 2147483647(Integer 최대값)로, 사실상 계속 재시도하라는 의미이다. 그렇다고 무한정 재시도할 수는 없으므로, 이는 뒤에 나올 전체 허용 시간으로 통제된다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "retries": 2147483647,  # 기본값. 직접 수정하지 말 것을 권장
}
```

### 재시도 가능한 실패와 불가능한 실패

재시도 가능한 실패는 쉽게 말해 일시적인 실패이다. 예를 들면 다음과 같다.

- `request.timeout.ms` 만료로 인한 timeout
- LEADER_NOT_AVAILABLE (리더 선출 중)

반면 재시도 불가능한 실패의 예는 MESSAGE_TOO_LARGE(메시지가 너무 큼)이다. 이는 아무리 재시도하더라도, 설정을 바꿔 서버를 재시작하지 않는 이상 무조건 실패할 수밖에 없는 종류의 에러이다.

### 재시도 조건

다음 네 가지 조건을 모두 만족해야 재시도한다.

1. `acks`가 0이 아니어야 한다. `acks = 0`은 응답 자체를 받지 않겠다는 설정이므로, 성공이든 실패든 응답이 오지 않아 재시도할 이유 자체가 없다.
2. 재시도 횟수를 아직 다 사용하지 않아야 한다.
3. 전체 허용 시간이 아직 만료되지 않아 다시 한번 재시도해 볼 시간적 여유가 있어야 한다.
4. 재시도 가능한 실패가 발생한 경우여야 한다.

값을 0으로 주면 재시도하지 않고 어떤 실패라도 예외를 발생시킨다.

### 핵심: 재시도는 프로듀서가 알아서 해준다

이 재시도는 프로듀서가 내부적으로 알아서 해주는 것이 핵심이다. 그렇기 때문에 개발자는 이런 재시도까지 다 설정해 놓고도 최종적으로 예외가 발생했다면(전송 결과나 콜백에서) 그 예외만 처리해 주면 되며, 예외를 받았을 때 굳이 다시 재시도 로직을 직접 구현해 줄 필요는 거의 없다.

공식 문서에서는 이 값을 직접 수정하지 말고 뒤에서 설명할 전체 허용 시간 설정으로 컨트롤할 것을 권장한다. 그럼에도 이 설정을 설명하는 이유는, 건드리면 안 되는 것도 알아 두는 것이 도움이 되고 또 그만큼 중요한 설정이기 때문이다.

## retry.backoff.ms

요청이 실패해서 재시도할 경우, 재시도하기 전에 잠시 기다리는 시간이다. 기본값은 100ms이다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "retry.backoff.ms": 100,  # 기본값. 직접 수정하지 말 것을 권장
}
```

`retries = 0`이거나 `acks = 0`이면 이 값은 아무런 의미가 없다. 이 두 경우에는 재시도할 일 자체가 없기 때문이다. 마찬가지로 이 값도 직접 수정하지 말고 전체 허용 시간 설정으로 컨트롤할 것을 권장한다.

## max.in.flight.requests.per.connection

프로듀서가 요청을 전송한 뒤 ACK를 받기 전에, 이어서 전송할 수 있는 최대 요청 수이다. 파이썬 기본값은 1000000이다(자바 기본값 5와 다르다).

중요한 점은 이것이 전체 통합 개수가 아니라 각 브로커와의 연결별 최대 개수를 의미한다는 것이다. 예를 들어 브로커가 세 개이고 이 값이 5라면, 단순하게 계산해서 15개가 ACK를 받기 전에도 카프카 클러스터로 갈 수 있다고 이해할 수 있다. 굳이 15개로 합산해 생각할 필요는 없고, 브로커마다 최대 다섯 개까지 ACK를 받기 전에도 보낼 수 있다고 이해하면 된다.

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "max.in.flight.requests.per.connection": 5,
}
```

### 순서 역전 문제

이 값이 왜 중요한가 하면 순서 역전 때문이다. 이 값이 1보다 크고 `enable.idempotence`가 false이며 재시도가 가능한 상황이면 순서 역전이 발생할 수 있다.

예를 들어 프로듀서가 A를 먼저 보내고 이어서 B를 보냈다고 하자. 그런데 A는 실패하고 B는 성공했다. 이후 A가 재시도되면, 프로듀서가 보낸 순서는 A 다음 B였지만 실제로 카프카 클러스터에 저장된 순서는 B가 먼저이고 그다음이 A가 된다. 순서 역전이 발생하는 것이다.

이런 내용을 이해하지 못하면 "나는 순서대로 넣었으니 당연히 순서대로 저장될 것"이라고 생각하게 되는데, 순서 역전이 발생할 수 있으므로 이 내용을 잘 이해하고 있는 것이 중요하다. 자칫 잘못하면 버그가 생길 수도 있다.

이 문제를 해결하는 방법은 여러 가지가 있다.

- 아예 재시도를 비활성화한다.
- `enable.idempotence`를 true로 설정한다. 이 설정을 켜면 프로듀서가 파티션별로 시퀀스 번호를 관리하면서 배치에 붙여 전송하고, 브로커는 이 번호를 보고 순서가 맞지 않으면 버퍼에 잡아두었다가 순서대로 커밋한다. 덕분에 중복 메시지도 걸러지고, `max.in.flight.requests.per.connection`을 최대 5까지 허용해도 순서가 유지되어 처리량 손해 없이 안전하게 쓸 수 있다.
- `max.in.flight.requests.per.connection` 자체를 1로 설정한다. 다만 이 방법은 처리량이 감소한다.

참고로 파이썬 `confluent-kafka`에서 `enable.idempotence = true`로 설정하면, `max.in.flight.requests.per.connection`은 자동으로 5로(5 이하여야 함), `retries`는 최대값으로, `acks`는 all로 조정된다. `enable.idempotence` 옵션은 추후 별도의 에피소드에서 설명될 예정이다.

## message.timeout.ms (자바delivery.timeout.ms)

마지막 설정이다. 프로듀서의 전송 호출이 리턴된 시점, 즉 레코드가 배치에 성공적으로 담겨 자리 잡은 시점부터, (재시도가 활성화되어 있다면 재시도 시간을 포함해서) 카프카로부터 ACK를 받기까지 기다리는 최대 시간을 설정한다.

파이썬에서의 설정 이름은 `message.timeout.ms`이며 `delivery.timeout.ms`가 그 별칭이다. 파이썬 기본값은 5분이다(자바 기본값은 2분).

```py
config = {
    "bootstrap.servers": "localhost:9092",
    "message.timeout.ms": 120000,  # 2분으로 두고 싶을 때
}
```

이 시간에는 샌더 스레드를 통해 네트워크 클라이언트로 요청을 보내고, 혹시 실패했다면 재시도로 다시 시도하는 그런 시간들이 모두 포함된다. 앞서 `retries`와 `retry.backoff.ms`를 직접 수정하지 말라고 한 것이 바로 이 값으로 컨트롤하라는 뜻이었다.

권장 값은 다음 세 값의 합보다 커야 한다는 것이다.

```txt
message.timeout.ms >= linger.ms + request.timeout.ms + retry.backoff.ms

linger.ms : 배치를 채우기 위해 기다리는 시간
request.timeout.ms: 프로듀서가 요청을 카프카 클러스터(특정 브로커)로 보낸 시점부터 응답(ACK)을 받기까지 기다리는 최대 시간
retry.backoff.ms : 요청이 실패해서 재시도할 경우, 재시도하기 전에 잠시 기다리는 시간이다
```

![image](/assets/img/posts/kafka-05-producer-python-config/img-05.png)

즉 재시도 횟수를 `retries`로 직접 지정하는 대신, 전체 허용 시간인 이 값으로 간접 제어하는 방식이다. 예를 들어 너무 오래 기다리는 것이 싫어서 `request.timeout.ms`를 10초로 설정하고, 2분까지 기다리는 것은 너무 길다고 판단해 `message.timeout.ms`을 1분 정도로 설정한다면, `linger.ms`까지 포함해 대략 몇 번의 재시도가 가능할지 계산이 나온다. 이런 식으로 컨트롤하라는 의미이다.

## 시간 관련 설정 종합 정리

지금까지 다룬 수많은 설정 중 시간과 관련된 것만 모아 보면 다음과 같다.

| 파이썬 설정 | 파이썬 기본값 | 적용 구간 |
| --- | --- | --- |
| `max.block.ms` | 60초 | 전송 호출 시점부터, 레코드가 어큐뮬레이터의 배치 안에 자리 잡을 때까지 스레드가 블락되는 최대 시간 |
| `linger.ms` | 5ms | 배치에 레코드가 들어온 뒤, 배치가 차기까지 기다리는 시간 |
| `request.timeout.ms` | 30초 | 브로커로 요청을 보낸 뒤 ACK를 받기까지 기다리는 시간 |
| `retry.backoff.ms` | 100ms | 재시도가 가능해졌을 때, 재시도하기 전 대기하는 시간 |
| `message.timeout.ms` | 5분 | 배치에 자리 잡은 이후부터 ACK를 받기까지의 전체 최대 시간 |

전체 흐름을 그래프로 보면 다음과 같다. 레코드가 배치 안에 자리 잡은 시점부터 시작해, 샌더 스레드가 이를 가져가는 아주 짧은 시간이 지나고, 네트워크 클라이언트를 통해 요청이 발생하는 순간 전송이 이루어진다. 그때부터 `request.timeout.ms`만큼 ACK를 기다린다. 만약 실패했고 재시도가 가능하다면 `retry.backoff.ms`만큼 기다린 후 재시도하며, 또 실패하면 다시 기다렸다가 보내는 것을 반복한다. 이를 언제까지고 반복할 수는 없으므로, 전체 대기 시간은 `message.timeout.ms`까지로 제한된다.

또한 ACK가 언제 돌아오는지는 `acks` 설정에 따라 달라진다. `acks = 0`은 아예 응답을 받지 않고, `1`은 리더에만 write되면 응답이 오며, `all`은 모든 ISR 레플리카에 write되어야 응답이 오므로 뒤로 갈수록 응답이 늦게 온다.

### 동기 호출과 콜백 호출의 차이

`max.block.ms`는 전송을 호출한 스레드가 블락되는 개념이다. 그런데 전송 후 동기적으로 응답을 받는 방식을 쓰면, 스레드는 `max.block.ms`만큼만 블락되는 것이 아니라 실제로 ACK를 받아 응답이 올 때까지, 즉 `message.timeout.ms`만큼을 추가로 더 기다릴 수 있다.

반면 콜백 방식으로 호출하면 전송·응답 영역이 비동기로 동작하므로, 사실상 스레드가 블락되는 것은 `max.block.ms`만큼에 그친다. 따라서 백엔드 애플리케이션 관점에서는 콜백으로 처리하는 것이 더 안정적이라고 볼 수 있다.

파이썬에서 콜백 방식은 `produce()`의 `on_delivery` 인자로 지정한다.

```py
def delivery_report(err, msg):
    if err is not None:
        print(f"전송 실패: {err}")
    else:
        print(f"전송 성공: {msg.topic()} [{msg.partition()}]")

producer.produce(topic="user-update", value="event", on_delivery=delivery_report)
producer.poll(0)   # 콜백 처리
producer.flush()   # 남은 메시지 전송 완료까지 대기
```

## 컨슈머에도 존재하는 동일한 이름의 설정

프로듀서에만 존재하는 것이 아니라, 동일한 이름의 설정이 컨슈머에도 존재하는 것들이 있다. 오늘 다룬 것 중에서는 `client.id`, `request.timeout.ms`, `retry.backoff.ms` 등이 이에 해당한다. 이후 컨슈머 설정을 다룰 때 참고하면 좋다.

## 정리

이번 단계에서는 배치가 실제로 브로커까지 전송되고 응답을 받기까지의 설정을 파이썬 기준으로 살펴보았다.

`message.max.bytes`(강의의 max.request.size, 기본 1MB)는 하나의 요청에 담기는 배치 총합 크기의 상한선이자 사실상 단일 레코드의 최대 크기이며, 브로커 쪽 설정과 맞추는 것이 좋다. `socket.send.buffer.bytes`와 `socket.receive.buffer.bytes`는 OS 레벨 소켓 버퍼 크기를 설정한다.

`acks`(기본 all)는 내구성과 직결되며, 0은 응답을 기다리지 않고, 1은 리더만 확인하며, all은 리더 포함 모든 ISR 레플리카에 복제된 후 응답한다. 여기서 핵심은 all이 ISR 기준이라는 점으로, ISR에서 빠진 레플리카는 대기 대상에서 제외된다. 브로커 설정인 `min.insync.replicas`와 함께 replication factor 3, min.insync.replicas 2, acks all 조합이 권장된다.

`request.timeout.ms`(30초)는 ACK 대기 시간이고, `retries`(최대값)와 `retry.backoff.ms`(100ms)는 재시도를 제어하되 직접 수정하지 말고 `message.timeout.ms`로 컨트롤할 것이 권장된다. `max.in.flight.requests.per.connection`은 브로커 연결별로 ACK 전에 보낼 수 있는 요청 수이며, 1보다 크고 멱등성이 꺼져 있으면 순서 역전이 발생할 수 있다.

`message.timeout.ms`(강의의 delivery.timeout.ms)는 배치에 자리 잡은 이후 ACK까지의 전체 최대 시간으로, `linger.ms + request.timeout.ms + retry.backoff.ms`의 합보다 커야 한다.

![image](/assets/img/posts/kafka-05-producer-python-config/img-06.png)
