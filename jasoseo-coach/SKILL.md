---
name: jasoseo-coach
description: >-
  Korean job application essay (자소서) and cover letter motivation authoring and
  rewriting skill. Analyzes job descriptions (JD) to extract prioritized keywords
  and builds headline-first (두괄식), decision-focused STAR essays with natural,
  non-AI phrasing. Use for JD analysis, motivation essays, project/conflict essays,
  and essay rewriting. Do NOT use for spoken interview scripts (use interview-answer-coach)
  or bullet-point resumes (use resume-coach).
---

# Jasoseo Coach (`jasoseo-coach`)

채용공고(JD) 분석, 경험 매칭, 판단 과정 중심 STAR 구조화, 두괄식 작성, AI 말투 제거까지 국문 자기소개서·지원동기를 실무자 관점으로 작성·첨삭하는 스킬이다.

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: 문항 유형에 맞는 `formats/` 파일 **1개** + 최종 검수용 [references/style-and-gotchas.md](./references/style-and-gotchas.md)만 읽는다.
2. **개인 경험 뱅크 확인 (선택)**: 로컬에 `references/experience-bank.md`나 사용자 제공 합격 샘플이 있으면 사실을 맞추기 위해 먼저 읽는다. 현재 대화에 더 최신 이력서·경험이 주어지면 대화 내용을 우선한다.
3. **비선택 파일 금지**: `README.md`, `experience-bank.example.md`, 해당하지 않는 `formats/*.md`는 읽지 않는다.
4. **사실 무결성**: 제공된 경험·대화 내용에 없는 수치, 기술, 성과는 절대 지어내지 않는다.

---

## Workflow

### Step 1. 입력 확인 & JD 분석
채용공고, 문항, 글자 수 제한 중 빠진 필수 항목이 있으면 짧게 확인한다. 주어지면 아래 3가지를 먼저 정리한다:
1. 회사가 집중하는 사업과 해당 팀이 풀고 있는 문제
2. 담당 업무·자격 요건·우대 사항에서 뽑은 핵심 역량 키워드
3. 키워드별 우선순위 (1순위 ~ 3순위)

### Step 2. 최적 경험 매칭
- **500자 ~ 800자 문항**: 핵심 경험 1개에 집중해 깊이를 살린다.
- **1,000자 이상 또는 복수 역량 문항**: 필요할 때만 보완 경험 1개를 추가한다.
- 경험을 고른 이유를 JD 키워드와 연결해 1~2줄로 먼저 밝힌다.

### Step 3. 판단 과정 중심 STAR 설계 (`20% / 60% / 20%`)
- **S + T (약 20%)**: 배경과 제약을 짧게 끊고 핵심 문제로 바로 진입한다.
- **A (약 60%)**: 비교한 대안, 선택 기준(트레이드오프), 실행과 검증 과정을 구체적으로 쓴다.
- **R (약 20%)**: 수치나 관찰 가능한 변화로 마무리한다.

### Step 4. 문항 유형별 Format 선택 (`formats/` — 1개만 로드)

| 문항 유형 | 트리거 상황 | 읽을 파일 |
| :--- | :--- | :--- |
| 지원동기 | 기업·직무 맞춤 지원동기 (A-B-C 공식 적용) | [formats/motivation.md](./formats/motivation.md) |
| 직무역량 · 프로젝트 · 갈등 | 경험 기반 STAR 문항, 복수 요구 항목 두괄식 작성 | [formats/experience-star.md](./formats/experience-star.md) |
| 기존 초안 첨삭 · 리라이팅 | 이미 작성한 자소서의 AI 말투·배경 과다·논리 교정 | [formats/rewrite.md](./formats/rewrite.md) |

### Step 5. AI 말투 제거 & 최종 검수
[references/style-and-gotchas.md](./references/style-and-gotchas.md) 기준으로 모든 문장을 검수하고, 글자 수 제한이 있으면 **공백 포함 90% ~ 98%** 범위로 맞춘다.

---

## Output Format (기본 출력 순서)

1. **JD 핵심 키워드 및 우선순위** (3~5줄)
2. **선정 경험 및 매칭 이유** (2~3줄)
3. **STAR 핵심 설계 메모** (S / T / A / R 각 1줄)
4. **최종 자기소개서 초안** (공백 포함 추정 글자 수 표기)
