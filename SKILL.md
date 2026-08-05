---
title: lora-carousel
trigger: "초록 테마 9장 카드뉴스/캐러셀 디자인 템플릿 제작 요청"
provenance:
  session: "2026-08-05 ai-study-promotion-carousels"
  decision: "기존 instagram-carousel 빌더(HTML/Puppeteer, 1080×1350) 재사용. 특정 홍보 문구를 제거하고 범용 디자인 템플릿 4세트로 일반화해 공개. 핵심 컬러 초록(#1B8F5E) 고정."
created: 2026-08-05
updated: 2026-08-05
---

# Lora Carousel

초록(`#1B8F5E`) 테마 카드뉴스/캐러셀 **디자인 템플릿** 세트. 콘텐츠 문구가 비워져 있어 어떤 주제에도 재사용 가능.

## 디자인 DNA

| 속성 | 값 |
|------|-----|
| 배경 | `#FFFFFF` |
| 본문 | `#1A1A1A` |
| 액센트 | `#1B8F5E` (초록) |
| 보조 | `rgba(0,0,0,0.4)` (회색) |
| 폰트 | Pretendard Variable |
| 캔버스 | 1080×1350 (4:5) |

## 레이아웃 규칙

- **2단 금지.** 전부 1단 세로
- **한 슬라이드 = 한 메시지**
- **여백 충분히.** 상단/하단 100px 이상, 좌우 100px
- **액센트는 슬라이드당 1곳** (#1B8F5E)
- **재사용 블록:** 강조 박스(border-left 8px #1B8F5E), 아이콘 원(64px), 언더라인 바(80×6px), CTA 박스

### 폰트 스케일

| 속성 | 값 |
|------|-----|
| Cover 헤드라인 | 100px, weight 800 |
| 본문 헤드라인 | 64~76px, weight 700, line-height 1.4 |
| 강조 박스 | 40~44px, weight 600 |
| 목록 아이템 | 34~36px |
| 캡션/보조 | 36px, rgba(0,0,0,0.4) |
| 작은 라벨 | 28px, #1B8F5E |
| CTA 박스 | 30px |
| 좌우 패딩 | 100px |

## 9슬라이드 구조

| # | 역할 | 템플릿 |
|:---:|:---|:---|
| 1 | Cover | 라벨 + 헤드라인(2줄, 한 줄 초록) + 서브카피 |
| 2 | Problem | "대부분의 XXX는..." 현실 문제 제기 |
| 3 | Insight | 고객 말 인용 → 해석 뒤집기 |
| 4 | 블로커/목록 | 1·2·3 항목 나열 |
| 5 | 해법 제시 | 강조 박스로 핵심 해법 |
| 6 | 진행 순서 | 1·2·3 순서 |
| 7 | 대비 | 강조 vs 비교 (세로 쌓기) |
| 8 | 가치 전달 | 강조 박스 |
| 9 | CTA | 액션 유도 + 안내 박스 |

## 템플릿

```
templates/
├── AI-실습-스터디/            # 포지셔닝형 9장
├── AI-실습-스터디-자기진단/    # 공감형 9장
├── AI-실습-스터디-실습케이스/  # 케이스형 9장
└── AI-실습-스터디-완주/       # 가치형 9장
```

각 세트: `slide-01.html` ~ `slide-09.html`. 문구를 원하는 주제로 교체해 사용.

## PNG 생성

빌더: [insta-carousel-builder](https://github.com/shdsjh123-cpu/insta-carousel-builder)

```bash
# templates/<세트>/ 복사 후 output/<topic>/slides/ 에 배치
node scripts/html-carousel-gen.js --topic <topic>
node scripts/html-carousel-gen.js --topic <topic> --only 4   # 단일 재생성
node scripts/quality-check.js --dir output/<topic>           # 9/9 검증
```

## Known Pitfalls

- **글자 겹침**: 박스 3개 + 하단 캡션 배치 시 내용물 총 높이를 계산하고 하단 캡션(`bottom:120~160px`)과 최소 90px 여유 확보. (CASE 박스 3개는 `top:480`부터, 폰트 34px, padding 28px 36px 권장)

## 라이선스

MIT
