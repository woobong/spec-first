# Spec First

**코드 전에 스펙을 작성하고, 그 스펙을 AI의 행동 제약으로 사용한다.**

TDD가 "테스트 먼저"라면, Spec First는 "스펙 먼저"다. AI에게 "이 스펙을 벗어나지 마"라고 제약을 걸면 hallucination이 급격히 줄어든다.

## 문제

AI에게 기능 구현을 맡기면:
- API 구조를 **hallucinate** 해서 설계와 다르게 만든다
- 구현이 복잡해지면 요구사항에서 **벗어난다**
- 문서가 크면 **무시하거나 빠뜨린다**
- 개발 중 스펙이 바뀌면 **동기화가 깨진다**

## 해결

Spec First는 **4-Phase 워크플로우**로 요구사항을 구조화된 문서로 만들고, 그 문서를 AI의 **절대 제약**으로 사용한다.

```
Phase 1: The "What"      → 용어 사전 + FUNC 분할 + 의존성 그래프 + 기능 명세서
Phase 2: The "Contract"   → API 스펙(OpenAPI) + ERD(DDL) + 아키텍처
Phase 3: The "Logic"      → 시퀀스 다이어그램 + 테스트 케이스(GWT)
Phase 4: The "TODO"       → 체크리스트 (스펙 + 구현)
```

### 핵심 패턴: Contract as Constraint

```markdown
## AI 작업 지시

### 절대 제약 (위반 불가)
1. API 스펙: api-spec.yaml ← 이 인터페이스를 정확히 따를 것
2. 테스트 케이스: test-cases.md ← 모든 케이스 통과 필수
3. ERD: erd.sql ← 테이블 구조 변경 불가

### 참고 문서
- 기능 명세서: FUNC-001.md
- 체크리스트: impl-checklist.md (순서대로 진행, 항목마다 체크)
```

## 주요 기능

### 의존성 기반 FUNC 분할
기능을 독립적으로 위임 가능한 단위로 분할하고, 명시적 의존성 그래프를 작성한다. AI 병렬 작업이 가능해지고 cross-feature hallucination을 방지한다.

```
FUNC-001: 사용자 CRUD        (의존성: 없음)     ┐
FUNC-003: 상품 CRUD          (의존성: 없음)     ┤ Round 1 (병렬)
FUNC-002: 인증               (의존성: FUNC-001) ┐
FUNC-004: 주문 생성           (의존성: 001, 003) ┤ Round 2 (병렬)
FUNC-005: 결제               (의존성: FUNC-004) ┘ Round 3
```

### 스펙 변경 로그 (Anti-Desync)
개발 중 스펙이 바뀌면 원본을 다시 쓰지 않고, changelog에 추가한다. AI는 "원본 + 변경 로그"를 합쳐 현재 유효한 스펙을 판단한다.

### 문서 분할 (Anti-Hallucination)
큰 문서는 AI가 무시하거나 hallucinate한다. 분할 기준:

| 문서 유형 | 분할 시점 |
|----------|----------|
| 기능 명세서 | 3개 기능 초과 |
| API 명세서 | 10개 엔드포인트 초과 |
| 테스트 케이스 | 20개 케이스 초과 |
| ERD | 10개 테이블 초과 |

### 규모별 선택 가이드

| 규모 | 권장 Phase | 예시 |
|------|-----------|------|
| 소 (1-2h) | Phase 2만 | 단순 CRUD API |
| 중 (1-2d) | Phase 1 + 2 + 3 | 결제 연동, 인증 시스템 |
| 대 (1w+) | 전체 Phase | 새 도메인 서비스 |

## 설치

### 마켓플레이스 (권장)

```shell
# 마켓플레이스 추가
/plugin marketplace add woobong/spec-first

# 플러그인 설치
/plugin install spec-first@spec-first-marketplace
```

### GitHub에서 직접 설치

```shell
/plugin install-from-github woobong/spec-first
```

### 수동 설치

```bash
git clone https://github.com/woobong/spec-first.git
cp -r spec-first/skills/spec-first ~/.claude/skills/spec-first
cp -r spec-first/templates ~/.claude/skills/spec-first/templates
```

Claude Code에서 사용:
```
/spec-first
```

### Claude Code 없이 사용

템플릿은 어떤 AI 코딩 도구(Cursor, Copilot 등)에서든 활용 가능:

1. `templates/`를 프로젝트에 복사
2. `skills/spec-first/SKILL.md`의 4-Phase 워크플로우를 따라 진행
3. 완성된 스펙 문서를 AI 프롬프트의 제약으로 사용

## 템플릿

| 템플릿 | 용도 |
|--------|------|
| `functional-spec.md` | 기능 명세서 (입력/출력/규칙) |
| `openapi.yaml` | OpenAPI 3.0 API 스펙 |
| `test-cases.md` | Given-When-Then 테스트 케이스 |
| `spec-checklist.md` | 스펙 문서 완성도 추적 |
| `impl-checklist.md` | AI 구현 추적 + 재점검 강제 |
| `changelog.md` | 스펙 변경 추적 (원본 보존) |

## 예시

[`examples/todo-api/`](examples/todo-api/)에서 전체 스펙 세트를 확인할 수 있다.

## 기여

이슈 등록이나 PR을 환영합니다!

## 라이선스

[MIT](LICENSE)

---

[English README](README.md)
