MIRAE HUB — PWA 배포 안내
==========================
구성: index.html / manifest.webmanifest / sw.js / icons/  (모두 같은 폴더에 그대로 올려야 합니다)

※ PWA는 HTTPS 주소에서만 설치됩니다. 파일을 더블클릭(file://)해서 열면 설치되지 않습니다.

가장 쉬운 무료 배포 방법
1) Netlify Drop (https://app.netlify.com/drop) — 이 폴더를 통째로 끌어다 놓기 → 즉시 https 주소 발급
2) Cloudflare Pages / GitHub Pages / Vercel — 폴더 내용을 업로드

설치 방법
- Android(Chrome): 주소 접속 → 상단 "📲 앱 설치" 버튼 또는 ⋮ 메뉴 → 앱 설치
- iPhone(Safari): 공유(□↑) → "홈 화면에 추가"
- PC(Chrome/Edge): 주소창 오른쪽 설치 아이콘(⊕) 또는 "📲 앱 설치" 버튼

업데이트: index.html 수정 후 sw.js 맨 위 VERSION 값을 올리면(v1 → v2) 모든 사용자에게 갱신됩니다.
