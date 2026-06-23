# opencode 글로벌 설정

opencode 세션 전반에 적용되는 글로벌 지시사항(`AGENTS.md`)과 스킬(`skills/`)을 관리하는 저장소. 새 프로젝트에서 `/init`을 실행하면 이 키트가 프로젝트 지식 베이스를 자동으로 구축한다.

## 구성

```mermaid
flowchart LR
    R["이 repo"] --> A["AGENTS.md<br/>글로벌 지시사항<br/>(항상 로드)"]
    R --> S["skills/<br/>(온디맨드)"]
    S --> KB["지식 베이스 계층"]
    S --> MM["작업 방법론 계층"]
    S --> QA["품질 감사 계층"]
    KB --> S1["init-project<br/>/init 실행 절차"]
    KB --> S2["maintain-harness<br/>harness 유지보수"]
    MM --> S3["spec-before-code<br/>요구사항 명확화"]
    MM --> S4["debug-methodically<br/>체계적 디버깅"]
    MM --> S6["loop-engineering<br/>자율 루프 방법론"]
    QA --> S5["audit-instructions<br/>지시체계 감사"]
    A -. "심볼릭링크" .-> G["~/.config/opencode/"]
    S -. "심볼릭링크" .-> G
    G --> SES["모든 opencode 세션에 적용"]
```

| 구성 요소 | 역할 |
|-----------|------|
| `AGENTS.md` | 모든 세션에 항상 로드. 언어 규칙·리서치/검증 원칙·/init 산출물 구조 요약·스킬 포인터 |
| `skills/init-project` | /init 요청 시 로드. 조사→유형판별→harness/+목차+프로젝트 스킬 생성 전체 절차 |
| `skills/maintain-harness` | 프로젝트 변경 시 harness/ 파일과 AGENTS.md 목차 동기화 절차 |
| `skills/spec-before-code` | 코딩 전 요구사항 명확화. 모호한 요청을 한 번에 한 질문씩 인터뷰 |
| `skills/debug-methodically` | 체계적 디버깅 5단계. 산탄식 금지, 3회 실패 시 Oracle 상향 |
| `skills/loop-engineering` | 자율 반복 루프(ralph/ulw) 최적 설정·운용. 실패 모드·회로차단기·harness 연동 |
| `skills/audit-instructions` | AGENTS.md·harness/·스킬 자체 품질 감사(중복·모순·누락·과잉·추측) |

역할 분리: `AGENTS.md`(항상 로드, 가벼운 원칙) ↔ `skills/`(온디맨드, 무거운 상세 절차).

## 설치 (새 환경)

이 repo를 글로벌 설정으로 인식시킨다. 심볼릭링크로 연결한다. repo가 원본(git 관리), `~/.config/opencode/`가 링크.

```bash
REPO=/home/mingyu/workspace/persnal/opencode  # 이 repo 경로

# 1. AGENTS.md 연결
rm -f ~/.config/opencode/AGENTS.md
ln -s "$REPO/AGENTS.md" ~/.config/opencode/AGENTS.md

# 2. skills/ 연결 (기존 디렉토리/링크 제거 후)
rm -rf ~/.config/opencode/skills
ln -s "$REPO/skills" ~/.config/opencode/skills
```

이후 repo 내용을 수정하면 글로벌 설정에 즉시 반영된다. 스킬을 새로 추가할 때도 repo의 `skills/`에 만들기만 하면 자동 인식된다.

## 사용법: 새 프로젝트 초기화

새 프로젝트 디렉토리에서 opencode를 열고 아래 프롬프트를 복사해 붙여넣는다.

```
이 프로젝트를 /init으로 초기화한다.

글로벌 AGENTS.md의 /init 규약과 init-project 스킬을 따라 다음을 생성하라:
1. AGENTS.md (목차 전용)
2. harness/ 폴더 (모든 실제 내용)
3. .opencode/skills/ (조사 기반 프로젝트 스킬 1-3개)

원칙: 한국어 산출, 이모지 금지, 구조는 mermaid, 리서치 우선, 산출 전 검수.
```

opencode이 프로젝트를 조사한 뒤 유형(application/document)을 판별하고, 그에 맞는 지식 베이스를 자동 생성한다. 상세 절차는 `init-project` 스킬에 정의되어 있다.

## 사용법: 루프 엔지니어링

에이전트가 완료까지 스스로 반복 작업하는 자율 루프. `/init`으로 초기화한 프로젝트에서 쓴다(application/document 모두). 두 종류가 있다.

### 사전 조건: oh-my-openagent

루프 명령은 oh-my-openagent 플러그인이 제공한다. 설치 확인:
```bash
# 1. 플러그인 선언 확인 — 이 항목이 있어야 함
grep plugin ~/.config/opencode/opencode.json
# 기대 출력: "plugin": ["oh-my-openagent@latest"]
```
선언이 없으면 `~/.config/opencode/opencode.json`에 추가 후 opencode 재시작(opencode가 npm에서 자동 설치).
```json
{
  "plugin": ["oh-my-openagent@latest"]
}
```
설치 확인: opencode를 시작해 `/ralph-loop`, `/ulw-loop` 명령이 자동완성에 보이면 OK.

### 두 가지 루프
| 명령 | 완료 조건 | 용도 |
|------|-----------|------|
| `/ralph-loop` | 에이전트가 완료 판단(`<promise>` 출력) | backpressure(테스트/검증) 있는 일반 작업 |
| `/ulw-loop` | Oracle 검증 통과해야 완료 | 고위험·되돌릴 수 없는 작업 |

공통 필수 규칙:
- `--strategy=reset` — 매 반복 fresh context(디스크에서 상태를 읽음)
- `--max-iterations` — 상한 필수(없으면 비용 화재)
- 완료 조건은 검증 가능하게("테스트 통과" / "검증된 출처로 커버". "깨끗하게"는 X)

### 예제 1 — ralph-loop (일반 자율 루프, code-loop)

상황: 로그인 폼에 이메일 유효성 검사 추가. 테스트가 backpressure.
```
/ralph-loop "로그인 폼(src/Login.tsx)에 이메일 유효성 검사 추가.
완료 조건: npm test 통과, 잘못된 입력 시 에러 메시지 표시.
범위: Login.tsx와 테스트만. 다른 파일 건드리지 말 것.
테스트 통과 후에만 커밋. 완료 시 <promise>DONE</promise> 출력." --max-iterations 20 --strategy reset
```
동작: 코드 수정 → 테스트 실행 → 실패하면 다음 반복에서 수정 → 통과 시 커밋 → 완료 판단 시 종료. 최대 20회.

### 예제 2 — ulw-loop (Oracle 검증 루프, 고위험 code-loop)

상황: 인증 로직 리팩터링. 되돌리기 어려워 Oracle 교차 검증이 필요.
```
/ulw-loop "JWT 인증을 리프레시 토큰 회전 방식으로 리팩터.
완료 조건: npm test 통과 + 기존 세션이 리프레시 후에도 유효.
범위: src/auth/만. DB 스키마 변경 금지.
완료 시 <promise>DONE</promise> 출력." --max-iterations 15 --strategy reset
```
동작: ralph처럼 반복하지만 "완료" 선언해도 **Oracle이 회의적으로 검증**, 통과해야 종료. 거짓 완료(자가 선언 7.8% 오탐)를 방어.

### document 프로젝트에서 (research/doc-loop)
완료 조건과 backpressure가 다르다:
```
/ralph-loop "문서 섹션(API 가이드) 작성. 완료 조건: 주제를 검증된 공식 문서로 커버.
각 주장은 출처 인용, 신선도(최근 자료 우선). 팩트 체크 통과 후에만 갱신.
완료 시 <promise>DONE</promise> 출력." --max-iterations 25 --strategy reset
```

루프 아키타입 표·실패 모드·회로차단기 계층화·완료 전 체크리스트는 `loop-engineering` 스킬을 로드할 것.
