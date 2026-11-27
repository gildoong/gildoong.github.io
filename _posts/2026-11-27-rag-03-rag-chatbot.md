---
title: "RAG 실습 (1) — LangChain으로 기본 RAG 챗봇 만들기"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, langchain, chatbot, faiss, openai, ai]
description: "문서 로딩부터 청킹, 임베딩, 벡터 저장소(FAISS) 검색, LLM 답변 생성까지 기본 RAG 챗봇 구현 과정을 정리한다."
---

## 크롤링 하기 전 페이지에 규칙이 있는지 확인하기

![image](/assets/img/posts/rag-03-rag-chatbot/img-01.png)

document.querySelector("#Ak_contents > div.vote_list > ul > li:nth-child(2) > div > div.ttl")

document.querySelector("#Ak_contents > div.vote_list > ul > li:nth-child(4) > div > div.ttl")

> 질문의 경우 child 뒤 숫자가 2씩 증가하고 있음

document.querySelector("#Ak_contents > div.vote_list > ul > li:nth-child(2) > div > div.ans")

document.querySelector("#Ak_contents > div.vote_list > ul > li:nth-child(4) > div > div.ans")

> 대답의 경우 child 뒤 숫자가 2씩 증가하며, 맨 뒷자리 구분자가 다름 “ans”

[https://www.easylaw.go.kr/CSP/OnhunqueansLstRetrieve.laf?curPage=2&sch=&astSeq=&onhunqnaAstSeq=&onhunqueAstSeq=&pageType=20](https://www.easylaw.go.kr/CSP/OnhunqueansLstRetrieve.laf?curPage=2&sch=&astSeq=&onhunqnaAstSeq=&onhunqueAstSeq=&pageType=20)

[https://www.easylaw.go.kr/CSP/OnhunqueansLstRetrieve.laf?curPage=1&sch=&astSeq=&onhunqnaAstSeq=&onhunqueAstSeq=&pageType=20](https://www.easylaw.go.kr/CSP/OnhunqueansLstRetrieve.laf?curPage=1&sch=&astSeq=&onhunqnaAstSeq=&onhunqueAstSeq=&pageType=20)

> 맨 아래 페이지 번호들은 해당 url에 page=1 값의 변화로 이루어지고 있다.

# 법률 벡터 DB 챗봇 (Streamlit + Pinecone + OpenAI)

crawler.py로 Pinecone에 저장해 둔 생활법령 백문백답 데이터를 검색해, 사용자의 법률 질문에 관련 문서를 근거로 답하는 RAG 챗봇을 구현했다. 데이터 적재(crawler)에 이어, 이 파일은 그 데이터를 실제로 활용하는 질의응답 단계를 담당한다.

## RAG 동작 흐름

이 챗봇은 RAG(Retrieval-Augmented Generation)의 전형적인 세 단계로 동작한다.

먼저 사용자 질문을 임베딩(벡터)으로 바꾸고, 그 벡터로 Pinecone에서 가장 비슷한 문서 몇 개를 찾은 뒤(검색, Retrieval), 찾은 문서를 참고 자료로 프롬프트에 붙여 LLM이 답을 생성한다(생성, Generation).

| 단계 | 담당 함수 | 하는 일 |
| --- | --- | --- |
| 검색 준비 | `get_embedding` | 질문을 벡터로 변환 |
| 검색 | `query_pinecone` | 벡터로 유사 문서 top_k개 찾기 |
| 문맥 구성 | `build_context` | 찾은 문서를 참고 자료로 정리 |
| 생성 | `generate_response` | 참고 자료 + 질문 → LLM 답변 |

## crawler와의 관계

crawler.py가 `index.upsert(...)`로 문서 벡터를 Pinecone에 저장했다면, 이 챗봇은 `index.query(...)`로 그 벡터를 검색해 꺼내 쓴다. 같은 저장소에 대해 하나는 넣는 기능, 하나는 찾는 기능이며, 이 둘이 짝을 이뤄야 RAG가 완성된다.

| 코드 | 기능 | 파일 |
| --- | --- | --- |
| `index.upsert(...)` | 저장(넣기) | crawler.py |
| `index.query(...)` | 검색(찾기) | chatbot.py |

## 원본 코드에서 최신화한 점

원본은 crawler.py와 동일한 낡은 문법 문제를 갖고 있어 수정이 필요했다. 특히 임베딩 모델 불일치는 검색 자체를 망가뜨리는 치명적 문제였다.

| 항목 | 수정 |
| --- | --- |
| OpenAI 문법 | 1.x로 교체 (`openai.Embedding.create` → `client.embeddings.create`, `openai.ChatCompletion.create` → `client.chat.completions.create`) |
| 임베딩 모델 불일치 | ★ crawler와 동일하게 `text-embedding-3-small`로 통일 (원본은 저장=3-small, 검색=ada-002로 불일치) |
| API 키 | 코드에서 분리해 `.env` 환경변수로 관리 |
| Pinecone 인자 | 불필요한 `environment` 제거 |

가장 중요한 것은 임베딩 모델 통일이다. 저장할 때와 검색할 때 임베딩 모델이 다르면, 문서 벡터와 질문 벡터가 서로 다른 벡터 공간에 놓여 유사도 비교가 무의미해진다. 아무리 관련 있는 문서라도 엉뚱한 결과가 나온다.

## 사전 준비와 실행

```bash
uv add streamlit pinecone openai python-dotenv
```

```txt
# .env  (.gitignore에 반드시 추가)
OPENAI_API_KEY=sk-...
PINECONE_API_KEY=pcsk_...
```

일반 `python` 실행이 아니라 streamlit 명령으로 실행해야 브라우저에 화면이 뜬다.

```bash
uv run streamlit run chatbot.py
```

## 0. 준비와 설정

```py
import os
import streamlit as st
from dotenv import load_dotenv
from openai import OpenAI
from pinecone import Pinecone

load_dotenv()
openai_client = OpenAI()                              # OPENAI_API_KEY 자동 인식
pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])

INDEX_NAME = "law-crawlings-test"       # crawler에서 만든 인덱스와 같은 이름
NAMESPACE = "ns1"                       # crawler에서 저장한 네임스페이스와 같아야 한다
EMBED_MODEL = "text-embedding-3-small"  # ★ crawler와 반드시 동일한 모델
CHAT_MODEL = "gpt-4o-mini"              # 답변 생성에 쓸 채팅 모델

index = pc.Index(INDEX_NAME)  # 인덱스에 연결
```

인덱스 이름·네임스페이스·임베딩 모델 세 가지가 crawler와 일치해야 저장한 데이터를 제대로 검색할 수 있다.

## 2. 임베딩 생성 — 질문을 벡터로

`return`은 화면 출력이 아니라, 만든 벡터를 함수 밖으로 내보내 다음 단계가 받아 쓰게 하는 것이다. 질문을 하나만 넣으므로 벡터도 하나뿐이고, 리스트에 담겨 오기에 `[0]`으로 꺼낸다.

```py
def get_embedding(text: str) -> list[float]:
    response = openai_client.embeddings.create(model=EMBED_MODEL, input=text)
    return response.data[0].embedding
    # 질문이 하나라 [0]으로 첫 번째 벡터만 꺼낸다.
    # text에는 추후 user_query(사용자 질문)가 들어온다: embedding = get_embedding(user_query)
```

`text`에는 나중에 사용자 질문이 들어온다. `user_query → text → input`으로 이름만 바뀌며 전달되는 같은 값이다.

## 3. 검색 — Pinecone에서 유사한 문서 찾기

`index.query(...)`는 "이 벡터와 비슷한 문서를 찾아줘"라고 Pinecone에 검색을 요청하는 기능이다. crawler의 `upsert`(저장)와 짝이 되는 `query`(검색)다.

```py
def query_pinecone(embedding: list[float], top_k: int = 3) -> dict:
    response = index.query(   # 이 response는 get_embedding의 response와 별개다
        namespace=NAMESPACE,      # 어느 칸막이에서 찾을지 (crawler가 저장한 "ns1")
        vector=embedding,         # 무엇과 비슷한 걸 찾을지 (질문 벡터)
        top_k=top_k,              # 몇 개를 가져올지 (상위 3개)
        include_metadata=True,    # 원본 정보(title/text/link)도 함께 받기
    )
    return response.to_dict()  # 다루기 쉽게 딕셔너리로 변환
```

`include_metadata=True`가 없으면 검색은 되지만 결과가 숫자 벡터뿐이라 무슨 글인지 알 수 없다. crawler가 저장할 때 메타데이터를 함께 넣어둔 이유가 여기서 드러난다.

각 함수의 `response`는 이름만 같을 뿐 서로 다른 값이다. 함수 안에서 만든 변수는 그 함수 안에서만 살다 사라지므로(지역 변수), `get_embedding`의 `response`(OpenAI 응답)와 이 `response`(Pinecone 응답)는 섞이지 않는다.

## 4. 문맥 만들기 — 검색 결과를 참고 자료로

검색된 문서들을 LLM에게 줄 하나의 참고 자료 문자열로 합친다.

```py
def build_context(matches: list[dict]) -> str:
    context_parts = []
    for match in matches:  # matches는 검색 결과 목록 (뒤에서 전달됨)
        metadata = match.get("metadata", {})       # 문서의 원본 정보
        title = metadata.get("title", "제목 없음")  # .get(키, 기본값) = 없으면 기본값
        text = metadata.get("text", "")
        link = metadata.get("link", "")
        context_parts.append(f"제목: {title}\n내용: {text}\n링크: {link}")
    return "\n\n".join(context_parts)  # 문서 사이를 빈 줄로 구분해 하나로 합침
```

`"\n\n".join(...)`은 리스트의 각 문서 사이에 빈 줄(`\n\n`)을 넣으며 하나로 합친다. 문서끼리 붙어 있으면 어디서 한 문서가 끝나고 다음이 시작되는지 구분이 안 되므로, 빈 줄로 경계를 만들어 LLM이 읽기 쉽게 한다.

## 5. 답변 생성 — 참고 자료 + 질문 → LLM

검색으로 찾은 참고 자료를 함께 넣어, LLM이 그것을 근거로 답하게 한다.

```py
def generate_response(user_query: str, context_prompt: str) -> str:
    prompt = (
        f"아래 정보를 참고하여 사용자 질문에 대해 상세히 답변해주세요.\n\n"
        f"{context_prompt}\n\n"
        f"사용자 질문: {user_query}\n\n답변:"
    )
    messages = [
        {"role": "system", "content": "당신은 법률 전문 챗봇입니다. 법률 관련 문의에 대해 정확하고 전문적인 답변을 제공합니다."},
        {"role": "user", "content": prompt},
    ]
    completion = openai_client.chat.completions.create(
        model=CHAT_MODEL,
        messages=messages,
        temperature=0.2,   # 낮을수록 일관되고 사실 위주. 법률 답변이라 낮게 둔다
        max_tokens=500,
    )
    return completion.choices[0].message.content
```

`messages`의 `system`은 챗봇의 역할을 설정하고, `user`는 실제 질문(참고 자료가 붙은 프롬프트)이다. `temperature=0.2`처럼 낮게 두어, 창의적 각색보다 사실 위주의 일관된 답을 유도한다. 법률 답변에서는 일관성이 중요하기 때문이다.

## 6. Streamlit 화면과 전체 실행 흐름

Streamlit은 파일을 위에서 아래로 실행하며 화면을 그린다. `st.xxx` 함수들이 각각 제목·입력창·버튼 같은 UI가 된다.

```py
st.title("법률 벡터 DB 챗봇")
st.write("Pinecone 벡터 DB와 OpenAI를 활용한 법률 전문 챗봇입니다.")

user_query = st.text_input("질문을 입력하세요:")

if st.button("질문하기") and user_query:   # 버튼이 눌렸고 질문이 비어 있지 않을 때만
    with st.spinner("답변 생성 중..."):
        embedding = get_embedding(user_query)                 # (1) 질문을 벡터로
        pinecone_response = query_pinecone(embedding, top_k=3) # (2) 관련 문서 검색
        matches = pinecone_response.get("matches", [])

        if matches:                                            # (3) 참고 자료 정리
            context_prompt = build_context(matches)
        else:
            context_prompt = "검색 결과가 없습니다."

        answer = generate_response(user_query, context_prompt) # (4) LLM 답변 생성

    st.markdown("### 챗봇 응답:")
    st.write(answer)

    # 어떤 문서를 근거로 답했는지 함께 표시 → 답변 신뢰도가 올라간다
    if matches:
        with st.expander("참고한 문서 보기"):
            for m in matches:
                md = m.get("metadata", {})
                st.markdown(f"- [{md.get('title', '제목 없음')}]({md.get('link', '')})")
```

전체 흐름은 4개 함수가 순서대로 이어지는 구조다. 질문을 벡터로(`get_embedding`) → 유사 문서 검색(`query_pinecone`) → 참고 자료 구성(`build_context`) → 답변 생성(`generate_response`). 앞 노트북에서 배운 `retriever → prompt → llm → parser` 체인이, 여기서는 함수 형태로 구현된 셈이다.

마지막에 "참고한 문서 보기"로 답변의 근거가 된 원문 링크를 함께 노출했다. RAG 챗봇에서 출처 표시는 답변의 신뢰도를 높이고, 사용자가 원문을 직접 확인할 수 있게 하는 중요한 요소다.

## 프로젝트 마무리

이로써 데이터 적재(crawler.py)부터 질의응답(chatbot.py)까지 RAG 파이프라인 전체가 완성되었다. 공공 법령 데이터를 크롤링해 벡터화·저장하고, 사용자 질문에 관련 문서를 근거로 답하는 법률 챗봇을 end-to-end로 구현한 프로젝트다.

![image](/assets/img/posts/rag-03-rag-chatbot/img-02.png)

![image](/assets/img/posts/rag-03-rag-chatbot/img-03.png)

![image](/assets/img/posts/rag-03-rag-chatbot/img-04.png)

> 정확한 응답을 얻을 수 있었다. 아마 내가 한 질문이 특정 케이스와 거의 일치하기 때문인 것 같은데 조금은 애매한 질문을 던지면 어떻게 될까?

## 뜬금없는 질문하기

“” 교통사고 났는데 합의금은 얼마가 적당한가요? “”

### **챗봇 응답:**

교통사고로 인한 합의금은 여러 가지 요소에 따라 달라지기 때문에 일률적으로 얼마가 적당하다고 말하기는 어렵습니다. 합의금 산정 시 고려해야 할 주요 요소는 다음과 같습니다:

1. **상해 정도**: 피해자가 입은 상해의 종류와 정도에 따라 합의금이 달라집니다. 예를 들어, 경미한 상해와 중상해는 합의금에서 큰 차이를 보입니다.
2. **치료비**: 치료에 소요된 비용, 병원비, 약제비 등을 포함하여 합의금에 반영됩니다. 치료가 길어질수록 비용이 증가하므로 합의금도 높아질 수 있습니다.
3. **휴업 손실**: 사고로 인해 피해자가 일할 수 없었던 기간에 대한 손실도 고려됩니다. 피해자의 직업과 소득 수준에 따라 다르게 산정될 수 있습니다.
4. **후유증**: 사고로 인해 발생할 수 있는 후유증이나 장기적인 건강 문제도 합의금에 영향을 미칩니다.
5. **정신적 고통**: 사고로 인한 정신적 고통이나 스트레스도 합의금에 포함될 수 있습니다.
6. **과실 비율**: 사고의 과실 비율에 따라 합의금이 조정될 수 있습니다. 만약 피해자에게도 일부 과실이 있다면, 합의금이 줄어들 수 있습니다.
7. **보험사와의 협상**: 보험사와의 협상 과정에서 제시되는 금액도 중요한 요소입니다. 보험사는 일반적으로 피해자의 손해를 최소화하려고 하므로, 합의금이 낮게 제안될 수 있습니다.

합의금의 적정 금액을 산정하기 위해서는 위의 요소들을 종합적으로 고려해야 하며, 필요하다면 법률 전문가의 도움을 받는 것이 좋습니다. 변호사와 상담하여 구체적인 사례에 맞는 합의금 산정 기준을 확인하고, 적절한 금액을 요구하는 것이 중요합니다.

> 거짓말을 하지 않고, 적당히 잘 말해주는 듯 하다

그렇다면 여러 주제를 섞어놓으면 어떻게 될까?

” "펀드 손해도 봤고 대출도 못 갚고 있는데 둘 다 어떻게 해결하죠?” “”

### **1. 펀드 손해에 대한 해결 방안**

펀드 투자에서 손해를 본 경우, 다음과 같은 조치를 고려할 수 있습니다:

- **투자자 보호 제도 활용**: 금융감독원이나 한국예탁결제원 등 관련 기관에 문의하여 투자자 보호 제도를 활용할 수 있습니다. 만약 펀드 운용사가 불법적인 행위를 하였거나, 투자자에게 충분한 정보를 제공하지 않았다면 손해배상을 청구할 수 있습니다.
- **소송 제기**: 손해가 발생한 원인이 펀드 운용사의 과실이나 불법행위에 기인한 경우, 민사소송을 통해 손해배상을 청구할 수 있습니다. 이 경우, 손해의 발생 원인과 손해액을 입증해야 합니다.
- **전문가 상담**: 금융 관련 법률 전문가와 상담하여 구체적인 상황에 맞는 조언을 받는 것이 좋습니다.

### **2. 대출 문제 해결 방안**

대출 상환에 어려움을 겪고 있다면 다음과 같은 방법을 고려할 수 있습니다:

- **대출 재조정**: 대출을 제공한 금융기관에 문의하여 상환 조건을 재조정할 수 있는지 확인해 보세요. 상환 기간 연장이나 이자율 인하 등의 방법이 있을 수 있습니다.
- **신용 상담**: 신용 상담 기관에 상담을 요청하여 재정 상황을 분석하고, 적절한 해결 방안을 모색할 수 있습니다. 이들은 채무 조정이나 개인회생 등의 방법을 안내해 줄 수 있습니다.
- **법적 절차**: 만약 채무가 과중하여 상환이 불가능한 경우, 개인회생이나 파산 신청을 고려할 수 있습니다. 이 경우 법률 전문가의 도움을 받는 것이 중요합니다.

![image](/assets/img/posts/rag-03-rag-chatbot/img-05.png)

> 그럴듯한 답변을 내놓았지만, 참고한 문서를 확인하니 엉뚱한 문서들만 확인했다. 펀드나 대출의 키워드를 잡지 못하고 “손해 배상” 이라는 키워드로 답변을 내놓았고. 답변 내용도 이전과 달리 전문적이지 못한 것을 보아 LLM이 본인의 지식을 바탕으로 작성한 듯 보인다.(참고 문서에서 가져온 것이 아니다..)

> 해결하기 위해서는 다음과 같은 방법이 있겠다.
1. 프롬프트 고도화
2. 유사도 검색 점수가 일정 점수보다 낮다면 버리기
3. 두 주제가 섞여 있으므로 질문을 쪼개서 검색하는 멀티 쿼리 방식

메모해두고, 나중 프로젝트에 써먹어보자!
