# SymPad

특수문자·이모지 스탠드얼론 입력기 (제작자 `2bornot`). Win32 + Direct2D/DirectWrite, 외부 런타임 의존성 없는 단일 실행 파일.

- 설치·로그인·인터넷 연결 없이 실행 파일 하나로 기호를 찾아 복사
- 라이브러리: 10개 분류, 2,457칸(고유 기호 2,314개), 검색 별칭 2,314건
- 상태 저장: `%APPDATA%\SymPad\state.dat`
- 최신 릴리스: v2.3.2 (x64 `SymPad.exe` / x86 `SymPad32.exe`)

## 이 리포가 정본이다

이 앱의 소스·빌드 워크플로·배포 릴리스는 이 리포에만 있다.

- `sympad.cpp`, `app.rc`, `app.manifest`, `icon.ico` — 소스
- `.github/workflows/sympad-build.yml` — mingw-w64 정적 링크 빌드 + Windows `--selftest` 검증
- 릴리스 태그 `sympad` — 고정 다운로드 포인터

이전 위치는 `sangkukzoa-ctrl/ChatHub_Brain`의 `projects/sympad`와
`sangkukzoa-ctrl/assets-human-only`의 `sympad` 릴리스다.
