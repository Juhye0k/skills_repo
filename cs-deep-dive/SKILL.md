---
name: cs-deep-dive
description: >-
  Structured backend & CS concept deep-dive and interview-prep skill.
  Use when the user asks to study, deeply understand, compare, visualize, or quiz
  backend/CS topics (data structures, algorithms, distributed system design,
  database internals, OS, networking, runtime).
  Do NOT use for writing/debugging production app code, writing or reviewing
  project RFC/ADR design docs, reviewing PRs/resumes, or simple one-line factual lookups.
---

# CS Deep Dive (`cs-deep-dive`)

백엔드·CS 핵심 개념을 **설명 뼈대(`formats/`)** 와 **결과 모양(`outputs/`)** 의 직교 조합으로 구조화해 학습하는 스킬이다.

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: 매 요청마다 `formats/`에서 **정확히 1개**, `outputs/`에서 **정확히 1개**만 읽는다.
2. **비선택 파일 금지**: `README.md`와 이번 요청에 해당하지 않는 `formats/*.md`, `outputs/*.md`는 읽지 않는다.
3. **군더더기 제거**: 교과서식 서론, 상식적 일반론, 과장된 수식어를 생략하고 동작 원리·트레이드오프·면접 핵심에 집중한다.
4. **언어 규칙**: 사용자가 다른 언어를 명시하지 않으면 한국어로 작성한다. 표준 CS·인프라 용어(예: MVCC, Split-Brain, Zero-Copy, CAS)는 영문을 병기한다.

---

## Step 1. Format 선택 (`formats/` — 1개만 로드)

주제의 성격에 가장 잘 맞는 포맷 1개만 읽고, 해당 파일이 정의한 섹션 순서와 핵심 항목을 따른다.
복합 주제는 사용자 질문의 초점이 더 큰 축 1개를 선택한다.

| 주제 성격 | 대표 키워드 | 읽을 파일 |
| :--- | :--- | :--- |
| 자료구조 · 알고리즘 | B+Tree, HashMap, SkipList, Consistent Hashing, 정렬/탐색, 동시성 컬렉션 | [formats/data-structure.md](./formats/data-structure.md) |
| 분산 · 시스템 설계 | 캐시 전략, Sentinel Split-Brain, Outbox/Saga, Kafka, Rate Limiter, MSA | [formats/system-design.md](./formats/system-design.md) |
| DB · 인덱스 · 트랜잭션 | 복합 인덱스, 실행계획, InnoDB 버퍼 풀, MVCC, Gap Lock, 격리 수준, WAL | [formats/db-internals.md](./formats/db-internals.md) |
| OS · 네트워크 · 런타임 | TCP 상태 전이, epoll/Non-blocking I/O, 프로세스/스레드, 가상 메모리, JVM GC | [formats/os-network.md](./formats/os-network.md) |

---

## Step 2. Output 선택 (`outputs/` — 1개만 로드)

별도 요청이 없으면 **기본값(`concept-interview.md`)** 을 적용한다. 명시적 요청이 있을 때만 다른 출력 파일로 분기한다.

| 조건 | 트리거 표현 예시 | 읽을 파일 |
| :--- | :--- | :--- |
| **기본값 (별도 지정 없음)** | "설명해줘", "정리해줘", "면접 대비", "딥다이브" | [outputs/concept-interview.md](./outputs/concept-interview.md) |
| 인터랙티브 시각화 요청 | "HTML로 시각화", "시뮬레이터 만들어줘", "인터랙티브로 보여줘" | [outputs/interactive-html.md](./outputs/interactive-html.md) |
| 능동 회상 퀴즈 요청 | "퀴즈 내줘", "문제 출제", "테스트해줘", "O/X" | [outputs/quiz.md](./outputs/quiz.md) |

---

## Step 3. 깊이(Depth) 조절

별도 지정이 없으면 **`standard`** 를 적용한다.

- **`brief`** ("짧게", "핵심만", "1분 요약"): 각 섹션 3~5줄 이내, 다이어그램 1개 이하, 꼬리질문 1단계.
- **`standard`** (기본값): 핵심 메커니즘 + 비교표 + 다이어그램 + 꼬리질문 3단계.
- **`deep`** ("깊게", "내부 구현까지", "커널/엔진 레벨"): 메모리·디스크 레이아웃, 엣지 케이스, 장애 재현 시나리오까지 포함.

---

## Quality Gate (출력 전 점검)

- [ ] 선택한 `formats/*.md`의 필수 섹션을 순서대로 빠짐없이 다루었는가?
- [ ] 선택한 `outputs/*.md`의 형식·제약 조건을 정확히 지켰는가?
- [ ] 모든 "왜(Why)"와 "트레이드오프"가 추상적 서술이 아닌 구체적 조건·비용·시나리오로 근거가 제시되었는가?
