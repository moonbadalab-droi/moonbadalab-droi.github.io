# 마음경계 연구소 · 공개 웹용 테스트 3종

인스타그램 · 스레드 · 카카오톡 프로필 링크에 그대로 걸 수 있는 정적 웹 패키지입니다.
서버 · 빌드 · 앱 설치가 필요 없고, 폴더째 어디에 올려도 그대로 동작합니다.

## 파일 구성

```
public-tests/
├── index.html          ← 마음경계 연구소 허브 (프로필 링크용 메인)
├── boundary.html       ← 1호 관계 경계선 유형 테스트 (8문항)
├── burnout.html        ← 2호 내 마음 배터리 테스트 (12문항)
├── perfectionism.html  ← 3호 완벽주의 · 자기비판 테스트 (12문항)
└── assets/
    ├── otter.png       ← 수달 소장님 (허브 히어로 · 소개)
    └── og-image.png    ← 링크 공유 미리보기 이미지 (1200×630)
```

## 배포 (유지비 0원)

1. GitHub Pages: 새 저장소에 이 폴더 내용을 올리고 Settings → Pages → Branch `main` / `/root` 선택
2. 또는 Vercel · Netlify에 폴더를 끌어다 놓기 (드래그 앤 드롭 배포)
3. 발급된 주소(예: `https://아이디.github.io/mindboundary/`)를 인스타 프로필 링크에 등록

## 배포 후 바꿀 것 (5분)

- [ ] **공유 미리보기 이미지 주소**: 카카오톡 · 인스타 · 스레드는 `og:image` **절대 주소**만 읽습니다.
      네 파일 모두에서 `content="assets/og-image.png"` 를 `content="https://내주소/assets/og-image.png"` 로 바꿔 주세요.
      (`og:image`, `twitter:image` 두 줄씩, 파일당 2곳)
- [ ] **판매처 링크**: 워크북이 크몽 · 스마트스토어에 열리면
      - `boundary.html`: `<span class="btn btn-sage btn-soon">` → `<a class="btn btn-sage" href="판매주소">`
      - `burnout.html` · `perfectionism.html`: `<span class="cta-link cta-soon">` → `<a class="cta-link cta-primary" href="판매주소">`
      - `index.html` 허브: `<span class="btn-soon">` → `<a class="btn-soon" href="판매주소" style="text-decoration:none">`

      문구에서 "(링크 연결 예정)"만 지우면 나머지 디자인은 그대로 유지됩니다. 해당 스타일(`cta-primary`, `btn-soon`)은 지금도 CSS에 남아 있어요.
- [ ] (선택) `og:url`, 검색엔진용 `sitemap.xml` 추가

## 이미 반영된 공개 웹 사항

- Pretendard · Hahmlet 웹폰트 CDN, 모바일 반응형 viewport, **다크 모드 기본 적용** — `:root` 에 다크 변수를 두고 `prefers-color-scheme` 분기를 없애 기기의 라이트/다크 설정과 무관하게 항상 다크로 표시 (`<meta name="color-scheme" content="dark">`)
- 페이지별 `og:title` · `og:description` · `twitter:card` (공유 시 제목·설명 카드 표시)
- 미니앱 전용 `prompt:` 링크 제거 → "크몽 · 스마트스토어에서 보기 (링크 연결 예정)" 안내로 교체
- 모든 테스트 페이지 상단 · 하단에 `← 마음경계 연구소 전체 테스트 보기` 링크
- 결과는 `localStorage` 에만 저장 (서버 전송 없음). 허브에서 "최근 결과" 배지로 표시
- 어떤 유형도 두드러지지 않을 때(예: 모든 문항 `전혀 아니다`, 또는 최고 유형이 25% 이하)는 4유형 대신 안정형 결과를 보여 줍니다 — `🌿 균형 잡힌 경계선 (안정형)` · `🔋 완충 · 안정 상태` · `🕊️ 유연 · 자기친절 상태`
- 자가진단 고지 문구를 모든 페이지 하단에 추가
- 첫 소개 화면·허브 카드에서 4유형 이름을 미리 노출하지 않고, 대신 스포일러 없는 한 줄 소개(예: "지금 내 경계선 패턴과 거절 연습법 찾기")만 보여 줍니다 (결과 화면에서는 그대로 표시)
- "무료" 표기를 허브 히어로 칩·title·description·og/twitter 메타에서 제거 ("로그인 없음"은 유지)
- 문항 선택 시 선택지에 테두리·배경·✓ 선택 표시(`.selected`, `aria-pressed="true"`)를 보여 준 뒤 약 220ms 뒤 다음 문항으로 넘어가고, 이전 문항으로 돌아오면 고른 답이 선택 표시된 채로 나옵니다 (연타 중복 방지 포함)
- 수달 프로필은 `border-radius: 50%` + 크림색 배경(`#efe4d2`)의 동그란 원형이고, 테두리 선(border/ring)은 넣지 않습니다 — `assets/otter.png` 는 배경이 투명한 수달 그림이고 원형은 CSS가 그립니다. 다크 모드에서도 크림색 원은 그대로 두어 수달 그림이 배경에 묻히지 않습니다

## 검사 결과

- 정적 검사: 태그 균형, 로컬 링크 · 이미지 경로, 필수 메타태그, 금지 패턴(prompt:, alert, data-wide) — 4/4 통과
- 동작 검사: quickjs + DOM 스텁으로 각 페이지의 실제 인라인 스크립트를 실행해
  시작 → 문항 진행 → 이전 문항 → 결과 산출 → 유형 카드 전환 → 다시 하기 → localStorage 저장까지 확인
  (2026-12-11 기준: boundary 35/35, burnout 32/32, perfectionism 26/26, hub 12/12 + 결과 배지 2/2 — 선택 표시·220ms 지연 이동·이전 문항 선택 유지 포함)
