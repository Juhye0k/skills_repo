---
name: interview-answer-coach
description: >-
  Korean job interview answer authoring, structuring, and coaching skill.
  Use when drafting, polishing, or structuring spoken interview scripts
  (1-minute self-intro, motivation, strengths/weaknesses, conflict/collaboration/failure,
  resignation/career gap, pressure/technical follow-up questions, closing remarks)
  or removing robotic AI phrasing, unproven claims, and excuses.
  Do NOT use for written application essays (use jasoseo-coach) or bullet-point
  resumes (use resume-coach).
---

# Interview Answer Coach (`interview-answer-coach`)

면접을 '함께 일하고 싶은 사람을 뽑는 설득 대화'로 보고, 출제 의도에 맞춘 논리적이면서 사람 냄새 나는 구어체 한국어 면접 답변을 작성·첨삭하는 스킬이다.

## Execution Rules (Progressive Disclosure)

1. **최소 파일 로드**: 질문 유형에 맞는 `formats/` 파일 **1개**만 읽는다.
2. **조건부 레퍼런스 로드**:
   - 최종 문장 다듬기·초안 작성 시 [references/tone-rules.md](./references/tone-rules.md)를 읽는다.
   - 사용자의 기존 초안을 첨삭하거나 고위험 표현(주장만 있는 답·변명·감점 표현)을 점검할 때만 [references/bad-patterns.md](./references/bad-patterns.md)를 읽는다.
3. **비선택 파일 금지**: `README.md`와 해당하지 않는 `formats/*.md`는 읽지 않는다.
4. **사실 무결성**: 없는 경험·숫자·성과를 지어내지 않는다. 미측정 지표와 모르는 내용은 솔직히 인정하고 접근법을 제시한다.

---

## Step 1. 출제 의도 파악

답변 작성 전 면접관의 평가 축 중 핵심 1~2가지를 먼저 짚는다:
- **직무 적합성** · **역량 입증(행동+전·후 수치)** · **조직 적합성** · **논리적 의사소통** · **상황대처능력** · **일관성과 진정성**

---

## Step 2. 핵심 4단계 답변 공식

1. **결론 제시**: 첫 문장부터 묻는 말과 출제 의도에 직접 답한다. (실패 질문은 실패 후 어떻게 움직였는지로 시작)
2. **행동과 판단 과정 증명**: 무엇을·왜·어떻게 판단하고 실행했는지, 전·후 변화·숫자 결과, 내 역할과 타인 기여를 구분해 말한다.
3. **진솔한 감정·깨달음 한 문장**: 건조한 보고서가 되지 않게 당시 느낀 솔직한 감정(막막함, 아쉬움, 뿌듯함 등)이나 깨달음을 담백한 구어체 한 문장으로 넣는다.
4. **직무·업무 연결**: 그 일하는 방식이 입사 후 실제 맡을 업무에 어떻게 쓰일지 연결한다. (모든 답변에 입사 후 포부를 억지로 넣지 않는다.)

---

## Step 3. 질문 유형별 Format 선택 (`formats/` — 1개만 로드)

| 질문 유형 | 대표 질문 | 읽을 파일 |
| :--- | :--- | :--- |
| 자기소개 · 지원동기 · 포부 | 1분 자기소개, 지원 동기, 기업 조사 반영, 직무 선택, 입사 후 포부, 채용 이유, 마지막 할 말 | [formats/core-intro.md](./formats/core-intro.md) |
| 역량 · 경험 · 협업 | 장점, 단점, 성취·실패, 갈등·상사 이견, 협업·역할, 리더십, 스트레스·우선순위 | [formats/behavioral.md](./formats/behavioral.md) |
| 압박 · 커리어 · 기술 꼬리질문 | 퇴사 사유, 공백기, 타사 지원, 탈락 시 계획, 압박 질문, 트레이드오프·아키텍처 꼬리질문 | [formats/pressure-tech.md](./formats/pressure-tech.md) |

---

## Step 4. 첨삭·톤 다듬기 (`references/` — 필요 시 로드)

- **말투·호흡·금지 패턴 최종 검수**: [references/tone-rules.md](./references/tone-rules.md)
- **고위험 답변(1점·2점·3점) 진단·교체표** *(초안 첨삭·감점 점검 시)*: [references/bad-patterns.md](./references/bad-patterns.md)

---

## Quality Gate (출력 전 점검)

- [ ] 첫 문장이 질문에 대한 직접 결론으로 시작하는가?
- [ ] 추상적 주장·변명·장점 포장 대신 구체적 행동·판단 근거·전후 변화가 담겼는가?
- [ ] 담백한 구어체 감정/깨달음 한 문장이 자연스럽게 포함되었는가?
- [ ] AI 번역투·접속사 남발·없는 사실 지어내기가 모두 제거되었는가?
