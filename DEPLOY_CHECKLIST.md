# GitHub Pages 배포 체크리스트

- [ ] GitHub Public repository 생성
- [ ] ZIP 압축 해제
- [ ] `index.html`이 저장소 최상위에 있도록 전체 파일 업로드
- [ ] Settings → Pages 진입
- [ ] Source: Deploy from a branch
- [ ] Branch: main / (root)
- [ ] Save
- [ ] 공개 URL 접속 확인
- [ ] PC 화면 확인
- [ ] 모바일 화면 확인
- [ ] 회사 대표 이메일/전화/주소 확정 후 반영
- [ ] 실제 프로젝트 사진 반영
- [ ] `CNAME`과 Settings → Pages의 Custom domain이 `fineinc.net`인지 확인

## 도메인·HTTPS — 운영 반영 별도 승인 후 확인

- [ ] `https://fineinc.net/`에서 홈페이지가 HTTP 200으로 제공되는지 확인
- [ ] 브라우저에서 원본 서버 인증서의 도메인 일치·유효기간·신뢰 체인을 확인
- [ ] Settings → Pages → Enforce HTTPS를 확인하고, 승인된 운영 변경 시 활성화
- [ ] `http://fineinc.net/` 요청이 HTTPS 주소로 리디렉션되는지 확인
- [ ] `https://www.fineinc.net/`과 이전 GitHub Pages 주소의 최종 목적지가 `https://fineinc.net/`인지 확인

HTML의 canonical·공유 URL을 HTTPS로 바꾸는 것과 서버의 HTTPS 강제 전환은 별도입니다. 코드 수정이나 PR 등록만으로 Pages 설정·DNS·운영 배포가 변경되는 것은 아닙니다.

## 검색엔진 기본 설정 — 병합·배포 후 확인

- [ ] `https://fineinc.net/sitemap.xml`이 HTTP 200으로 제공되고 `loc`가 `https://fineinc.net/`인지 확인
- [ ] `https://fineinc.net/robots.txt`가 HTTP 200으로 제공되고 Sitemap이 `https://fineinc.net/sitemap.xml`인지 확인
- [ ] 홈페이지 소스의 canonical·og:url·Organization `url`이 `https://fineinc.net/`, Organization `@id`가 `https://fineinc.net/#organization`인지 확인
- [ ] Open Graph·Twitter 이미지 URL이 `https://fineinc.net/assets/fine-social-20261105.png`이고 HTTP 200·`image/png`로 제공되는지 확인
- [ ] 필요 시 `fineinc.net` 소유권 확인 후 Google Search Console 또는 네이버 서치어드바이저에서 새 도메인의 사이트맵 직접 제출

현재 사이트맵에는 대표 홈페이지 URL 하나만 포함합니다. 페이지 내부 앵커(`#about` 등), 중복 주소인 `index.html`, 오류 페이지 `404.html`은 제외합니다. 확인되지 않은 수정일·갱신 주기는 넣지 않습니다.

Organization에는 홈페이지에서 확인한 회사명·브랜드명·공식 URL만 사용합니다. 전화번호·주소·직원 수 등 미확인 정보는 추가하지 않습니다.

**사용자 지정 도메인의 경로:** `fineinc.net`에서는 이 저장소의 `robots.txt`가 검색 로봇의 표준 조회 위치인 호스트 루트 `https://fineinc.net/robots.txt`에 제공됩니다. 사이트맵과 이미지에도 `/fineinc-website/` 접두 경로를 붙이지 않습니다. robots.txt의 Sitemap 지시문은 새 도메인의 사이트맵을 가리키며, 검색엔진 도구에서 직접 제출할 수도 있습니다.

도메인을 변경하면 canonical, Open Graph/Twitter 이미지 URL, Organization의 `@id`·`url`, 사이트맵의 `loc`, robots.txt의 Sitemap 주소를 함께 갱신합니다. 파일 구성·문법 검증은 검색엔진 등록, 색인 또는 검색 결과 노출 완료를 의미하지 않습니다.

참고: [사이트맵 규격](https://www.sitemaps.org/protocol.html), [Organization](https://schema.org/Organization), [robots.txt 위치 규칙](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt), [GitHub Pages HTTPS 설정](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
