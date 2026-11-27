---
title: "RAG 실습 (6) — Hybrid RAG 검색 파이프라인 (Dense · Sparse · RRF)"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, hybrid-search, dense, sparse, rrf, ai]
description: "Dense 벡터 검색과 Sparse 키워드 검색 결과를 Reciprocal Rank Fusion(RRF)으로 융합하는 Hybrid RAG 파이프라인을 정리한다."
---

한국어 문서를 대상으로 임베딩 기반 Dense 검색과 BM25 기반 Sparse 검색을 함께 구성하고, RRF로 두 결과를 융합한 검색 파이프라인이다. 기존 실습 코드를 최신 API 기준으로 이관하는 과정에서 검색 품질을 무너뜨리는 결함 4건을 발견하고 수정했다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.07 |
| 형태 | 개인 학습 프로젝트 |
| 코드 | (GitHub 링크) |
| 키워드 | RAG, Hybrid Search, BM25, RRF, ChromaDB, 한국어 형태소 분석 |

---

## 요약

- 기존 실습 코드가 표면적으로는 정상 동작했으나, 실제로는 `BM25`가 한국어를 전혀 매칭하지 못하고 있었고 유사도 점수가 음수로 산출되고 있었다. 원인을 파악하여 4건 모두 수정했다.
- Chroma의 기본 거리 함수가 `l2`라는 점을 확인하고 `cosine`으로 명시해 유사도 점수를 정상 범위(0~1)로 복원했다.
- 한국어 교착어 특성으로 인한 BM25 토큰 불일치를 Kiwi 형태소 분석기 주입으로 해결했다.
- 청크 ID를 `uuid4()`에서 내용 기반 SHA-256 해시로 전환해, 영속 저장소와 메모리 상태의 불일치를 제거하고 upsert 멱등성을 확보했다.
- Dense · Sparse · Hybrid(RRF) · Parent Document 복원까지 전체 검색 경로를 완성했다.

---

## 기술 스택

| 레이어 | 선택 | 선택 이유 |
| --- | --- | --- |
| Dense 검색 | ChromaDB + `text-embedding-3-small` | 로컬 영속화가 간단하고 메타데이터 필터를 지원한다 |
| Sparse 검색 | `rank_bm25` + `BM25Retriever` | BM25 내부 동작을 직접 확인할 수 있다 |
| 한국어 처리 | `kiwipiepy` | C++ 구현으로 JVM 의존성이 없다. konlpy 계열과 달리 JDK 설치가 불필요하다 |
| 융합 | `EnsembleRetriever` (RRF) | 점수 스케일 정규화 없이 순위만으로 융합한다 |
| 청크 분할 | `RecursiveCharacterTextSplitter` | parent–child 2단 구성 |
| 환경 | uv + Python 3.12 | 재현 가능한 잠금 파일 관리 |

---

## 아키텍처

![image](/assets/img/posts/rag-08-hybrid-rag-dense-sparse-rrf/img-01.png)

설계의 핵심은 두 가지다. 하나는 검색 경로를 의미 기반과 단어 기반으로 분리했다가 RRF로 다시 합치는 구조이고, 다른 하나는 검색 단위(자식 청크, 300자)와 전달 단위(부모 청크, 1000자)를 분리한 Parent Document 패턴이다.

---

## 문제 해결 기록

이 프로젝트의 실질적 성과는 파이프라인 구현 자체보다, 조용히 잘못 동작하던 코드의 원인을 규명한 과정에 있다. 네 건 모두 예외를 던지지 않고 그럴듯한 결과를 출력하고 있었다.

### 1. BM25가 한국어를 매칭하지 못함

| 구분 | 내용 |
| --- | --- |
| 증상 | BM25 검색 결과가 질의와 무관하게 나옴. 예외는 발생하지 않음 |
| 원인 | `BM25Retriever`의 기본 토크나이저가 `str.split()`이다. 한국어는 교착어라 조사가 어절에 결합한다 |
| 해결 | Kiwi 형태소 분석기를 `preprocess_func`로 주입 |

```txt
문서: "해당 데이터센터는 서울, 싱가포르에"
질의: "데이터센터"

[str.split()]
  문서 토큰: ['해당', '데이터센터는', '서울,', '싱가포르에']
  질의 토큰: ['데이터센터']
  교집합: set()          → BM25 점수 0

[Kiwi 형태소]
  문서 토큰: ['해당', '데이터', '센터', '는', '서울', ...]
  질의 토큰: ['데이터', '센터']
  교집합: {'데이터', '센터'}   → 매칭 성공
```

BM25는 정확한 토큰 일치로 점수를 산출하는 알고리즘이므로, 토큰화가 틀리면 알고리즘 자체가 무력화된다. Sparse 검색 실습에서 Sparse가 작동하지 않고 있었던 셈이다.

```py
bm25_retriever = BM25Retriever.from_documents(
    child_chunks,
    preprocess_func=kiwi_tokenize,       # 기본값 str.split() 대체
    bm25_params={'k1': 1.2, 'b': 0.75},
    k=RETRIEVAL_K,
)
```

### 2. 유사도 점수가 음수로 산출됨

| 구분 | 내용 |
| --- | --- |
| 증상 | `유사도 -0.1223`, `-0.2993` 등 음수 출력. `UserWarning: Relevance scores must be between 0 and 1` 발생 |
| 원인 | Chroma의 기본 거리 함수는 `l2`(제곱 유클리드)다. LangChain은 l2일 때 `1 - distance / √2` 공식을 적용하는데, 정규화된 OpenAI 임베딩의 제곱 L2 거리가 √2를 초과하면 결과가 음수가 된다 |
| 해결 | 컬렉션 생성 시 `hnsw:space='cosine'` 명시 |

```py
vectorstore = Chroma(
    client=chroma_client,
    collection_name=COLLECTION_NAME,
    embedding_function=embeddings,
    collection_metadata={'hnsw:space': 'cosine'},   # 기본값 l2 대체
)
```

순위 자체는 정상이었기 때문에 넘어가기 쉬운 결함이다. 그러나 점수를 임계값으로 필터링하는 로직이나 Reranking을 추가하는 순간 전체 결과가 폐기된다. Chroma는 거리 함수를 컬렉션 생성 후 변경할 수 없으므로, 컬렉션 이름을 새로 부여해 재생성해야 했다.

### 3. 실행할 때마다 ID가 달라져 저장소와 불일치

| 구분 | 내용 |
| --- | --- |
| 증상 | Dense와 BM25 결과 비교 시 공통 문서가 항상 0개로 집계됨 |
| 원인 | `parent_id = str(uuid.uuid4())`가 매 실행마다 새 값을 생성한다. Chroma는 디스크에 영속되므로 "이미 적재됨"으로 판단해 재적재를 건너뛰고, 결과적으로 디스크의 과거 ID와 메모리의 신규 ID가 어긋난다 |
| 해결 | 내용 기반 SHA-256 해시로 결정적 ID 생성 |

```py
def stable_id(text: str) -> str:
    """내용이 같으면 항상 같은 ID를 반환한다."""
    return hashlib.sha256(text.encode('utf-8')).hexdigest()[:16]
```

문서가 3개이고 `k=3`이므로 겹침은 3개가 정상이다. 0개라는 결과는 발견이 아니라 결함의 징후였다. 원본 코드는 이 수치를 근거로 "Hybrid Search의 가치"라는 결론을 출력하고 있었으나, 이는 데이터가 아니라 버그에서 도출된 결론이다.

`ids`를 명시적으로 지정해 upsert 멱등성도 함께 확보했다.

```py
vectorstore.add_documents(
    batch,
    ids=[c.metadata['child_id'] for c in batch],   # 동일 내용 → 덮어쓰기
)
```

### 4. LangChain 1.0 네임스페이스 이관

| 구분 | 내용 |
| --- | --- |
| 증상 | `No module named 'langchain.retrievers'` |
| 원인 | LangChain 1.0에서 `langchain` 패키지가 표준 인터페이스와 에이전트 중심으로 축소되고, 기존 `langchain.retrievers` 모듈은 `langchain-classic`으로 이관됐다 |
| 해결 | `from langchain_classic.retrievers import EnsembleRetriever` |

Colab 환경에서는 캐시된 구버전이 설치돼 있어 재현되지 않았고, uv로 로컬 환경을 구성하면서 최신 버전이 설치되자 드러났다. 환경을 고정하지 않으면 이런 차이가 조용히 누적된다는 점을 확인했다.

---

## RRF — 왜 점수가 아니라 순위인가

```txt
RRF_score(d) = Σ  weight_i / (c + rank_i(d))       c = 60
              각 검색기
```

Dense 유사도는 0~1 범위인 반면 BM25 점수는 상한이 없다. 스케일이 다르므로 단순 합산이 불가능하고, 정규화를 시도해도 질의마다 점수 분포가 달라 불안정하다. 순위는 항상 1, 2, 3이므로 스케일 문제가 구조적으로 발생하지 않는다.

```py
hybrid_retriever = EnsembleRetriever(
    retrievers=[dense_retriever, bm25_retriever],
    weights=[0.5, 0.5],
)
```

가중치는 도메인 특성에 따라 조정한다. 고유명사·코드·식별자 비중이 높은 문서는 BM25 쪽을, 자연어 대화나 요약 중심 문서는 Dense 쪽을 높인다.

---

## 검증 결과

질의 유형별로 두 검색기의 강점이 분리되는 것을 확인했다.

| 질의 | 유형 | 우세한 검색기 | 근거 |
| --- | --- | --- | --- |
| `예산은 어디에 사용되나요?` | 의미 질의 | Dense | 질의 어휘가 문서에 직접 등장하지 않음 |
| `프랑크푸르트` | 고유명사 | BM25 | 임베딩이 희귀 고유명사를 뭉갬 |
| `RLHF 파인튜닝` | 전문 용어 | BM25 | 약어의 정확한 토큰 일치 |
| `회사가 앞으로 뭘 하려고 하나요?` | 추상 질의 | Dense | BM25가 매칭할 토큰이 없음 |

두 방식이 서로 다른 실패 지점을 가지며, 그 실패가 상호 배타적이라는 것이 Hybrid 구성의 근거다.

| 검색기 | 원리 | 강점 | 약점 |
| --- | --- | --- | --- |
| Dense | 임베딩 코사인 유사도 | 의미·동의어·의역 | 고유명사·희귀어·오타 |
| Sparse (BM25) | 토큰 정확 일치 + IDF | 고유명사·코드·전문 용어 | 동의어 인식 불가 |
| Hybrid (RRF) | 순위 융합 | 양쪽 실패 지점 보완 | 지연 시간 증가, 가중치 튜닝 필요 |

---

## 회고

이번 작업에서 가장 크게 남은 것은 예외를 던지지 않는 결함이 가장 위험하다는 점이다. 네 건 모두 코드는 정상 종료했고 그럴듯한 출력을 냈다. BM25는 결과를 반환했고, 유사도 점수도 숫자로 찍혔으며, 비교 통계도 집계됐다. 출력의 존재와 출력의 타당성은 다른 문제다.

특히 3번 결함은 잘못된 결론까지 생성하고 있었다. "공통 결과 0개"라는 버그의 산물이 "Hybrid Search가 필요하다"는 그럴듯한 서사로 포장돼 있었다. 데이터 파이프라인에서 결정적 ID를 쓰는 관행이 왜 필요한지를 체감한 사례다.

한국어 RAG에서 토크나이저는 선택 사항이 아니라 전제 조건이다. 영어 기준으로 작성된 예제를 한국어에 적용할 때 이 지점이 가장 먼저 무너지는데, 이것을 알아차리기 어렵다.

---

## 다음 단계

- Reranking: Hybrid로 20건을 회수한 뒤 Cross-Encoder로 5건으로 압축하는 Two-Stage Retrieval 구성
- 정량 평가: 평가셋을 구축해 Hit Rate · MRR · NDCG로 Dense · BM25 · Hybrid를 수치 비교
- 가중치 튜닝: 평가셋 기반 그리드 서치로 `weights` 최적화
- BM25 영속화: 현재 pickle 기반이나, 실무 관점에서는 OpenSearch 등 검색 엔진으로 이관하는 편이 적절하다

---

## 실행 환경

```bash
uv init rag-clip46 && cd rag-clip46
uv python pin 3.12

uv add langchain langchain-classic langchain-community langchain-openai \
       langchain-chroma langchain-text-splitters \
       chromadb rank_bm25 kiwipiepy openai tiktoken python-dotenv

uv add --dev ipykernel jupyterlab
```

`.env`에 `OPENAI_API_KEY`를 정의하고 `load_dotenv()`로 로드한다. `.env`와 Chroma 영속 디렉터리는 `.gitignore`에 포함한다.
