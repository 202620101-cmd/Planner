플래너 앱 - GitHub Pages 업로드용

포함 파일
- index.html: 플래너 앱 본체
- manifest.json: 앱 설치 정보
- icon-192.png / icon-512.png: 앱 아이콘

GitHub Pages에 올리는 방법
1. GitHub에서 새 저장소(repository)를 만듭니다.
2. 이 압축 파일을 풀고, 안에 있는 네 파일을 저장소 최상위(root)에 업로드합니다.
3. 저장소 Settings > Pages로 이동합니다.
4. 배포 소스를 설정하고 저장한 뒤, 생성된 주소로 접속합니다.
5. 사이트가 HTTPS로 열리면 브라우저의 '앱 설치' 안내 또는 '홈 화면에 추가' 기능을 이용합니다.

참고
- HTML 앱의 기존 기능과 화면 구성은 유지하고, 동적 데이터 URL 방식의 PWA manifest/icon을 정적 파일 방식으로 바꿨습니다.
- 테마 색상 변경은 브라우저 상단 테마 색상 메타 태그에 계속 반영됩니다.
- 기록은 브라우저 localStorage에 저장됩니다. 브라우저 데이터 삭제 또는 기기/브라우저 변경 시 기록이 사라지거나 보이지 않을 수 있으니, 앱 안의 데이터 백업 기능을 주기적으로 이용하세요.
- 외부 CDN(Tailwind CSS, Font Awesome, Google Fonts)을 사용하므로 최초 로딩에는 인터넷 연결이 필요합니다.
