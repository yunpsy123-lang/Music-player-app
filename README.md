# 음악 플레이어 앱

## 1. 휴대폰에 바로 설치 (PWA)
www 폴더를 HTTPS 주소에 올린 뒤(Netlify, Vercel, GitHub Pages 등) 휴대폰 Chrome으로 접속하고
메뉴에서 "홈 화면에 추가" 또는 "앱 설치"를 누르면 앱처럼 실행됩니다. 오프라인에서도 열립니다.

## 2. 안드로이드 APK 만들기 (Capacitor)
필요: Node.js 18 이상, Android Studio
    npm install
    npm run android:init
    npm run android:open     # Android Studio가 열리면 Build > Build APK 선택
USB 디버깅을 켠 휴대폰을 연결했다면 `npm run android:run`으로 바로 설치됩니다.
앱 ID는 capacitor.config.json의 appId에서 바꿉니다.

## 3. PC 없이 APK 받기 (GitHub Actions)
1. github.com에서 새 저장소를 만들고 이 폴더의 내용을 모두 올립니다. (.github 폴더 포함)
2. 저장소의 Actions 탭에서 "Build APK" 실행이 끝날 때까지 기다립니다. (약 3~5분)
3. 완료된 실행 화면 아래쪽 Artifacts의 music-player-apk를 내려받아 압축을 풀면 app-debug.apk가 나옵니다.
4. 휴대폰으로 옮겨 설치합니다. "출처를 알 수 없는 앱 설치"를 허용해야 합니다.
