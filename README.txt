[설치 방법 - LED 안내전광판 제안서 통합 계산기]

1) 이 폴더 전체를 웹 호스팅(HTTPS)에 올립니다. 예: GitHub Pages
   - GitHub에서 새 저장소(Repository) 생성 > 파일 전체 업로드
   - Settings > Pages > Branch: main / (root) 선택 > 주소 발급
   - 주소 예: https://아이디.github.io/저장소이름/
   * HTTPS 주소여야 홈 화면 설치와 오프라인 저장이 동작합니다.
2) 안드로이드(Chrome): 주소 접속 > 메뉴(⋮) > 앱 설치 또는 홈 화면에 추가
3) 아이폰(Safari): 주소 접속 > 공유 버튼 > 홈 화면에 추가
4) 한 번 접속해 두면 인터넷이 없어도 열립니다. 수정본을 올리면 sw.js의 CACHE 이름(led-calc-v1)을 v2로 바꿔야 갱신됩니다.

[파일 구성] index.html, manifest.webmanifest, sw.js, icons/
