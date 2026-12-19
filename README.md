# Personal Agent Skills (`skills_repo`)

AI 코딩 에이전트(Antigravity, Claude Code, Codex 등)에서 재사용하기 위해 설계한 개인 에이전트 스킬 저장소입니다.
토큰 사용량을 최소화하면서도 일관된 고품질 결과물을 얻도록 구성했습니다.

## Skills

### 학습 · 설계 · 리뷰 (Engineering & CS)
| Skill | 설명 | 경로 |
| :--- | :--- | :--- |
| **`cs-deep-dive`** | 백엔드·CS 핵심 개념(자료구조, 시스템 설계, DB 내부, OS/네트워크) 심화 학습 + 면접 꼬리질문 / 인터랙티브 HTML 시각화 / 퀴즈 | [`cs-deep-dive/`](./cs-deep-dive/) |
| **`design-doc`** | 프로젝트 신규 기능·아키텍처 설계 문서(RFC · ADR) 작성 및 기존 설계서 요약·리뷰 (3단계 12칸 구조, 확장성·유지보수성·가용성·트레이드오프·롤백) | [`design-doc/`](./design-doc/) |
| **`pr-review-gate`** | 결정론 위험도(Python) + AI 리뷰 분업 기반 `REVIEW.md → 로컬 → GitHub 3단계 → 배포 게이트` 하이브리드 리뷰 키트 | [`pr-review-gate/`](./pr-review-gate/) |
| **`pr-walkthrough`** | PR 작성자용 리뷰어 친화 PR 본문 생성기 (한 줄 요약 · 적합한 Mermaid 다이어그램 · `간단히 → 자세히` 단계별 설명 · 파일 읽기 순서) | [`pr-walkthrough/`](./pr-walkthrough/) |

### 취업 준비 (Career & Job Prep)
| Skill | 설명 | 경로 |
| :--- | :--- | :--- |
| **`interview-answer-coach`** | 채용 면접 구어체 답변 작성·첨삭·구조화 (4단계 공식, 고위험 감점 패턴 45개 진단표, AI 말투 제거) | [`interview-answer-coach/`](./interview-answer-coach/) |
| **`jasoseo-coach`** | JD 키워드 분석 기반 두괄식 + 판단 과정 중심 STAR(20/60/20) 자기소개서·지원동기(A-B-C 공식) 작성·첨삭 | [`jasoseo-coach/`](./jasoseo-coach/) |
| **`resume-coach`** | 채용 사이트 5필드 이력서·경력기술서 작성·첨삭 (직무 연관성 선별, JD 실무 용어, 행동-성과 순 개조식) | [`resume-coach/`](./resume-coach/) |

## Quick Start

### `npx skills`로 설치
```bash
# 학습 · 설계 · 리뷰
npx skills add Juhye0k/skills_repo --skill cs-deep-dive
npx skills add Juhye0k/skills_repo --skill design-doc
npx skills add Juhye0k/skills_repo --skill pr-review-gate
npx skills add Juhye0k/skills_repo --skill pr-walkthrough

# 취업 준비
npx skills add Juhye0k/skills_repo --skill interview-answer-coach
npx skills add Juhye0k/skills_repo --skill jasoseo-coach
npx skills add Juhye0k/skills_repo --skill resume-coach
```

> **취준 스킬 로컬 경험 뱅크 사용**: `jasoseo-coach/references/` 및 `resume-coach/references/`의 `experience-bank.example.md`를 복사해 `experience-bank.md`로 만들어 본인 경험을 채우세요. `experience-bank.md`와 `*.pdf`는 `.gitignore`에 등록되어 공개 저장소에 커밋되지 않습니다.

### 수동 설치
원하는 스킬 폴더를 사용하는 에이전트의 스킬 디렉터리에 복사합니다.

| 에이전트 | 전역 경로 | 프로젝트 경로 |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/<skill-name>/` | `.agents/skills/<skill-name>/` |
| **Claude Code** | `~/.claude/skills/<skill-name>/` | `.claude/skills/<skill-name>/` |

## 설계 원칙

- **얇은 라우터 (`SKILL.md`)**: 진입점 파일은 100줄 이내로 유지하고, 세부 템플릿은 `formats/`, `outputs/` 하위 파일로 분리합니다.
- **조건부 지연 로딩 (Lazy Loading)**: 매 요청마다 필요한 하위 파일만 선택적으로 읽어 컨텍스트 토큰 낭비를 막습니다.
- **직교적 조합 (Composability)**: 입력 축(`formats/`)과 출력 축(`outputs/`)을 분리해 적은 파일 수로 다양한 학습 형태를 지원합니다.
- **프루닝 (Pruning)**: 지워도 에이전트 행동이 바뀌지 않는 일반론적 문장은 제거합니다.


