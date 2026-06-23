---
name: loop-engineering
description: 자율 반복 작업 루프(ralph-loop, ulw-loop)를 최적으로 설정·운용하는 방법론. Ralph 패턴 원리, 실패 모드, 회로차단기 계층화, ralph vs ulw 결정, harness 연동을 다룬다. 루프를 시작하거나 설계할 때, 루프가 무한히 도는 것을 막고 싶을 때 사용한다.
---

# loop-engineering — 자율 루프 방법론

루프 엔지니어링 = AI 에이전트를 완료까지 자율 반복시키는 루프를 안전·효율적으로 설정·운용하는 것. Geoffrey Huntley의 Ralph 패턴("Ralph is a Bash loop")과 산업 실패 연구를 기반으로 한다. 핵심 한 줄: **"CI/CD 파이프라인인데 빌드 단계가 언어모델인 것."**

## 트리거
- /ralph-loop 또는 /ulw-loop 시작을 고려 중
- 루프가 무한히 도는 것을 막고 싶을 때
- 루프 환경(harness)과 루프 실행을 연동하려 할 때

## 1. Ralph 패턴 3대 불가결 원리

```mermaid
flowchart LR
    START["루프 시작"] --> ITER["단일 반복"]
    ITER --> FRESH["1. fresh context<br/>(매번 초기화)"]
    FRESH --> READ["2. 디스크에서 상태 읽기<br/>PLAN + git + 테스트 결과"]
    READ --> DO["3. 한 작업 수행"]
    DO --> VERIFY["4. backpressure 검증<br/>(테스트/빌드/lint)"]
    VERIFY --> COMMIT["5. 통과 시 커밋"]
    COMMIT --> PROMISE{완료 신호?}
    PROMISE -->|아니오| ITER
    PROMISE -->|예| DONE["루프 종료"]
    PROMISE -->|max 도달| STOP["회로차단"]
```

1. **상태는 디스크에, 컨텍스트에는 두지 않는다** — 진행상황은 PLAN 파일·git·테스트 결과가 담당. 대화 기록에 쌓지 않는다.
2. **반복당 한 작업** — "한 작업 + 리팩터 살짝"이 아니다. 계획에서 가장 중요한 하나만.
3. **backpressure가 품질을 지킨다** — 테스트/빌드/lint가 통과해야 커밋. 못 통과하면 다음 반복에서 자가치유.

## 2. 왜 fresh context인가 (회피할 부패)
| 현상 | 데이터 |
|------|--------|
| 컨텍스트 부패 | 20-40% 지나면 지시 준수 급락 ("dumb zone") |
| 단계별 망각 | 단계당 ~2% 맥락 유실. 50단계 후 원지시 <36% 접근 |
| 압축 건망증 | 컨텍스트 압축 시 핵심 제약이 삭제됨 |
| 비용 폭발 | 5단계 3배, 50단계 30배, 200단계 100배 비용 |

→ `--strategy=reset`이 정답. `continue`/`resume`은 fresh-context 보장을 깨뜨려 Ralph 존재 이유를 없앤다.

## 3. 필수 회피: 실패 모드
```mermaid
flowchart TD
    LOOP["자율 루프"] --> F1["무한 루프<br/>상한 없음 = 비용 화재"]
    LOOP --> F2["범위 creep<br/>성공해도 계속 일함"]
    LOOP --> F3["yak-shaving 드리프트<br/>장애→장애→원임무 망각"]
    LOOP --> F4["회귀 진동<br/>같은 edit/test/fail 반복"]
    LOOP --> F5["거짓 완료 선언<br/>7.8% 가짜 '통과'"]
```

| 실패 | 방어 |
|------|------|
| 무한 루프 | `--max-iterations` 필수 (회로차단기) |
| 범위 creep | 명시적 promise + "안 할 것" 범위 |
| 회귀 진동 | 같은 실패 3회 → 정지 (debug-methodically 스킬이 처리) |
| 거짓 완료 | 외부 검증 (ulw-loop의 Oracle 검증). 자가 인증 금지 |

## 4. 최적 설정: 회로차단기 계층화
단일 방어는 우회된다. 계층으로 쌓는다:
| 계층 | 설정 | 권장값 |
|------|------|--------|
| 반복 상한 | `--max-iterations` | 프로덕션 코드 15-25, 그린필드/테스트 좋으면 50-100 |
| 완료 신호 | `--completion-promise` | 명확한 문자열 (기본 "DONE") |
| fresh context | `--strategy=reset` | 항상 reset |
| backpressure | 테스트/빌드/lint 게이트 | harness/commands.md에 명시 |
| 검증 | 외부 검증자 | 고위험은 ulw-loop (Oracle 검증) |

가장 큰 신뢰성 업그레이드: **two-phase** — PLANNING(계획 생성)과 BUILDING(구현) 분리. 루프는 구현만.

## 5. ralph vs ulw 결정
| | `/ralph-loop` | `/ulw-loop` |
|---|---------------|-------------|
| 완료 조건 | promise 출력 | **Oracle 검증 통과** |
| 반복 한계 | 100 (조정 가능) | 500 |
| 신뢰도 | 보통 (자가 선언) | **높음 (외부 검증)** |
| 용도 | 기계적·테스트 좋은 작업 | 고위험·되돌릴 수 없는 작업 |

- **ralph-loop**: 요구사항 명확 + 자동 검증(테스트) 있는 기계적 작업
- **ulw-loop**: 프로덕션·보안·되돌릴 수 없는 작업 (자가 선언 7.8% 오탐 → Oracle 검증이 방어)

## 6. 최적 명령어 템플릿
```
/ralph-loop "작업 설명. 완료 조건: [검증 가능한 조건].
범위: 할 것 / 안 할 것.
테스트 통과 후에만 커밋.
완료 시 <promise>DONE</promise> 출력." --max-iterations 30 --strategy reset
```

## 7. harness와 루프는 한 몸
```mermaid
flowchart LR
    subgraph HE["harness (정적 환경)"]
        H1["commands.md<br/>backpressure 명령"]
        H2["gotchas.md<br/>절대 금지 가드레일"]
        H3["workflow.md<br/>루프 사용 정책"]
    end
    subgraph LE["루프 (동적 실행)"]
        L1["반복·검증·회로차단"]
    end
    HE --> ENV["루프 운용 환경"]
    LE --> ENV
```
- harness의 commands.md/gotchas.md/workflow.md = 루프의 운용 환경 (정적)
- 이 스킬 = 루프의 실행 방법론 (동적, 온디맨드)
- harness가 잘 되어 있을수록 루프가 안전하다.

## 8. 완료 전 체크리스트
1. 요구사항 명확? — 모호하면 spec-before-code로 먼저 명확화
2. backpressure 존재? — commands.md에 테스트/빌드 명령 있어야 자가치유 가능
3. 전략 reset? — fresh context가 Ralph 존재 이유
4. max-iterations 설정? — 없는 루프는 비용 화재
5. 위험도에 맞는 루프? — 보통 ralph, 고위험 ulw
6. 완료 조건 검증 가능? — "테스트 통과"지 "깨끗하게"가 아님
7. harness 동기화? — gotchas/commands가 루프 안전망

## 언제 쓰지 말 것
- 요구사항 모호 → spec-before-code 먼저
- 단일 큰 설계 결정 필요 → 루프는 설계를 안 함
- 자동 검증 수단 없음 → backpressure 없으면 품질 무보장
- 아주 작은 변경 → 루프 오버헤드가 더 큼
