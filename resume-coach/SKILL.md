---
name: resume-coach
description: >-
  Korean job portal resume and career history (이력서·경력기술서) authoring and
  polishing skill. Selects job-relevant experiences from JD terminology and writes
  concise action-to-result bullet points (개조식) for activity, project, and education
  entries while stripping vague reflections and AI phrasing.
  Do NOT use for narrative essays (use jasoseo-coach) or spoken interview scripts
  (use interview-answer-coach).
---

# Resume Coach (`resume-coach`)

기업 채용 사이트의 이력서(경험, 학내외활동, 프로젝트, 교육이수사항) 항목을 지원 직무에 맞춰 선별하고, **행동 → 실무 용어 → 정량 성과** 순의 짧은 개조식으로 작성·첨삭하는 스킬이다.

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: 요청 유형에 맞는 `formats/` 파일 **1개** + [references/bullet-rules.md](./references/bullet-rules.md)만 읽는다.
2. **개인 경험 뱅크 확인 (선택)**: 로컬에 `references/experience-bank.md`나 기존 이력서 샘플이 있으면 기간·기관명·역할·수치를 맞추기 위해 먼저 읽는다. 현재 대화에 더 최신 정보가 주어지면 대화 내용을 우선한다.
3. **비선택 파일 금지**: `README.md`, `experience-bank.example.md`, 해당하지 않는 `formats/*.md`는 읽지 않는다.
4. **사실 무결성**: 제공된 자료·대화에 없는 수치, 비율, 순위, 역할, 기술을 절대 지어내지 않는다.

---

## Workflow

### Step 1. 채용공고(JD) 분석 & 실무 용어 추출
채용공고, 지원 직무, 작성할 칸의 글자 수 제한이 빠졌으면 짧게 확인한다. 주어지면 아래 2가지를 먼저 정리한다:
1. 담당 업무·자격 요건·우대 사항에서 뽑은 핵심 직무 역량 3가지
2. 현업 실무 용어 목록 (예: 트래픽 부하 테스트, 실행 계획 분석, 커버링 인덱스, 장애 복구, 스펙 조율, 관측성/모니터링)

### Step 2. 직무 연관성 기반 활동 선별
- **포함 우선**: 지원 직무의 기술·문제 해결·협업 방식을 직접 증명하는 프로젝트, 부트캠프, 연구, 기술 운영진, TA 활동.
- **축소/제외**: 단순 참여나 직무 무관 대외활동은 제외를 권하며 이유를 1줄로 설명한다.

### Step 3. 유형별 Format 선택 (`formats/` — 1개만 로드)

| 요청 유형 | 트리거 상황 | 읽을 파일 |
| :--- | :--- | :--- |
| 채용 사이트 5필드 작성 (기본) | `활동구분 / 기관명 / 기간 / 역할 / 상세 내용` 칸 작성 | [formats/activity-entry.md](./formats/activity-entry.md) |
| 프로젝트 · 경력기술서 | 기술 의사결정·성능 개선·장애 대응 중심 프로젝트 항목 | [formats/project-career.md](./formats/project-career.md) |
| 기존 이력서 압축 · 첨삭 | 줄글·소감형 이력서를 행동-성과 개조식으로 리라이팅 | [formats/rewrite.md](./formats/rewrite.md) |

### Step 4. 금지 표현 & 글자 수 검수
[references/bullet-rules.md](./references/bullet-rules.md)로 모든 불렛을 검수하고, 글자 수 제한이 있으면 **공백 포함 85% ~ 95%** 이내로 맞춘다.

---

## Output Format (기본 출력 순서)

1. **선별 활동 및 JD 매칭 요약** (포함 이유 + 제외 활동이 있으면 이유 1줄)
2. **이력서 입력 양식별 최종본** (활동마다 반복):
   - `활동구분` / `기관 및 조직명` / `활동기간` / `역할`
   - `상세 내용` (복사 가능한 코드 블록 안 개조식 불렛 + 공백 포함 추정 글자 수)
3. **사실 확인 또는 보강 포인트** (필요 시 1~2줄)
