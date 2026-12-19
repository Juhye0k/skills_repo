---
name: pr-walkthrough
description: >-
  Author reviewer-friendly GitHub Pull Request descriptions from local branch diffs
  so first-time reviewers understand not just what changed, but why. Generates a
  one-line summary, Before vs After problem-solution comparison, design alternatives
  and trade-offs, Mermaid flow diagrams, and a 3-tier (LOW/MEDIUM/HIGH) reviewer
  guide aligned with pr-review-gate. Use when writing or polishing a PR description.
  Do NOT use for pre-coding RFC/ADR design docs (use design-doc) or automated risk
  scoring and merge gating (use pr-review-gate).
---

# PR Walkthrough (`pr-walkthrough`)

내가 작업한 브랜치의 변경 사항을 **이 PR을 처음 보는 리뷰어도 별도 설명 없이 "무엇이 문제였고, 왜 이 방식을 골랐으며, 어떤 순서로 어디를 집중해 리뷰하면 되는지" 단번에 파악할 수 있는 PR 본문**으로 정리하는 스킬이다.

> **핵심 서사 축**: `개요(Before vs After 비교) → 흐름(Mermaid) → 주요 변경 · 대안과 트레이드오프 → 3단계 연계 리뷰어 가이드 → 검증`

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: PR 성격에 맞는 `formats/` **1개** + `outputs/` **1개**만 읽는다.
2. **비선택 파일 금지**: `README.md`와 해당하지 않는 `formats/*.md`, `outputs/*.md`는 읽지 않는다.
3. **사실 기반 작성 (No Guessing)**: 반드시 `git diff BASE...HEAD`, 변경 파일 목록, 최근 커밋 로그를 먼저 읽고 작성한다. 확인되지 않은 수치·테스트 결과·위험 점수는 지어내지 않는다.
4. **불친절한 과도 압축 금지 (Zero-Context Readability)**:
   - 내부 개념·고유 용어·숫자(예: `보조 테이블 5개`, `읽기 승인`, `500ms`)는 **무엇이고 왜 필요한지** 처음 보는 리뷰어 기준으로 반드시 풀어쓴다.
5. **위험도 3단계(`pr-review-gate`) 연계 리뷰 가이드**:
   - `pr-review-gate`의 3단계(`🟢 LOW` / `🟠 MEDIUM` / `🔴 HIGH`)에 맞춰 리뷰어의 검토 강도와 집중 포인트를 안내한다. *(실제 위험 점수는 추정하지 않고, 변경 성격에 따른 권장 리뷰 깊이로 안내한다.)*
   - **`🟢 LOW` (문서·설정·테스트·단순 수정)**: 30초 빠른 확인 — 의도 일치 & CI 통과 중심
   - **`🟠 MEDIUM` (일반 기능·설정 분기·중규모 수정)**: Before/After + 트레이드오프 + 경계값·예외 처리 확인
   - **`🔴 HIGH` (결제·인증·DB 스키마·동시성·장애 대응·대형 전환)**: 집중 검토 — ① 트레이드오프·장애/롤백 먼저 확인 → ② 핵심 파일 읽기 순서대로 정합성·락 검증 → ③ 리뷰 요청 질문 점검
6. **기존 PR 템플릿 존중**: `.github/pull_request_template.md`가 있으면 기존 섹션 틀(`개요`, `주요 변경 사항`, `검증/스크린샷`)을 유지하면서 본 스킬 구조를 자연스럽게 통합한다.

---

## Step 1. 변경 컨텍스트 수집

- `git diff --stat BASE...HEAD` 및 핵심 클래스·스키마·설정·테스트 diff 확인
- `git log --oneline BASE..HEAD`로 설계 의도·선행/후속 PR 관계 확인
- `.github/pull_request_template.md` 유무 확인

---

## Step 2. PR 성격별 Format 선택 (`formats/` — 1개만 로드)

| PR 성격 | 대표 예시 | 읽을 파일 |
| :--- | :--- | :--- |
| **신규 기능 · 아키텍처 전환 (기본값)** | 새 기능, DB/캐시/비동기 전환, 동시성·트랜잭션·장애 대응 설계 | [formats/feature-arch.md](./formats/feature-arch.md) |
| **버그 수정 · 장애 대응** | 회귀 버그 수정, 동시성/경계값 오류 패치, 긴급 핫픽스 | [formats/bugfix-hotfix.md](./formats/bugfix-hotfix.md) |
| **리팩터링 · CI · 설정 · 인프라** | 코드 구조 정리, GitHub Actions/스킬 추가, 빌드·설정·연결 변경 | [formats/refactor-chore.md](./formats/refactor-chore.md) |

---

## Step 3. Output 선택 (`outputs/` — 1개만 로드)

| 조건 | 트리거 표현 예시 | 읽을 파일 |
| :--- | :--- | :--- |
| **기본값 (GitHub PR 본문)** | "PR 본문 써줘", "PR 설명 정리해줘", "리뷰하기 쉽게 정리" | [outputs/github-pr-md.md](./outputs/github-pr-md.md) |
| 인터랙티브 HTML 리뷰 보드 | "HTML로 시각화해줘", "인터랙티브 리뷰 보드로 만들어줘" | [outputs/interactive-html.md](./outputs/interactive-html.md) |

---

## Quality Gate (출력 전 자체 점검)

- [ ] **개요**에 `Before(문제)` vs `After(해결)` 비교가 한눈에 들어오는가?
- [ ] **주요 변경 사항**에 `고려한 대안`과 `감수한 트레이드오프(+ 보완책)`가 구체적으로 드러나는가?
- [ ] **리뷰어 가이드**가 위험도 3단계(`🟢 LOW / 🟠 MEDIUM / 🔴 HIGH`)에 맞춰 추천 리뷰 순서와 주의 깊게 볼 지점을 짚어주는가?
- [ ] 내부 용어·테이블·수치를 맥락 없는 리뷰어도 이해할 수 있게 풀어썼는가?
