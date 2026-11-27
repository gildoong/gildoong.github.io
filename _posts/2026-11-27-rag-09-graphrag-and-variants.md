---
title: "RAG 이론 정리 (2) — GraphRAG 이후의 확장과 주요 변형들"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, graphrag, knowledge-graph, llm, ai]
description: "Microsoft GraphRAG 이후 등장한 Auto-Tuning, LazyGraphRAG 등 다양한 후속 변형과 설계 트레이드오프를 정리한다."
---

## GraphRAG 이후

### 논문 이후 GraphRAG의 확장

Microsoft GraphRAG 논문이 제안한 초기 구조의 핵심은 세 가지였다. 문서에서 entity knowledge graph를 만들고, community summary를 생성한 뒤, global question과 local question 모두에 대응하는 것이다.

논문 이후 Microsoft는 이 구조를 계속 발전시켰다. 질문 유형별로 검색 전략을 분화시키고, domain-specific indexing을 자동화하고, global search 비용을 절감하고, dynamic community 선택을 가능하게 하고, graph 구축 비용과 품질 사이의 trade-off를 최적화했다. 그리고 개발자 사용성을 높인 1.0 버전을 정리해서 공개했다.

### 후속 변형이 계속 나온 이유

GraphRAG 논문이 나온 이후 다양한 후속 변형이 등장했다. 단순히 성능을 더 높이려는 욕심이 아니라, 초기 구현이 가진 세 가지 운영 문제를 해결하려는 과정이었다.

첫째는 인덱싱 비용 문제다. entity 추출, 관계 정리, community summary 생성까지 사전 작업이 많다. 문서 규모가 커질수록 이 Indexing Time 비용이 선형 이상으로 커진다. 실제 서비스에 도입하려면 이 비용을 어떻게 줄일 것인가가 현실적인 문제가 된다.

둘째는 질문 유형 불일치 문제다. GraphRAG는 global question에는 강하지만, "이 계약서의 3조 2항이 뭐야?"처럼 특정 위치를 찾는 local question에는 오히려 과하거나 비효율적일 수 있다. 모든 질문을 같은 방식으로 처리하는 구조는 낭비가 생긴다.

셋째는 도메인 적응 문제다. 논문이 뉴스 문서를 기준으로 설계된 prompt와 extraction 규칙은 다른 도메인에서 그대로 잘 맞지 않을 수 있다. 법률 문서, 의료 기록, 코드 문서는 entity와 관계의 성격 자체가 다르기 때문이다.

GraphRAG의 후속 진화는 이 세 가지 문제를 해결하려는 과정이다. 비용을 낮추고, 질문 유형에 맞게 전략을 나누고, 도메인별로 적응 가능한 구조를 만드는 방향으로 계속 발전하고 있다.

---

## GraphRAG 변형들

### GraphRAG Auto-Tuning

초기 GraphRAG의 도메인 적응 문제를 해결하기 위해 나온 변형이다.

GraphRAG의 핵심 추출 프롬프트는 도메인에 민감하다. 기본 프롬프트가 뉴스 문서에 최적화되어 있다면, 법률 문서나 의료 기록, 데이터 엔지니어링 문서에서는 entity type과 relation type이 빈약하게 추출될 수 있다. 뉴스에서 중요한 entity는 인물과 기관이지만, 데이터 플랫폼 문서에서는 Dataset, Job, Pipeline, Schema가 핵심 entity다. 같은 프롬프트로 두 도메인을 처리하면 한쪽은 잘 맞고 한쪽은 엉성한 그래프가 만들어진다.

Auto-Tuning은 이 문제를 자동화로 해결한다. 다이어그램에서 흐름을 따라가면 이렇다.

![image](/assets/img/posts/rag-09-graphrag-and-variants/img-01.png)

먼저 입력 문서에서 샘플 텍스트 단위를 뽑는다(Sample Text Units from Raw Input Text). 전체 문서를 다 보는 게 아니라 대표적인 샘플만 사용한다. 그 다음 LLM이 샘플을 보고 이 문서가 어떤 도메인인지, 어떤 페르소나와 역할로 추출해야 하는지를 자동으로 판단한다(Use LLM to Generate Persona, Domain, Roles). 이 판단 결과가 세 갈래로 나뉘어 각각의 프롬프트를 자동 생성한다.

**Entity/Relationship Extraction 프롬프트**는 텍스트에서 개체와 관계를 뽑아내는 규칙을 담는다. 단순히 "개체를 추출해라"가 아니라 "이 도메인에서 중요한 개체 유형은 무엇이고, 관계는 어떤 형태로 표현되는가"까지 담긴다. Auto-Tuning은 샘플 문서 일부로 LLM이 직접 추출 예시를 만들게 하고, 그걸 few-shot 예시로 삼아 프롬프트를 완성한다. 예를 들어 데이터 플랫폼 문서라면 "Dataset, Job, Pipeline이 주요 entity이고, produces, dependsOn, ownedBy가 주요 관계다"라는 예시가 프롬프트 안에 자동으로 들어간다.

- Few-shot(퓨샷)은 머신러닝, 특히 LLM(대형 언어 모델)에게 작업을 지시할 때 **"몇 개의 구체적인 예시(Sample)"를 프롬프트에 포함하여 제공하는 방식**을 뜻한다.

**Entity/Relationship Summarization 프롬프트**는 추출된 개체와 관계를 어떻게 요약할지를 담는다. 같은 entity라도 도메인마다 중요한 맥락이 다르다. 뉴스에서 "Jeff Bezos"를 요약한다면 인물 중심으로 쓰겠지만, 데이터 플랫폼 문서에서 "dataset_sales_daily"를 요약한다면 소유팀, 갱신 주기, 의존 관계 중심으로 써야 한다. 이 프롬프트가 그 맥락을 도메인에 맞게 잡아준다.

**Community Reports 프롬프트**는 커뮤니티 요약 리포트를 어떤 형식과 관점으로 작성할지를 담는다. 어떤 정보를 우선순위로 쓸지, 어떤 리포터 프로필(예: 데이터 엔지니어 관점인지, 비즈니스 분석가 관점인지)로 작성할지가 결정된다. 이 프롬프트의 품질이 나중에 global question에 대한 답변 품질을 좌우한다.

**Entity/Relationship Extraction 프롬프트 예시**

```sql
당신은 데이터 엔지니어링 플랫폼 문서에서 핵심 개체와 관계를 추출하는 전문가입니다.

이 도메인에서 중요한 entity 유형:
- Dataset: 데이터 파이프라인이 생성하거나 소비하는 데이터셋
- Job: 데이터를 처리하거나 변환하는 배치/스트리밍 작업
- Pipeline: 여러 Job으로 구성된 데이터 처리 흐름
- Dashboard: 데이터를 시각화하는 BI 도구의 결과물
- Team: 데이터셋이나 파이프라인을 소유하는 조직 단위
- Schema: 데이터셋의 구조 정의

이 도메인에서 중요한 relation 유형:
- produces: Job이 Dataset을 생성함
- dependsOn: Dataset 또는 Job이 다른 Dataset에 의존함
- ownedBy: Dataset 또는 Dashboard가 특정 Team에 속함
- usesDataset: Dashboard가 Dataset을 사용함
- triggeredBy: Job이 특정 스케줄이나 이벤트에 의해 실행됨

추출 예시:
텍스트: "daily_sales_job은 매일 새벽 2시에 실행되어 dataset_sales_daily를 생성하며,
         이 데이터셋은 마케팅팀의 sales_dashboard에서 사용된다"

추출 결과:
- entity: daily_sales_job (Job), dataset_sales_daily (Dataset),
          marketing_team (Team), sales_dashboard (Dashboard)
- relation: daily_sales_job → produces → dataset_sales_daily
            sales_dashboard → usesDataset → dataset_sales_daily
            sales_dashboard → ownedBy → marketing_team

위 예시를 참고하여 아래 텍스트에서 entity와 relation을 추출하세요.
텍스트: {input_text}
```

---

**Entity/Relationship Summarization 프롬프트 예시**

```sql
당신은 데이터 엔지니어링 플랫폼의 메타데이터를 정리하는 데이터 카탈로그 담당자입니다.

아래 entity가 여러 문서에서 어떤 맥락으로 등장했는지를 바탕으로
데이터 엔지니어와 데이터 분석가가 이해하기 쉬운 형태로 요약하세요.

요약 시 반드시 포함해야 할 정보:
- 이 entity가 무엇인지 (유형과 역할)
- 어떤 팀 또는 시스템이 소유하거나 관리하는지
- 어떤 다른 entity와 연결되어 있는지 (upstream/downstream)
- 운영 특성 (갱신 주기, SLA, 품질 기준 등)이 언급된 경우 포함

요약 예시:
entity: dataset_sales_daily
요약: "마케팅팀이 소유한 일별 매출 데이터셋으로, daily_sales_job이 매일 새벽 2시에
      생성한다. sales_dashboard와 revenue_report_job의 upstream 데이터셋이며,
      SLA는 오전 6시 이전 적재 완료다. 결측치 발생 이력이 있어 품질 모니터링
      대상으로 지정되어 있다."

위 형식을 참고하여 아래 entity를 요약하세요.
entity: {entity_name}
등장 맥락: {context_passages}
```

---

**Community Reports 프롬프트 예시**

```sql
당신은 데이터 플랫폼의 아키텍처와 운영 현황을 파악하는 데이터 엔지니어링 팀 리드입니다.
아래 커뮤니티는 서로 긴밀하게 연결된 entity와 relation의 묶음입니다.

이 커뮤니티가 전체 데이터 플랫폼에서 어떤 역할을 하는지 리포트를 작성하세요.

리포트에 반드시 포함할 항목:
1. 이 커뮤니티의 핵심 주제와 비즈니스 목적
   (예: 매출 분석 파이프라인, 사용자 행동 추적 시스템 등)
2. 커뮤니티 내 핵심 entity와 그 역할
3. 커뮤니티 내부의 주요 데이터 흐름 (upstream → downstream)
4. 이 커뮤니티가 다른 커뮤니티와 맺는 외부 의존 관계
5. 운영 리스크 또는 주목할 만한 특성
   (단일 장애점, 높은 의존도를 가진 entity 등)

리포트 예시:
커뮤니티명: 매출 분석 파이프라인
요약: "이 커뮤니티는 마케팅팀의 매출 분석을 지원하는 파이프라인 묶음이다.
      daily_sales_job이 원천 데이터를 수집하고, dataset_sales_daily를 거쳐
      sales_dashboard에서 최종 시각화된다. dataset_sales_daily는 이 커뮤니티
      외부의 revenue_forecast 커뮤니티에서도 참조되어 의존도가 높다.
      장애 발생 시 마케팅팀 대시보드 전체와 매출 예측 파이프라인에 동시 영향을
      줄 수 있는 단일 장애점이다."

위 형식을 참고하여 아래 커뮤니티의 리포트를 작성하세요.
커뮤니티 entity 목록: {entity_list}
커뮤니티 relation 목록: {relation_list}
```

---

실제 Auto-Tuning은 이런 프롬프트를 사람이 직접 쓰는 게 아니라, 샘플 문서를 본 LLM이 자동으로 생성한다. `{input_text}`, `{entity_name}`, `{entity_list}` 같은 자리는 나중에 실제 데이터가 채워지는 템플릿 변수다.

결과적으로 사람이 직접 도메인별 프롬프트를 작성하지 않아도, 입력 문서 자체를 보고 그 도메인에 맞는 추출 규칙을 자동으로 만들어낸다.

GraphRAG의 품질은 그래프 질의 전에 무엇을 entity와 relation으로 뽑아내느냐에서 이미 갈린다. 아무리 좋은 Community Summary가 있어도 추출 단계에서 중요한 개념이 빠졌다면 그 그래프는 처음부터 불완전하다. Auto-Tuning은 이 추출 단계의 품질을 도메인에 맞게 자동으로 높이는 장치다.

---

## GraphRAG 변형들

### 질문 유형 분기: Global Search와 Local Search

모든 질문을 한 가지 방식으로 처리하면 비효율이 생긴다. GraphRAG는 질문 유형에 따라 검색 전략을 나눈다.

Global Search는 코퍼스 전체의 주제, 패턴, 리스크처럼 전역 의미를 묻는 질문에 적합하다. "우리 데이터 플랫폼에서 가장 많이 참조되는 데이터셋은 무엇인가?", "이 문서 전체에서 반복되는 품질 이슈의 패턴은?" 같은 질문이다. Community Summary를 활용해서 코퍼스 전체를 조망하는 방식으로 답한다.

Local Search는 특정 개체, 특정 사건, 특정 문서 근처의 사실처럼 국소 정보를 묻는 질문에 적합하다. "dataset_sales_daily의 소유 팀이 어디야?", "daily_sales_job의 실행 주기가 뭐야?" 같은 질문이다. entity graph를 직접 탐색해서 관련 노드와 인접 관계를 찾아오는 방식으로 답한다.

두 방식은 트레이드오프가 있다. Global Search는 넓게 보지만 비싸다. 커뮤니티 요약 여러 개를 동시에 참조하고 합성하는 과정이 LLM 호출을 많이 소모한다. Local Search는 깊게 보지만 전역 맥락이 약할 수 있다. 특정 노드 주변만 보기 때문에 코퍼스 전체를 아우르는 패턴은 놓칠 수 있다.

### DRIFT Search

Global Search와 Local Search의 한계를 동시에 넘으려는 변형이다. DRIFT는 Dynamic Reasoning with Fine-grained Information Tree의 약자다.

작동 방식은 두 단계로 나뉜다. 먼저 상위 Community Report를 사용해서 넓은 초기 답변과 follow-up question을 만든다. "이 질문에 답하려면 어떤 세부 정보가 더 필요한가?"를 LLM이 스스로 판단해서 후속 질문 목록을 생성하는 것이다. 그 다음 그 follow-up question들을 Local Search 방식으로 파고들어 세부 사실을 채운다.

다이어그램에서 보이는 트리 구조가 이 과정을 시각화한 것이다. 맨 위 A 노드가 초기 global 답변이고, B 레벨이 follow-up question으로 파생된 중간 탐색 노드들이고, C 레벨이 local search로 찾아낸 세부 사실들이다. 위에서 넓게 시작해서 아래로 내려갈수록 점점 구체적인 정보를 채워나가는 구조다.

예를 들어 "우리 플랫폼에서 장애 위험이 가장 높은 파이프라인은 무엇인가?"라는 질문이 들어오면 이렇게 흐른다.

```txt
[Global - A 노드]
Community Summary 참조 →
"매출 파이프라인과 사용자 행동 파이프라인이 의존도가 높아 위험할 수 있음"
follow-up question 생성:
- "매출 파이프라인의 단일 장애점은 무엇인가?"
- "사용자 행동 파이프라인의 downstream 범위는?"

[Local - B, C 노드]
각 follow-up question을 entity graph에서 탐색:
- dataset_sales_daily → 3개 팀 dashboard에 연결됨 (단일 장애점 확인)
- dataset_user_events → 추천팀, 분석팀, 광고팀 모두 의존 (영향 범위 확인)

[최종 합성]
"dataset_sales_daily와 dataset_user_events가 가장 위험하며,
 각각 마케팅/운영 3개 팀과 추천/분석/광고 3개 팀에 영향을 준다"
```

Global Search만 쓰면 "매출과 사용자 행동 파이프라인이 위험하다"는 수준에서 끝난다. DRIFT는 거기서 멈추지 않고 Local Search로 내려가 구체적인 근거까지 채워서 훨씬 밀도 있는 답변을 만든다.

---

### 비용 구조 재설계: LazyGraphRAG

Full GraphRAG의 가장 큰 현실적 문제는 인덱싱 비용이다. entity 추출, 관계 정리, community summary 생성까지 query가 들어오기 전에 모든 작업을 마쳐야 한다. 문서가 수만 개라면 이 선행 비용이 상당하다.

LazyGraphRAG는 이 비용 구조를 뒤집는다. 사전 요약을 크게 줄이고, 대신 질의 시점에 더 많은 relevance test와 query refinement를 수행하는 방식이다. upfront indexing cost를 줄이고 질의 시점에 계산을 집중한다는 발상이다.

Microsoft의 자사 비교에 따르면 LazyGraphRAG의 인덱싱 비용이 vector RAG와 같은 수준이고, full GraphRAG의 0.1% 수준이라고 설명한다. 그러면서 일부 설정에서는 global/local 질의 품질을 유지하거나 능가하면서 비용을 크게 낮췄다고 주장한다.

### LazyGraphRAG Process Funnel

![image](/assets/img/posts/rag-09-graphrag-and-variants/img-02.png)

다이어그램의 깔때기(funnel) 구조가 LazyGraphRAG의 핵심을 잘 보여준다. 위로 갈수록 넓고, 아래로 갈수록 좁아진다. 처음에는 많은 후보를 대상으로 시작해서 단계를 거칠수록 점점 걸러내어 최종 답변으로 압축하는 흐름이다.

**Build Index**는 개념을 추출하고 그래프를 최적화하는 단계다. full GraphRAG와 달리 community summary를 미리 만들지 않는다. entity와 관계 수준의 가벼운 그래프 구조만 사전에 구축한다. 깔때기의 가장 넓은 입구에 해당한다.

**Refine Query**는 들어온 질문을 분석해서 세부 subquery로 쪼개고 정제하는 단계다. "우리 플랫폼에서 장애 위험이 높은 파이프라인은?"이라는 질문이 들어오면 "어떤 데이터셋이 가장 많은 downstream 의존성을 가지는가?", "단일 장애점이 존재하는 파이프라인은?" 같은 subquery로 분해된다. full GraphRAG에서 Indexing Time에 미리 만들어두던 community summary 대신, Query Time에 질문을 정밀하게 분해하는 방식으로 대체하는 것이다.

**Match Query**는 refined subquery에 맞는 text chunk를 찾아서 관련도를 평가하고 순위를 매기는 단계다. 모든 청크를 다 보는 게 아니라 관련도 점수를 기준으로 빠르게 필터링한다. 깔때기가 좁아지는 구간이다.

**Map Answers**는 순위가 높은 청크들에서 질문과 관련된 주장(claim)을 추출하고 그룹으로 묶는 단계다. 각 청크가 질문의 어떤 부분에 답하는지를 매핑한다. 흩어진 근거를 구조화하는 작업이다.

**Reduce Answers**는 Map 단계에서 모인 claim들을 LLM이 읽고 최종 답변으로 합성하는 단계다. 깔때기의 끝, 가장 좁은 지점이다. 여러 곳에서 수집된 근거가 하나의 일관된 답변으로 압축된다.

결국 LazyGraphRAG는 full GraphRAG에서 Indexing Time에 미리 만들어두던 community 요약 작업을 Query Time으로 미룬 구조다. 문서 청킹과 entity/relation 추출까지는 사전에 수행하지만, 그래프 전체를 커뮤니티로 묶고 각 커뮤니티마다 LLM 요약문을 생성하는 가장 비싼 단계는 하지 않는다. 대신 질문이 들어왔을 때 subquery로 분해하고, 관련도 높은 청크만 골라내고, 그 안에서 claim을 추출해 합성하는 방식으로 필요한 만큼만 즉석에서 처리한다.
비용의 관점에서 보면 full GraphRAG는 "미리 다 만들어두고 빠르게 꺼낸다"는 전략이고, LazyGraphRAG는 "아무것도 미리 만들지 않고 질문이 올 때 필요한 것만 처리한다"는 전략이다. 전자는 질의 응답이 빠르지만 사전 인덱싱 비용이 크고, 후자는 인덱싱 비용이 거의 없는 대신 질의마다 계산이 일어난다. 어느 쪽이 낫다는 게 아니라, 질의 빈도와 문서 규모, 허용 응답 시간에 따라 적합한 선택이 달라진다.
GraphRAG는 무조건 무거운 구조가 아니라 비용을 어디에 배분하느냐에 따라 다시 설계될 수 있다는 걸 LazyGraphRAG가 보여준다.
