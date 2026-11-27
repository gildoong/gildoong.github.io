---
title: "Kafka의 두 가지 Commit과 High Watermark 완벽 이해"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Kafka
subcategory_tag: kafka
tags: [kafka, apache-kafka, commit, high-watermark, isr, consumer, data-engineering]
description: "Consumer Offset Commit과 Broker-side Commit(High Watermark, ISR)의 차이와 데이터 일관성 보장 원리를 정리한다."
---

# Kafka의 두 가지 Commit과 High Watermark

Kafka를 공부하다 보면 "commit"이라는 용어가 서로 다른 맥락에서 등장하여 혼동하기 쉽다. 본 글에서는 Kafka에 존재하는 두 가지 commit 개념을 구분하고, 그중 broker-side commit의 핵심인 High Watermark가 브로커 내부에서 어떤 과정을 거쳐 전진하는지를 단계별로 정리한다.

## 1. Kafka에 존재하는 두 가지 commit

Kafka의 commit은 발생 주체에 따라 크게 두 가지로 구분된다.

첫째는 consumer commit이다. Consumer가 consume하여 처리를 완료한 records의 마지막 offset에 1을 더한 값, 즉 다음 차례에 읽어야 할 offset을 커밋하는 것이다. 이는 consumer가 Kafka 클러스터 쪽으로 수행하는 commit이다. 참고로 consumer 쪽에는 트랜잭션과 관련된 별도의 commit 개념도 존재하지만, 이는 consumer를 본격적으로 다룰 때 정리한다.

둘째는 broker-side commit이다. ISR(In-Sync Replica)에 속한 모든 replica에 레코드가 복제되면, leader replica가 해당 레코드를 커밋한다. 이는 "복제가 안전하게 완료되었다"는 것을 표시하는 개념으로, 브로커 내부에서 발생하는 commit이다.

## 2. Consumer commit

Consumer commit의 의미는 "커밋된 offset의 직전까지 consumer에서 처리가 완료되었다"는 것이다.

예제를 통해 살펴본다. 브로커 3대로 구성된 Kafka 클러스터에 logs라는 토픽이 있고, 파티션은 1개, replication factor는 3이다. 따라서 leader replica 1개와 follower replica 2개가 존재한다. Consumer group에는 consumer가 1개만 있다고 가정한다.

1. Consumer가 leader로부터 offset 4까지의 레코드들(offset 0~4, 총 5개)을 consume한다. 읽기와 쓰기는 기본적으로 leader를 대상으로 수행된다.
2. Consumer는 consume한 레코드들을 모두 처리한다. 예를 들어 LinkedIn에서 사용자가 프로필을 업데이트했다면, 그 정보를 바탕으로 뉴스피드에 새로운 회사 정보를 노출하거나 DB에 저장하는 등의 처리를 수행한다.
3. 처리가 끝나면 consume한 레코드들의 마지막 offset(4)의 다음 offset인 5를 Group Coordinator에 commit한다. "나는 offset 5 이전까지 모두 처리했고, 다음에는 offset 5부터 읽어야 한다"는 의미이다.

Group Coordinator의 상세한 동작은 consumer 편에서 다룬다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-01.png)

## 3. Broker-side commit과 High Watermark

### 3.1 개념 정의

Broker-side commit은 관념적으로는 "ISR에 속한 모든 replica에 레코드가 복제되면 leader replica가 해당 레코드를 커밋한다"는 개념이다. 커밋된 레코드는 어떤 장애 상황에서도 안전한 데이터임을 의미한다.

그렇다면 코드 레벨에서는 이 "커밋"을 어떻게 구현하는가. 여기서 High Watermark라는 용어가 등장한다. 레코드를 커밋한다는 것은 High Watermark를 해당 레코드의 offset 다음까지 전진시키는 것을 의미한다.

- HW(High Watermark): 커밋된, 즉 믿고 consume할 수 있는 레코드들의 offset의 상한 경계. exclusive offset이다. 예를 들어 HW가 5라면 offset 5는 포함하지 않으며, offset 4까지가 커밋된 상태라는 뜻이다.
- LEO(Log End Offset): 마지막으로 append된 레코드의 그다음 offset. 예를 들어 offset 0에 레코드 1개가 저장되어 있다면 LEO는 1이다.

정의상 LEO는 항상 HW보다 크거나 같다.

이 개념이 중요한 이유는 단 하나의 원칙 때문이다. Consumer는 HW 이전의 레코드들만 읽어간다.

### 3.2 leader가 관리하는 정보

Leader replica는 자기 자신과 각 follower replica의 LEO를 함께 관리한다. 그리고 ISR에 속한 모든 replica의 LEO 중 최솟값(minimum)이 곧 HW가 된다. 이후의 모든 흐름은 이 원리 하나로 설명된다.

## 4. 복제와 HW 전진의 상세 흐름 (acks=all)

이제 PPT 애니메이션에서 다루는 흐름을 글로 복원한다. 초기 상황은 다음과 같다.

- Producer 1개, 설정은 acks=all. ISR의 모든 replica까지 복제가 완료되어야 응답(ack)을 받는 설정이다. acks 설정은 producer 생성 시 정해지며 실행 중 동적으로 변경할 수 없다.
- 브로커 설정으로 min.insync.replicas=2가 지정되어 있다. 이 설정의 동작은 6절에서 확인한다.
- 브로커 3대, logs 토픽의 파티션 1개, replication factor 3. Broker1이 leader(L), Broker0과 Broker2가 follower(F)이다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-02.png)

### 4.1 워밍업: 아무 데이터도 없는 상태의 복제 루프

1. 두 follower는 leader에게 `FetchRequest(offset=0)`를 계속 보낸다. offset=0은 "내가 복제해 가고 싶은 offset의 출발점이 0"이라는 의미이다.
2. 모든 replica의 HW는 0을 가리키고 있다. HW는 exclusive offset이므로 "offset 0 앞까지 커밋되었다"는 뜻인데, 0 앞에는 아무것도 없으므로 데이터가 없다는 의미와 같다.
3. Leader는 `FetchResponse(hw=0, records=[])`로 응답한다. Follower는 항상 이 응답을 통해 leader의 HW 값을 전달받는다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-03.png)

### 4.2 레코드 저장과 HW 전진

1. Producer가 레코드 R0를 프로듀싱한다. R0는 leader 파티션의 offset 0 위치에 저장된다. acks=all이므로 이 시점에는 아직 producer에게 응답이 돌아가지 않는다는 점이 중요하다.
2. 두 follower가 다시 FetchRequest(offset=0)를 보낸다. Leader는 FetchResponse(hw=0, records=[R0])로 응답하고, 각 follower는 자신의 offset 0 자리에 R0를 복제하여 저장한다.
3. 여기서 Kafka의 재미있는 특징이 등장한다. Follower는 "잘 저장했다"는 별도의 ack를 leader에게 보내지 않는다. 대신 곧바로 다음 FetchRequest(offset=1)를 보낸다. offset 0까지 저장을 마쳤으므로 다음에 읽을 offset이 1이라는 뜻이다.
4. Leader는 offset 1에 대한 요청을 받는 순간 "offset 0까지는 이 follower에 잘 저장되었구나"라고 판단한다. 즉 fetch request의 offset 자체가 복제 완료 확인의 역할을 겸한다.
5. 두 follower가 모두 offset 1을 요청하면, leader는 "모든 follower가 offset 1 직전까지 복제를 마쳤다"고 인지하고 자신의 HW를 0에서 1로 전진시킨다. 이것이 바로 broker-side commit이다.
6. Leader는 FetchResponse(hw=1, records=[])로 응답한다. 이 응답을 받은 follower는 "leader의 HW가 1인데 내 HW는 0이므로 나도 전진시켜야겠다"고 판단하여 자신의 HW를 1로 올린다.
7. HW가 전진하여 복제 완료가 확정된 이 시점에서야 비로소 leader는 producer에게 ack 응답을 돌려준다. 이것이 acks=all 설정의 동작이다.

한 가지 짚어둘 점은, leader와 follower의 HW 전진 사이에는 약간의 시간차가 존재한다는 것이다. HW는 leader에서 가장 먼저 전진하고, 각 follower는 그다음 fetch의 응답을 받아야 전진한다. 예제에서도 한 follower가 먼저 HW를 올리고, 나머지 follower는 자신의 다음 FetchRequest(offset=1)에 대한 응답(hw=1)을 받고서야 HW를 1로 올렸다. 이 시간차 개념은 이후 consumer 설정을 이해할 때 필요하므로 기억해 둘 필요가 있다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-04.png)

## 5. LEO 관점에서 본 HW 전진 (acks=1)

이번에는 설명의 편의를 위해 acks=1로 동작한다고 가정한다. acks=1은 leader에 쓰이기만 하면 즉시 응답을 돌려주는 설정이다. 현재 상태는 모든 replica에 R0가 저장되어 있고 HW=1, 모든 LEO=1이다. Leader는 자신을 포함한 세 replica의 LEO 테이블(F0=1, L1=1, F2=1)을 관리하고 있다.

### 5.1 R1 프로듀싱

1. Producer가 R1을 쓴다. Leader의 offset 1에 저장되고 leader의 LEO는 2가 된다. Leader가 관리하는 LEO 테이블에서 자기 자신의 값도 2로 갱신된다. acks=1이므로 이 시점에 곧바로 producer에게 ack가 돌아간다.
2. Follower A가 FetchRequest(offset=1)를 보낸다. Leader는 FetchResponse(hw=1, records=[R1])로 응답하고, follower A는 offset 1에 R1을 저장한다. 이제 follower A 자신의 LEO는 2가 되었다.
3. 그런데 이 순간 불일치가 발생한다. Follower A의 실제 LEO는 2인데, leader가 관리하는 테이블상의 follower A LEO는 아직 1이다. 이 불일치는 follower A가 다음 FetchRequest(offset=2)를 보내는 순간 해소된다. Leader가 "offset 2를 요청하니 offset 1까지 잘 받았구나"라고 판단하여 테이블의 값을 2로 갱신하기 때문이다.
4. Leader는 FetchResponse(hw=1, records=[])로 응답한다. offset 2에 해당하는 레코드가 아직 없기 때문이다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-05.png)

### 5.2 R2, R3 프로듀싱과 부분 전진

1. 한편 follower B가 fetch를 보내기 전, producer가 R2와 R3를 한 번에 프로듀싱한다. Leader의 offset 2, 3에 저장되고 leader의 LEO는 4가 된다(테이블: F0=?, L1=4). acks=1이므로 즉시 ack가 돌아간다.
2. 이제 follower B가 FetchRequest(offset=1)를 보낸다. Follower B의 LEO가 아직 1이기 때문이다. Leader는 FetchResponse(hw=1, records=[R1, R2, R3])로 offset 1부터의 모든 레코드를 내려준다.
3. Follower B는 offset 1, 2, 3에 세 레코드를 저장하고, 자신의 LEO는 4가 된다. 역시 leader 테이블과의 불일치가 발생한다.
4. Follower B가 FetchRequest(offset=4)를 보낸다. Leader는 테이블에서 follower B의 LEO를 4로 갱신한다.
5. 이 순간 leader는 LEO들의 최솟값을 다시 계산한다. 갱신 결과 최솟값이 1이 아니라 2가 되었다(follower A의 LEO가 2이므로). 따라서 leader는 자신의 HW를 2로 전진시킨다. 4가 아니라 2까지만 전진한다는 점이 핵심이다. HW는 항상 ISR 내 LEO들의 최솟값이기 때문이다.
6. Leader는 FetchResponse(hw=2, records=[])로 응답하고, follower B는 자신의 HW를 2로 전진시킨다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-06.png)

### 5.3 퀴즈: 이 상태에서 consumer는 어디까지 읽는가

현재 leader의 HW는 2이다. 이 상태에서 consumer가 이 파티션을 읽으면 몇 번 offset까지 consume할 수 있는가.

정답은 offset 1까지이다. HW는 exclusive offset이므로 HW가 2를 가리키면 offset 2는 포함하지 않고, offset 0과 1의 두 레코드만 읽어간다. Leader의 로그에는 offset 3까지 데이터가 존재하지만 consumer는 HW 이전만 읽을 수 있다.

### 5.4 나머지 follower의 동기화

1. Follower A가 FetchRequest(offset=2)를 보낸다. Leader는 FetchResponse(hw=2, records=[R2, R3])로 응답한다.
2. Follower A는 offset 2, 3에 레코드를 저장하고(LEO=4), 응답에 실려온 hw=2를 보고 자신의 HW를 2로 전진시킨다.
3. Follower A가 FetchRequest(offset=4)를 보낸다. Leader는 테이블에서 follower A의 LEO를 4로 갱신한다. 이제 세 replica의 LEO가 모두 4이므로 최솟값이 4가 되고, leader는 자신의 HW를 4로 전진시킨다.
4. Leader는 FetchResponse(hw=4, records=[])로 응답하고, follower A는 HW를 4로 전진시킨다.
5. 마지막으로 follower B가 FetchRequest(offset=4)를 보내면 leader는 FetchResponse(hw=4, records=[])로 응답하고, follower B도 HW를 4로 전진시킨다. 이로써 모든 replica의 레코드와 HW가 일치하게 된다.

이처럼 복제는 follower가 끊임없이 fetch request를 보내는 루프를 통해 일어나며, HW는 "leader 전진 → 응답에 실려 follower로 전파"의 순서로 시간차를 두고 퍼져나간다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-07.png)

## 6. Consumer가 HW 이후를 읽으면 안 되는 이유

앞선 퀴즈의 연장선에서, 만약 consumer가 HW 이후의 레코드(위 예제의 offset 2, 3)까지 읽어가도록 허용하면 어떤 문제가 생기는가.

어떤 consumer가 offset 2, 3까지 읽어갔다고 가정한다. 그런데 그 직후 leader에 장애가 발생하여, 아직 offset 2, 3을 복제하지 못한 follower가 새로운 leader로 승격되었다고 하자. 새 leader의 로그에는 offset 2, 3에 해당하는 레코드가 존재하지 않는다. 결과적으로 consumer는 Kafka에 존재하지 않는 레코드를 읽어간 셈이 되어, Kafka에 실제로 남아 있는 데이터와 consumer가 읽어간 데이터 사이에 불일치가 발생한다.

이러한 불일치를 방지하기 위해, ISR 전체에 복제가 확정된(=커밋된) HW 이전의 레코드만 안전하다고 판단하고 consumer가 읽어갈 수 있도록 하는 것이다. 또한 장애로 leader가 교체될 때에도 HW는 데이터 정합성을 지키는 기준으로서 중요한 역할을 한다.

## 7. Follower replica가 ISR에서 제외된다면: min.insync.replicas와 acks=all

마지막으로 브로커 다운 등으로 follower replica가 ISR에서 제외되는 경우를 살펴본다. 설정은 다시 acks=all이며, 브로커 설정 min.insync.replicas=2이다. 현재 모든 replica의 HW와 LEO는 4로 동기화된 상태이다.

1. Follower인 Broker2가 다운되어 해당 replica가 ISR에서 제외된다. 이제 ISR에는 leader(Broker1)와 follower(Broker0), 총 2개의 replica만 남는다. Leader가 관리하는 LEO 테이블에서도 F2 항목은 제외 처리된다.
2. 이때 producer가 계속 쓰기를 할 수 있는지를 결정하는 것이 min.insync.replicas이다. 만약 이 값이 3이었다면 ISR의 replica 수(2)가 최소 조건(3)을 충족하지 못하므로 프로듀싱 시 exception이 발생한다. 지금은 2이므로 ISR에 2개가 살아 있는 조건을 만족하여 쓰기가 가능하다.
** confluent-kafka의 `produce()`는 비동기로 로컬 큐에 넣기만 하고 즉시 리턴하기 때문에, 콜백을 등록하고 `poll()`이나 `flush()`를 호출해야 이 에러를 받아볼 수 있다.
3. Producer가 R4를 produce한다. Leader의 offset 4에 저장되고 leader의 LEO는 5가 된다(테이블: F0=4, L1=5).
4. Broker0이 FetchRequest(offset=4)를 보내고, leader는 FetchResponse(hw=4, records=[R4])로 응답한다. Broker0은 R4를 저장하고 자신의 LEO는 5가 된다.
5. Broker0이 FetchRequest(offset=5)를 보낸다. Leader는 테이블에서 F0의 LEO를 5로 갱신한다.
6. 여기서 중요한 점은, ISR에서 제외된 replica는 LEO 최솟값 계산에서 빠진다는 것이다. ISR에 남은 두 replica의 LEO가 모두 5이므로 최솟값은 5가 되고, leader는 HW를 5로 전진시킨다.
7. Leader는 FetchResponse(hw=5, records=[])로 응답하고, Broker0도 자신의 HW를 5로 전진시킨다.
8. acks=all의 조건, 즉 "ISR에 속한 모든 replica에 복제 완료"가 충족되었으므로, 이 시점에 비로소 producer에게 OK(ack) 응답이 돌아간다.

![image](/assets/img/posts/kafka-06-commit-and-high-watermark/img-08.png)

즉 acks=all의 의미는 "ISR에 현재 속해 있는 모든 replica에 복제가 완료되면 응답한다"이며, min.insync.replicas는 쓰기를 허용하기 위한 ISR의 최소 개수 조건이다.

여담으로, 강의에서는 흔히 퍼져 있는 잘못된 설명 하나를 지적하였다. Replication factor 3, min.insync.replicas=2, acks=all 상황에서 "3개 중 2개에만 저장이 확정되면 나머지 복제 확정 없이도 성공 응답을 돌려줄 수 있다"는 설명이 인터넷과 AI 답변에 널리 퍼져 있는데, 공식 문서 기준으로는 acks=all일 때 ISR에 속한 모든 replica의 복제가 완료되어야 응답이 돌아간다. min.insync.replicas는 ack의 정족수가 아니라 쓰기 가능 여부를 판단하는 최소 조건이라는 점을 구분할 필요가 있다.

## 8. Follower replica는 언제 ISR에서 제외되는가

Follower가 ISR에서 제외되는 조건을 제어하는 설정은 다음과 같다.

첫째, replica.lag.time.max.ms이다. 브로커 쪽 설정이며 기본값은 30초(30000ms)이다. 아래 두 조건 중 하나에 해당하면 leader가 해당 follower를 ISR에서 제외한다.

- 위 시간 동안 follower가 leader에게 FetchRequest를 보내지 않으면 제외
- 위 시간 동안 follower가 leader의 LEO를 따라잡지 못하면 제외

둘째, 과거에는 replica.lag.max.messages라는 브로커 설정도 존재하였다. 기본값은 4,000이었으며, follower가 이 메시지(레코드) 수 이상으로 leader와 간격이 벌어지면 ISR에서 제외하는 방식이었다. 그러나 이 옵션은 0.9.0.0 버전부터 제거되어, 최신 버전에서는 replica.lag.time.max.ms만 사용된다.

## 9. 브로커 장애 관점에서 ISR이 중요한 이유

Leader가 다운되면 ISR 중에 하나의 replica가 새로운 leader가 된다.

예를 들어 replication factor가 5인 파티션에서 follower 3번과 5번이 다운되어 ISR 밖으로 나간 상태에서 leader(1번)마저 다운되면, ISR에 남아 있던 2번과 4번 중 하나가 leader가 된다. 이미 ISR에서 제외된 3번과 5번이 leader가 되는 일은 없다. ISR은 leader의 데이터를 온전히 따라가고 있음이 검증된 replica의 집합이므로, 이 안에서만 leader를 선출함으로써 장애 상황에서도 데이터 정합성을 지킬 수 있는 것이다.

## 10. 정리

- Kafka의 commit은 consumer commit(다음에 읽을 offset을 Group Coordinator에 기록)과 broker-side commit(ISR 전체 복제 완료를 표시)으로 구분된다.
- Broker-side commit은 코드 레벨에서 HW를 해당 레코드의 offset 다음까지 전진시키는 것으로 구현된다. HW는 커밋된 레코드 offset의 상한 경계(exclusive)이며, LEO는 마지막으로 append된 레코드의 다음 offset이다.
- Follower는 별도의 ack 없이 다음 fetch request의 offset으로 복제 완료를 알리며, leader는 ISR 내 모든 LEO의 최솟값으로 HW를 결정한다.
- HW는 leader에서 먼저 전진하고 fetch response를 통해 follower로 전파되므로 약간의 시간차가 존재한다.
- Consumer는 HW 이전의 레코드만 읽을 수 있다. 이는 leader 교체 시 존재하지 않는 레코드를 읽는 불일치를 방지하기 위함이다.
- acks=all은 ISR에 속한 모든 replica의 복제 완료를 기다리는 설정이고, min.insync.replicas는 쓰기를 허용하는 ISR의 최소 개수이다.
- Follower는 replica.lag.time.max.ms(기본 30초) 동안 FetchRequest를 보내지 않거나 leader의 LEO를 따라잡지 못하면 ISR에서 제외된다. 과거의 replica.lag.max.messages(기본 4,000) 설정은 0.9.0.0 버전부터 제거되었다.
- Leader가 다운되면 ISR 중 하나의 replica가 새로운 leader가 된다. 새 leader는 항상 ISR 내에서만 선출되며, 이것이 브로커 장애 관점에서 ISR이 중요한 이유이다.
