# lora-carousel

초록(`#1B8F5E`) 테마 9장 카드뉴스/캐러셀 **디자인 템플릿** 세트. 콘텐츠 문구가 비워져 있어 어떤 주제에도 재사용할 수 있습니다.

## 특징

- **1080×1350 (4:5)** 인스타 카드뉴스 표준
- **HTML/Puppeteer** 기반 — 한글 100% 정확, 비용 0원
- **9슬라이드 구조** — 커버 → 문제 → 인사이트 → 해법 → 대비 → CTA
- **4가지 레이아웃 세트** — 포지셔닝 / 공감 / 케이스 / 가치
- Pretendard 폰트, 모바일 가독성 폰트 스케일 적용

## 템플릿 구조

```
templates/
├── AI-실습-스터디/            # 포지셔닝형 9장
├── AI-실습-스터디-자기진단/    # 공감형 9장
├── AI-실습-스터디-실습케이스/  # 케이스형 9장
└── AI-실습-스터디-완주/       # 가치형 9장
```

각 세트는 `slide-01.html` ~ `slide-09.html`. 문구를 원하는 주제로 교체해 사용하세요.

## 9슬라이드 구조

| # | 역할 |
|:---:|:---|
| 1 | Cover (라벨 + 헤드라인 + 서브카피) |
| 2 | Problem (현실 문제 제기) |
| 3 | Insight (해석 뒤집기) |
| 4 | 블로커/목록 (1·2·3) |
| 5 | 해법 제시 (강조 박스) |
| 6 | 진행 순서 (1·2·3) |
| 7 | 대비 (강조 vs 비교) |
| 8 | 가치 전달 |
| 9 | CTA |

## PNG 생성 (Puppeteer)

레포에 생성기가 포함되어 있습니다. HTML → PNG(1080×1350) 변환, 비용 0원.

```bash
npm install          # puppeteer 설치

# templates/<세트>/ 를 output/<topic>/slides/ 로 복사
mkdir -p output/my-topic/slides
cp templates/AI-실습-스터디/*.html output/my-topic/slides/

# 전체 생성
node scripts/html-carousel-gen.js --topic my-topic

# 단일 슬라이드만 재생성
node scripts/html-carousel-gen.js --topic my-topic --only 4

# 품질 검증 (9/9 PASS 확인)
node scripts/quality-check.js --dir output/my-topic
```

출력: `output/my-topic/slide-01.png` ~ `slide-09.png`

## 의존성

- Node.js ≥ 20
- Puppeteer (npm install)

## 라이선스

MIT
