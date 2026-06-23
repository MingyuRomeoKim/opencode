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
