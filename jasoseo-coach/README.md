# `jasoseo-coach`

채용공고(JD) 분석부터 경험 매칭, 판단 과정 중심 STAR(20/60/20) 구조화, 두괄식 작성, AI 말투 제거까지 국문 자기소개서·지원동기를 작성·첨삭하는 에이전트 스킬입니다.

> *(이 `README.md`는 사람용 문서입니다. 에이전트 실행 시에는 읽히지 않으므로 토큰을 소모하지 않습니다.)*

## 디렉터리 구조 (토큰 최적화)

```text
jasoseo-coach/
├── README.md                      # 사람용 가이드 (에이전트 미로드)
├── SKILL.md                       # 얇은 라우터 + 5단계 워크플로우 (~65줄)
├── formats/                       # [문항 유형 축] 요청당 1개만 로드
│   ├── motivation.md              # 지원동기 3대 검증 & A-B-C 한 문장 공식
│   ├── experience-star.md         # 직무역량·프로젝트·갈등 경험 (두괄식 + STAR)
│   └── rewrite.md                 # 기존 자소서 초안 진단 및 리라이팅
└── references/
    ├── style-and-gotchas.md       # AI 말투 제거 체크리스트 & 사실 무결성 규칙
    └── experience-bank.example.md # 본인 경험 뱅크 템플릿 (복사해 experience-bank.md로 사용)
```

## 본인 경험 뱅크 연결하기 (비공개 보호)

1. `references/experience-bank.example.md`를 복사해 `references/experience-bank.md`로 만듭니다.
2. 본인의 검증된 프로젝트, 정량 지표, 활동 내역을 채웁니다. (원할 경우 본인 합격 자소서 샘플도 `references/`에 추가 가능)
3. 루트 `.gitignore`에 `**/references/experience-bank.md`와 `**/references/*.pdf`가 등록되어 있어, 로컬에서 사용해도 공개 저장소에 실수로 커밋되지 않습니다.

## 사용 예시 프롬프트

```text
# 1. 지원동기 작성
[JD 붙여넣기]
문항: 당사 및 해당 직무에 지원한 동기를 작성해주세요. (700자)
jasoseo-coach로 초안 작성해줘.

# 2. 프로젝트·갈등 경험 STAR 작성
문항: 기술적 난제를 해결하거나 팀 내 의견 충돌을 조율한 경험을 작성해주세요. (800자)

# 3. 기존 자소서 첨삭
내가 쓴 자소서 초안에서 AI 말투와 배경 과다 부분을 짚고 판단 과정 중심으로 고쳐줘.
```

## 설치 방법

```bash
npx skills add Juhye0k/skills_repo --skill jasoseo-coach
```
