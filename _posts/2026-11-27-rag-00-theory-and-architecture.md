---
title: "RAG 이론 정리 (1) — Naive RAG부터 Advanced·Modular RAG 아키텍처까지"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, llm, retriever, vector-search, architecture, ai]
description: "RAG가 필요한 배경부터 Retriever·Knowledge Source·Generator 구조, Advanced/Modular RAG 확장 패턴까지 이론을 정리한다."
---

## RAG (Retrieval-Augmented Generation)

### RAG가 필요하게 된 이유

LLM은 방대한 지식을 파라미터 안에 저장한다. 그런데 파라미터에 저장된 지식에만 의존하는 방식은 한계가 있다. 필요한 시점에 정확한 사실을 꺼내는 것, 최신 정보를 반영하는 것, 출처를 함께 제시하는 것이 어렵다. 그렇다고 새로운 정보가 생길 때마다 모델을 재학습하는 건 현실적으로 불가능하다.

RAG는 이 문제를 다른 방향으로 푼다. 모델이 모든 지식을 내부 파라미터에만 의존하지 않고, 외부 지식 저장소에서 관련 정보를 검색한 뒤 그 정보를 근거로 답변을 생성하는 방식이다. 기억만으로 답하는 게 아니라 찾아보고 답하는 방식으로 전환하는 것이다.

원 논문 제목이 "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"인데, 여기서 핵심 아이디어는 pre-trained parametric memory와 non-parametric memory의 결합이다. parametric memory는 모델 파라미터에 녹아있는 지식이고, non-parametric memory는 외부 문서나 데이터베이스처럼 별도로 저장된 지식이다. 이 둘을 함께 쓰는 것이 RAG의 출발점이다.

### RAG의 기본 구조 (Naive RAG)

가장 기본적인 RAG 구조는 네 단계로 흐른다.

1단계는 사용자 질문 입력이다. 사용자가 프롬프트와 질문을 입력한다.

2단계는 Retriever가 외부 지식 저장소에서 관련 문서를 검색하는 단계다. 질문과 의미적으로 유사한 문서나 청크를 벡터 검색 등으로 찾아온다.

3단계는 검색된 문서를 프롬프트 컨텍스트에 삽입하는 단계다. "이 정보를 참고해서 답해라"는 형태로 검색 결과가 프롬프트에 붙는다.

4단계는 Generator, 즉 LLM이 컨텍스트를 바탕으로 답변을 생성하는 단계다. 모델은 내부 지식과 주입된 외부 컨텍스트를 함께 활용해서 답변을 만든다.

이 구조가 Naive RAG다. 단순하지만 효과적이고, 대부분의 RAG 시스템이 이 흐름을 기반으로 한다. 뒤에서 다룰 Graph RAG는 이 구조에서 검색 단계를 그래프 기반으로 고도화한 것이다.

---

## RAG를 이루는 핵심 구성요소

### Retriever · Knowledge Source · Generator

RAG는 크게 두 개의 축으로 나뉜다. 찾는 쪽인 Retriever와 읽고 답하는 쪽인 Generator다.

Retriever는 질문과 관련 있는 문서를 external memory, 즉 외부 지식 저장소에서 검색해오는 역할을 한다. 벡터 유사도 검색이 가장 많이 쓰이는데, 질문을 임베딩으로 변환한 뒤 미리 인덱싱된 문서 임베딩과 비교해서 가장 유사한 문서를 가져온다.

Generator는 검색된 문서와 질문을 함께 보고 답변을 생성하는 LLM이다. 검색 결과가 프롬프트 컨텍스트로 주입되고, Generator는 그 내용을 근거로 삼아 답변을 만든다.

여기서 중요한 점이 있다. 검색은 답변을 만드는 게 아니다. 답변 생성을 위한 후보 근거를 공급하는 단계다. 그래서 RAG의 성능은 Retriever가 얼마나 관련성 높은 문서를 잘 찾아오는가와, Generator가 그 문서를 얼마나 잘 읽고 답하는가, 이 두 단계의 결합 품질에 달려 있다. 둘 중 하나만 좋아서는 안 된다.

### RAG-Sequence와 RAG-Token

원 논문은 RAG를 한 가지 방식으로만 제안하지 않았다. retrieval과 generation을 어떻게 결합하느냐에 따라 두 가지 변형을 제시했다.

RAG-Sequence는 생성 전체 동안 같은 retrieved passages를 사용한다. 처음에 검색한 문서를 답변이 끝날 때까지 그대로 컨텍스트로 유지하는 방식이다. 정답이 하나의 문서 안에 있는 경우에 적합하다.

RAG-Token은 생성 토큰마다 다른 retrieved passages를 사용할 수 있다. 답변을 한 토큰씩 생성할 때 그 토큰에 필요한 근거를 그때그때 다르게 가져오는 방식이다. 답변을 구성하는 중간에 필요한 근거가 달라지는 경우, 예를 들어 여러 출처를 종합해서 답해야 하는 질문에서 유리하다.

이 두 가지 변형이 처음부터 제안됐다는 건 RAG가 단순히 "문서 몇 개 붙이는 것"이 아님을 보여준다. RAG는 생성과 retrieval의 결합 방식을 어떻게 설계할 것인가의 문제이고, 풀려는 질문의 성격에 따라 최적의 전략이 달라진다.

---

## RAG 분해

### 실무의 RAG는 단계가 많다

Naive RAG를 "검색하고 생성한다"는 두 줄로 요약할 수 있지만, 실무에서는 각 단계 앞뒤로 처리해야 할 것들이 많다.

검색 이전 단계에서는 문서를 어떻게 쪼개고 인덱싱할지를 결정한다. 문서 분할 방식, chunk size 결정, 각 청크에 붙일 메타데이터 설계, 임베딩 생성, 그리고 벡터 인덱싱이 여기에 해당한다. chunk size 하나만 해도 너무 작으면 맥락이 잘리고 너무 크면 노이즈가 섞인다. 이 단계에서 내린 결정이 이후 검색 품질 전체에 영향을 준다.

검색 단계에서는 질문을 임베딩으로 변환하고 nearest neighbor retrieval로 유사 문서를 찾는다. 벡터 검색만 쓰는 경우도 있지만 키워드 검색과 벡터 검색을 결합한 hybrid search를 쓰는 경우도 많다. 여기에 메타데이터 기반 필터링을 추가하면 검색 범위를 좁혀서 정밀도를 높일 수 있다.

검색 이후에도 할 일이 남는다. 검색된 문서들을 관련도 순으로 다시 정렬하는 reranking, 중복 청크를 제거하는 deduplication, 컨텍스트 길이 제한에 맞게 압축하는 compression, 그리고 LLM이 중간에 있는 내용을 잘 못 읽는 특성을 감안해서 중요한 내용을 앞뒤에 배치하는 context ordering이 있다.

생성 단계에서도 단순히 LLM에 던지는 게 전부가 아니다. 검색 결과와 질문을 어떻게 조합해서 프롬프트를 구성할지(prompt assembly), 어떤 문서를 근거로 답했는지 출처를 어떻게 표시할지(citation strategy), 모델이 검색 결과에 없는 내용을 지어내지 않도록 어떻게 제어할지(answer control)까지 고려해야 한다.

### 왜 RAG가 잘 동작하는가

RAG의 강점은 단순히 최신 정보를 더 넣는 데 있지 않다. 네 가지 이유가 있다.

첫째, 모델이 학습하지 않은 private corpus에도 접근할 수 있다. 사내 문서, 내부 DB, 비공개 보고서처럼 학습 데이터에 없는 정보를 런타임에 주입할 수 있다.

둘째, 외부 문서를 보여주기 때문에 답변 근거를 연결하기 쉽다. 어떤 문서를 참조해서 이 답을 냈는지 추적할 수 있어서 hallucination 검증과 출처 표시가 가능해진다.

셋째, 도메인 문서를 인덱스로 관리하면 모델 재학습 없이도 지식을 업데이트할 수 있다. 새 문서를 인덱스에 추가하는 것만으로 RAG 시스템의 지식이 갱신된다.

넷째, 파라미터 내부 지식만으로 답할 때보다 더 specific하고 diverse하고 factual한 출력이 가능하다. 모델의 기억에만 의존하지 않기 때문에 더 구체적이고 사실에 근거한 답변이 나온다.

정리하면 RAG는 모델을 더 똑똑하게 만드는 기술이 아니다. 모델이 외부 지식을 더 잘 쓰게 만드는 기술이다. 모델의 능력 자체는 그대로지만, 답변의 재료를 훨씬 풍부하게 공급할 수 있게 된다.

---

## RAG의 한계

### 1. 검색 단위와 의미 단위가 일치하지 않는다

많은 RAG 시스템은 긴 문서를 chunk로 나눈 뒤 검색한다. 그런데 사용자가 궁금한 것은 종종 chunk 단위가 아니다. 개체, 사건, 원인-결과, 정책-예외, 문서 간 관계 같은 더 큰 의미 단위인 경우가 많다.

예를 들어 "이번 장애의 원인, 영향 범위, 복구 이력을 알려줘"라는 질문을 받았다고 하자. 장애 원인은 A 문서에, 영향 범위는 B 문서에, 복구 이력은 C 문서에 흩어져 있을 수 있다. 하지만 검색은 각 조각을 따로 찾아온다. 세 문서가 하나의 사건으로 연결되어 있다는 구조적 맥락은 chunk 기반 검색으로는 잡히지 않는다.

RAG의 첫 번째 문제는 검색 단위가 보통 chunk인데, 질문 단위는 structure인 경우가 많다는 것이다.

### 2. 검색-생성 정합성 문제

검색을 잘했다고 해서 답변이 자동으로 좋아지지는 않는다. Retriever는 유사한 문서를 찾고, Generator는 그 문서를 읽고 답변을 만들어야 하는데, 이 두 단계의 목적 함수가 다르다.

Retriever가 높은 recall을 보였다고 해도, Generator가 그 문서를 정답 근거로 제대로 활용한다는 보장은 없다. 실무에서 자주 나타나는 증상이 세 가지다. 관련 문서를 가져왔는데 답변이 틀리는 경우, 불필요한 문서가 많아서 오히려 답변이 흐려지는 경우, 정답 문서가 포함됐는데도 Generator가 엉뚱한 문장을 근거로 삼는 경우다.

RAG의 품질 문제는 retrieval failure뿐 아니라 retrieval-generation mismatch 문제이기도 하다.

### 3. Lost in the Middle

그러면 검색 결과를 더 많이 넣으면 해결되지 않을까. 그렇지 않다.

"Lost in the Middle"이라는 연구에서 이 문제를 실험으로 보여줬다. 관련 정보가 입력의 앞이나 뒤에 있을 때보다 중간에 있을 때 모델 성능이 크게 떨어진다는 것이다. 즉 긴 context window가 있어도 모델이 그 안의 정보를 고르게 잘 쓰는 것은 아니다.

Transformer 기반 언어 모델은 시퀀스 길이에 따라 메모리와 연산량이 제곱으로 증가하는 특성이 있다. 문서를 많이 주면 정보를 많이 가져갈 수 있겠지만, 동시에 처리해야 할 양도 많아진다. 입력이 길면 비싼 비용을 지불하면서 성능 향상은 없는 상황이 생길 수 있다.

결론적으로 정답 문서는 가운데 있지 않을수록 좋다. 중요한 문서는 컨텍스트의 처음이나 끝으로 옮기는 것이 낫고, 이게 앞서 말한 context ordering이 필요한 이유다.

### 4. 고정된 k개 문서 검색의 문제

기본 RAG 구현은 보통 질문마다 top-k 문서를 검색해서 모두 넣는 방식이다. 그런데 이 방식에는 두 가지 문제가 있다.

첫째, 어떤 질문은 retrieval이 거의 필요 없는데도 무조건 문서를 붙여서 응답을 흐릴 수 있다. "오늘 날짜가 뭐야?"처럼 외부 문서가 필요 없는 질문에도 k개를 채워 넣는 것이다.

둘째, 검색된 문서 중 일부가 relevance가 낮아도 고정된 수만큼 강제로 들어가면 noise가 된다. 관련도가 낮은 문서가 컨텍스트를 오염시키고 답변 품질을 떨어뜨린다.

모든 질문이 같은 retrieval budget을 가져야 하는 건 아니다. retrieval should be adaptive, 즉 질문의 성격과 난이도에 따라 검색량을 동적으로 조절해야 한다.

---

## RAG의 진화

### Naive RAG에서 구조화된 RAG로

이런 한계들을 해결하는 방향으로 RAG는 계속 진화했다. 흐름은 이렇다.

```txt
Naive RAG → Advanced RAG → 구조화된 RAG
```

초기 RAG는 단순했다. 검색하고, 붙이고, 생성한다. Advanced RAG에서는 이 파이프라인 곳곳에 개선이 붙었다. reranking으로 검색 결과를 재정렬하고, query rewriting으로 질문 자체를 더 검색하기 좋게 다듬고, adaptive retrieval로 질문마다 검색량을 조절하고, compression으로 컨텍스트를 줄이고, self-reflection으로 생성된 답변을 스스로 검토하는 단계가 추가됐다.

그리고 더 근본적인 방향의 변화도 생겼다. 텍스트를 단순 검색 대상이 아니라 구조화 대상으로 보기 시작한 것이다. 문서를 더 많이 넣는 방향에서, 문서를 더 잘 구조화하고 그 구조를 검색·요약·추론에 쓰는 방향으로 이동했다.

Graph RAG는 이 흐름의 자연스러운 도착점이다. 기존 RAG가 부딪힌 구조적 한계, 즉 chunk 단위 검색의 맥락 손실 문제와 문서 간 관계를 활용하지 못하는 문제를 그래프 구조로 해결하려는 방향이다.

---

## RAG의 한계

### 1. 검색 단위와 의미 단위가 일치하지 않는다

많은 RAG 시스템은 긴 문서를 chunk로 나눈 뒤 검색한다. 그런데 사용자가 궁금한 것은 종종 chunk 단위가 아니다. 개체, 사건, 원인-결과, 정책-예외, 문서 간 관계 같은 더 큰 의미 단위인 경우가 많다.

예를 들어 "이번 장애의 원인, 영향 범위, 복구 이력을 알려줘"라는 질문을 받았다고 하자. 장애 원인은 A 문서에, 영향 범위는 B 문서에, 복구 이력은 C 문서에 흩어져 있을 수 있다. 하지만 검색은 각 조각을 따로 찾아온다. 세 문서가 하나의 사건으로 연결되어 있다는 구조적 맥락은 chunk 기반 검색으로는 잡히지 않는다.

RAG의 첫 번째 문제는 검색 단위가 보통 chunk인데, 질문 단위는 structure인 경우가 많다는 것이다.

### 2. 검색-생성 정합성 문제

검색을 잘했다고 해서 답변이 자동으로 좋아지지는 않는다. Retriever는 유사한 문서를 찾고, Generator는 그 문서를 읽고 답변을 만들어야 하는데, 이 두 단계의 목적 함수가 다르다.

Retriever가 높은 recall을 보였다고 해도, Generator가 그 문서를 정답 근거로 제대로 활용한다는 보장은 없다. 실무에서 자주 나타나는 증상이 세 가지다. 관련 문서를 가져왔는데 답변이 틀리는 경우, 불필요한 문서가 많아서 오히려 답변이 흐려지는 경우, 정답 문서가 포함됐는데도 Generator가 엉뚱한 문장을 근거로 삼는 경우다.

RAG의 품질 문제는 retrieval failure뿐 아니라 retrieval-generation mismatch 문제이기도 하다.

### 3. Lost in the Middle

그러면 검색 결과를 더 많이 넣으면 해결되지 않을까. 그렇지 않다.

"Lost in the Middle"이라는 연구에서 이 문제를 실험으로 보여줬다.

RAG는 검색된 문서 여러 개를 한꺼번에 프롬프트에 붙여서 LLM에게 넘긴다. 예를 들어 top-5로 검색하면 이런 식이 된다.

```sql
[문서 1] - 컨텍스트 앞부분
[문서 2]
[문서 3] ← 정답이 여기 있음
[문서 4]
[문서 5] - 컨텍스트 뒷부분

질문: ...
```

연구 결과, 정답이 들어있는 문서가 프롬프트의 앞쪽(1번)이나 뒤쪽(5번)에 배치됐을 때는 LLM이 잘 찾아서 답하는데, 중간(3번)에 배치됐을 때는 성능이 뚝 떨어지더라는 거야. LLM이 긴 텍스트를 읽을 때 앞뒤는 잘 보는데 가운데는 상대적으로 덜 집중한다는 특성 때문이다.

Transformer 기반 언어 모델은 시퀀스 길이에 따라 메모리와 연산량이 제곱으로 증가하는 특성이 있다. 문서를 많이 주면 정보를 많이 가져갈 수 있겠지만, 동시에 처리해야 할 양도 많아진다. 입력이 길면 비싼 비용을 지불하면서 성능 향상은 없는 상황이 생길 수 있다.

결론적으로 정답 문서는 가운데 있지 않을수록 좋다. 중요한 문서는 컨텍스트의 처음이나 끝으로 옮기는 것이 낫고, 이게 앞서 말한 context ordering이 필요한 이유다.

### 4. 고정된 k개 문서 검색의 문제

기본 RAG 구현은 보통 질문마다 top-k 문서를 검색해서 모두 넣는 방식이다. 그런데 이 방식에는 두 가지 문제가 있다.

첫째, 어떤 질문은 retrieval이 거의 필요 없는데도 무조건 문서를 붙여서 응답을 흐릴 수 있다. "오늘 날짜가 뭐야?"처럼 외부 문서가 필요 없는 질문에도 k개를 채워 넣는 것이다.

둘째, 검색된 문서 중 일부가 relevance가 낮아도 고정된 수만큼 강제로 들어가면 noise가 된다. 관련도가 낮은 문서가 컨텍스트를 오염시키고 답변 품질을 떨어뜨린다.

모든 질문이 같은 retrieval budget을 가져야 하는 건 아니다. retrieval should be adaptive, 즉 질문의 성격과 난이도에 따라 검색량을 동적으로 조절해야 한다.

---

## RAG의 진화

### Naive RAG에서 구조화된 RAG로

이런 한계들을 해결하는 방향으로 RAG는 계속 진화했다. 흐름은 이렇다.

```txt
Naive RAG → Advanced RAG → 구조화된 RAG
```

초기 RAG는 단순했다. 검색하고, 붙이고, 생성한다. Advanced RAG에서는 이 파이프라인 곳곳에 개선이 붙었다. reranking으로 검색 결과를 재정렬하고, query rewriting으로 질문 자체를 더 검색하기 좋게 다듬고, adaptive retrieval로 질문마다 검색량을 조절하고, compression으로 컨텍스트를 줄이고, self-reflection으로 생성된 답변을 스스로 검토하는 단계가 추가됐다.

그리고 더 근본적인 방향의 변화도 생겼다. 텍스트를 단순 검색 대상이 아니라 구조화 대상으로 보기 시작한 것이다. 문서를 더 많이 넣는 방향에서, 문서를 더 잘 구조화하고 그 구조를 검색·요약·추론에 쓰는 방향으로 이동했다.

Graph RAG는 이 흐름의 자연스러운 도착점이다. 기존 RAG가 부딪힌 구조적 한계, 즉 chunk 단위 검색의 맥락 손실 문제와 문서 간 관계를 활용하지 못하는 문제를 그래프 구조로 해결하려는 방향이다.

---

## From Local to Global: Microsoft GraphRAG

### 나무가 아닌 숲을 보는 RAG

Microsoft GraphRAG의 핵심 아이디어는 한 줄로 요약된다. 나무가 아닌 숲을 보는 RAG다.

기존 RAG의 한계는 특정 키워드 중심의 파편화된 정보 검색, 즉 Point-lookup에 있다. 어떤 문서 조각이 이 질문과 유사한가를 찾는 것이 전부다. GraphRAG의 해법은 데이터 간 관계를 그래프로 구조화하고, 이를 계층적으로 요약해서 전역적인 통찰을 도출하는 것이다.

파이프라인은 크게 두 단계로 나뉜다. 질문이 들어오기 전에 지식을 구조화하는 Indexing Time과, 질문이 들어온 뒤 추론하고 합성하는 Query Time이다.

### 파이프라인의 구성 요소

Indexing Time과 Query Time을 이해하려면 파이프라인에서 등장하는 개념들을 먼저 정리해야 한다.

Source Documents와 Text Chunks는 기존 RAG와 동일하다. 원본 문서를 처리 가능한 크기로 잘라낸 텍스트 조각이다.

Element Instances는 텍스트 청크에서 추출한 개체(Entity)와 관계(Relationship)다. 문서 안에서 누가(Who), 무엇이(What) 등장하는지를 뽑아내고, 그것들 사이의 연결 고리를 정의한 상태다. 이것이 지식 그래프의 노드와 간선이 된다.

Element Summaries는 추출된 각 노드와 간선이 어떤 맥락에서 등장했는지를 LLM이 짧게 요약한 데이터다. 단순한 이름 이상의 의미적 정보를 담는다.

Graph Communities는 Leiden 같은 알고리즘을 통해 그래프 안에서 서로 긴밀하게 연결된 노드들을 하나의 그룹으로 묶은 것이다. 비슷한 주제나 맥락으로 연결된 개체들이 하나의 커뮤니티가 된다.

Community Summaries는 각 커뮤니티가 전체적으로 어떤 주제나 내용을 다루는지 LLM이 생성한 고수준 요약이다. 개별 노드 수준이 아니라 주제 묶음 수준의 요약이다.

### Step 1. Indexing Time: 지식의 구조화 (Top-Down)

질문이 들어오기 전에 문서 전체를 구조화해두는 단계다. 데이터 플랫폼 운영 문서 수백 개가 있다고 가정하고 따라가보자.

첫째, 추출(Extraction)이다. 문서를 청크로 나누고 각 청크에서 개체와 관계를 추출한다.

```txt
문서 A 청크: "daily_sales_job은 매일 새벽 2시에 실행되어 dataset_sales_daily를 생성한다"
  → 개체: daily_sales_job, dataset_sales_daily
  → 관계: daily_sales_job → produces → dataset_sales_daily

문서 B 청크: "sales_dashboard는 dataset_sales_daily를 사용하며 마케팅팀이 소유한다"
  → 개체: sales_dashboard, marketing_team
  → 관계: sales_dashboard → usesDataset → dataset_sales_daily
           sales_dashboard → ownedBy → marketing_team
```

둘째, 구조화(Structuring)다. 여러 문서에서 추출된 개체들을 하나의 그래프로 연결한다. 문서 A와 B에서 각각 나온 `dataset_sales_daily`가 같은 노드로 합쳐지면서 `daily_sales_job → dataset_sales_daily → sales_dashboard`라는 연결이 만들어진다.

셋째, 추상화(Abstraction)다. 그래프를 분석해서 긴밀하게 연결된 노드 묶음을 커뮤니티로 분류하고 각 커뮤니티 요약을 생성한다.

```txt
커뮤니티 A: 매출 데이터 파이프라인
  → daily_sales_job, dataset_sales_daily, sales_dashboard, marketing_team
  → 요약: "마케팅팀이 사용하는 매출 대시보드는 매일 실행되는 배치 잡에서 생성된 데이터셋에 의존한다"

커뮤니티 B: 재고 관리 파이프라인
  → inventory_job, dataset_inventory, ops_dashboard, ops_team
  → 요약: "운영팀이 사용하는 재고 대시보드는 재고 배치 잡의 산출물에 연결되어 있다"
```

질문이 들어오기 전에 이미 "이 데이터 플랫폼은 매출, 재고, 사용자 행동 등 N개의 주요 주제 영역으로 구성되어 있다"는 지도가 완성된 상태다.

### Step 2. Query Time: 추론 및 합성 (Bottom-Up)

질문이 들어오면 Indexing Time에 만들어둔 구조를 활용해서 답변을 만든다. "우리 데이터 플랫폼에서 장애가 발생했을 때 가장 많은 팀에 영향을 주는 데이터셋은 무엇인가?"라는 global question이 들어왔다고 하자.

기존 RAG라면 이 질문과 유사한 chunk를 몇 개 찾아오겠지만, 어떤 단일 문서도 전체 의존 관계를 담고 있지 않기 때문에 제대로 된 답을 내기 어렵다.

GraphRAG의 Query Time은 이렇게 흐른다.

첫째, 병렬 검색(Parallel Retrieval)이다. 질문과 관련된 여러 Community Summaries를 동시에 참조한다.

```txt
참조 커뮤니티:
- 커뮤니티 A (매출 파이프라인 요약)
- 커뮤니티 B (재고 파이프라인 요약)
- 커뮤니티 C (사용자 행동 파이프라인 요약)
...
```

둘째, 중간 답변 생성(Community Answers)이다. 각 커뮤니티 관점에서 질문에 대한 조각 답변을 만든다.

```txt
커뮤니티 A 관점: "dataset_sales_daily는 마케팅팀의 3개 대시보드에 사용되며 영향도가 높다"
커뮤니티 B 관점: "dataset_inventory는 운영팀 단독 사용으로 영향 범위가 제한적이다"
커뮤니티 C 관점: "dataset_user_events는 추천팀과 분석팀 양쪽에서 사용되어 영향도가 크다"
```

셋째, 최종 합성(Global Answer)이다. 중간 답변들을 모아 하나의 완성된 답을 만든다.

```txt
최종 답변:
"장애 영향이 가장 큰 데이터셋은 dataset_sales_daily와 dataset_user_events입니다.
 dataset_sales_daily는 마케팅팀의 핵심 대시보드 3개에 연결되어 있고,
 dataset_user_events는 추천팀과 분석팀 양쪽의 파이프라인 상류에 위치합니다.
 두 데이터셋에 대한 SLA와 모니터링을 우선적으로 강화하는 것이 권장됩니다."
```

기존 RAG가 관련 chunk를 찾아서 붙이는 구조라면, GraphRAG는 이미 구조화된 지식 지도에서 관련 주제를 찾아 계층적으로 합성하는 구조다. 코퍼스 전체를 조망하는 답이 필요할 때 GraphRAG가 진가를 발휘하는 이유가 여기에 있다.

---

## 현실세계의 GraphRAG

### 그래프를 retrieval에 활용하는 RAG 패턴군

실무와 업계에서는 GraphRAG를 Microsoft 논문의 구현 방식보다 더 넓은 의미로 쓰는 경우가 많다. retrieval 단계에서 graph structure를 활용하면 GraphRAG라고 부르는 것이다.

구체적으로 보면 이런 패턴들이 모두 GraphRAG 범주에 들어간다.

knowledge graph를 직접 탐색해서 retrieval하는 방식, vector search로 진입점을 찾은 뒤 graph traversal로 주변 사실을 확장하는 방식, graph community를 이용한 global summary retrieval 방식, subgraph를 LLM의 컨텍스트로 전달하는 방식. 이 모두가 넓은 의미의 GraphRAG 패턴이다.

Microsoft 논문형 GraphRAG는 이 패턴들 중 하나의 대표 구현이다. 실무형 GraphRAG는 그보다 넓은 graph-aware retrieval architecture로 이해하는 편이 맞다. 어떤 구현을 쓰든 핵심은 같다. retrieval 단계에서 텍스트 조각이 아니라 그래프 구조를 활용한다는 것이다.

### 검색 대상이 chunk에서 structure로 확장됐다

기존 RAG의 retrieval object는 text chunk다. 질문과 유사한 문단 조각을 찾고, 그 조각을 LLM 컨텍스트에 넣는다. 검색의 단위가 문서 조각이라는 뜻이다.

GraphRAG에서는 retrieval object가 더 넓어진다. entity, relationship, subgraph, community summary, graph path 같은 구조화된 단위가 retrieval 대상으로 들어오기 시작한다. "이 질문과 유사한 문단을 찾아라"가 아니라 "이 질문과 관련된 개체와 그 연결 구조를 찾아라"로 바뀐다.

GraphRAG의 본질은 그래프 DB 사용 여부가 아니다. 검색 가능한 지식의 단위를 문서 조각에서 구조화된 의미 단위로 바꾼 것이다. 그 결과 검색 가능한 대상이 넓어지고, 기존 RAG가 답하지 못했던 구조적 질문에 답할 수 있게 된다.

---

## GraphRAG가 RAG 한계를 넘는 방식

### 기존 RAG의 한계와 GraphRAG의 대응

앞서 살펴본 RAG의 네 가지 한계는 GraphRAG에서 각각 구조적으로 대응된다.

첫 번째 한계는 파편화된 정보 도출이었다. 문서 조각 단위 검색으로는 개체 간 구조적 연결성을 잡을 수 없다는 문제다. GraphRAG는 Entity Graph로 이를 해결한다. 개체 간 관계를 그래프로 명시화해두면 "A와 B가 어떻게 연결되어 있는가"를 검색 단계에서부터 다룰 수 있다.

```sql
질문: sales_dashboard가 장애 나면 어떤 팀이 영향받아?

GraphRAG 답변 근거:
sales_dashboard → usesDataset → dataset_sales_daily  [source: 문서 B]
dataset_sales_daily → ownedBy → marketing_team       [source: 문서 C]
dataset_sales_daily → usedBy → analytics_team        [source: 문서 D]

→ 따라서 marketing_team, analytics_team이 영향받음
```

단순히 "문서 B, C, D를 참조했다"가 아니라, 어떤 개체가 어떤 관계로 연결되어 있어서 이 결론이 나왔는지 경로 자체를 추적할 수 있다. 출처는 그 경로 위의 부산물 중 하나이고 기존 RAG도 만들 수 있다.

두 번째 한계는 전역적 질문(Global Q) 취약성이었다. 전체 말뭉치를 아우르는 요약이 불가능하다는 문제다. Community Summary가 이를 해결한다. 커뮤니티 단위의 사전 요약본이 있기 때문에 "이 코퍼스 전체에서 핵심 주제가 무엇인가" 같은 질문에도 답할 수 있다.

세 번째 한계는 복잡한 다단계 추론 약화였다. Multi-hop 관계를 추적할 때 정보가 손실되는 문제다. Graph Traversal이 대응한다. 그래프 탐색을 통해 A → B → C로 이어지는 연쇄적 정보를 끊김 없이 도출할 수 있다.

네 번째 한계는 긴 컨텍스트의 불안정성이었다. 무의미한 정보가 섞여 노이즈가 생기는 문제다. Subgraph Selection으로 해결한다. 필요한 서브그래프와 요약본만 선택해서 컨텍스트에 넣기 때문에 불필요한 문서가 섞이지 않는다.

### 현실에서 GraphRAG를 받아들이는 세 가지 이유

한계 대응 외에도, 현실에서 GraphRAG가 채택되는 데는 세 가지 실질적인 이유가 있다.

첫째는 설명 가능성이다. 기존 RAG는 어떤 chunk를 참조했는지는 알 수 있지만, 왜 그 답이 나왔는지를 추적하기 어렵다. GraphRAG는 entity path, subgraph, source link로 답변의 근거를 구조적으로 설명하기 쉽다. 엔터프라이즈 환경에서 "왜 이런 답이 나왔는가"를 설명해야 하는 상황에서 특히 강점이 된다.

둘째는 복잡한 도메인 질의 대응력이다. 고객-상품-브랜드, 계정-기기-IP, Dataset-Job-Dashboard처럼 여러 개체가 관계로 얽혀 있는 도메인에서는 관계 중심 질문이 자주 나온다. 이런 질문은 텍스트 유사도 검색으로는 잘 잡히지 않는다. 그래프 구조 위에서 탐색해야 자연스럽게 답할 수 있다.

셋째는 구조화 데이터와 비구조화 문서의 결합이다. GraphRAG는 문서 검색만이 아니라 기존에 구축된 knowledge graph, metadata graph, enterprise graph까지 함께 활용할 수 있다. 이미 그래프 형태의 자산을 가진 기업이라면 그것을 RAG의 retrieval 대상으로 바로 연결할 수 있다.

결국 GraphRAG는 문서 QA를 개선하는 기술이라기보다, 기업 지식을 구조화해서 더 신뢰 가능한 검색·질의 시스템을 만드는 패턴으로 자리잡고 있다.

이어서 써줄게.

---

## GraphRAG 대표패턴과 사례

### 현실에서 많이 보이는 4가지 GraphRAG 패턴

GraphRAG는 하나의 제품명이 아니라 graph를 retrieval에 넣는 여러 설계 패턴의 묶음이다. 현실에서는 네 가지 패턴이 자주 등장한다.

**Pattern 1: 논문형 (Microsoft GraphRAG 스타일)**

비정형 텍스트를 구조적 데이터로 완전히 재설계하는 방식이다. 모든 문서에서 Entity와 Relation을 추출하고, 전역적 요약인 Community Summary를 사전에 생성해둔다. Indexing 시점에 모든 관계를 정의하므로 초기 비용이 많이 들지만, 질문 시점에는 문서 전체를 보지 않아도 Community Summary만으로 답변이 가능하다. 수천 장의 시장 분석 보고서 전체를 조망하는 것처럼 포괄적인 질문에 가장 정확하다.

**Pattern 2: 하이브리드 확장 (Hybrid Retrieval)**

기존 Vector RAG의 유사도 기반 검색에 그래프의 연결성을 덧붙인 방식이다. 먼저 vector search로 관련 청크를 찾고, 그 청크 안에 있는 entity의 인접 노드를 그래프에서 추가로 호출하는 multi-hop expansion을 수행한다.

예를 들어 "이 프로젝트 담당자가 누구지?"라는 질문으로 관련 문서 조각을 찾았는데 담당자 정보가 직접 적혀있지 않더라도, 그래프를 통해 담당자 entity를 추가로 끌어올 수 있다. 컨텍스트의 밀도가 비약적으로 향상되는 것이 이 패턴의 강점이다. 수사나 법률 문서에서 인물 관계를 추적하는 경우처럼 특정 개체 중심의 심층 조사에 적합하다.

**Pattern 3: 엔터프라이즈 그라운딩 (Legacy Integration)**

LLM이 추출한 그래프가 정확한지 신뢰하기 어려울 때 쓰는 패턴이다. 문서에서 엔티티를 새로 뽑는 대신, 이미 검증된 기업 내부의 Knowledge Graph나 마스터 데이터(MDM), ERP, CRM을 RAG의 기준점으로 그대로 활용한다.

예를 들어 문서에 "A배터리"라고 적혀 있다면, 이를 기업 DB의 공식 모델 코드 P-1004 노드와 연결해서 LLM이 지어낼 수 없게 만든다. Hallucination을 원천 차단하는 구조다. 데이터 신뢰성이 최우선인 기업 내부 데이터, 예를 들어 제품 매뉴얼과 실제 재고/사양 DB를 연결하는 경우에 주로 쓰인다.

**Pattern 4: NL2Cypher (Semantic Querying)**

LLM을 검색기가 아닌 쿼리 생성기로 사용하는 패턴이다. 그래프 DB의 스키마를 프롬프트에 제공하고, LLM이 사용자의 자연어 질문을 Cypher나 Gremlin 같은 그래프 전용 쿼리 언어로 변환한다. 변환된 쿼리가 그래프 DB에서 실행되어 정확한 결과를 가져온다.

Cypher는 Neo4j에서 사용하는 그래프 쿼리 언어로, SQL이 관계형 DB를 위한 언어인 것처럼 Cypher는 그래프 DB를 위한 언어다. 결과값이 결정론적(Deterministic)이어야 하는 정형 관계 분석에 최적화되어 있다. "A 제품을 구매한 고객 중 B 지역에 사는 사람들의 불만 사항은?" 같은 질문이 여기에 해당한다.

### 사례 1: Technology Media Company - 분석 질의의 구조화

Neo4j와 Deloitte가 공개한 사례다. 대형 gaming/technology media 기업이 Neo4j GraphRAG와 Amazon Bedrock을 이용한 자연어 분석 플랫폼을 구축했다.

아키텍처는 이렇게 구성된다. Neo4j Graph Database가 핵심 저장소 역할을 하고, Graph Analytics로 그래프를 분석한다. Bloom은 Neo4j의 그래프 시각화 툴로, 사람이 그래프 구조를 탐색할 수 있게 해준다. 이 Neo4j 클러스터가 AWS Cloud 위에서 돌아가고, LangChain이 오케스트레이션 레이어로 중간에서 연결을 담당한다. LangChain은 LLM 애플리케이션을 만들 때 retrieval, 프롬프트 구성, LLM 호출을 체인으로 연결해주는 프레임워크다. 여기에 Amazon SageMaker로 임베딩 모델을 운영하고, Amazon Bedrock을 통해 Claude를 Generator로 사용한다. Snowflake는 원천 데이터 웨어하우스로 연결되어 있다.

이 플랫폼은 GraphRAG를 문서 QA가 아니라 games, promotions, market events, revenue 같은 비즈니스 entity를 중심으로 한 기업 분석 world model로 사용했다는 점이 핵심이다. 문서 검색을 넘어서 비즈니스 엔티티와 지표를 그래프 구조로 연결한 분석형 GraphRAG 사례다. 결과적으로 기존 대비 time-to-insight가 10배 개선됐고, 반복적인 분석 요청에 대한 analyst 시간이 92% 감소했으며, 150명 이상의 비즈니스 사용자가 활용 중이라고 소개됐다.

### 사례 2: DUCK / Kiku AI - 고객 대화 데이터의 factual foundation

Neo4j 공개 사례로, 고객 대화 데이터를 어떻게 신뢰 가능한 구조로 만들었는지를 보여주는 사례다.

아키텍처를 보면 Facebook, Reddit, Instagram, YouTube 같은 소셜 플랫폼의 Posts와 Comments를 원천으로 수집한다. 이 데이터들이 AWS Cloud의 Neo4j EE(Enterprise Edition) 클러스터로 들어간다. 각 플랫폼 데이터마다 별도 EC2 인스턴스 위의 Neo4j가 담당하는 구조다. 아래에서는 Cultural Knowledge를 담은 CHAT MTC가 Neo4j 클러스터에 연결되어 맥락 데이터를 보강한다. 이 그래프 위에서 세 가지 레벨의 결과물이 나온다. 전략적 인사이트(Strategic deliverable), 운영 실행 도구(Tactical/Operational deliverable), 그리고 전사 단일 소스(Company wide deliverable)다.

핵심 설계 철학은 이렇다. 고객 대화, 리뷰, 커뮤니티 데이터를 Neo4j knowledge graph로 연결하고, 공개 인용 기준으로 그래프를 foundation of facts로 둔다. LLM은 그 위에서 reasoning만 담당하는 구조다. 그래프가 사실의 기반이 되고, LLM은 그 사실 위에서 추론하는 역할만 하기 때문에 Hallucination이 발생할 여지가 구조적으로 줄어든다.

GraphRAG를 문서 QA가 아니라 고객 대화 데이터의 구조화와 grounding에 활용한 사례다. 소셜 데이터처럼 비정형적이고 출처가 다양한 데이터를 신뢰 가능한 형태로 만들고 싶을 때 이 패턴이 유효하다.
