# 아키텍처와 구성요소

![시스템 아키텍처](https://github.com/encore-ai-campus/mlo-03-p1-team3/raw/main/docs/images/banking_system_architecture.drawio.svg)

## 요청과 수집 흐름

```text
브라우저 → Nginx → HAProxy → FastAPI 1 / FastAPI 2 → MariaDB master
                                              └→ MongoDB (이벤트)
MariaDB master → MariaDB replica
Nginx·HAProxy·FastAPI 로그 → Alloy → Loki → Grafana
서버·서비스 지표(exporter) → Prometheus → Grafana
FastAPI 요청·DB·이벤트 추적 → Tempo → Grafana
```

## 구성요소

| 구성요소 | 한 줄 설명 |
|---|---|
| **Nginx** | 서비스의 정문입니다. 프론트 화면(정적 파일)을 내려주고 `/api/` 요청을 HAProxy로 넘깁니다. 인증서가 있으면 HTTPS(443)로 받습니다. |
| **HAProxy** | 로드 밸런서입니다. 요청을 FastAPI 두 대에 번갈아(roundrobin) 보내고, 헬스체크(`/api/v1/health`)에 실패한 서버는 제외합니다. |
| **FastAPI (api-1, api-2)** | 뱅킹 API 서버입니다. 로그인, 입출금, 송금, 카드, 대출을 처리하고 MariaDB와 MongoDB에 저장합니다. 서버마다 Uvicorn worker 4개가 돕니다. |
| **MariaDB master** | 업무 데이터(회원, 계좌, 원장, 카드 결제, 대출)를 저장하는 주 DB입니다. 모든 쓰기가 여기로 갑니다. |
| **MariaDB replica** | master의 데이터를 복제해 두는 보조 DB입니다. |
| **MongoDB** | 사용자 행동·금융 이벤트(로그인, 송금, 카드 결제, 대출 등)를 저장하는 이벤트 DB입니다. |
| **Alloy** | 각 서버의 로그를 모아 Loki로 보내는 수집기입니다. |
| **Loki** | 로그를 저장하고 조회하는 저장소입니다. |
| **Tempo** | 요청이 어디서 얼마나 걸렸는지(추적)를 저장합니다. |
| **Prometheus** | 서버(CPU·메모리·디스크)와 서비스(요청 수·응답 시간) 지표를 주기적으로 수집합니다. |
| **exporter** | 각 서버와 Nginx, DB 등의 상태를 Prometheus가 읽을 수 있는 형태로 노출합니다. |
| **Grafana** | 위 데이터(Prometheus·Loki·Tempo)를 대시보드로 보여줍니다. |
| **Terraform / Ansible** | VMware에 VM을 만들고(Terraform), 서버 설정과 배포를 자동화합니다(Ansible). |
