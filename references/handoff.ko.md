# 다음 작업자 인수인계

## 현재 상태 · 2026-12-06 KST

| 항목 | 상태 |
| --- | --- |
| 릴레이 검증 개선 | 로컬 `main`에서 완료. Discord `prefix`·`all_text`의 원문 확인을 수집 규칙과 일치시켰다. 수신증 검증에 환경 변수 우선과 OS 자격 증명 저장소 조회를 적용했다. |
| macOS 실검증 | Python 3.12에서 단위 테스트 111개, 패키지 해시 56개, 복사 설치와 CLI·SQLite·MCP 검증을 통과했다. 한글·이모지 보존, 재입력 중복 제거, MCP 변경 커서와 프로젝트 격리를 확인했다. |
| Notion·Discord 연결 | 채팅의 Notion 커넥터는 연결을 확인했다. 이 Mac에서 독립 ANDA 런타임의 상태 설정과 Notion 자격 증명을 찾지 못했다. 실제 키체인 조회, Notion·Discord 왕복 및 외부 수신증은 미검증이다. |
| 네이티브 Codex | 생성된 MCP 설정을 Codex CLI가 읽었다. 관리 환경에서 Codex App Server 초기화가 권한 오류로 막혀 네이티브 훅 턴은 미검증이다. |
| 작업 파일 정리 | 격리 설치본, 테스트 상태, 합성 데이터와 Python 바이트코드 캐시를 정리했다. Git에는 코드, 필요한 테스트 픽스처, 문서와 패키지 매니페스트가 남아 있다. |

### Git 확인과 재개

Python 3.11 이상으로 아래 명령을 실행한다. 환경 변수는 하위 MCP 프로세스까지 적용하여 Python 캐시를 생성하지 않도록 한다.

~~~sh
git status --short --branch
git log -1 --oneline main
git rev-list --left-right --count origin/main...main
python3 -B scripts/check_release.py
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest discover -s tests -q
python3 -B scripts/smoke.py
~~~

다음 실검증은 승인된 비공개 Notion 페이지와 Discord 채널을 사용하는 별도 상태 디렉터리에서 시작한다. 토큰은 환경 변수 또는 OS 자격 증명 저장소로 제공한다. [실제 왕복 검증](live-acceptance.ko.md)에 따라 `doctor --live`의 읽기 결과를 확인하고, 허용된 합성 요청 한 건의 응답을 `scripts/verify_live.py`로 대조한다. 제품 목표와 작업 범위는 저장소의 `_docs/`에서 확인한다. 실행 증거는 [릴레이 검증 기록](../VERIFICATION-RELAY.md)에 있다.

## 기존 프로젝트 인수인계

### 기준

ANDA = Agent + Notion + Discord Automation. Git 링크로 설치하는 스킬 패키지. 별도 웹/앱을 만들지 않는다. 한국어·영어 문서를 함께 유지한다.

### 기본 실행

~~~sh
python3 -m unittest discover -s tests -v
python3 scripts/smoke.py
~~~

MANIFEST.json이 소스와 다르면 설치가 실패하는 것이 정상이다. 검토한 파일만 해시 목록에 포함하고 개인 상태를 절대 넣지 않는다.

### 이전 검증 범위

실제 로컬 설치·CLI·MCP subprocess·전체 스냅샷은 검증 대상이다. Notion/Discord 네트워크·자동 구성은 fixture 검증이며 실연결로 바꾸어 보고하지 않는다. 공식 Codex CLI의 작은 실제 요청도 이 클라우드의 읽기 전용 초기화 오류로 결과를 얻지 못했다. Claude/Gemini/Grok native 프로그램은 여기 설치되지 않았다.

두 프로세스의 기억 공유는 실제지만 두 AI 모델이 작업한 것과 다르다. SSH 원격 설정 생성은 실제지만 원격 연결 시험은 하지 않았다.

### 전체 연결 검증 순서

1. 허가된 쓰기 가능 호스트에 고정 커밋을 설치하고 별도 개인 상태 생성.
2. 사용자 본인의 노션 integration·봇 토큰을 비밀 저장소/보호된 런타임 환경에 주입. 기존 운영 자산이나 다른 세션에서 토큰을 추출하지 않음.
3. 신규 테스트 부모·guild를 명시하고 provision 계획 검토 후 적용. 실제 반환 ID와 권한 확인.
4. 새 테스트 요청 한 개 → 모델 응답 → 노션 페이지 ID·디스코드 메시지 ID를 각각 확인.
5. 다른 native AI 클라이언트에서 같은 MCP 기억을 읽고 출처를 확인. 일반 웹·앱 전체 대화는 자동 수집하지 않음.
6. 두 번째 기기는 동일 호스트의 SSH stdio에 연결. 별도 로컬 SQLite끼리 동기화된다고 설명하지 않음.
7. 중단·재시작·권한 철회·부분 실패 후 중복 전송 없는지 확인. 최소 48시간 관찰 후 상시 운영 선언.

### 남은 개발

- 노션 DB·뷰 템플릿과 DB 명령 수신.
- OAuth·OS별 supervisor 설치, 개인 원장 보관기간/삭제 정책, 대형 큐 제어.
- Gemini/Grok 실행 어댑터는 공식 기능과 도구 경계 검증 후 추가.
- provisioning의 unknown을 실제 리소스와 대조하여 복구하는 운영자 도구.

실제 외부 성공을 주장할 때는 대상 ID·반환 receipt·실행한 버전·검증 시각을 남긴다. 승인·로그인·실연결과 구현 코드는 별도 상태로 기록한다.


### v0.3 후속 · KST

#### 2026-12-05 · macOS 로컬 실검증

- 작업 브랜치 `codex/anda-local-verification`, 기준 커밋 `a18be99`. 셸의 GitHub DNS 조회가 실패하여 GitHub 연결 도구로 동일한 Git 객체를 검증한 뒤 로컬 얕은 체크아웃을 만들었다. 12월 5일 로컬 작업 커밋을 `main`에 fast-forward로 통합했다.
- 런타임과 회귀 검증은 `runtime/anda/engine.py`, `runtime/anda/relay.py`, `scripts/verify_live.py`, `tests/test_relay.py`에 있다. 사용 흐름과 증거는 `SKILL.md`, `references/live-acceptance.ko.md`, `VERIFICATION-RELAY.md`에 있으며, 패키지 해시와 작업 문서는 `MANIFEST.json`, `_docs/00-goals.md`, `_docs/01-design.md`, `_docs/02-architecture.md`, `_docs/03-workplan.md`에 갱신했다.
- Python 3.12.14에서 `python3 -B -m unittest discover -s tests -q` 111개 및 `python3 -B scripts/check_release.py` 56개 파일 통과. 격리한 설치본에서 `scripts/smoke.py`, CLI 훅 입력, SQLite 중복 제거와 MCP 커서·프로젝트 범위 검증도 통과했다. 스킬 프런트매터는 PyYAML이 없어 macOS Psych 파서를 사용해 공식 검증 로직으로 확인했다.
- 외부 서비스 수신증 회귀 검증에는 합성 REST 응답을 사용했다. 이 Mac의 승인된 비공개 테스트 대상과 ANDA 커넥터 자격 증명이 없어 Notion·Discord 실수신증과 실제 키체인 조회는 미검증이다. Codex CLI는 생성된 MCP 설정을 읽었고, App Server의 초기화는 관리 환경의 권한 오류로 막혔다.
- 재개할 때 Git 상태를 먼저 확인하고, [실제 왕복 검증](live-acceptance.ko.md)에 따라 승인된 테스트 범위에서 `doctor --live`부터 실행한다. 읽기 확인 후 허용된 합성 요청 1건을 처리하고 `scripts/verify_live.py`로 응답 수신증을 대조한다.

