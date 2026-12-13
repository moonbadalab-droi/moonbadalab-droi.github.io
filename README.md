# 마음경계 연구소 · 공식 판매 사이트 + 무료 테스트 3종

인스타그램 · 스레드 · 카카오톡 프로필 링크에 그대로 걸 수 있는 정적 웹 패키지입니다.
서버 · 빌드 · 앱 설치가 필요 없고, 폴더째 어디에 올려도 그대로 동작합니다.

## 2026-12-13 개편 — 공식 판매 사이트로 전환

`index.html` 은 테스트 허브에서 **고전환 판매 랜딩페이지**로 바뀌었습니다.
무료 테스트 3종은 그대로 살아 있고, 랜딩의 각 단계가 테스트 → 워크북 소개 → 구매로 이어집니다.

섹션 구성 (`index.html`)

| # | 섹션 | id |
|---|---|---|
| — | 히어로 (헤드라인 · 3분 테스트 · 수치 요약) | `#top` |
| 01 | 무료 테스트 3종 카드 (리드 마그넷) | `#tests` |
| 02 | 공감 체크 — "혹시 지금 이 상태 아닙니까" 4장 | `#empathy` |
| 03 | 해결 원리 — 알아차림 → 연습 → 매일 10분 기록 | `#how` |
| 04 | 워크북 1~3호 + 3종 합본 · 미리보기 | `#workbooks` |
| 05 | 구매 안내 (형식·전달·환불·저작권) | `#guide` |
| 06 | 이런 분께 맞습니다 / 권하지 않습니다 | `#fit` |
| 07 | 저자 소개 (문바다) | `#author` |
| 08 | FAQ · 면책 | `#faq` |

확정 가격: **단품 5,900원** (정가 9,900원 · 40% 할인) / **3종 합본 13,900원** (정가 29,700원 · 53% 할인)

디자인은 2026-12-13에 어두운 다크 톤에서 밝은 화이트 톤으로 전환하고, 이어서 배경만 아주 살짝 따뜻한 미색으로 낮췄습니다.
판매 페이지와 테스트 3종 페이지(`boundary.html` · `burnout.html` · `perfectionism.html`)가 모두 같은 톤입니다.

## 구매 버튼 연결 (상품 등록 후 2군데만 수정)

`index.html` 맨 아래 `<script>` 안의 `STORE` 객체가 유일한 설정 지점입니다.

```js
const STORE = {
  live: false,                                        // ← 상품 등록을 마치면 true
  home: "https://smartstore.naver.com/moonbada_lab",  // 확인된 스토어 주소
  b1: "",   // 1호 관계 경계선 상품 URL
  b2: "",   // 2호 번아웃 리셋 상품 URL
  b3: "",   // 3호 완벽주의 상품 URL
  set: ""   // 3종 합본 상품 URL
};
```

- 상품 페이지 주소 형식: `https://smartstore.naver.com/moonbada_lab/products/상품번호`
- `live: true` + 상품 URL 입력 → 각 카드의 `🛍️ 스마트스토어에서 구매하기` 버튼이 곧바로 결제창으로 이동
- URL을 비워 두면 `home`(스토어 홈)으로 연결
- `live: false` 인 동안에는 버튼을 누르면 "상품 등록 준비 중" 안내 문구가 카드 안에 표시됩니다.
  ※ 스마트스토어 스토어 URL은 **상품이 1개 이상 등록되어야 활성화**되므로, 그전에는 스토어 홈으로 보내지 않습니다.

## 파일 구성

```
├── index.html          ← 공식 판매 사이트 (프로필 링크용 메인)
├── boundary.html       ← 1호 관계 경계선 유형 테스트 (8문항)
├── burnout.html        ← 2호 내 마음 배터리 테스트 (12문항)
├── perfectionism.html  ← 3호 완벽주의 · 자기비판 테스트 (12문항)
└── assets/
    ├── otter.png       ← 수달 소장님 (히어로 · 저자 소개)
    ├── og-image.png    ← 링크 공유 미리보기 이미지 (1200×630, v9)
    └── books/
        ├── b1-cover.jpg · b2-cover.jpg · b3-cover.jpg  ← 워크북 표지 (780×1102)
        └── b1-page.jpg · b2-page.jpg · b3-page.jpg      ← 본문 미리보기 (700×989)
```

## 이미 반영된 사항

- **화이트(라이트) 톤 + 은은한 미색 배경** — `:root` 에 라이트 변수를 두고 `prefers-color-scheme` 분기를 없애 기기 설정과 무관하게 항상 밝게 (`<meta name="color-scheme" content="light">`). 배경은 순백이 아니라 아주 살짝 따뜻한 미색 `#faf8f3`, 카드는 순백 `#ffffff`, 보조 패널 `#f4f2ec`, 테두리 `#e2ded4`·`#ebe7de`, 본문 `#18181b`, 보조 `#3f3f46`·`#52525b`, 포인트 딥그린 `#1f6f54`·테라코타 `#a8482c` 입니다.
- **큼직한 핵심 타이포** — 히어로 제목 `clamp(34px, 8.8vw, 54px)`, 섹션 제목 `clamp(27px, 6.9vw, 39px)`, 가격 `34px`, 테스트 문항 `23px`, 결과 헤드라인 `29px` 로 키워 눈에 들어오게 했습니다.
- 모바일 우선 반응형 (`.wrap` 최대 780px, 640px·720px 분기), 하단 고정 CTA 바는 720px 미만에서만 표시
- 상단 sticky 내비 + 앵커 이동 (`scroll-padding-top`), 모션 최소화 설정 존중 (`prefers-reduced-motion`)
- FAQ는 `<details>` 로 접힘 (자바스크립트 없이 동작)
- 테스트 결과 화면의 CTA가 판매 페이지 워크북 섹션(`index.html#workbooks`)으로 연결
- 테스트 페이지 상단·하단 링크는 `index.html#tests` (다른 테스트 보기)
- 모든 테스트 결과는 `localStorage` 에만 저장 (서버 전송 없음). 랜딩 카드에 "최근 결과" 배지 표시

## 배포

GitHub Pages: `moonbadalab-droi/moonbadalab-droi.github.io` → Settings → Pages → Branch `main` / `/root`
공개 주소: https://moonbadalab-droi.github.io/

## 검사

- 정적 검사: 태그 균형, 중복 id, CSS 괄호, 로컬 링크·이미지 경로, 금지 패턴(`prompt:`, `alert(`, `data-wide`) — 4/4 통과
- 배포 후 라이브 URL에서 데스크톱·모바일 렌더링과 테스트 3종 진행을 실제로 확인합니다.
