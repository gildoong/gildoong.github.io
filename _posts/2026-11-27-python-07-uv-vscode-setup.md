---
title: "Python 개발 환경 설정 — uv로 VSCode 가상환경과 .env 구성하기"
categories: [Python, 개념 정리]
subcategory: 개발환경
subcategory_tag: dev-env
tags: [python, uv, vscode, venv, dotenv]
description: "빠른 Python 패키지 매니저 uv를 설치하고 VSCode Jupyter 커널(.venv)과 .env 환경변수를 안전하게 구성하는 방법을 정리한다."
---

로컬 VSCode에서 진행한다면 `uv`로 프로젝트 환경을 격리하는 게 좋다. Colab과 달리 로컬은 시스템 파이썬에 패키지를 마구 깔면 프로젝트마다 버전이 충돌하는데, `uv`는 이걸 프로젝트 단위로 딱 잘라준다. pip보다 훨씬 빠르기도 하다.

전체 흐름은 이렇다.

먼저 `uv`를 설치한다. macOS(Apple Silicon)라면:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 새로 열거나 `source ~/.zshrc` 하면 `uv` 명령이 잡힌다. Homebrew를 쓴다면 `brew install uv`도 된다.

프로젝트 폴더를 만들고 초기화한다.

```bash
mkdir langchain-study && cd langchain-study
uv init
uv venv --python 3.11
```

`uv init`은 `pyproject.toml`을 만들고, `uv venv`는 `.venv` 가상환경을 만든다. 파이썬은 3.11로 고정하는 걸 권장한다(3.13은 일부 패키지 호환이 아직 덜 여물어서다).

패키지를 추가한다. `pip install` 대신 `uv add`를 쓰면 `pyproject.toml`에 의존성이 기록되고 `uv.lock`으로 버전이 잠긴다.

```bash
uv add langchain langchain-core langchain-openai langchain-community
uv add langchain-text-splitters pymupdf faiss-cpu tiktoken
uv add langgraph
uv add ipykernel   # VSCode 노트북 커널용, 필수
```

`ipykernel`을 빼먹으면 노트북에서 이 환경을 커널로 못 잡으니 꼭 넣는다.

이제 VSCode에서 노트북을 연결한다.

우상단의 **Select Kernel**(스크린샷에 보이는 그 버튼)을 누르고 → **Python Environments** → `.venv` 를 고르면 된다. VSCode가 프로젝트 안의 `.venv`를 자동 인식한다.

한 가지 정리해둘 점이 있다. 노트북 안의 `!pip install ...` 셀은 `uv` 환경에서는 지우거나 주석 처리하는 게 좋다. 이미 `uv add`로 설치를 끝냈으니 노트북에서 다시 pip를 부를 필요가 없고, 자칫 `.venv`가 아닌 다른 파이썬에 깔릴 수도 있다. 설치는 터미널의 `uv add`로, 노트북은 순수하게 코드 실행만 하는 식으로 역할을 나누는 게 깔끔하다.

API 키는 노트북의 `getpass` 방식 그대로 써도 되지만, 로컬이라면 `.env` 파일이 더 편하다.

```bash
uv add python-dotenv
```

```txt
# .env  (반드시 .gitignore에 추가)
OPENAI_API_KEY=sk-...
```

노트북 첫 셀에서:

```py
from dotenv import load_dotenv
load_dotenv()
```

이러면 매번 키를 입력할 필요가 없다. 단 `.env`는 반드시 `.gitignore`에 넣어서 GitHub에 안 올라가게 해야 한다. 블로그/포트폴리오로 이 저장소를 공개할 계획이라면 특히 중요하다.

정리하면 순서는 이렇다. `uv` 설치 → `uv init` + `uv venv --python 3.11` → `uv add`로 패키지 일괄 설치(`ipykernel` 포함) → VSCode에서 Select Kernel로 `.venv` 선택 → 노트북의 `!pip` 셀 제거 → `.env`로 키 관리. 이 방식이면 나중에 다른 사람이 저장소를 받아도 `uv sync` 한 번으로 동일 환경이 재현돼서, 포트폴리오 저장소로서도 훨씬 프로다운 모양새가 된다.

`.env`는 아직 없다. 직접 만들어야 한다.

`uv init`이 만들어주는 건 `.gitignore`, `.python-version`, `main.py`, `pyproject.toml`, `README.md`, `uv.lock` 정도이고 `.env`는 포함되지 않는다. 스크린샷의 파일 목록에도 없는 게 정상이다.

프로젝트 루트(`RAG - FAST` 폴더 바로 아래, `pyproject.toml`과 같은 위치)에 만든다. 터미널에서:

```bash
cd "RAG - FAST"   # 이미 프로젝트 루트라면 생략
echo 'OPENAI_API_KEY=sk-...' > .env
```

또는 VSCode 탐색기에서 최상단 `RAG - FAST`를 선택한 상태로 새 파일 아이콘을 눌러 `.env`를 만들고 아래처럼 적으면 된다.

```txt
OPENAI_API_KEY=sk-여기에_본인_키
```

만들고 나서 반드시 확인할 것 두 가지.

첫째, `.gitignore`에 `.env`가 들어있는지 본다. 프로젝트 루트의 `.gitignore`(스크린샷에서 `.venv` 밖에 있는 것)를 열어 `.env` 줄이 없으면 추가한다.

```bash
echo '.env' >> .gitignore
```

`uv init`이 만드는 기본 `.gitignore`에는 `.env`가 빠져 있는 경우가 있어서 직접 확인하는 게 안전하다. 이걸 빼먹으면 키가 GitHub에 그대로 올라간다.

둘째, 노트북에서 불러오려면 `python-dotenv`가 깔려 있어야 한다.

```bash
uv add python-dotenv
```

혹은 .gitignore에 아래와 같이 넣는다

```gitignore
# Python-generated files
__pycache__/
*.py[oc]
build/
dist/
wheels/
*.egg-info

# Virtual environments
.venv

# Environment variables
.env
```

그다음 노트북 첫 셀에서:

```py
from dotenv import load_dotenv
load_dotenv()   # .env를 찾아 환경변수로 로드
```

한 가지 주의점은 `load_dotenv()`가 "현재 작업 디렉토리 기준"으로 `.env`를 찾는다는 것이다. 노트북 파일(`8_...ipynb`, `9_...ipynb`)이 프로젝트 루트에 `.env`와 같은 위치에 있으니 대개 그냥 찾아지지만, 혹시 못 찾으면 경로를 명시하면 된다.

```py
from dotenv import load_dotenv
load_dotenv(dotenv_path=".env")   # 또는 절대경로
```

정리하면, `.env`는 스스로 만드는 파일이고 → 루트에 생성 → `.gitignore`에 `.env` 확인 → `uv add python-dotenv` → 노트북에서 `load_dotenv()`, 이 순서다.
