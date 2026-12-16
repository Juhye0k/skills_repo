# `resume-coach`

기업 채용 사이트의 이력서(경험, 학내외활동, 프로젝트, 교육이수사항)와 경력기술서 항목을 JD 실무 용어와 **행동 → 성과 순 개조식(불렛포인트)** 으로 작성·첨삭하는 에이전트 스킬입니다.

> *(이 `README.md`는 사람용 문서입니다. 에이전트 실행 시에는 읽히지 않으므로 토큰을 소모하지 않습니다.)*

## 디렉터리 구조 (토큰 최적화)

```text
resume-coach/
├── README.md                      # 사람용 가이드 (에이전트 미로드)
├── SKILL.md                       # 얇은 라우터 + 4단계 워크플로우 (~62줄)
├── formats/                       # [요청 유형 축] 요청당 1개만 로드
│   ├── activity-entry.md          # 채용 사이트 5필드(활동구분/기관명/기간/역할/상세 내용)
│   ├── project-career.md          # 프로젝트·경력기술서(기술 판단·병목 개선·정량 검증)
│   └── rewrite.md                 # 기존 줄글·소감형 이력서 개조식 압축·첨삭
└── references/
    ├── bullet-rules.md            # 명사형 종결, 금지 표현, Bad vs Good 대비 예시
    └── experience-bank.example.md # 본인 경험 뱅크 템플릿 (복사해 experience-bank.md로 사용)
```

## 본인 경험 뱅크 연결하기 (비공개 보호)

1. `references/experience-bank.example.md`를 복사해 `references/experience-bank.md`로 만듭니다.
2. 본인의 정확한 활동기간, 기관명, 역할, 정량 지표를 입력합니다.
3. 루트 `.gitignore`에 `**/references/experience-bank.md`와 `**/references/*.pdf`가 등록되어 있어, 로컬에서 개인 파일을 추가해도 공개 저장소에 실수로 커밋되지 않습니다.

## 사용 예시 프롬프트

```text
# 1. 채용 사이트 활동 칸 작성
[JD 붙여넣기]
내 활동 목록 중 직무에 맞는 3개만 골라 resume-coach로 5필드 양식(상세 내용 500자 이내)으로 정리해줘.

# 2. 기존 줄글 이력서 개조식 압축
아래 프로젝트 설명에서 추상적 소감을 빼고 행동-성과 순 개조식 불렛 4개로 줄여줘.
```

## 설치 방법

```bash
npx skills add Juhye0k/skills_repo --skill resume-coach
```
