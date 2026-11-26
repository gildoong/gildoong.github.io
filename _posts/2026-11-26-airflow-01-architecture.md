---
title: "Apache Airflow 핵심 정리 (1) — Airflow 아키텍처 (Airflow 3.x 기준)"
categories: [Data Engineering, 개념 정리]
subcategory: Apache Airflow
subcategory_tag: airflow
tags: [airflow, apache-airflow, architecture, scheduler, dag-processor, data-engineering]
description: "Airflow의 핵심 컴포넌트(Scheduler, DAG Processor, Worker, API Server, Metadata DB)와 Airflow 3.x 아키텍처 변화를 정리한다."
---

Airflow의 구성 요소가 서로 어떻게 맞물려 돌아가는지 알면 문제를 디버깅하고, 성능을 가늠하고, 장애가 났을 때 원인을 추적하기 쉬워집니다.

## 구성 요소 (The Components)

![image](/assets/img/posts/airflow-01-architecture/img-01.png)

- **스케줄러 (Scheduler)** — 두뇌 역할을 합니다. DAG 폴더를 스캔하고 모든 파이썬 파일을 파싱하며, 스케줄과 의존성에 따라 실행할 준비가 된 태스크를 결정합니다. Executor(실행기) 로직도 스케줄러 안에서 돌아갑니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 스케줄러는 더 이상 DAG 파일을 파싱하지 않습니다. 파싱은 아래의 DAG Processor가 전담하고, 스케줄러는 DB에 저장된 직렬화(serialized) DAG만 읽습니다. 즉 스케줄러는 사용자 DAG 코드를 import하지 않습니다. 2.x에 있던 `[scheduler] standalone_dag_processor` 옵션은 사라졌고, 이제 항상 분리되어 동작합니다. Executor 로직이 스케줄러 안에서 돌아간다는 설명은 3.x에서도 그대로 맞습니다.

- **웹 서버 (Web Server)** — Airflow UI를 제공합니다. 메타데이터 DB를 조회해 DAG 실행 내역, 태스크 상태, 로그, 리니지(lineage)를 보여줍니다. 수동으로 실행을 트리거하고 지난 기록을 살펴볼 수 있습니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 웹 서버가 API 서버(API Server)로 바뀌었습니다. `airflow webserver` 명령은 없어졌고 `airflow api-server`를 씁니다. Flask 대신 FastAPI 기반이며, 프로세스 하나가 세 가지를 모두 맡습니다. React로 새로 만든 UI, REST API, 그리고 워커가 쓰는 Task Execution API입니다.
>
> 설정 섹션도 `[webserver]`에서 `[api]`로 옮겨 갔습니다(`web_server_port` → `[api] port`, 기본값 8080). 이 코스의 `start.sh`에 들어 있는 `AIRFLOW__WEBSERVER__WEB_SERVER_PORT=8090`은 아직 동작하지만 deprecation 경고가 찍히는 옛 키입니다(→ `AIRFLOW__API__PORT`).

- **메타데이터 데이터베이스 (Metadata Database)** — 모든 상태가 모이는 곳입니다. DAG 정의, 태스크 상태, 실행 이력, XCom 값, 커넥션(Connection), 변수(Variable)를 저장합니다. 모든 구성 요소가 이 데이터베이스를 읽고 씁니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 모든 구성 요소가 DB를 읽고 쓴다는 설명은 더 이상 맞지 않습니다. 워커(태스크)는 메타데이터 DB에 직접 접근할 수 없습니다. DB에 직접 붙는 것은 스케줄러, DAG Processor, API 서버, Triggerer뿐이고 태스크는 API 서버를 거칩니다. 태스크 코드에서 ORM을 직접 쓰면 `RuntimeError: Direct database access via the ORM is not allowed in Airflow 3.0`으로 막힙니다.

- **DAG 폴더 (DAG Folder)** — 파이썬 파일이 놓인 디렉터리입니다. 스케줄러가 이 디렉터리를 주기적으로 폴링(polling)하면서 파일을 다시 파싱합니다(기본값은 약 30초마다).

> **버전 업데이트 (Airflow 3.x)**
>
> 이제 DAG 번들(DAG Bundle)이라는 개념으로 추상화되었습니다(AIP-66). 기본값은 `dags-folder`라는 이름의 `LocalDagBundle`이고, Git 저장소를 번들로 바로 지정할 수도 있습니다. `dag_version` 테이블도 생겨서 각 DAG 실행이 어떤 버전의 코드로 돌았는지 추적됩니다.
>
> 폴링하는 주체는 스케줄러가 아니라 DAG Processor이고, 관련 설정도 `[scheduler]`에서 `[dag_processor]` 섹션으로 옮겨 갔습니다. `min_file_process_interval = 30`이 개별 파일을 다시 파싱하는 주기로, 본문의 "약 30초"가 여기에 해당합니다. `refresh_interval = 300`은 번들과 폴더를 갱신하는 주기입니다.

- **워커 (Workers)** — 태스크를 실제로 실행하는 프로세스(또는 파드, 컨테이너)입니다. Executor에게서 작업을 받아 실행한 뒤 결과를 메타데이터 DB에 기록합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 워커는 결과를 메타데이터 DB에 직접 기록하지 않습니다. 태스크는 Task SDK(`apache-airflow-task-sdk`)를 통해 API 서버의 Task Execution API와 HTTP로 통신합니다(AIP-72). 상태 보고뿐 아니라 XCom, Variable, Connection 조회도 모두 이 API를 거치며(`xcoms/...`, `variables/...`, `connections/...`), DB 기록은 API 서버가 대신 합니다.
>
> 이 통신 경로가 `start.sh`에 설정된 `AIRFLOW__CORE__EXECUTION_API_SERVER_URL`입니다. 덕분에 워커에는 DB 접속 정보가 아예 필요 없고, 원격 워커(Edge Executor)나 파이썬이 아닌 언어의 SDK도 쓸 수 있습니다.

> **버전 업데이트 (Airflow 3.x) — 목록에 빠진 구성 요소 둘**
>
> - **DAG Processor** — DAG 번들을 폴링하고 파이썬 파일을 파싱합니다. 그 결과로 만들어진 직렬화 DAG를 메타데이터 DB에 기록합니다. 독립 프로세스(`airflow dag-processor`)이고 생략할 수 없습니다. 스케줄링 쪽에서 사용자 코드를 실행하는 유일한 컴포넌트라, 스케줄러를 사용자 코드로부터 떼어 놓는 역할을 합니다.
> - **Triggerer** — deferrable operator와 sensor의 대기를 비동기로 처리하는 프로세스입니다(`airflow triggerer`). 2.2에서 들어왔습니다.

## 단계별 워크플로우 (The Workflow Step by Step)

1. **DAG 정의** — DAG 디렉터리에 파이썬 파일을 작성합니다.
2. **DAG 파싱** — 스케줄러가 파일을 스캔하고 임포트해 DAG를 메타데이터 DB에 등록합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 파일을 import해 직렬화 DAG를 메타데이터 DB에 기록하는 쪽은 DAG Processor입니다. 스케줄러와 API 서버는 직렬화 결과만 읽습니다.

3. **스케줄링** — 스케줄러가 실행 시점이 된 태스크를 확인해 큐(대기열)에 넣습니다.
4. **태스크 실행** — Executor가 대기 중인 태스크를 가져와 워커에게 넘깁니다.
5. **상태 업데이트** — 워커가 성공(success) 또는 실패(failed) 상태를 메타데이터 DB에 기록합니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 워커는 Execution API(API 서버)로 상태를 보고하고, DB 기록은 API 서버가 합니다.

6. **모니터링** — API 서버가 DB를 읽어 실시간 상태를 보여줍니다.
7. **재시도** — 태스크가 실패하면 스케줄러가 재시도 설정에 따라 다시 큐에 등록합니다.

> **버전 업데이트 (Airflow 3.x) — 흐름에 빠진 단계**
>
> deferred(지연) 상태입니다. deferrable 태스크는 대기하는 동안 워커 슬롯을 반납하고 Triggerer로 넘어갑니다. 조건이 충족되면 다시 큐에 등록되어 워커에서 이어서 실행됩니다.

## 실무에서 이것이 중요한 이유 (Why This Matters in Practice)

- **스케줄러는 DAG 파일을 반복해서 파싱합니다.** DAG 파일 최상위 레벨(태스크 함수 바깥)에 쓴 코드는 파싱할 때마다 실행됩니다. 최상위에서 데이터베이스를 쿼리하거나 API를 호출하면 안 되는 이유가 여기에 있습니다. 스케줄러가 크게 느려지고 프로세스가 죽을 수도 있습니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 지켜야 할 규칙은 똑같지만 피해를 입는 쪽이 달라졌습니다. 무거운 최상위 코드는 이제 DAG Processor를 느리게 만들고 `[dag_processor] dag_file_processor_timeout`(기본 50초)에 걸립니다. 스케줄링 루프는 살아남으므로 스케줄러가 통째로 죽는 일은 줄었습니다. 다만 DAG 변경이 반영되지 않고 새 DAG가 등록되지 않는 문제는 그대로 생깁니다.

- **메타데이터 DB는 병목이 될 수 있습니다.** XCom은 데이터를 이 DB에 저장합니다. XCom으로 너무 큰 객체를 넘기면 DB를 조회하는 모든 구성 요소가 느려집니다.

> **버전 업데이트 (Airflow 3.x)**
>
> XCom은 여전히 기본적으로 메타데이터 DB에 저장되지만 경로가 하나 늘었습니다. 태스크의 XCom 읽기와 쓰기가 모두 API 서버를 거치므로, 큰 값은 DB 부하에 더해 API 서버의 직렬화와 전송 부하까지 만듭니다. 대용량 데이터라면 object storage XCom 백엔드를 쓰는 쪽이 3.x의 권장 방식입니다.

- **워커는 메모리를 공유하지 않습니다.** 태스크마다 격리된 프로세스(또는 컨테이너)에서 실행됩니다. 태스크끼리 파이썬 객체를 직접 공유할 수 없고, XCom이나 외부 저장소로만 주고받습니다.

> **버전 업데이트 (Airflow 3.x)**
>
> 그대로 유효하며 오히려 더 빡빡해졌습니다. 태스크에서 메타데이터 DB에 직접 접근하는 길이 막혔기 때문에, XCom이나 외부 저장소만 쓸 수 있다는 제약을 런타임이 직접 강제합니다.

## 로컬 실행 (Running Locally)

이번 코스에서는 3단계 전까지, 초기 환경 구성 단계에서 명령어 하나로 모든 구성 요소를 로컬 머신에 개별 프로세스로 띄웁니다.

```bash
./start.sh
```

실행한 뒤 `http://localhost:8090`에 접속해 `admin/admin`으로 UI에 로그인하면 됩니다.

> **버전 업데이트 (Airflow 3.x)**
>
> `./start.sh`는 내부적으로 `airflow standalone`을 실행하고, 실제로 뜨는 프로세스는 api-server, scheduler, dag-processor, triggerer 네 개입니다. 2.x의 webserver와 scheduler 조합과는 구성이 다릅니다.
>
> 기본 인증은 `SimpleAuthManager`입니다. `start.sh`가 미리 만들어 두는 `.airflow/simple_auth_manager_passwords.json.generated` 파일에서 `admin/admin` 계정이 나옵니다. 2.x의 `airflow users create`와 FAB 기반 사용자 관리는 코어에서 빠져 별도 provider로 옮겨 갔습니다.
>
> `[core] executor` 기본값도 `SequentialExecutor`에서 `LocalExecutor`로 바뀌었습니다.

---
