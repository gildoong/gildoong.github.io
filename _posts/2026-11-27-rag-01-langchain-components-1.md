---
title: "LangChain 핵심 컴포넌트 (1) — Prompts, LLMs, Chains, Agents"
categories: [AI/LLM, 개념 정리]
subcategory: RAG
subcategory_tag: rag
tags: [rag, langchain, llm, prompt, agent, ai]
description: "LangChain의 기본 구성 요소인 PromptTemplate, LLM/ChatModel, LCEL Chain, 그리고 Agent의 역할과 동작 방식을 정리한다."
---

LangChain의 4대 기본 컴포넌트를 최신 문법(LangChain 0.3.x + LCEL)으로 실습한다.

| 컴포넌트 | 역할 |
| --- | --- |
| Prompt | 입력을 모델에 보낼 질의문으로 가공한다 |
| LLM (Chat Model) | 질의문을 모델에 보내고 응답을 받는다 |
| Chain | 컴포넌트를 \` |
| Agent | 도구를 스스로 골라 호출하며 추론하는 실행 주체다 |

구버전과 달라진 핵심은 두 가지다.

첫째, 모델·프롬프트·파서 클래스가 `langchain_openai`, `langchain_core` 등 별도 패키지로 분리되었다.

둘째, `LLMChain`·`.run()`·`.predict()`가 모두 deprecated 되고, `prompt | llm | parser` 형태의 LCEL과 `.invoke()`로 대체되었다.

## 0. 설치

```py
from dotenv import load_dotenv
load_dotenv()
```

## 1. API 키 설정

API 키를 코드에 직접 문자열로 적으면 노트북을 공유하는 순간 그대로 노출된다. 실행 시점에 `getpass`로 입력받거나, Colab이라면 좌측 열쇠 아이콘(Secrets)에 저장해 불러오는 방식을 쓴다. 이 노트북에서는 `.env` 파일을 환경변수로 불러오는 방식으로 관리한다.

## 2. Prompt — 입력을 질의문으로 가공

`PromptTemplate`의 위치가 `langchain.prompts` 에서 `langchain_core.prompts` 로 바뀌었다. `{topic}` 과 같은 변수 자리를 실제 값으로 채워 완성된 질의문을 만든다.

```py
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template("{topic}에 대해 간단히 설명해줘.")

# 변수를 채워 최종 문자열 확인
print(prompt.format(topic="LangChain"))
```

## 3. LLM (Chat Model) — 모델 호출

`ChatOpenAI` 는 `langchain.chat_models` 에서 `langchain_openai` 로 이동했다. `.predict()` 는 deprecated 되었으므로 `.invoke()` 를 사용한다.

응답은 문자열이 아니라 `AIMessage` 객체로 반환되며, 실제 텍스트는 `.content` 에 담겨 있다.

```py
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="gpt-4o-mini",   # 구버전의 model_name 대신 model 사용 권장
    temperature=0.7,       # 응답의 창의성 (0.0 ~ 1.0)
    max_tokens=512,
)

response = llm.invoke("LangChain이 무엇인가요?")
print(response.content)
```

## 4. Chain — LCEL 파이프라인

이 노트북의 핵심 변화 지점이다. `LLMChain(llm=llm, prompt=prompt)` 과 `chain.run(...)` 조합은 deprecated 되었다. 대신 `prompt | llm | StrOutputParser()` 로 컴포넌트를 연결하고 `.invoke({...})` 로 실행한다.

`StrOutputParser` 는 모델의 `AIMessage` 응답에서 문자열만 뽑아낸다. `|` 는 앞 단계의 출력을 다음 단계의 입력으로 넘기므로, `prompt → llm → parser` 흐름이 코드에 그대로 드러난다.

```py
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = PromptTemplate.from_template("{question}에 대해 설명해줘.")

chain = prompt | llm | StrOutputParser()

response = chain.invoke({"question": "LangChain이 무엇인가요?"})
print(response)
```

### 4-1. 두 방식은 무엇이 다른가

바로 위의 LLM 직접 호출과 Chain 호출은 결과가 거의 같다. 그래서 "Chain이 무엇을 더 해준 것인가"라는 의문이 자연스럽게 생긴다. 결론부터 말하면, Chain은 답변을 정리해 준 것이 아니다. 답변 내용 자체는 사실상 같고, 차이는 결과물이 아니라 구조에 있다.

두 방식이 실제로 하는 일은 다음과 같다.

LLM 직접 호출은 `"LangChain이 무엇인가요?"` 라는 완성된 문장을 그대로 모델에 전달한다. 질문이 코드에 통째로 박혀 있다.

Chain 호출은 질문을 두 조각으로 나눈다. 고정된 틀(`"{question}에 대해 설명해줘."`)과 그때그때 바뀌는 값(`question`)이다. 실행 시점에 `{question}` 자리에 값이 채워져 최종 질의문이 완성된 뒤 모델로 전달된다.

즉 Chain은 모델을 두 번 부르지도, 답을 후처리하지도 않는다. 모델 호출은 동일하게 한 번이다. 따라서 답이 비슷하게 나오는 것이 정상이다. 말투가 미세하게 다른 것은 `"에 대해 설명해줘"` 라는 틀이 붙어 프롬프트가 조금 달라졌기 때문이지, 별도의 정리 단계가 추가된 것이 아니다.

이렇게 나누는 이유는 재사용 때문이다. 직접 호출 방식은 질문이 바뀔 때마다 문자열을 새로 작성해야 한다. Chain은 틀을 한 번 만들어 두면 값만 바꿔 끼우면 된다.

```py
chain.invoke({"question": "벡터 데이터베이스"})
chain.invoke({"question": "트랜스포머 구조"})
chain.invoke({"question": "RAG"})
```

진짜 차이는 지금이 아니라 확장 단계에서 드러난다. `prompt | llm | parser` 의 `|` 구조는 부품을 끼워 넣을 자리를 미리 만들어 둔 것이다. 예를 들어 RAG로 확장하면 앞단에 검색기가 붙는다.

```py
chain = retriever | prompt | llm | parser
```

이 경우 검색기가 관련 문서를 먼저 찾아 `prompt` 의 빈 자리에 채워 넣고, 모델은 그 문서를 근거로 답한다. 문자열을 그대로 전달하는 직접 호출 방식으로는 구현하기 어려운 구조다.

정리하면, 이 단계의 목적은 결과를 다르게 만드는 것이 아니라 앞으로 부품을 끼워 확장할 골격을 세우는 것이다. Chain 호출은 답을 정리한 것이 아니라, 이후 retriever·memory·여러 도구를 붙일 수 있는 빈 골격을 미리 만들어 둔 것으로 이해하면 정확하다.

### 4-2. 스트리밍 — LCEL이 주는 이점

LCEL로 만든 체인은 `.stream()`, `.batch()`, `.ainvoke()`(비동기)를 별도 구현 없이 바로 지원한다. 아래 코드는 응답을 토큰 단위로 흘려받아 즉시 출력하는 예시로, ChatGPT에서 글자가 타이핑되듯 이어져 나오는 효과를 만든다.

`.invoke()` 와 `.stream()` 의 차이

`.invoke()` 는 모델이 답변을 모두 생성할 때까지 기다린 뒤 전체 문자열을 한 번에 반환한다. 답변이 길수록 화면에 아무것도 표시되지 않다가 마지막에 한꺼번에 출력된다.

```py
response = chain.invoke({"question": "..."})   # 완성될 때까지 기다렸다가 통째로 반환
```

`.stream()` 은 답변이 생성되는 대로 작은 조각(chunk)으로 흘려보낸다. 조각이 하나씩 도착하므로 `for` 반복문으로 받는다.

```py
for chunk in chain.stream({"question": "..."}):   # 조각 단위로 반환
    ...
```

코드 각 부분의 의미

`chain.stream({...})` 은 결과를 한 번에 반환하지 않고 조각을 순차적으로 내보내는 흐름(제너레이터)을 만든다. `for` 문으로 반복할 수 있는 대상이다.

`for chunk in ...` 은 조각이 도착할 때마다 하나씩 꺼내 `chunk` 변수에 담는다. `"벡터"`, `" 데이터"`, `"베이스는"` 과 같이 문자열 조각이 차례로 들어온다.

`print(chunk, end="", flush=True)` 의 두 인자가 스트리밍 출력의 핵심이다.

| 인자 | 역할 |
| --- | --- |
| `end=""` | `print` 가 기본으로 붙이는 줄바꿈을 제거한다. 없으면 조각마다 줄이 바뀌어 세로로 쌓이므로, 이를 없애야 조각이 한 줄로 이어져 하나의 문장처럼 보인다. |
| `flush=True` | 파이썬이 출력을 잠시 모아 두는 버퍼링을 끄고 즉시 화면에 출력한다. 없으면 조각이 뭉쳐 한꺼번에 나와 실시간 효과가 사라진다. |

정리하면 이 코드는 체인을 스트리밍 모드로 실행해(`chain.stream`), 도착하는 답변 조각을 하나씩 받아(`for chunk in`), 줄바꿈 없이(`end=""`) 즉시 화면에 이어 출력한다(`flush=True`).

최종 결과는 같고, 체감이 다르다

`.invoke()` 와 `.stream()` 은 최종 결과물인 전체 답변이 동일하다. 차이는 사용자가 답변을 기다리는 체감에 있다. 답변이 길수록 `.invoke()` 는 한동안 멈춰 있다가 출력되는 반면, `.stream()` 은 응답이 즉시 시작되어 더 빠르게 느껴진다. 챗봇 UI를 구현할 때 이 차이가 사용자 경험을 크게 좌우한다.

```py
for chunk in chain.stream({"question": "벡터 데이터베이스"}):
    print(chunk, end="", flush=True)
```

## 5. Agent — 도구를 스스로 골라 호출

구버전 `initialize_agent` 와 `agent.run()` 도 deprecated 되었다. 최신 방식은 `langgraph` 의 `create_react_agent` 를 사용하는 것이며, 도구는 `@tool` 데코레이터로 정의한다.

에이전트는 사용자의 질문을 받아 어떤 도구를 어떤 입력으로 호출할지 스스로 추론(ReAct: Reasoning + Acting)하고, 도구의 반환값(Observation)을 근거로 최종 답을 만든다.

### 5-1. 코드 실행 흐름 따라가기

아래 에이전트 코드가 실행되면 내부에서 다음 순서로 동작한다.

준비 단계 (실행 전)

1. 도구 등록 — `@tool` 이 `fake_api` 함수를 감싸, 이름(`fake_api`)·설명(독스트링)·입력 형태(`query: str`)를 모델이 읽을 수 있는 도구 명세로 만든다. 이 시점에는 함수가 실행되지 않고 "이런 도구가 있다"고 등록만 된 상태다.
2. 에이전트 조립 — `create_react_agent(llm, tools=[fake_api])` 가 모델과 도구 목록을 하나로 묶는다. 이제 에이전트는 질문을 받으면 도구를 쓸지 스스로 판단할 수 있다.

실행 단계 (`agent.invoke` 호출 후)

1. 질문 투입 — `{"messages": [("user", "...")]}` 형태로 사용자 메시지가 에이전트에 전달된다.
2. 모델의 1차 판단 (Reason) — 모델이 질문과 등록된 도구의 설명을 함께 읽고 판단한다. 도구를 호출하기로 하고, `query` 자리에 넣을 값(`"LangChain"`)도 이때 모델이 정한다.
3. 도구 호출 (Act) — 에이전트가 모델의 결정대로 `fake_api(query="LangChain")` 을 실행한다. 이 순간 처음으로 함수가 실제로 동작한다.
4. 도구가 값 반환 — 함수가 `"API에서 가져온 정보: LangChain 관련 데이터"` 문자열을 반환한다. 이 값은 모델이 아니라 파이썬 함수가 만든 것이며, 결과가 다시 모델에 전달된다.
5. 모델의 2차 판단 (Reason) — 모델이 반환값을 확인하고, 더 호출할 도구가 없다고 판단하면 최종 답변 작성으로 넘어간다. 정보가 부족하다고 판단하면 4~6을 다시 반복한다. 이 순환이 ReAct의 핵심이다.
6. 최종 답변 생성 — 모델이 도구 결과를 반영해 최종 답변을 만들고, 이 답변이 메시지 리스트의 맨 뒤에 쌓인다.

출력 단계

1. 결과 추출 — `result["messages"]` 에는 위 과정에서 오간 메시지가 순서대로 쌓여 있다(사용자 질문 → 도구 호출 결정 → 도구 반환값 → 최종 답변). `[-1]` 로 맨 마지막(최종 답변)을 꺼내고 `.content` 로 텍스트만 뽑아 출력한다.

한눈에 보는 흐름

| 순서 | 하는 일 | 주체 |
| --- | --- | --- |
| 1 | 도구 등록 | `@tool` |
| 2 | 에이전트 조립 | `create_react_agent` |
| 3 | 질문 투입 | 사용자 |
| 4 | 도구 사용 여부와 `query` 값 결정 | 모델 |
| 5 | 도구 실행 | 에이전트 |
| 6 | 값 반환 | 파이썬 함수 |
| 7 | 결과 확인 후 다음 판단 | 모델 |
| 8 | 최종 답변 작성 | 모델 |
| 9 | 마지막 메시지 텍스트 출력 | `[-1].content` |

핵심은 4~7의 순환이다. 체인(`prompt | llm | parser`)은 3에서 8까지 한 방향으로 지나가지만, 에이전트는 판단 → 도구 → 결과 확인 → 다시 판단을 필요한 만큼 반복한다. 이 반복 덕분에 모델이 자기 바깥의 정보를 가져와 답할 수 있다.

에이전트의 역할 정리

에이전트는 LLM(판단하는 뇌)과 도구(실제로 일하는 손)를 잇는 조율자다. LLM은 도구를 쓸지, 무엇을 넣을지, 결과를 어떻게 해석할지 판단만 할 뿐 함수를 직접 실행하지는 못한다. 도구는 실제 작업을 수행하지만 스스로 실행되지는 못하며 누군가 호출해 주어야 동작한다. 에이전트는 그 사이에서 LLM의 호출 의사를 받아 함수를 실행하고, 반환값을 다시 LLM에 전달하며, 이 왕복을 답변이 완성될 때까지 반복해 관리한다.

| 구성요소 | 비유 | 담당하는 일 |
| --- | --- | --- |
| LLM | 관리자 | 도구 사용 여부·입력값·최종 답변을 판단 |
| 도구(함수) | 작업자 | 호출되면 실제 작업을 수행하고 값을 반환 |
| 에이전트 | 중간 전달자 | 둘 사이를 오가며 지시와 결과를 중계하고 순환을 관리 |

```py
!pip install -qU langgraph
```

```py
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent

@tool
def fake_api(query: str) -> str:
    """사용자의 질문과 관련된 데이터를 API에서 가져온다."""
    return f"API에서 가져온 정보: {query} 관련 데이터"

agent = create_react_agent(llm, tools=[fake_api])

result = agent.invoke(
    {"messages": [("user", "LangChain이 무엇인가요? Fake API 도구를 사용해줘.")]}
)

# 마지막 메시지가 최종 답변
print(result["messages"][-1].content)
```

### 5-2. 중간 추론 과정 관찰

에이전트가 어떤 도구를 호출하고 무엇을 관찰했는지 전체 메시지 흐름을 출력해 본다. 구버전의 `verbose=True` 가 보여주던 Thought / Action / Observation 흐름을 여기서 확인할 수 있다.

```py
for msg in result["messages"]:
    msg.pretty_print()
```

## 정리 — 이 실습에서 얻어갈 인사이트

1. LangChain의 본질은 컴포넌트 조립이다.

Prompt·LLM·Parser·Tool 같은 표준 부품을 `|` 로 이어 하나의 실행 흐름을 만든다. 순수 OpenAI SDK라면 프롬프트 조립·API 호출·응답 파싱을 각각 직접 작성해야 하지만, LangChain은 이를 부품화해 조립과 교체를 자유롭게 만든다. 모델만 바꾸고 싶다면 `llm` 부품만 갈아 끼우면 된다.

1. 버전에 따라 import 경로와 API가 크게 달라졌다.

0.3.x부터 기능이 목적별 패키지로 분리되었다. 아래 대응표를 기억해 두면 대부분의 마이그레이션 오류를 해결할 수 있다.

| 구버전 | 최신 버전 |
| --- | --- |
| `from langchain.prompts import PromptTemplate` | `from langchain_core.prompts import PromptTemplate` |
| `from langchain.chat_models import ChatOpenAI` | `from langchain_openai import ChatOpenAI` |
| `LLMChain(llm=llm, prompt=prompt)` | \`prompt |
| `chain.run(...)` / `llm.predict(...)` | `chain.invoke(...)` / `llm.invoke(...)` |
| `initialize_agent` + `agent.run()` | `create_react_agent` + `.invoke()` |

1. LCEL은 확장의 출발점이다.

`.stream()`·`.batch()`·비동기를 별도 구현 없이 얻고, RAG로 확장할 때 `retriever | prompt | llm | parser` 처럼 앞단에 검색기만 끼우면 된다. 지금 만든 `prompt | llm | parser` 골격이 이후 배울 RAG·에이전트의 공통 뼈대다.

2. Agent는 정해진 흐름이 아니라 스스로 판단하는 흐름이다.

Chain이 고정된 파이프라인이라면, Agent는 어떤 도구를 언제 쓸지 모델이 추론으로 결정한다. 다만 실습 결과에서 보이듯 도구를 불필요하게 반복 호출하거나 엉뚱한 결론에 이르기도 하므로, 도구 설명(description)을 명확히 작성하고 호출 과정을 관찰·제어하는 것이 중요하다.

3. API 키는 코드에 직접 적지 않는다.

노트북을 공유하거나 GitHub에 올리는 순간 키가 그대로 노출된다. `.env` 환경변수, `getpass`, Colab Secrets 등으로 분리해 관리한다.
