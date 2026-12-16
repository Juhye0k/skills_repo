# `cs-deep-dive`

백엔드·CS 면접 핵심 개념을 **일관된 뼈대(`formats/`)** 와 **원하는 결과 형태(`outputs/`)** 로 조합해 학습하는 에이전트 스킬입니다.

> 이 `README.md`는 사람용 문서입니다. 에이전트 실행 시에는 읽히지 않으므로 컨텍스트 토큰을 소모하지 않습니다.

## 설계 원리

1. **점진적 공개 (Progressive Disclosure)**
   - 상시 로드: `SKILL.md`의 `name`과 `description`만 유지
   - 트리거 시: 얇은 라우터(`SKILL.md`, ~70줄)만 로드
   - 선택적 로드: 요청에 맞는 `formats/` 1개 + `outputs/` 1개만 추가 로드
2. **관심사 분리 & 직교 조합 (4 × 3 = 12가지 조합)**
   - **입력 축 (`formats/`)**: 주제의 성격에 따라 무엇을 어떤 순서로 설명할지 정의
   - **출력 축 (`outputs/`)**: 정리된 내용을 어떤 형태(개념 노트+꼬리질문, 인터랙티브 HTML, 퀴즈)로 변환할지 정의
3. **기본값 1개 + 명시적 분기**
   - 별도 지정이 없으면 `concept-interview.md` + `standard` 깊이로 바로 출력하여 판단 비용과 토큰 낭비를 줄입니다.

## 디렉터리 구조

```text
cs-deep-dive/
├── README.md                      # 사람용 가이드 (에이전트 미로드)
├── SKILL.md                       # 에이전트용 얇은 라우터
├── formats/                       # [설명 뼈대] 주제 성격별 1개만 로드
│   ├── data-structure.md          # 자료구조 · 알고리즘
│   ├── system-design.md           # 분산 · 백엔드 아키텍처
│   ├── db-internals.md            # DB · 인덱스 · 트랜잭션
│   └── os-network.md              # OS · 네트워크 · 런타임
└── outputs/                       # [결과 모양] 기본 1개, 요청 시 분기
    ├── concept-interview.md       # [기본값] 핵심 개념 노트 + 3단계 면접 꼬리질문
    ├── interactive-html.md        # [요청 시] 단일 파일 인터랙티브 HTML 시각화
    └── quiz.md                    # [요청 시] 능동 회상 퀴즈 (O/X, 객관식, 시나리오)
```

## 조합 매트릭스 (`formats/` × `outputs/`)

| Format (`formats/`) | 기본 (`concept-interview`) | 시각화 (`interactive-html`) | 퀴즈 (`quiz`) |
| :--- | :--- | :--- | :--- |
| `data-structure.md` | 내부 구조·복잡도·꼬리질문 | 단계별 노드/연산 시뮬레이터 | 복잡도·함정 O/X & 객관식 |
| `system-design.md` | 데이터 흐름·병목·장애·꼬리질문 | 분산 흐름·장애 시뮬레이터 | 아키텍처 장애 시나리오 퀴즈 |
| `db-internals.md` | 페이지·실행계획·락·꼬리질문 | 인덱스 탐색·MVCC 시뮬레이터 | 쿼리 튜닝·격리 수준 퀴즈 |
| `os-network.md` | 커널 경계·상태 전이·꼬리질문 | 핸드셰이크·I/O 모델 시뮬레이터 | 장애 진단·상태 전이 퀴즈 |

### 깊이(Depth) 조절
- `brief`: "짧게", "핵심만", "1분 요약"
- `standard` (기본값): 핵심 원리 + 비교표 + 다이어그램 + 3단계 꼬리질문
- `deep`: "깊게", "내부 구현까지", "커널/엔진 레벨"

## 사용 예시 프롬프트

```text
# 1. 기본 학습 (개념 노트 + 3단계 면접 꼬리질문)
MySQL 복합 인덱스의 선두 컬럼 원칙과 커버링 인덱스를 cs-deep-dive로 정리해줘.

# 2. 인터랙티브 HTML 시각화
Redis Sentinel Split-Brain 발생 과정과 대응 전략을 인터랙티브 HTML 시뮬레이터로 만들어줘.

# 3. 능동 회상 퀴즈
InnoDB MVCC와 Gap Lock에 대해 면접 대비 퀴즈 내줘.

# 4. 깊이 조절
TCP 3-way handshake랑 TIME_WAIT 고갈 문제를 커널 레벨까지 깊게 정리해줘.
HashMap 리사이징 원리 핵심만 1분 요약으로 정리해줘.
```

## 설치 방법

### 1) `npx skills` CLI (권장 — GitHub 공개 후)
```bash
npx skills add Juhye0k/skills_repo --skill cs-deep-dive
```

### 2) Antigravity
- **전역 설치** (모든 프로젝트에서 사용):
  `cs-deep-dive/` 폴더를 `~/.gemini/config/skills/cs-deep-dive/` 로 복사
- **프로젝트별 설치**:
  `cs-deep-dive/` 폴더를 `<프로젝트 루트>/.agents/skills/cs-deep-dive/` 로 복사

### 3) Claude Code / Codex
- `cs-deep-dive/` 폴더를 `~/.claude/skills/cs-deep-dive/` 또는 프로젝트의 `.claude/skills/cs-deep-dive/` 로 복사
