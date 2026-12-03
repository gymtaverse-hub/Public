# free-diagnosis

AI 특공대 · 소상공인 1분 마케팅 무료 진단 신청 랜딩페이지.

- 공개 주소: https://gymtaverse-hub.github.io/Public/
- 저장소: https://github.com/gymtaverse-hub/Public (공개)
- 페이지: `index.html` (외부 CDN·외부 스크립트 없음, 모바일 우선, 다크모드 대응)
- GitHub Pages 설정: `gh-pages` 브랜치 `/` (root). `main`도 같은 내용으로 유지

## 페이지가 하는 일

1. 매장명 · 업종 · 네이버 플레이스/인스타 URL · 연락처(또는 이메일) + 궁금한 항목 + 한 줄 고민을 입력받습니다.
2. 제출하면 신청 요약 텍스트를 만들어 세 가지 방법으로 보낼 수 있게 합니다.
   - 인스타 `@gymtaverse` DM (`https://ig.me/m/gymtaverse`) — 누르면 요약이 복사되고 DM 창이 열립니다.
   - 이메일 `mailto:dongfitness@gmail.com` (제목·본문 자동 채움)
   - 신청 내용 복사(클립보드)
3. AI 특공대의 실제 진단 항목(SEO·GEO 노출, 상세페이지 전환율, 3초 훅 숏폼)과 진행 순서를 안내합니다.

입력값은 서버로 전송되지 않습니다. 작성 중인 내용은 신청자 브라우저의 `localStorage`에만 임시 저장됩니다.

## 수정 방법

`index.html` 한 파일만 고치면 됩니다. 스타일과 스크립트가 파일 안에 들어 있어 빌드 과정이 없습니다.
