# NarrRec — 보면서 녹음

영상을 보면서 녹음하고, 설명한 장면을 MP4·SRT로 내보내는 맥 앱입니다.

[macOS용 내려받기 — Apple Silicon 0.1.1](https://github.com/jkf87/narrrec-releases/releases/latest/download/NarrRec-0.1.1-arm64.dmg) · [사용법](https://narrrec.netlify.app)

1. DMG를 열고 NarrRec.app을 응용 프로그램으로 끌어 놓습니다.
2. 처음 열 때 막히면 시스템 설정 → 개인정보 보호 및 보안 → 「그래도 열기」를 누릅니다. 개발자 인증서와 공증이 없는 임시 서명 앱입니다.
3. 마이크 권한을 허용합니다.
4. ⌘O 또는 창에 mp4·mov를 끌어다 놓아 엽니다. R로 녹음합니다.

Apple Silicon·macOS 14 이상. 내보내기에는 `brew install ffmpeg`가 필요합니다. Python은 시스템 또는 Homebrew Python을 사용합니다. 자막은 murdic 엔진이 있을 때만 동작합니다. 원본 영상 소리는 녹음하지 않습니다.

소스 코드는 비공개 저장소에서 관리합니다.
