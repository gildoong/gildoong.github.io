---
title: "Apache Airflow 핵심 정리 (20) — Deferrable Sensors(Triggerer)와 Secrets Backend"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, deferrable-sensors, triggerer, secrets-backend, data-engineering]
description: "워커 슬롯을 점유하지 않는 비동기 Deferrable Sensor·Triggerer와 AWS/Vault 등 외부 Secrets Backend 연동을 정리한다."
---

일반적인 센서(Sensor)는 조건이 충족되기를 기다리는 동안 워커 슬롯(Worker slot) 하나를 계속 차지한 채, `poke_interval`(확인 주기) 초마다 루프를 돌며 조건을 찔러봅니다(Polling). 동시 실행 작업이 많은 환경에서 이는 실제 연산 작업을 처리해야 할 귀중한 워커 자원을 낭비하게 만듭니다. 예를 들어 파일이 들어오기를 6시간 동안 기다리는 `FileSensor`는, 확인 주기 사이에 그저 잠만 자고(`sleep`) 있을 뿐인데도 6시간 내내 워커 슬롯 하나를 붙잡고 놓아주지 않습니다.

## Deferrable 센서의 작동 원리 (How Deferrable Sensors Work)

Deferrable(지연 가능한) 센서는 첫 번째 확인(Poke)이 실패하면 스스로 실행을 일시 중단(Suspend)하고, 감시 제어권을 **`triggerer`** **프로세스**에 넘긴 뒤, 조건이 참(True)이 되었을 때만 다시 워커를 깨웁니다. 기다리는 시간 동안 **워커 슬롯은 완전히 비워져(Free) 다른 태스크가 사용할 수 있게 됩니다.**

```py
# 일반 센서 (주석과 코드 불일치 주의: 아래 교정 노트 참고!)
FileSensor(
    task_id="wait_for_file",
    filepath=".airflow/sensor_test.txt",
    mode="reschedule",      # 조금 더 나은 방식: 찔러보는(poke) 사이사이에 워커 슬롯을 반납하고 재대기함
)

# Deferrable 센서: 대기하는 동안 워커 슬롯을 완전히 해방시킴
FileSensor(
    task_id="wait_for_file",
    filepath=".airflow/sensor_test.txt",
    deferrable=True,        # 감시 역할을 triggerer에게 넘김
)
```

### 단계별 실행 흐름 (Step-by-step flow):

1. 태스크가 워커에서 시작되어 조건을 **딱 한 번** 찔러봅니다(Poke).
2. 조건이 충족되지 않으면 태스크는 내부적으로 `self.defer()`를 호출하여 현재 상태를 직렬화(Serialize)해 저장하고 스스로 멈춥니다. **이 즉시 워커 슬롯은 반납됩니다.**
3. **Triggerer 프로세스**(가벼운 비동기 이벤트 루프인 `asyncio` 기반)가 워커 개입 없이 비동기적으로 조건을 계속 감시합니다. (Triggerer 1대 혼자서 수천 개의 Deferrable 센서를 동시에 감시할 수 있습니다.)
4. 조건이 충족되면 Triggerer가 태스크를 깨우는 이벤트를 보냅니다. Airflow 스케줄러는 마무리 로직을 실행하기 위해 해당 태스크를 다시 워커에 할당합니다.

> **[코드 주석 및 동작 디테일 체크]**
>
> - 위 예제 코드의 첫 번째 주석에는 `# Regular sensor, holds a worker slot the entire time`(내내 워커 슬롯을 잡고 있음)이라고 적혀 있는데, 정작 코드 안에는 `mode="reschedule"`이 적혀 있습니다. 내내 워커 슬롯을 잡고 있는 기본값은 `mode="poke"`*입니다!
> - **Airflow 3.0 변경 사항 (****`start_from_trigger`****):** 위 설명의 1번 단계에서는 "워커에서 먼저 시작해 한 번 찔러보고 안 되면 Triggerer로 간다"고 되어 있죠? **최신 Airflow 및 3.0**에서는 센서 설계에 따라 아예 처음부터 워커를 거치지도 않고 스케줄러에서 곧바로 Triggerer로 직행하는 기능(`start_from_trigger=True`)도 지원하여 초기 워커 점유 비용조차 아낄 수 있게 발전했습니다.

## 필수 요구 사항 (Requirements)

- **Triggerer 프로세스가 반드시 실행 중이어야 합니다:** `airflow standalone`으로 실행할 때는 자동으로 함께 시작됩니다. Docker Compose 환경에서는 별도의 `airflow-triggerer` 서비스 컨테이너가 떠 있어야 합니다.
- **센서가 속한 프로바이더 패키지가 비동기 트리거(Async trigger) 클래스를 제공해야 합니다:** `apache-airflow-providers-standard`에 포함된 대부분의 기본 내장 센서들은 `deferrable=True`를 지원합니다.

> **[Airflow 3.0 핵심 변경 사항:** **`standard`** **프로바이더 분리 및 전역 설정]**
>
> 1. **`apache-airflow-providers-standard`****의 등장:** Airflow 2.x까지는 `FileSensor`, `TimeDeltaSensor`, `BashOperator`, `PythonOperator` 등이 Airflow 코어(`airflow.sensors.*`)에 내장되어 있었습니다. **Airflow 3.0부터는 이 기본 오퍼레이터와 센서들이** **`apache-airflow-providers-standard`****라는 별도 프로바이더 패키지로 완전히 분리**되었습니다 (`from airflow.providers.standard.sensors.filesystem import FileSensor`).
> 2. **일일이 코드에 안 적어도 되는 전역 설정 (****`default_deferrable`****):** 실무에서는 모든 센서와 오퍼레이터에 일일이 `deferrable=True`를 타이핑하는 대신, 환경 변수로 `AIRFLOW__OPERATORS__DEFAULT_DEFERRABLE=True`를 설정합니다. 이렇게 하면 `deferrable`을 지원하는 모든 센서와 오퍼레이터(KPO, BigQuery, Snowflake 등)가 코드 수정 없이도 **자동으로 Deferrable 모드로 동작**합니다!

## 3가지 방식 비교 (Comparison)

| **비교 항목** | **mode="poke" (기본값)** | **mode="reschedule"** | **deferrable=True** |
| --- | --- | --- | --- |
| **워커 슬롯 점유** *(Worker slot held)* | **계속 점유함** *(Continuously)* | *(원문: Between pokes)* **실제: 찔러보는(Poke) 순간에만 잠깐 점유하고 대기 중엔 반납함** | **대기 중엔 전혀 점유 안 함** *(Never during wait)* |
| **구현 및 인프라** | 단순함 | 단순함 (추가 컴포넌트 불필요) | `triggerer` 컴포넌트 필요 |
| **적합한 상황** | 아주 짧은 대기 (수 초 이내) | 중간 길이의 대기 | 긴 대기 및 고성능 운영 환경 |

> **[원문 표 표현 교정:** **`mode="reschedule"`****의 슬롯 점유 시점]**
>
> - 원문 표에서는 `mode="reschedule"`이 워커 슬롯을 언제 잡고 있는지에 대해 `"Between pokes"`(찌르는 사이사이에 잡고 있음)라고 적어두었는데, **정반대입니다!**
> - `mode="reschedule"`은 **찌르는 순간(During pokes)에만 워커 슬롯을 잠깐 썼다가, 찌르는 사이사이의 대기 시간(Between pokes)에는 슬롯을 반납하고** **`up_for_reschedule`** **상태로 빠져나오는 방식**입니다.
> - **그렇다면** **`mode="reschedule"`****도 슬롯을 반납하는데 왜** **`deferrable=True`****가 훨씬 더 좋을까요?**
>   - `reschedule`은 1분마다 한 번씩 확인하려면 **1분마다 스케줄러가 태스크를 다시 스케줄링 → Redis 큐로 전송 → 워커가 가져와서 프로세스 띄움 → 확인 실패 → 다시 반납**하는 무거운 과정을 매번 반복해야 합니다(스케줄러와 DB 부하 발생).
>   - 반면 `deferrable=True`는 일단 `deferred` 상태로 넘어가면 조건이 성공할 때까지 스케줄러나 워커를 전혀 건드리지 않고, `triggerer` 혼자서 가볍게 감시하다가 **성공했을 때 단 한 번만 워커를 부르기 때문**에 압도적으로 효율적입니다.

## 왜 이 단계는 코딩 실습(Exercise)이 없을까요? (Why There Is No Exercise for This)

이 지연(Deferral) 동작이 실제로 일어났는지를 채점 프로그램으로 자동 검증하는 것은 구조적으로 매우 까다롭습니다.

가장 핵심적인 동작인 '대기 중에 워커 슬롯을 놓아주는 행위'는 실행 도중(Runtime)에만 일어나는 이벤트여서, 태스크가 최종 완료되고 나면 깔끔한 흔적(Artifact)이 남지 않기 때문입니다:

- 단순히 태스크 성공 여부(`run_success`)만 체크하면 일반 센서로 돌려도 통과해 버립니다.
- 소스 코드에 `deferrable=True` 글자가 있는지만 검사하는 것은 타이핑 여부만 확인할 뿐 실제로 지연 동작이 일어났는지는 증명하지 못합니다.
- 태스크 인스턴스(DB)의 `trigger_id` 필드는 태스크가 `deferred` 상태일 때만 값이 채워져 있고, 깨어나서 완료되는 순간 `null`로 지워지므로 실행이 끝난 뒤에 DB를 조회해도 아무것도 안 보입니다.
- 로그에 `"Deferring task"`라는 문구가 찍혔는지 검사하는 방식은 프로바이더 버전이 바뀔 때마다 로그 메시지가 조금씩 달라져서 쉽게 깨집니다.

Deferrable 동작을 확인하는 가장 올바른 방법은 **눈으로 직접 관찰하는 것**입니다. 센서가 대기하는 동안 Airflow UI에서 태스크 색상이 보라색(`deferred`)으로 변하는지, 그리고 Celery Flower나 워커 모니터링에서 실행 중인 워커 작업 수가 0으로 유지되는지 보는 것입니다. 따라서 이번 단계는 코드 검증(`v:verify`) 없이 이론만 읽고 넘어갑니다.

## 언제 사용해야 하며, 흔히 하는 실수는 무엇일까요?

### 언제 사용해야 할까요? (When to Use)

- 몇 분에서 몇 시간씩 기다려야 해서 워커 슬롯을 붙잡고 있는 것이 낭비일 때
- 동시 실행 태스크가 많아 워커 슬롯이 늘 부족한 환경일 때
- 현재 운영 환경에서 `mode="reschedule"`을 쓰고 있는 모든 DAG — 사용하는 프로바이더가 지원하기만 한다면 `deferrable=True`가 모든 면에서 완벽한 상위 호환(Strictly better)입니다.

### 흔히 하는 실수 (Common Pitfalls)

- **Triggerer 컨테이너가 실행되지 않은 경우:** 태스크가 성공적으로 `deferred`(보라색) 상태에 진입하지만, 정작 깨워줄 주체가 없어서 **영원히 깨어나지 못합니다.** UI의 **Admin → Triggers**(또는 대시보드의 Triggerer 헬스 상태)에서 Triggerer가 정상 작동 중인지 확인하세요.
- **프로바이더 패키지 버전이 너무 낮은 경우:** 구버전 프로바이더의 센서들은 `deferrable=True` 파라미터를 지원하지 않을 수 있습니다. 만약 `AttributeError`나 `TypeError`가 발생한다면 `apache-airflow-providers-standard`(또는 해당 클라우드 프로바이더 패키지)를 최신 버전으로 업그레이드하세요.
- **매우 짧은 대기 시간에** **`deferrable=True`****를 남발하는 경우:** 상태를 직렬화해서 Triggerer로 넘기고 다시 워커로 깨워 복원하는 과정 자체가 몇 초의 오버헤드(시간 비용)를 발생시킵니다. 30초 이내에 금방 끝날 조건이라면 굳이 Deferrable을 쓰지 말고 기본값인 `mode="poke"`를 쓰는 것이 훨씬 빠릅니다.

## Secrets Backend

Airflow의 Connections(연결 정보)와 Variables(변수)에는 데이터베이스 비밀번호, API 키, 서비스 계정 토큰 같은 민감한 자격 증명(Credentials)이 포함됩니다. 기본적으로 이 정보들은 Airflow 메타데이터 데이터베이스에 (Fernet 키로 암호화되어) 저장됩니다. 이 기본 방식도 잘 작동하긴 하지만 다음과 같은 한계가 있습니다:

- **관리의 파편화:** 사내의 다른 인프라 시크릿들과 별개로 Airflow만의 시크릿을 따로 관리해야 합니다.
- **교체(Rotation)의 번거로움:** 비밀번호를 주기적으로 교체하려면 Airflow DB를 직접 업데이트하거나 UI에 들어가서 수동으로 고쳐야 합니다.
- **감사(Auditing) 추적의 어려움:** 누가, 언제, 어떤 자격 증명에 접근했는지 감사 로그를 남기기가 쉽지 않습니다.
- **보안 규정(Compliance) 문제:** 금융권이나 보안 규제가 엄격한 환경에서는 일반 관계형 DB(Postgres 등)를 승인된 시크릿 저장소로 인정하지 않습니다.

전용 시크릿 백엔드(Secrets Backend)를 도입하면 이 모든 문제가 해결됩니다. 자격 증명은 중앙 집중화되고 감사 추적이 가능한 외부 금고(HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager 등)에 보관되며, Airflow는 필요할 때만(On demand) 이를 실시간으로 가져와 사용합니다.

## 작동 원리 및 조회 순서 (How It Works)

Airflow가 Connection이나 Variable을 필요로 할 때, 다음 백엔드들을 순서대로 확인합니다:

1. **환경 변수 (Environment variables):** `AIRFLOW_CONN_<CONN_ID>` 또는 `AIRFLOW_VAR_<KEY>`
2. **설정된 외부 시크릿 백엔드 (Configured secrets backend):** Vault, AWS Secrets Manager 등
3. **메타데이터 데이터베이스 (Metadata database):** 기본 저장소

가장 먼저 일치하는 값이 선택됩니다(First match wins). 만약 Vault에 해당 시크릿이 존재한다면 그 값을 즉시 사용하고, 메타데이터 DB는 아예 조회하지도 않습니다.

> **[원문 오류 교정: 1순위와 2순위가 바뀐 이유 (실무 단골 함정!)]**
>
> 원문에서는 **1순위가 환경 변수, 2순위가 외부 시크릿 백엔드**라고 적혀 있지만, **실제 Airflow의 기본 동작 순서는 그 반대입니다!**
>
> - **실제 Airflow의 검색 순서 (****`DEFAULT_SECRETS_SEARCH_PATH`****):**
>   1. **1순위: 외부 시크릿 백엔드 (Alternative Secrets Backend)** — Vault, AWS, GCP 등 (설정되어 있는 경우 가장 먼저 확인!)
>   2. **2순위: 환경 변수 (Environment Variables)** — `AIRFLOW_CONN_*`, `AIRFLOW_VAR_*`
>   3. **3순위: 메타데이터 DB (Metastore Backend)** — UI에서 입력한 값
> - **왜 이게 중요할까요?** 로컬에서 테스트하려고 Docker 환경 변수에 `AIRFLOW_CONN_MY_DB`를 넣어뒀는데, 회사 외부 Vault에도 똑같은 이름의 `my_db`가 들어있다면 환경 변수가 무시되고 무조건 1순위인 Vault의 값을 가져오게 됩니다. (만약 원문처럼 환경 변수를 1순위로 먼저 체크하게 바꾸고 싶다면 `Secrets Backend`의 로컬 캐시나 커스텀 순서를 별도로 조정해야 합니다.)

## 설정 방법 (Configuration)

`airflow.cfg` 파일 또는 환경 변수를 통해 사용할 백엔드 클래스와 옵션을 지정합니다:

```py
# 1. HashiCorp Vault 사용 시
AIRFLOW__SECRETS__BACKEND=airflow.providers.hashicorp.secrets.vault.VaultBackend
AIRFLOW__SECRETS__BACKEND_KWARGS={"connections_path": "airflow/connections", "variables_path": "airflow/variables", "url": "http://vault:8200", "token": "..."}

# 2. AWS Secrets Manager 사용 시
AIRFLOW__SECRETS__BACKEND=airflow.providers.amazon.aws.secrets.secrets_manager.SecretsManagerBackend
AIRFLOW__SECRETS__BACKEND_KWARGS={"connections_prefix": "airflow/connections", "variables_prefix": "airflow/variables"}

# 3. GCP Secret Manager 사용 시
AIRFLOW__SECRETS__BACKEND=airflow.providers.google.cloud.secrets.secret_manager.CloudSecretManagerBackend
AIRFLOW__SECRETS__BACKEND_KWARGS={"connections_prefix": "airflow-connections", "variables_prefix": "airflow-variables", "project_id": "my-project"}
```

한 번 이렇게 인프라 설정을 해두면, **여러분이 작성한 DAG 코드는 단 한 줄도 바꿀 필요가 없습니다.** 코드 안의 `BaseHook.get_connection("my_conn")`이나 `Variable.get("my_key")`는 기존과 완벽히 똑같이 작동하며, Airflow가 뒤에서 투명하게 외부 백엔드로부터 값을 가져옵니다.

> **[Airflow 3.0 핵심 변경 사항: Task SDK 도입과 시크릿 조회 아키텍처 변화]**
>
> **1. Airflow 3.0에서의 새로운 권장 문법:**
>
> - 기존의 `from airflow.models import Variable`이나 `from airflow.hooks.base import BaseHook`도 하위 호환성을 위해 작동하지만, Airflow 3.0에서는 `from airflow.sdk import Variable, Connection`을 사용하는 것이 표준입니다.
>
> ```py
> from airflow.sdk import Variable, Connection
>
> # Airflow 3.0 Task SDK 방식
> my_var = Variable.get("my_key")
> my_conn = Connection.get("my_conn") # 기존 BaseHook.get_connection 대체
> ```
>
> **2. 워커(Worker)와 API 서버(apiserver) 간의 시크릿 통신 구조 변화 (AIP-72):**
>
> - **Airflow 2.x 시절:** 워커가 Vault나 AWS를 직접 찌르고, 없으면 워커가 직접 메타데이터 DB(Postgres)에 쿼리를 날려 시크릿을 가져왔습니다.
> - **Airflow 3.0:** 앞서 배웠듯 워커는 메타데이터 DB에 직접 접근할 수 없습니다! 따라서 워커 내부에 구성된 Secrets Backend나 환경 변수에서 시크릿을 찾지 못해 3순위(메타데이터 DB)로 넘어가야 할 때는, 워커가 **`airflow-apiserver`****의 Execution API에게 요청을 보내 안전하게 시크릿을 전달받는 구조**로 변경되었습니다.
> - 또한 아키텍처 설계에 따라 워커에는 아예 AWS/Vault 접근 권한을 주지 않고, 오직 `airflow-apiserver`만 외부 금고(Vault/GCP Secret Manager)와 통신하게 만든 뒤 워커는 `apiserver`로부터만 시크릿을 받아 쓰도록 중앙 통제하는 구성도 가능해졌습니다.

## 흔히 하는 실수 (Common Pitfalls)

- **시크릿 이름 규칙(Naming conventions) 불일치:**
  - 각 클라우드 백엔드마다 요구하는 경로(Path) 및 이름 규칙이 다릅니다. 예를 들어 AWS Secrets Manager는 슬래시(`/`)를 허용하여 기본 경로가 `airflow/connections/<conn_id>`이지만, **GCP Secret Manager는 이름에 슬래시(****`/`****)를 쓸 수 없어서 하이픈()을 사용한** **`airflow-connections-<conn_id>`** **형태**를 기본으로 씁니다. 만약 금고에 이름을 잘못된 형식으로 저장해 두면, Airflow는 금고에서 값을 찾지 못하고 아무런 에러 없이 조용히 3순위인 메타데이터 DB로 넘어가 버립니다(Fall through).
- **IAM 권한 누락:**
  - Airflow 워커(또는 3.0의 `apiserver` / `dag-processor`)가 실행되는 서버의 IAM Role이나 GCP 서비스 계정(Service Account)에 해당 시크릿을 읽을 수 있는 권한(예: AWS의 `secretsmanager:GetSecretValue`, GCP의 `Secret Manager Secret Accessor`)이 부여되어 있어야 합니다. 권한이 빠지면 태스크가 실행될 때 원인을 알기 힘든 연결 에러가 발생합니다.
- **시크릿 캐싱(Caching)과 API 요금 폭탄 문제:**
  - 기본적으로 Airflow는 커넥션이나 변수를 조회할 때마다 외부 백엔드에 매번 API 요청을 보냅니다. 반대로 일부 백엔드나 미들웨어는 자체 캐싱 계층을 가지고 있어서, 비밀번호를 교체(Rotation)했음에도 캐시 때문에 이전 비밀번호가 한동안 계속 참조될 수 있습니다.

> **[실무 핵심 팁: Top-level 코드에서** **`Variable.get()`** **금지 &** **`use_cache`****]**
>
> - 만약 DAG 파일 맨 바깥(Top-level, `@task` 함수 외부)에 `my_key = Variable.get("my_key")`라고 적어두면 어떻게 될까요?
> - `airflow-dag-processor`가 30초마다 DAG 파일을 파싱할 때마다 AWS Secrets Manager나 GCP Secret Manager에 API 호출을 날립니다. DAG가 100개면 **한 달에 수백만 번의 Secret Manager API가 호출되어 클라우드 요금 폭탄과 API Rate Limit 장애**를 맞습니다.
> - **해결책:**
>   1. 반드시 `@task` 함수 내부(실제 실행 시점)에서만 호출하거나 진자 템플릿({% raw %}`"{{ var.value.my_key }}"`{% endraw %})을 사용하세요.
>   2. 만약 불가피하게 자주 조회해야 한다면 `BACKEND_KWARGS`에 캐시 설정(또는 Vault/AWS 측 에이전트 캐싱)을 켜서 일정 시간(TTL) 동안은 메모리에 캐싱된 값을 쓰도록 구성해야 합니다.
