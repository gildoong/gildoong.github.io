---
title: "LangChain 핵심 컴포넌트 (2) — Memory, Document Loaders, TextSplitters, VectorStores"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, langchain, vector-store, text-splitter, memory, ai]
description: "RAG 파이프라인의 핵심 구성 요소인 Memory, Document Loaders, TextSplitters, Embeddings, VectorStores를 정리한다."
---

RAG 파이프라인을 구성하는 나머지 컴포넌트를 최신 문법(LangChain 0.3.x + LCEL)으로 실습한다.

- **Memory** : 대화 맥락을 기억해 다음 응답에 반영
- **Document Loader** : PDF·웹 등 외부 문서를 불러옴
- **Text Splitter** : 긴 문서를 검색 가능한 청크로 분할
- **VectorStore + Embeddings** : 청크를 벡터로 변환해 저장하고 유사도 검색

이 네 가지가 이어지면 곧 **RAG(문서 로드 → 분할 → 임베딩/저장 → 검색)**의 뼈대가 된다.
앞 실습(Prompt·LLM·Chain·Agent)에서 만든 `prompt | llm | parser` 골격 앞에
`retriever`를 끼우면 완전한 RAG가 완성된다.

## 0. 설치

## 1. API 키 설정

키를 코드에 직접 적으면 노트북 공유 시 그대로 노출된다. `getpass`로 실행 시점에 입력받는다.
지금은 환경변수를 사용하고 있다.

```py
# import os
# import getpass

# if not os.environ.get("OPENAI_API_KEY"):
#     os.environ["OPENAI_API_KEY"] = getpass.getpass("OpenAI API Key: ")

from dotenv import load_dotenv
load_dotenv()
```

## 2. Memory — 대화 맥락 기억

구버전 `ConversationBufferMemory` + `ConversationChain` 조합은 deprecated 되었다. 최신 방식은 LCEL 체인을 `RunnableWithMessageHistory` 로 감싸 세션별로 대화 기록을 관리하는 것이다.

세 요소가 맞물려 동작한다. `InMemoryChatMessageHistory` 는 대화 메시지를 담는 상자, `get_session_history` 는 세션 ID로 알맞은 상자를 찾아 주는 함수, `RunnableWithMessageHistory` 는 체인을 감싸 실행 전후로 상자를 읽고 쓰며 기억을 입히는 래퍼다.

```py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.chat_history import InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

prompt = ChatPromptTemplate.from_messages([
    ("system", "너는 친절한 한국어 대화 상대다."),
    # variable_name은 값이 아니라 '자리 이름표'다. history라는 변수를 따로 정의할 필요가 없다.
    # 실행 시점에 래퍼가 이 자리를 과거 대화로 자동으로 채운다.
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}"),  # {input}도 정의된 변수가 아니라 빈 자리. invoke의 "input" 키로 채워진다.
])

chain = prompt | llm  # 이 체인 자체는 기억이 없다. 매 호출이 독립적이다.

# 세션 id별로 대화 상자를 보관하는 창고. {세션ID: 대화상자} 형태.
store = {}

def get_session_history(session_id: str) -> InMemoryChatMessageHistory:
    # 이 함수는 '저장'이 아니라, 세션 ID에 맞는 대화 상자를 찾아 돌려주는 배달부다.
    if session_id not in store:  # 처음 보는 세션이면
        # InMemoryChatMessageHistory()는 메시지를 담는 '빈 상자'.
        # 메모리(RAM)에만 저장돼 커널을 끄면 사라진다. 여기선 빈 상자를 만들기만 한다.
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]  # 이미 있으면 그동안 쌓인 대화가 든 같은 상자를 그대로 반환

conversation = RunnableWithMessageHistory(  # 체인에 기억을 입히는 래퍼
    chain,                          # 원래 체인은 과거를 기억하지 못해 래퍼로 감싸주는 것
    get_session_history,            # 과거 데이터를 '어디서 가져올지' (출처)
    input_messages_key="input",     # 이번 사용자 입력이 담긴 키 이름
    history_messages_key="history", # 가져온 과거 데이터를 '어디에 넣을지' (프롬프트의 history 자리)
)
# 세 곳의 "history" 이름이 일치해야 연결된다:
#   프롬프트의 MessagesPlaceholder(variable_name="history")  → 넣을 자리
#   래퍼의 history_messages_key="history"                    → 그 자리에 넣으라는 지정
#   get_session_history가 돌려준 상자                         → 넣을 과거 데이터
```

### 2-1. 실행 시 동작 순서

`conversation.invoke()` 를 호출하면 래퍼가 내부에서 다음 순서로 동작한다.

```py
conversation.invoke(
    {"input": "뭐라고 인사했지?"},
    config={"configurable": {"session_id": "demo-1"}}  # 어느 대화인지 지목하는 단서
)
```

1. `config` 에서 `session_id` "demo-1"을 읽는다.
2. `get_session_history("demo-1")` 로 그 세션의 상자를 가져온다. (과거 데이터의 위치를 찾는 단계)
3. 상자 속 과거 메시지를 프롬프트의 `history` 자리에 채운다.
4. 이번 입력을 `{input}` 자리에 채운다.
5. 완성된 프롬프트로 모델을 호출한다.
6. 나온 답변과 이번 질문을 다시 그 상자에 추가한다. (다음 호출을 위한 누적)

```py
config = {"configurable": {"session_id": "demo-1"}} # 세션 ID를 정해둔다.
# configurable, session_id는 고정이다.
user_input1 = "안녕하세요, 오늘 기분이 어때?"
response1 = conversation.invoke({"input": user_input1}, config=config) # invoke 인자가 config라는 키워드 인자를 받는다고 이미 정의되어 있음
# 래퍼가 config["configurable"]["session_id"]에서 "demo-1"을 읽고
# → get_session_history("demo-1")로 그 세션의 대화 상자를 찾아
# → 과거 대화를 프롬프트에 채운 뒤 모델 호출
print("첫 번째 응답")
print("사람 :", user_input1)
print("AI   :", response1.content)
print()

user_input2 = "제가 뭐라고 인사했는지 기억해?"
response2 = conversation.invoke({"input": user_input2}, config=config) # 같은 세션!
print("두 번째 응답")
print("사람 :", user_input2)
print("AI   :", response2.content)
```

```py
# 저장된 대화 기록 확인 — 세션에 메시지가 누적돼 있다
for msg in store["demo-1"].messages:
    print(f"[{msg.type}] {msg.content}")
```

## 3. Document Loader — 외부 문서 불러오기

`PyMuPDFLoader`의 위치가 `langchain.document_loaders` → `langchain_community.document_loaders`로 이동했다.
`.load()`는 페이지별로 `Document` 객체 리스트를 반환하며, 각 객체는 `page_content`(본문)와 `metadata`(출처·페이지 번호 등)를 가진다.

```py
!curl -sL -o example.pdf "https://example-files.online-convert.com/document/pdf/example.pdf"
```

```py
from langchain_community.document_loaders import PyMuPDFLoader

loader = PyMuPDFLoader("example.pdf")
docs = loader.load()

print(f"불러온 문서(페이지) 개수: {len(docs)}")
print(f"첫 번째 문서의 내용 일부:\n{docs[0].page_content[:200]}...")
print(f"\n메타데이터: {docs[0].metadata}")
```

## 4. Text Splitter — 문서를 청크로 분할

`RecursiveCharacterTextSplitter`는 이제 `langchain_text_splitters`(독립 패키지)에서 가져온다.
`langchain.text_splitter` 경로도 당분간 동작하지만 독립 패키지 경로가 권장된다.

- `chunk_size` : 청크 하나의 최대 글자 수
- `chunk_overlap` : 청크 간 겹치는 글자 수 (문맥이 경계에서 끊기는 것을 방지)

긴 문서를 그대로 임베딩하면 검색 정밀도가 떨어지므로, 의미 단위로 잘게 쪼갠다.

### RecursiveCharacterTextSplitter 의 동작 원리

스플리터 이름에 붙은 "Recursive"는 문서를 무작정 500자에서 잘라내지 않는다는 의미다. 큰 단위부터 순서대로 분할을 시도한다. 먼저 문단(`\n\n`) 단위로 나누고, 그래도 청크가 너무 크면 줄바꿈(`\n`), 그다음 문장, 단어 순으로 점점 잘게 쪼갠다. 이렇게 하면 가능한 한 의미 단위(문단·문장)를 지키면서 자를 수 있어, 문서 분할에서 가장 무난한 기본값으로 널리 쓰인다.

### 청크 크기와 오버랩은 직접 정하는 값이다

`chunk_size` 와 `chunk_overlap` 은 정답이 정해진 값이 아니라 직접 조정하는 튜닝 값이다. 다만 임의로 넣는 것이 아니라 명확한 트레이드오프가 있다.

`chunk_size` 는 다음과 같이 갈린다.

값이 너무 크면(예: 2000) 청크 하나에 여러 주제가 섞여, 검색 시 질문과 무관한 내용까지 함께 딸려온다. LLM에 전달하는 토큰도 늘어 비용이 커진다.

값이 너무 작으면(예: 100) 문맥이 조각나, 답변에 필요한 정보가 여러 청크로 흩어진다. 청크 하나만으로는 답을 구성하기 어렵다.

`chunk_overlap` 은 청크 경계에서 문맥이 끊기는 것을 막는 장치다. 예를 들어 "결론적으로 A는 B다"라는 문장이 청크 경계에 걸리면, 오버랩이 없을 경우 "결론적으로 A는"과 "B다"가 서로 다른 청크로 갈라진다. 겹침을 두면 앞 청크의 끝부분이 다음 청크의 앞부분에도 복제되어 이러한 단절을 완화한다.

### 대략적인 기준

절대적인 기준은 아니지만, 실무에서 흔히 쓰는 출발점은 다음과 같다.

| 문서 성격 | chunk_size | chunk_overlap | 이유 |
| --- | --- | --- | --- |
| 일반 문서·기사 | 500 ~ 1000 | 50 ~ 100 | 무난한 기본값 |
| 조밀한 기술 문서·논문 | 300 ~ 500 | 50 ~ 100 | 정밀 검색이 중요 |
| 긴 서사·소설 | 1000 ~ 2000 | 100 ~ 200 | 넓은 맥락이 필요 |

관용적으로 오버랩은 `chunk_size` 의 10 ~ 20 % 정도를 준다. `chunk_size` 가 500이면 오버랩 50 ~ 100이 여기서 나온 값이며, 이번 실습의 500 / 50 조합은 일반 문서용 표준 출발점에 해당한다.

실제로는 이 값을 한 번에 확정하지 말고, 검색 결과가 지나치게 잘게 끊긴다면 `chunk_size` 를 키우고, 관련 없는 내용이 딸려온다면 줄이는 방식으로 조정하는 것이 정석이다. 즉 문서 종류와 검색 품질을 확인하며 맞춰가는 값이지, 처음부터 정답이 있는 값은 아니다.

```py
from langchain_text_splitters import RecursiveCharacterTextSplitter

# chunk_size: 청크 하나의 최대 글자 수 (여기선 500자)
# chunk_overlap: 인접한 청크끼리 겹치는 글자 수 (여기선 50자)
#   → 문장이 청크 경계에서 잘려 문맥이 끊기는 것을 막는 안전장치
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)

# split_documents: Document 리스트를 받아 설정대로 잘게 나눈다
# (반환값도 Document 리스트이며, 각 조각은 원본의 metadata를 그대로 물려받는다)
split_docs = text_splitter.split_documents(docs)

print(f"분할된 텍스트 조각 개수: {len(split_docs)}")
print(f"\n첫 번째 청크:\n{split_docs[0].page_content[:150]}...")
```

## 5. VectorStore + Embeddings — 벡터화·저장·검색

`OpenAIEmbeddings`는 `langchain.embeddings` → `langchain_openai`로,
`FAISS`는 `langchain.vectorstores` → `langchain_community.vectorstores`로 이동했다.

동작 흐름:

1. `OpenAIEmbeddings`가 각 청크를 고차원 벡터로 변환
2. `FAISS`가 그 벡터들을 인덱싱해 저장
3. `similarity_search`가 질의를 같은 방식으로 벡터화한 뒤 가장 가까운 청크를 찾음

`text-embedding-3-small`은 구형 `text-embedding-ada-002`보다 저렴하고 성능이 좋아 현재 기본값으로 권장된다.

```py
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import FAISS

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")

vector_store = FAISS.from_documents(split_docs, embeddings)

query = "What is John Doe used for?"
results = vector_store.similarity_search(query, k=1)
# 유사한 청크 값을 1개만 가져온다.
# similarity_search는 벡터화된 문서에서 쿼리와 가장 가까운 벡터를 찾아 반환한다.

print("질의에 대한 검색 결과 조각:\n", results[0].page_content[:250])
```

### 5-1. Retriever로 감싸 RAG의 입구 만들기

VectorStore를 `.as_retriever()`로 감싸면 LCEL 체인에 바로 연결 가능한 컴포넌트가 된다.
이것이 RAG 파이프라인의 첫 부품이다.

```py
retriever = vector_store.as_retriever(search_kwargs={"k": 2})
# search_kwargs={"k": 2} → 유사도 상위 2개 청크를 가져오라는 설정

retrieved = retriever.invoke("Where is John Doe used?")
for i, doc in enumerate(retrieved, 1): # enumerate(..., 1) → 인덱스를 1부터 매기며 반복 (검색 결과 1, 2 ...)
# 청크를 가져오는 순서는 벡터화된 문서에서 쿼리와 가장 가까운 순서다. (유사도 상위 2개)
    print(f"--- 검색 결과 {i} ---")
    print(doc.page_content[:150], "...\n")
```

### 5-2. 전체 RAG 파이프라인 완성

앞 실습의 `prompt | llm | parser` 앞에 `retriever`를 끼워 완전한 RAG를 만든다.
검색된 문서를 `context`로 주입하고, 그것만 근거로 답하게 한다.

```py
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# 검색된 문맥(context)과 질문(question)을 끼워 넣을 프롬프트 틀.
# "문맥에 없으면 모른다고 답하라" → 모델이 아는 척 지어내는 것(환각)을 막는 장치.
rag_prompt = ChatPromptTemplate.from_template(
    """다음 문맥만 근거로 질문에 답하라. 문맥에 없으면 모른다고 답하라.

문맥:
{context}

질문: {question}"""
)

# retriever가 돌려준 청크 리스트(Document 여러 개)를 하나의 문자열로 합친다.
# 각 청크의 본문(page_content)만 뽑아 빈 줄로 이어붙인다 → 프롬프트의 {context}에 들어갈 형태.
def format_docs(docs):
    return "\n\n".join(d.page_content for d in docs)

# ── RAG 파이프라인 조립 ────────────────────────────
rag_chain = (
    # 1단계: 두 자리(context, question)를 동시에 채운다.
    {
        # 질문 → retriever로 관련 청크 검색 → format_docs로 문자열 변환 → context 자리에
        "context": retriever | format_docs,
        # 질문을 가공 없이 그대로 question 자리로 넘긴다 (RunnablePassthrough = "통과").
        "question": RunnablePassthrough()
    }
    | rag_prompt        # 2단계: 위에서 채운 context/question을 프롬프트 틀에 끼운다
    | llm               # 3단계: 완성된 프롬프트로 모델 호출
    | StrOutputParser() # 4단계: 모델 응답(AIMessage)에서 텍스트만 추출
)
# ──────────────────────────────────────────────────

# invoke에 넣은 질문 하나가 위 파이프라인 전체를 타고 흐른다.
answer = rag_chain.invoke("What is 'John Doe' used for?")
# context와 question을 해당 질문으로 동시에 채워서 모델 호출
print(answer)
```

## 정리 — 이 실습에서 얻어갈 인사이트

**1. 이 네 컴포넌트가 곧 RAG의 뼈대다.**
Document Loader(로드) → Text Splitter(분할) → Embeddings+VectorStore(저장) → Retriever(검색).
여기에 앞 실습의 `prompt | llm | parser`를 이으면 `retriever | prompt | llm | parser`,
즉 완전한 RAG 체인이 된다. 마지막 셀에서 이 전체 흐름을 직접 확인했다.

**2. 버전별 import 경로가 크게 재편되었다.**

| 구버전 | 최신 버전 |
| --- | --- |
| `from langchain.memory import ConversationBufferMemory` | `RunnableWithMessageHistory` (langchain_core) |
| `ConversationChain` + `.predict()` | \`prompt |
| `from langchain.document_loaders import PyMuPDFLoader` | `from langchain_community.document_loaders import PyMuPDFLoader` |
| `from langchain.text_splitter import ...` | `from langchain_text_splitters import ...` |
| `from langchain.embeddings import OpenAIEmbeddings` | `from langchain_openai import OpenAIEmbeddings` |
| `from langchain.vectorstores import FAISS` | `from langchain_community.vectorstores import FAISS` |

경로 규칙: **모델 제공자별(OpenAI 등) →** **`langchain_openai`**, **서드파티 통합(FAISS·PDF 로더 등) →** **`langchain_community`**, **핵심 추상(프롬프트·파서·메모리 인터페이스) →** **`langchain_core`**.

**3. Memory의 패러다임이 바뀌었다.**
구버전은 메모리를 전용 클래스로 다뤘지만, 최신 방식은 LCEL 체인을 `RunnableWithMessageHistory`로 감싸
`session_id` 단위로 기록을 관리한다. 멀티 유저·멀티 세션 서비스로 확장하기에 이 구조가 자연스럽다.

**4. 청크 전략이 검색 품질을 좌우한다.**`chunk_size`가 너무 크면 검색 정밀도가 떨어지고, 너무 작으면 문맥이 끊긴다.
`chunk_overlap`은 경계에서 의미가 잘리는 것을 막는 안전장치다. 문서 종류에 따라 튜닝 대상이다.

**5. 임베딩 모델 선택도 비용·성능 트레이드오프다.**`text-embedding-3-small`은 구형 `ada-002` 대비 저렴하면서 성능이 좋아 기본 권장값이다.
정밀도가 더 필요하면 `text-embedding-3-large`를 고려한다.

**6. VectorStore는** **`.as_retriever()`****로 감싸는 순간 LCEL 부품이 된다.**
검색기를 체인의 앞단 부품으로 만들면, 이후 배울 대화형 RAG·멀티 검색·재순위(rerank) 확장이
모두 이 파이프에 부품을 더하는 방식으로 이어진다.
