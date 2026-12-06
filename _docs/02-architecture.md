# 실검증 관련 아키텍처

```text
scripts/install.py           매니페스트 검증 및 명시한 경로에 복사
scripts/anda.py               CLI와 stdio MCP 진입점
runtime/anda/
  core.py                     프로젝트 범위와 SQLite 이벤트·작업·수신증 원장
  engine.py                   입력 수집, 모델 작업 및 발송
  relay.py                    릴레이 범위와 Discord 메시지 해석
  credentials.py              환경 변수 우선, OS 자격 증명 저장소 조회
  connectors.py               Notion·Discord HTTP 연결
scripts/verify_live.py        로컬 원장 → 외부 GET 읽기 → MCP 확인
tests/test_relay.py            합성 플랫폼 응답과 실제 원장·프로세스 검증
```

Python 3.11 이상과 표준 라이브러리를 사용한다. SQLite가 안정적인 이벤트 ID 및 아웃박스 상태를 보존하고, MCP는 같은 원장을 프로젝트 단위로 조회한다. 설치는 `scripts/install.py`의 복사 방식으로 진행한다. 상태, 자격 증명과 실행 설정은 설치물 및 버전 관리 밖에서 관리한다. 검증은 사용자 작업 공간의 격리된 임시 경로에서 진행하며, 배포는 별도 요청 범위다.
