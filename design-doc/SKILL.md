---
name: design-doc
description: >-
  Structured RFC and ADR design document authoring, summarizing, and reviewing skill.
  Use when the user asks to write a technical design doc (RFC/ADR) for a new feature
  or architecture change, compare technical alternatives with trade-offs (scalability,
  maintainability, availability), or summarize and review an existing design document.
  Do NOT use for general CS concept studying, interview Q&A, or writing production code
  directly without a design request.
---

# Design Doc (`design-doc`)

프로젝트 신규 기능·아키텍처의 **RFC · ADR 설계 문서를 작성하거나, 기존 설계 문서를 요약·리뷰**하는 스킬이다.

> **읽는 사람이 궁금한 3가지**: ① 무슨 문제인가 · ② 무엇으로 정했나 · ③ 왜 다른 안은 아닌가

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: 매 요청마다 `formats/`에서 **정확히 1개**, `outputs/`에서 **정확히 1개**만 읽는다.
2. **비선택 파일 금지**: `README.md`와 이번 요청에 해당하지 않는 `formats/*.md`, `outputs/*.md`는 읽지 않는다.
3. **정직한 트레이드오프**: 좋은 점만 나열하지 않는다. 선택한 안이 포기하는 것과 운영·유지보수 비용을 반드시 함께 적는다.
4. **상태 동사 규칙**: 한 줄 요약의 동사는 문서의 현재 상태를 드러낸다 — **`제안했다`**(검토 중) · **`정했다`**(채택 확정) · **`접었다`**(폐기/보류).
5. **사실 경계**: 기존 문서 요약·리뷰 시 문서에 없는 내용은 지어내지 않고 `[미기재]`로 표기한다. 새 문서 작성 시 불확실한 가정은 `열린 질문`에 남긴다.

---

## Step 1. Format 선택 (`formats/` — 1개만 로드)

| 작업 성격 | 트리거 상황 예시 | 읽을 파일 |
| :--- | :--- | :--- |
| **RFC 작성 (기본값)** | 새 기능·시스템 설계서 작성, 아키텍처 제안, 확장성·가용성 검토 | [formats/rfc.md](./formats/rfc.md) |
| **ADR 작성** | 단일 기술 의사결정 기록 ("A vs B 결정 정리", "ADR 써줘") | [formats/adr.md](./formats/adr.md) |
| **기존 설계서 요약 · 리뷰** | 기존 RFC/설계 문서 요약, 빈틈·트레이드오프·롤백 누락 점검 | [formats/review-summary.md](./formats/review-summary.md) |

---

## Step 2. Output 선택 (`outputs/` — 1개만 로드)

별도 요청이 없으면 **기본값(`markdown-doc.md`)** 을 사용한다. 명시적 요청이 있을 때만 분기한다.

| 조건 | 트리거 표현 예시 | 읽을 파일 |
| :--- | :--- | :--- |
| **기본값 (별도 지정 없음)** | "설계 문서 써줘", "RFC 작성", "ADR 정리", "요약해줘" | [outputs/markdown-doc.md](./outputs/markdown-doc.md) |
| 인터랙티브 리뷰 보드 | "HTML로 시각화", "팀 공유용 웹페이지", "인터랙티브 보드" | [outputs/interactive-html.md](./outputs/interactive-html.md) |
| 리뷰 미팅 체크리스트 | "리뷰 체크리스트", "반론 뽑아줘", "회의 안건으로 정리" | [outputs/review-checklist.md](./outputs/review-checklist.md) |

---

## Step 3. 깊이(Depth) 선택 — 점진적 12칸 구조

별도 지정이 없으면 **`detailed`(자세히)** 를 적용한다.

- **`brief` (간단히 — 5칸)**: "짧게", "핵심만", "요약만" → 1~5번 칸만 작성
- **`detailed` (자세히 — 9칸, 기본값)**: 일반 작성·리뷰 → 1~9번 칸 작성
- **`deep` (아주 자세히 — 12칸)**: "구현 직전", "배포·롤백까지", "상세 설계" → 1~12번 칸 전부 작성

---

## Quality Gate (출력 전 점검)

- [ ] `한 줄 요약`이 상태 동사(`제안했다` · `정했다` · `접었다`)로 끝나는가?
- [ ] `고른 안과 버린 안`에 이유 한 줄씩이 있고, `트레이드오프`에 단점·포기한 것이 빠지지 않았는가?
- [ ] `대안 비교` 표가 확장성·유지보수성·가용성 등 동일한 기준으로 대안을 비교했는가?
- [ ] 선택한 깊이(`brief` / `detailed` / `deep`)의 필수 칸을 순서대로 채웠는가?
