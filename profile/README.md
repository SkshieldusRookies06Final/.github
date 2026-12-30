<div align="center">

# Log 인

### AWS 클라우드 보안관제 시스템

흩어진 로그를 모아, 사람이 판단할 알림으로

**SK쉴더스 루키즈 6기 최종 프로젝트** · 개발 중 · 2027.02.02 발표

[저장소](#저장소) · [기술 스택](#기술-스택) · [일정](#일정) · [설계 문서](https://github.com/SkshieldusRookies06Final/Document)

</div>

## Log 인은

클라우드에서는 공격의 흔적이 계정 활동과 웹 요청 기록에 남습니다.
Log人은 그 기록을 한곳에 모아 규칙으로 징후를 찾고, 관제 요원이 위험한 것부터 판단하게 돕는 보안관제 시스템입니다.

- **모은다** — CloudTrail, AWS WAF, 웹 접속 로그를 하나의 이벤트 형식으로 바꿉니다.
- **찾는다** — 탐지 규칙으로 알림을 만들고, 정탐일 확률을 ML로 계산해 붙입니다.
- **판단한다** — 요원이 근거 이벤트를 확인하고 정탐 · 오탐 · 정상 행위로 종결합니다.

## 로그 한 건이 지나는 길

```mermaid
flowchart TB
    SRC["CloudTrail · AWS WAF · 웹 접속 로그"] --> COL["수집 — 에이전트 · Fluent Bit"]
    COL -->|Kafka 원본 로그| NORM["정규화 — NiFi"]
    NORM -->|Kafka 정규화 이벤트| LOAD["적재 — NiFi"]
    NORM -->|Kafka 정규화 이벤트| DET["탐지 — Spark"]
    LOAD --> ES[("Elasticsearch")]
    DET -->|Kafka 탐지 결과| SVC["알림 저장 — 알림 서비스"]
    SVC <-->|정탐 확률| ML["ML 서비스"]
    SVC --> PG[("PostgreSQL")]
    ES --> UI["관제 화면 — 관제 요원이 확인 · 판정 · 종결"]
    PG --> UI

    classDef hot fill:#C8371F,stroke:#C8371F,color:#FFFFFF
    class DET,SVC,PG hot
```

## 저장소

| 저장소 | 담고 있는 것 |
|---|---|
| [**Document**](https://github.com/SkshieldusRookies06Final/Document) | 요구사항, 설계서, 스토리와 태스크, 결정 기록 |
| [**Backend**](https://github.com/SkshieldusRookies06Final/Backend) | 게이트웨이와 서비스, 수집 · 정규화, 탐지, 로컬 실행 환경 |
| [**Frontend**](https://github.com/SkshieldusRookies06Final/Frontend) | 관제 메인, 이벤트 검색, 보고서 화면 |
| [**Infra**](https://github.com/SkshieldusRookies06Final/Infra) | AWS 인프라와 Kubernetes 배포 |
| [**ML**](https://github.com/SkshieldusRookies06Final/ML) | 알림의 정탐 확률 계산과 모델 학습 |

처음 오셨다면 [설계 문서의 README](https://github.com/SkshieldusRookies06Final/Document#readme)부터 읽어 보세요.

## 기술 스택

| 영역 | 기술 |
|---|---|
| 수집 · 정규화 | Python · Fluent Bit · Apache NiFi · Apache Kafka |
| 탐지 | Apache Spark · Scala |
| 저장 | Elasticsearch · PostgreSQL · Redis |
| 서비스 · 화면 | Java · Spring Boot · React · Vite |
| 인프라 | Amazon EKS · Terraform · Docker |

## 일정

| 단계 | 계획 기간 | 끝나면 보이는 것 |
|---|---|---|
| R1 뼈대 | 12.14 – 12.23 | 견본 로그 한 건이 수집에서 화면까지 간다 |
| R2 한 줄기 | 12.14 – 01.14 | 실제 로그가 들어와 검색되고, CloudTrail 알림이 화면에 뜬다 |
| R3 관제 | 12.23 – 01.20 | 공격을 재현해 탐지하고, 요원이 판정해 종결한다 |
| R4 운영 | 01.15 – 01.27 | 장애에도 돌고, 통계와 보고서 초안을 만든다 |
| **최종 발표** | **2027.02.02** | |
