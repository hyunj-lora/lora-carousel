# lora-carousel

AI 스터디 홍보 캐러셀(카드뉴스) 제작 스킬 + 완성 템플릿 세트.

초록(`#1B8F5E`) 테마, 1080×1350 (4:5) HTML/Puppeteer 기반 카드뉴스.

## 대상자

ChatGPT, Claude, Gemini, Perplexity, Notion AI 등 AI 서비스 **하나 이상을 유료로 구독 중이지만 제대로 활용하지 못하는 사람**.

- AI 완전 입문자용 아님 → 입문자는 입문 강의로 안내
- 포지셔닝: "AI 유료 구독은 하고 있지만, 내 일에 제대로 못 붙이고 있는 분들을 위한 4시간 오픈 실습 스터디"

## 4개 세트 구조

| 세트 | 각도 | 커버 후킹 |
|------|------|-----------|
| 메인 | 포지셔닝 | "AI를 처음 배우는 입문 강의가 아닙니다" |
| 자기진단 | 공감/자기점검 | "AI를 결제만 하고 검색만 하고 있지 않나요?" |
| 실습케이스 | 구체성 | "4시간 안에 이런 작업을 끝냅니다" |
| 완주 | 가치/신뢰비 | "혼자 하면 계속 미뤄지는 작업 이번엔 끝냅니다" |

## 구조

```
├── SKILL.md          # 제작 가이드 (대상자, 문구, 디자인 DNA, 워크플로)
└── templates/
    ├── AI-실습-스터디/            # 메인 9장 HTML
    ├── AI-실습-스터디-자기진단/    # 9장 HTML
    ├── AI-실습-스터디-실습케이스/  # 9장 HTML
    └── AI-실습-스터디-완주/       # 9장 HTML
```

각 templates 세트는 `slide-01.html` ~ `slide-09.html` (1080×1350).

## 사용법

새 요청 시 `templates/` 의 HTML을 복사해 문구만 수정. PNG 생성은 [insta-carousel-builder](https://github.com/shdsjh123-cpu/insta-carousel-builder) 의 `html-carousel-gen.js` 사용:

```bash
node scripts/html-carousel-gen.js --topic <세트명>
```

## 라이선스

MIT
