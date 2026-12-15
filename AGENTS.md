# AGENTS.md

## 배포 환경 (GitHub Pages)

- 이 프로젝트는 **GitHub Pages**로 배포되는 정적 웹 애플리케이션입니다.
  - 저장소: `ssprinf/sspring` (`public`)
  - 배포 브랜치 / 경로: `main` 브랜치의 `/ (root)`
  - 배포 URL: `https://ssprinf.github.io/sspring/`
  - `.nojekyll` 파일이 루트에 포함되어 Jekyll 빌드 없이 정적 파일이 그대로 서빙됩니다.
- `main` 브랜치에 푸시하면 GitHub Pages(`pages build and deployment`)가 자동으로 재배포됩니다.

## GitHub Pages 기준 코드 작성 규칙

코드를 작성하거나 수정할 때는 반드시 아래 GitHub Pages 환경 제약을 감안해 구현하세요.

1. **순수 정적 클라이언트 코드 유지**
   - 서버 사이드 런타임(Node.js/Python/PHP 백엔드, SSR, 서버 API 라우트, 서버 환경변수 `.env`)을 사용할 수 없습니다.
   - 별도 빌드 파이프라인을 추가하지 않는 한, 별도 번들링 없이 브라우저에서 바로 실행되는 HTML/CSS/JS(`index.html` 진입점)로 유지하세요.
   - 루트의 `.nojekyll` 파일은 삭제하지 마세요.

2. **서브경로(`/sspring/`) 대응 — 상대 경로 사용**
   - 사이트가 도메인 루트(`/`)가 아니라 `/sspring/` 하위 경로에서 서빙됩니다.
   - `/style.css`, `/app.js`, `/images/a.png` 같은 **루트 절대 경로를 사용하지 말고**, 반드시 `./style.css`, `images/a.png` 같은 **상대 경로** 또는 인라인 리소스를 사용하세요.

3. **HTTPS 및 외부 리소스 / CORS 고려**
   - GitHub Pages는 HTTPS로 서빙되므로, 외부 CDN 스크립트·폰트·이미지는 모두 `https://`만 사용하세요(Mixed Content 차단 방지).
   - 브라우저에서 외부 API를 직접 `fetch()` 호출할 때는 CORS 차단 가능성을 항상 고려하고, 실패 시 사용자에게 안내하거나 대체 흐름을 제공하세요.

4. **비밀키·민감정보 커밋 금지**
   - 공개 저장소이며 배포된 모든 파일이 브라우저에 그대로 노출됩니다.
   - API 키·토큰 등 민감정보를 코드에 하드코딩하지 말고, 필요 시 사용자가 브라우저에서 직접 입력(`<input type="password">`)하도록 구현하세요.

5. **라우팅 제약 (404 방지)**
   - 서버 측 URL 리라이팅이 지원되지 않으므로, 새로고침 시 404가 발생하는 History API 하위 경로(`/tab/caution` 등) 대신 클라이언트 상태, 해시(`#...`), 또는 쿼리 파라미터를 사용하세요.

6. **푸시 전 확인**
   - `main` 브랜치 푸시가 곧 실서비스 배포로 이어지므로, 푸시 전에 HTML 태그 구조, CSS 문법, JS 구문 오류 및 콘솔 에러가 없는지 반드시 검증하세요.
   - 정적 파일 분리 시 GitHub Pages 브라우저 캐시(`cache-control: max-age=600`)를 고려해 필요하면 파일명이나 쿼리로 버전을 관리하세요.

## Git 커밋 및 푸시 규칙

- **작업 단위마다 즉시 커밋 및 푸시**합니다.
- **커밋 메시지는 반드시 한글**로 작업 내용이 명확히 드러나게 작성합니다. (예: `UI 디자인 및 레이아웃 개선`, `GitHub Pages용 AGENTS.md 규칙 추가`)
- 커밋 전 `git status`와 변경 사항을 확인하고, 불필요한 임시 파일이 포함되지 않도록 합니다.
