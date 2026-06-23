---
name: init-project
description: /init 요청 시 로드한다. 프로젝트를 조사하고 유형(application/document)을 판별한 뒤, AGENTS.md(목차 전용) + harness/ 폴더 + 프로젝트 스킬(.opencode/skills/)을 생성하는 전체 초기화 절차를 실행한다. 한국어 산출, 이모지 금지, 구조는 mermaid.
---

# init-project — 프로젝트 초기화 절차

이 스킬은 `/init` 요청 시 실행되는 상세 절차를 담는다. 글로벌 AGENTS.md는 핵심 원칙(리서치 우선·산출 전 검수)과 산출물 구조 요약만 제공하고, 실행 상세는 이 스킬에 있다.

목표: 프로젝트를 처음 접하는 에이전트가 실수 없이 빠르게 올라가도록 하는 지식 베이스를 구축한다.

## 1. 조사 순서 (신호도가 높은 것부터)
1. `README*`, 루트 manifest, workspace 설정, lockfile, `opencode.json`
2. build / test / lint / formatter / typecheck / codegen 설정
3. CI 워크플로, pre-commit, task runner 설정
4. 기존 지시 파일(`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/`, `.cursorrules`, `.github/copilot-instructions.md`)
5. 설정과 문서만으로 구조가 안 보이면, 시스템 연결을 설명하는 대표 진입점 파일 소수를 직접 읽는다. 무작위 leaf 파일은 피한다.

추출 우선순위: 정확한 개발 명령(특히 비자명한 것) / 단일 테스트·단일 패키지 검증 방법 / 명령 의존 순서 / 모노레포·패키지 경계와 실제 진입점 / 프레임워크 특이점(생성 코드·마이그레이션·코드젠·빌드 산출물·특수 환경 로딩) / 기본값과 다른 규칙 / 테스트 특이점(fixtures, 통합 테스트 전제조건, snapshot, 필수 서비스) / 기존 지시 파일에서 보존할 가치가 있는 제약.

## 2. 프로젝트 유형 판별
- **application**: manifest(`package.json`, `go.mod`, `Cargo.toml`, `pyproject.toml` 등) 또는 소스 진입점이 존재.
- **document**: 마크다운·문서 중심, 정적 사이트 생성기(docusaurus, mkdocs, hugo 등), 또는 별도 manifest 없이 문서만 존재.
- 두 유형 모두 `harness/` 폴더와 프로젝트 스킬을 생성한다. 파일 내용은 유형에 맞게 채운다.

## 3. 산출물 구조
초기화가 끝나면 프로젝트 루트에 반드시 세 가지가 존재해야 한다:

```mermaid
flowchart TD
    ROOT["프로젝트 루트"] --> A["AGENTS.md<br/>목차 전용 (본문 없음)"]
    ROOT --> H["harness/<br/>모든 실제 내용"]
    ROOT --> S[".opencode/skills/<br/>조사 기반 프로젝트 스킬 1-3개"]
```

## 4. harness/ 파일 규격

핵심 파일 (항상 생성, 단 실질적 내용이 없으면 생성하지 않고 목차에서도 뺀다):

| 파일 | 내용 | application일 때 | document일 때 |
|------|------|------------------|---------------|
| `overview.md` | 프로젝트 정체성, 목적, 핵심 기술/도구, 범위 | 스택, 런타임, 버전 | 문서 종류, 독자, 목적 |
| `structure.md` | 디렉토리 트리(mermaid `graph`) + 최상위 디렉토리/파일의 비자명한 역할 + 주요 진입점 | 엔트리포인트, 패키지 경계, 모듈 소유권 | 문서 조직/색인 구조, 주요 문서 |
| `commands.md` | 모든 개발/빌드/실행 명령어 + 단일 테스트·단일 패키지 실행법 + 의존 순서 | build/test/lint/run 전체 | 문서 빌드·프리뷰 명령(있으면) |
| `conventions.md` | 언어/프레임워크 기본값과 다른 규칙만 | 코드 스타일, 네이밍, 패턴, 에러 처리 | 글쓰기 스타일, 용어집, 톤, 문서 템플릿 |
| `workflow.md` | 이 프로젝트에서 작업이 일어나는 방식 + 루프 사용 정책(언제 ralph vs ulw, max-iterations 근거, 루프 프롬프트 관례). 루프 환경은 commands.md(backpressure)·gotchas.md(가드레일)와 함께 이 파일이 완성 | 테스트/검토/배포 흐름, CI 특이점 | 리뷰/게시 흐름, 버전 관리 |
| `gotchas.md` | 함정, 환경 특이점, 비자명한 제약. `## 절대 금지` 하위섹션에 hard boundaries(secrets, 수정불가 파일, 되돌릴 수 없는 명령 등)를 분리 | 동일 | 동일 |

조건부 파일 (해당할 때만 생성):
- `architecture.md` — 구조 다이어그램. C4 단계: System Context(필수) → Container(권장) → Component(복잡 시). 가치를 더하는 단계만(mermaid). 데이터 흐름, 프레임워크 특이점, 생성 코드·마이그레이션·코드젠 산출물 위치. 단순 프로젝트·document는 생략. **구조="무엇" 담당.**
- `decisions.md` — 경량 ADR. 중요 아키텍처 결정이 2개 이상일 때. 각 결정: 맥락 / 결정 / **결과(트레이드오프)**. architecture.md(구조)와 분리하여 **"왜"만** 담는다. document도 설계 결정이 핵심이면 생성.
- `testing.md` — 비자명한 테스트 설정이 있을 때(fixtures, 통합 테스트 전제조건, mocking, snapshot, 필수 서비스). 프레임워크·단일 테스트 실행·커버리지 요구·테스트 특이점. 단순 프로젝트는 commands.md에 머뭄.

각 파일 작성 규칙:
- 짧은 섹션 + 개조식. 서술형 단락은 최소화.
- 실행 가능한 정보원에서 검증된 사실만. 검증 못 하면 빼거나 "미확인" 표시.
- **what/why 분리 (Diátaxis)**: `overview.md`·`architecture.md`·`decisions.md`는 Explanation(왜/맥락), 나머지는 Reference(사실). 한 파일에 두 성격을 섞지 않는다.
- 제외 대상: 모든 프로젝트에 통하는 일반적 조언 / 긴 튜토리얼 / 파일 트리 전체 덤프 / 언어·프레임워크 기본 규칙 / 추측성 내용.

대형·모노레포 스케일링:
- 도메인이 명확히 분리되면 `harness/<domain>/` 하위디렉토리를 허용한다(예: `harness/frontend/`, `harness/backend/`). 각 하위디렉토리에 핵심 파일 세트를 둘 수 있다.
- AGENTS.md 목차는 중첩 구조로 표현한다. 무리한 분할은 금지 — 한 파일이 커질 때만 분리를 고려한다.

## 5. AGENTS.md(목차) 규격
목차 파일은 아래 형식을 따른다. 본문 내용은 쓰지 않고 `harness/` 참조만:

```
# {프로젝트명} — 지식 베이스

본문 내용은 harness/ 폴더에 있다. 이 파일은 목차만 제공한다.

## 프로젝트 유형
application | document — {한 줄 요약}

## harness/ 목차
| 파일 | 역할 | 언제 읽을지 |
|------|------|-------------|
| overview.md | ... | 프로젝트 시작 시 |
| structure.md | ... | 탐색·수정 전 |
| ... | ... | ... |

## 빠른 참조
- 명령어: harness/commands.md
- 규칙: harness/conventions.md
- 함정: harness/gotchas.md
```

목차는 항상 harness/ 실제 파일 목록과 정확히 일치해야 한다.

## 6. 프로젝트 스킬 생성 규칙
조사 결과를 바탕으로 반복 가능한 워크플로우를 `.opencode/skills/<name>/SKILL.md` 로 인코딩한다. 1-3개 생성하되, 프로젝트에 맞는 것이 없으면 0개도 허용한다(무리하게 만들지 않는다).

스킬 형식 요구사항 (opencode 스킬 규격):
- `name`: 정규식 `^[a-z0-9]+(-[a-z0-9]+)*$` 만족, 폴더명과 일치, 1-64자.
- `description`: 1-1024자. 에이전트가 스킬을 선택할 수 있을 만큼 구체적으로.
- 본문: 이 스킬이 무엇을 하는지, 언제 쓰는지.

유형별 생성 예시 (고정 아님, 조사 결과에 따라):
- application: `dev-workflow`(build/test/lint 통합 실행 절차), `test-check`(단일 테스트/단일 패키지 검증)
- document: `doc-build`(빌드/프리뷰), `doc-lint`(링크/문체 검사)

후보 라이브러리 (프로젝트 성격에 따라 동적 생성 고려):
| 후보 스킬 | 하는 일 | 생성 조건 |
|-----------|--------|-----------|
| `review-security` | OWASP 기반 보안 검토. 인증·입력검증·비밀관리·의존성·권한 | 사용자 입력·인증·데이터 저장·외부 연동을 다루는 application |
| `test-first` | TDD discipline(red-green-refactor, 테스트 피라미드) | 기존 테스트 코드가 있거나 테스트가 핵심인 application |
| `design-api` | 계약 우선 API/모듈 경계 설계(Hyrum's Law, 단일 버전 규칙) | API·공개 인터페이스·모듈 경계가 핵심인 application |
| `review-performance` | 측정 우선 성능 검토(프로파일링, 병목, 안티패턴) | 성능 요구사항이 있거나 성능 회귀 우려가 있는 application |
| `deprecate-migrate` | 사용중단/마이그레이션 패턴(점진적, 좀비 코드 제거) | 레거시 마이그레이션·기능 사용중단이 진행 중인 프로젝트 |

이 후보들은 고정이 아니다. 조사 결과 프로젝트에 맞으면 생성하고, 아니면 생략한다. 본문은 해당 프로젝트의 실제 명령·구조·제약으로 채운다(일반론 복사 금지).

생성 원칙:
- 발견한 비자명한 명령 순서나 전제조건을 스킬 본문에 인코딩한다.
- 일반적이거나 자명한 것은 스킬로 만들지 않는다.

## 7. 기존 AGENTS.md 처리
- 이미 존재하면 검증된 유용한 내용은 보존하고, 헛소리·유효기간 만료 내용은 삭제한다.
- 구조가 이 규격(목차 + harness/ + 프로젝트 스킬)과 다르면 이 규격으로 재구성하고, 기존 내용을 해당 harness/ 파일로 이동한다.
- 맹목 재작성 금지. 기존에서 배울 점이 있으면 반영한다.

## 8. 산출물 검수 (완료 전 필수)
글로벌 AGENTS.md 2.2(산출 전 검수)를 초기화 산출물에도 적용:
- 모든 명령어가 실제로 동작하는지 manifest·스크립트와 대조.
- 구조 설명이 실제 디렉토리와 일치하는지.
- 일반적 조언·추측이 섞이지 않았는지.
- `AGENTS.md`가 목차 전용이고 본문이 `harness/`에 있는지.
- 목차와 harness/ 실제 파일 목록이 일치하는지(하위디렉토리 포함).
- `decisions.md`의 각 결정에 결과(트레이드오프)가 있는지. `architecture.md`(구조)와 `decisions.md`(근거)가 분리되어 있는지.
- `gotchas.md`에 `## 절대 금지` hard boundaries가 있는지(해당 시).
- 프로젝트 스킬의 name이 정규식을 만족하고 description이 1-1024자인지.
