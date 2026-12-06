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

[자료실 연결]
index.html 맨 아래쪽 <script id="site-config"> 안의 LIBRARY_URL 한 줄에 자료실 주소를 넣으면
상단·하단 메뉴의 "자료실"이 그 주소를 새 탭으로 엽니다. (현재 언어가 ?lang= 으로 함께 전달됩니다)
비워 두면 "자료실 주소가 아직 연결되지 않았습니다" 안내가 나옵니다.
