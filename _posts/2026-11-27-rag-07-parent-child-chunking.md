---
title: "RAG 실습 (5) — Parent-Child 계층형 청킹(Hierarchical Chunking) 구현"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, chunking, parent-child, langchain, retrieval, ai]
description: "검색 정확도를 위한 작은 Child 청크와 LLM 문맥 보존을 위한 큰 Parent 청크를 분리하는 Parent-Child 청킹 구현을 정리한다."
---

![image](/assets/img/posts/rag-07-parent-child-chunking/img-01.png)

# Parent-Child 계층형 청킹 구현

RAG 검색 정확도와 답변 품질을 동시에 잡기 위한 Parent-Child 청킹 파이프라인을 직접 구현한 실습이다.

---

## 프로젝트 개요

RAG(검색 증강 생성)에서 문서를 어떻게 자르느냐(청킹)는 검색 품질을 좌우하는 핵심 요소다. 청크가 너무 크면 질문과 무관한 내용까지 섞여 검색 정확도가 떨어지고, 너무 작으면 정작 답변을 생성할 때 문맥이 부족해진다. 이 두 요구는 서로 충돌한다.

Parent-Child 전략은 이 충돌을 분리해서 해결한다. 검색은 작게 자른 자식 청크로 수행해 정확도를 확보하고, 실제 LLM 에 넘길 답변 재료는 그 자식이 속한 큰 부모 청크로 되돌려 문맥을 확보한다. 즉 "정확히 찾는 단위"와 "충분히 넘기는 단위"를 다르게 가져가는 것이다.

전체 흐름은 다음과 같다.

1. 원본 문서를 부모 크기(1000자)로 자른다.
2. 각 부모를 다시 자식 크기(300자)로 잘게 자른다.
3. 자식 청크에 부모를 가리키는 `parent_id` 를 심어 벡터 DB 에 저장하고, 부모 청크는 별도 딕셔너리(docstore)에 보관한다.
4. 질문이 들어오면 자식 청크로 유사도 검색을 수행한다. (Phase 1)
5. 검색된 자식의 `parent_id` 로 원래 부모를 되찾아 반환한다. (Phase 2)

---

## 기술 스택

문서 파싱은 PyMuPDF 를 사용한다. PDF 페이지에서 머리말·꼬리말 여백을 제외한 본문 영역만 추출해 노이즈를 줄인다.

청킹은 LangChain 의 `RecursiveCharacterTextSplitter` 를 사용한다. 문단, 줄바꿈, 마침표, 공백 순으로 자연스러운 경계를 찾아 자르므로 문장이 어색하게 끊기는 것을 줄인다. 부모용과 자식용 splitter 를 크기만 다르게 두 개 구성한다.

임베딩은 OpenAI 의 `text-embedding-3-small` 을 사용한다. 자식 청크를 벡터로 변환해 의미 기반 검색이 가능하도록 한다.

벡터 저장·검색은 Chroma 를 사용한다. 이때 거리 메트릭을 코사인(`hnsw:space: cosine`)으로 명시하는데, chromadb 1.x 는 기본값이 L2 라서 유사도 스코어가 0~1 범위를 벗어나기 때문이다. 코사인을 지정해야 relevance score 가 정상 범위로 반환된다.

부모 저장소는 별도의 파이썬 딕셔너리로 구현한다. `{parent_id: 부모 Document}` 구조로, 검색된 자식의 부모를 O(1) 로 되찾는다.

실행 환경은 uv 로 관리하며 Python 3.11 을 사용한다. (chromadb 가 의존하는 onnxruntime 이 3.11 이상 휠만 제공한다.)

---

## 1. 환경 설정

`.env` 에서 API 키를 불러오고, 파이프라인 설정값을 dataclass 한곳에 모은다.

```py
# 환경 설정

# ── 표준 라이브러리 (파이썬에 기본 내장) ──
import os        # 환경 변수(예: API 키)를 읽고 쓰는 도구
import uuid      # 겹치지 않는 고유 ID 를 만드는 도구 (부모 청크마다 이름표를 붙일 때 사용)
import json      # 딕셔너리를 보기 좋은 문자열로 출력할 때 사용
from pathlib import Path            # 파일 경로를 다루는 도구 (파일명만 뽑아낼 때 사용)
from dataclasses import dataclass, field  # 설정 상자(dataclass)를 만드는 도구
from typing import Optional        # "값이 있을 수도, 없을 수도 있다"는 타입 힌트
from dotenv import load_dotenv     # .env 파일을 읽어 환경 변수로 넣어주는 외부 라이브러리

# 프로젝트 루트의 .env 파일에서 OPENAI_API_KEY 를 로드한다.
# .env 예시:  OPENAI_API_KEY=sk-...
# .env 는 반드시 .gitignore 에 추가해 커밋되지 않도록 한다.
load_dotenv()

# 키가 제대로 로드됐는지 미리 확인한다.
# 여기서 걸러주지 않으면, 한참 뒤 임베딩 단계에서야 인증 에러가 나서 원인 찾기가 어렵다.
if not os.environ.get("OPENAI_API_KEY"):
    raise RuntimeError(".env 에서 OPENAI_API_KEY 를 찾을 수 없다. .env 파일을 확인한다.")

# @dataclass 를 붙이면, 아래에 나열한 값들을 담는 "설정 상자" 클래스가 만들어진다.
# 각 줄의 형식은  이름: 타입 = 기본값  이다.
@dataclass
class PipelineConfig:
  # 임베딩 모델: 문장을 숫자 벡터로 바꿔주는 OpenAI 모델 이름
  embedding_model: str = 'text-embedding-3-small'

  parent_chunk_size: int = 1000     # 부모 청크의 최대 글자 수 (크게)
  parent_chunk_overlap: int = 100   # 부모 청크끼리 겹치는 글자 수 (문맥이 끊기지 않도록)
  child_chunk_size: int = 300       # 자식 청크의 최대 글자 수 (작게)
  child_chunk_overlap: int = 50     # 자식 청크끼리 겹치는 글자 수

  # 검색 파라미터: 질문 하나에 자식 청크를 몇 개까지 찾아올지
  retrieval_k: int = 3

  # chroma 컬렉션 이름 (벡터 DB 안에서 이 데이터 묶음을 부르는 이름표)
  collection_name: str = 'rag_lecture_collection'

# 설정 상자를 실제로 하나 만들어 CONFIG 라는 이름으로 쓴다.
# 앞으로 설정값이 필요하면 CONFIG.child_chunk_size 처럼 꺼내 쓴다.
CONFIG = PipelineConfig()

print("설정 완료")
print(f"임베딩 모델 : {CONFIG.embedding_model}")
print(f"부모 청크 크기 : {CONFIG.parent_chunk_size}")
print(f"자식 청크 크기 : {CONFIG.child_chunk_size}")
```

---

## 2. 문서 준비

PDF 에서 본문을 추출하는 실전용 함수와, PDF 없이 바로 실습할 수 있는 샘플 문서 생성 함수를 함께 둔다. 두 경우 모두 LangChain 의 `Document`(본문 + 메타데이터) 형식으로 통일한다.

```py
# 텍스트 추출하기
import pymupdf  # PyMuPDF: PDF 를 읽는 라이브러리. (예전 이름은 import fitz 였다)
from langchain_core.documents import Document  # LangChain 의 "문서 한 조각" 형식

# ── 실전용 함수: 실제 PDF 파일에서 텍스트를 뽑아 Document 리스트로 만든다 ──
# 반환 타입 힌트 -> list[Document] 는 "Document 여러 개가 든 리스트를 돌려준다"는 뜻이다.
def parse_pdf_to_documents(
    pdf_path: str,                       # 읽을 PDF 파일 경로
    source_name: Optional[str] = None,   # 출처 이름 (없으면 파일명에서 자동으로 만듦)
    header_margin: float = 50.0,         # 페이지 위쪽에서 잘라낼 여백(머리말 제거용)
    footer_margin: float = 50.0          # 페이지 아래쪽에서 잘라낼 여백(꼬리말 제거용)
) -> list[Document]:

    # source_name 이 주어지면 그걸 쓰고, 없으면(None 이면) 파일명(확장자 제외)을 쓴다.
    source_label = source_name or Path(pdf_path).stem
    documents = []  # 결과를 담을 빈 리스트

    # with 로 파일을 열면, 블록이 끝날 때 파일이 자동으로 안전하게 닫힌다.
    with pymupdf.open(pdf_path) as pdf:
      total_pages = len(pdf)  # 전체 페이지 수
      print(f'로드 완료 : "{source_label}" 총 {total_pages}페이지')

      # enumerate(..., start=1) : 페이지를 1번부터 세면서 하나씩 순회한다.
      for page_num, page in enumerate(pdf, start=1):
        page_height = page.rect.height

        # 페이지에서 머리말/꼬리말 여백을 뺀 "본문 영역"만 사각형으로 지정한다.
        body_rect = pymupdf.Rect(
            page.rect.x0,
            page.rect.y0 + header_margin,
            page.rect.x1,
            page.rect.y1 - footer_margin
        )

        # 지정한 본문 영역에서만 텍스트를 뽑고, 앞뒤 공백을 제거한다(strip).
        text = page.get_text('text', clip=body_rect, sort=True).strip()

        # 텍스트가 비어 있으면(빈 페이지 등) 건너뛴다.
        if not text:
          continue

        # 첫 줄을 섹션 제목 후보로 삼는다. 너무 길면(80자 이상) 제목이 아니라고 보고 "N/A".
        first_line = text.split('\n')[0].strip()
        section_title = first_line if len(first_line) < 80 else "N/A"

        # 뽑아낸 텍스트와 부가정보를 묶어 Document 한 개를 만든다.
        doc =Document(
            page_content = text,   # 본문
            metadata= {            # 부가정보(나중에 출처 표시에 사용)
                "source": source_label,
                "page" : page_num,
                "total_pages" : total_pages,
                "section_title" : section_title,
                "char_count" : len(text),
            },
        )
        documents.append(doc)  # 리스트에 추가

    print(f'유효 페이지 {len(documents)}개 추출 완료')
    return documents

# ── 실습용 함수: PDF 없이 바로 쓸 수 있는 가짜(Mock) 문서 3개를 만든다 ──
def create_sample_documents() -> list[Document]:
  # 각 문서는 {"text": 본문, "metadata": 부가정보} 형태의 딕셔너리다.
  raw_texts = [
        {
            "text": (
                "1장. 인공지능과 기업 전략\n\n"
                "글로벌 AI 테크는 2026년 전략 계획에 따라 총 5천억 원의 투자를 유치하였습니다. "
                "이 자금은 세 가지 핵심 축—인프라, 인재, 연구—에 집중 투입될 예정입니다. "
                "특히 데이터센터 인프라 고도화는 모든 AI 서비스의 기반이 되는 만큼 최우선 과제로 선정되었습니다. "
                "경영진은 2026년 말까지 아시아 태평양 지역에서 시장 점유율 1위를 달성하겠다는 목표를 공식 발표했습니다."
            ),
            "metadata": {"source": "annual_report_2026", "page": 1, "section_title": "1장. 인공지능과 기업 전략"},
        },
        {
            "text": (
                "2장. 예산 배분 및 투자 계획\n\n"
                "투자금 5천억 원의 세부 배분은 다음과 같습니다. "
                "GPU 인프라 및 데이터센터 건립에 3천억 원(60%)이 투입됩니다. "
                "해당 데이터센터는 서울, 싱가포르, 프랑크푸르트 3개 거점에 분산 구축될 예정입니다. "
                "나머지 2천억 원(40%)은 생성형 AI 아키텍트 100명 영입에 사용됩니다. "
                "채용 목표 지역은 북미 40명, 유럽 30명, 아시아 30명이며, 평균 연봉 패키지는 5억 원 수준입니다."
            ),
            "metadata": {"source": "annual_report_2026", "page": 2, "section_title": "2장. 예산 배분 및 투자 계획"},
        },
        {
            "text": (
                "3장. 기술 로드맵\n\n"
                "기술 측면에서는 멀티모달 대형 언어 모델(LLM) 개발이 핵심입니다. "
                "1분기에는 사내 기반 모델(Base Model) 사전학습을 완료하고, "
                "2분기에는 도메인 특화 파인튜닝 및 RLHF 적용을 진행합니다. "
                "3분기에는 RAG 파이프라인과 연동한 엔터프라이즈 제품을 출시하며, "
                "4분기에는 에이전트 프레임워크를 통합한 차세대 플랫폼 베타를 공개할 예정입니다."
            ),
            "metadata": {"source": "annual_report_2026", "page": 3, "section_title": "3장. 기술 로드맵"},
        },
    ]
  # 위 딕셔너리 리스트를 실제 Document 객체 리스트로 변환한다.
  # 이 한 줄은 "raw_texts 안의 d 하나하나에 대해 Document 를 만들어 리스트로 모아라"는 뜻이다.
  docs = [Document(page_content=d["text"], metadata=d["metadata"]) for d in raw_texts]
  print(f"📝 샘플 문서 {len(docs)}개 생성 완료 (Mock 데이터)")
  return docs

# 실제로 샘플 문서를 만들어 raw_docs 에 담는다. 이후 셀에서 이 변수를 재료로 쓴다.
raw_docs = create_sample_documents()

print('\n[파싱 결과 미리보기]')
for doc in raw_docs:
  print(f"페이지 {doc.metadata['page']} | 섹션 : {doc.metadata['section_title']} | {len(doc.page_content)}자")
```

---

## 3. 핵심 로직 — 계층형 인덱스 클래스

파이프라인의 심장이다. 초기화(splitter·벡터 DB 준비), 인덱스 구축(부모/자식 분할 및 저장), 검색(자식 검색 후 부모 역추적)의 세 가지 기능을 하나의 클래스로 묶는다.

```py
from langchain_text_splitters import RecursiveCharacterTextSplitter  # 텍스트를 규칙에 따라 잘라주는 도구
from langchain_chroma import Chroma          # Chroma: 벡터를 저장하고 검색하는 벡터 DB
from langchain_openai import OpenAIEmbeddings # 문장을 숫자 벡터로 바꿔주는 OpenAI 임베딩

class ParentDocumentIndex:
  # __init__ 은 ParentDocumentIndex(...) 로 객체를 만들 때 딱 한 번 자동 실행된다.
  # config 로 앞서 만든 CONFIG(설정 상자)를 받아 초기 세팅을 한다.
  def __init__(self, config: PipelineConfig):
        self.config = config  # 설정을 객체 안에 저장해 두고 계속 참조한다.

        # 임베딩 모델 준비. 실제 문장→벡터 변환은 나중에 벡터 DB 가 이 도구를 써서 한다.
        self.embeddings = OpenAIEmbeddings(model=config.embedding_model)

        # 부모용 splitter: 큰 크기(1000자)로 자른다.
        self.parent_splitter = RecursiveCharacterTextSplitter(
            chunk_size=config.parent_chunk_size,
            chunk_overlap=config.parent_chunk_overlap,
            # separators: 이 순서대로 잘라볼 지점을 시도한다.
            # 문단(\n\n) → 줄바꿈(\n) → 마침표(.) → 공백( ) 순으로 자연스러운 경계를 찾는다.
            separators=["\n\n", "\n", ".", " "],
        )

        # 자식용 splitter: 작은 크기(300자)로 자른다.
        self.child_splitter = RecursiveCharacterTextSplitter(
            chunk_size=config.child_chunk_size,
            chunk_overlap=config.child_chunk_overlap,
            separators=["\n\n", "\n", ".", " "],
        )

        # chromadb 1.x 는 기본 거리 메트릭이 L2 라서 relevance score 가 0~1 범위를
        # 벗어난다. cosine 을 명시해야 similarity_search_with_relevance_scores 가
        # 정상적으로 0~1 스코어를 반환하고 UserWarning 이 사라진다.
        # 또한 chromadb 1.5.x 부터 collection_name 은 3~512자, [a-zA-Z0-9._-] 만 허용되며
        # 영숫자로 시작/종료해야 한다.
        self.vectorstore = Chroma(
            collection_name=config.collection_name,
            embedding_function=self.embeddings,
            collection_metadata={"hnsw:space": "cosine"},  # 거리 계산 방식을 코사인으로 지정
        )

        # docstore: 부모 청크를 저장하는 파이썬 딕셔너리. {부모ID: 부모Document} 형태다.
        # 벡터 DB 에는 자식만 넣고, 부모는 여기 따로 보관했다가 나중에 ID 로 되찾는다.
        self.docstore: dict[str, Document] = {}
        self._index_stats: dict = {}  # 통계(부모/자식 개수 등)를 담아둘 곳

  # ── 인덱스 구축: 문서를 잘라 저장하는 단계 ──
  def build_index(self, raw_docs: list[Document]) -> None:  # -> None: 돌려주는 값 없이 저장만 한다
    print("=" * 60)
    print("🏗️  계층형 인덱스 구축 시작")
    print("=" * 60)

    child_batch: list[Document] = []  # 벡터 DB 에 한 번에 넣을 자식들을 모아둘 리스트
    total_parents = 0                 # 부모 개수 세기
    total_children = 0                # 자식 개수 세기

    # 원본 문서를 하나씩 순회한다. doc_idx 는 0,1,2... 순번.
    for doc_idx, raw_doc in enumerate(raw_docs):
      # (1) 원본을 부모 크기로 자른다. split_documents 는 리스트를 받으므로 [raw_doc] 로 감싼다.
      parent_chunks = self.parent_splitter.split_documents([raw_doc])

      for parent_chunk in parent_chunks:
        # (2) 부모마다 겹치지 않는 고유 ID 를 만들어 docstore 에 저장한다.
        parent_id = str(uuid.uuid4())
        self.docstore[parent_id] = parent_chunk
        total_parents += 1

        # (3) 이 부모를 다시 자식 크기로 잘게 자른다.
        child_chunks = self.child_splitter.split_documents([parent_chunk])

        for child_chunk in child_chunks:
          # (4) 각 자식에게 "내 부모가 누구인지"를 metadata 에 적어둔다.
          #     나중에 자식이 검색되면 이 parent_id 로 부모를 되찾는다.
          child_chunk.metadata["parent_id"] = parent_id
          child_chunk.metadata["doc_index"] = doc_idx
          child_batch.append(child_chunk)
          total_children += 1

        print(f"  문서 {doc_idx + 1} | 부모 ID: {parent_id[:8]}... "
              f"| 자식 청크 {len(child_chunks)}개 생성")

    # (5) 모아둔 자식 전체를 벡터 DB 에 한 번에 넣는다.
    #     이때 각 자식이 임베딩(벡터)으로 변환되어 저장된다.
    print(f"\n📤 벡터 DB 적재 중... (자식 청크 {total_children}개)")
    self.vectorstore.add_documents(child_batch)

    # 통계 정리
    self._index_stats = {
            "원본 문서 수": len(raw_docs),
            "부모 청크 수": total_parents,
            "자식 청크 수": total_children,
            "평균 자식/부모 비율": round(total_children / total_parents, 1),
        }

    print("\n✅ 인덱스 구축 완료!")
    print(json.dumps(self._index_stats, ensure_ascii=False, indent=2))
    print("=" * 60)

  # ── 검색: 질문으로 부모 청크를 찾아오는 단계 ──
  def retrieve(self, query: str, k: Optional[int] = None) -> list[Document]:
    # k 를 따로 안 주면 설정값(retrieval_k=3)을 쓴다.
    retrieval_k = k or self.config.retrieval_k

    print(f"\n{'=' * 60}")
    print(f"🔍 검색 질의: \"{query}\"")
    print(f"{'=' * 60}")

    # [Phase 1] 질문과 가장 비슷한 "자식" 청크를 k개 찾는다.
    # 결과는 (자식Document, 유사도점수) 쌍의 리스트다. 점수는 cosine 이라 0~1, 높을수록 비슷함.
    child_hits = self.vectorstore.similarity_search_with_relevance_scores(
            query, k=retrieval_k
        )
    print(f"\n[Phase 1] 자식 청크 검색 결과 ({len(child_hits)}개)")

    for rank, (child_doc, score) in enumerate(child_hits, start=1):
        print(
            f"  #{rank} 유사도: {score:.4f} | "
            f"부모 ID: {child_doc.metadata.get('parent_id', 'N/A')[:8]}... | "
            f"내용: {child_doc.page_content[:60]}..."
        )

    # [Phase 2] 찾은 자식들의 "부모"를 docstore 에서 되찾는다.
    retrieved_parents: list[Document] = []
    seen_parent_ids: set[str] = set()  # 같은 부모를 중복으로 넣지 않기 위한 기록용 집합

    for child_doc, _ in child_hits:  # _ 는 점수를 쓰지 않고 버린다는 관습적 표시
      parent_id = child_doc.metadata.get("parent_id")
      # 부모 ID 가 있고, 아직 안 넣은 부모라면 추가한다.
      if parent_id and parent_id not in seen_parent_ids:
        parent_doc = self.docstore.get(parent_id)
        if parent_doc:
          retrieved_parents.append(parent_doc)
          seen_parent_ids.add(parent_id)

    print(f"\n[Phase 2] 부모 청크 역추적 결과 ({len(retrieved_parents)}개)")
    for i, parent_doc in enumerate(retrieved_parents, start=1):
      section = parent_doc.metadata.get("section_title", "N/A")
      page = parent_doc.metadata.get("page", "N/A")
      print(f"\n  ── 컨텍스트 {i} ──────────────────────────")
      print(f"  출처: {parent_doc.metadata.get('source', 'N/A')} | 페이지: {page} | 섹션: {section}")
      print(f"  길이: {len(parent_doc.page_content)}자")
      print(f"  내용 미리보기:\n    {parent_doc.page_content[:200]}...")

    # 최종적으로 "부모 청크들"을 돌려준다. 실전에서는 이걸 LLM 에게 답변 재료로 넘긴다.
    return retrieved_parents

  # 저장해 둔 통계를 꺼내 보는 간단한 기능
  def get_stats(self) -> dict:
    return self._index_stats
```

---

## 4. 실행 및 검증

설정 → 구축 → 검색 순으로 실행하고, 서로 다른 세 질문으로 알맞은 부모 청크가 반환되는지 확인한다.

```py
# 인덱스 구축 -> 검색 -> 결과 검증

# (1) 인덱서 초기화: 이 순간 __init__ 이 실행되어 splitter 와 벡터 DB 가 준비된다.
indexer = ParentDocumentIndex(config=CONFIG)

# (2) 인덱스 구축: 샘플 문서를 부모/자식으로 잘라 저장한다.
indexer.build_index(raw_docs)

# (3) 검색 실행: 서로 다른 세 질문으로 잘 찾아오는지 확인한다.
test_queries = [
    "예산은 어디에 얼마나 사용되나요?",
    "데이터센터는 어느 지역에 건립되나요?",
    "기술 로드맵의 3분기 목표는 무엇인가요?",
]

# 질문을 하나씩 꺼내 검색하고, 몇 개의 부모 청크가 반환됐는지 출력한다.
for query in test_queries:
    result_docs = indexer.retrieve(query)
    print(f"\n→ 반환된 부모 청크 수: {len(result_docs)}개\n")
```

---

## 정리

이 실습으로 검색 단위(작은 자식)와 답변 단위(큰 부모)를 분리하는 Parent-Child 청킹을 구현했다. 자식과 부모의 연결은 `parent_id` 메타데이터 하나로 유지된다. 다음 단계로 반환된 부모 청크를 LLM 에 컨텍스트로 넘기면 RAG 답변 생성까지 완성된다.
