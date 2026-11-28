<h1>
  <img src="docs/noop_icon.png" width="44" align="absmiddle" alt="NooP" />
  &nbsp;NooP
</h1>

> **일어나지 마세요, 누워서 하세요.**

iPhone을 **무선 마우스 · 키보드 · 원격 미니 모니터**로 사용하는 경량 로컬 + 원격 제어 앱입니다.  
같은 Wi-Fi에서는 자동으로 초고속 연결되고, Wi-Fi가 없을 때는 **Bluetooth LE**, 외부(LTE/5G/외부 Wi-Fi)에서는 별도 VPN이나 포트포워딩 없이 **6자리 원격 코드(1회성 연결 / 쌍방 영구 기기 등록)**로 바로 연결됩니다.

> **다운로드 (`v1.1.2`)**: [최신 버전 다운로드 바로가기](https://github.com/sungomi/NooP/releases/latest)  
> - **Mac (`NooP`)**: `NooP.dmg`  
> - **Windows (`NooP for pc`)**: `NooP-Setup.exe` *(Windows 10/11 64비트)*  
> - **iPhone (`NooP`)**: **App Store 출시 예정** *(Coming Soon)*

---

## 한눈에 보기

| 홈 허브 (`홈`) | 화면 공유 · 키보드 (`로컬`) | 화면 공유 · 트랙패드 (`마우스`) | 원격 접속 (`원격`) |
| :---: | :---: | :---: | :---: |
| <img src="docs/iphone_home.png" width="195" /> | <img src="docs/iphone_screen_connected.png" width="195" /> | <img src="docs/iphone_trackpad.png" width="195" /> | <img src="docs/iphone_remote.png" width="195" /> |

---

## 주요 기능

### 1. Retina 실시간 원격 화면 & 가로 전체화면 분할 키보드
- **실시간 화질 전환**: `초고화질 2560px` / `고화질 2200px` / `균형 1600px` / `절약 1280px`
- **키보드 + 즉시 마우스 제어**: 영문 QWERTY · 한글 두벌식 · 기호 · `F1~F12` · `⌘C/⌘V/⌘Z/⌘A/⌘W` · 미디어 컨트롤 · 중앙 **커서 핸들 & 좌/우 클릭**
- **트랙패드 & 제스처**: 한 손가락 이동(속도 가속), 탭 좌클릭, 두 손가락 스크롤·우클릭, 제스처 모드(Mission Control · 데스크톱 전환 · 핀치 줌)
- **가로 전체화면 분할 키보드**: 화면 우측 하단 전체화면 버튼으로 가로 전환 후 양손 분할 플로팅 키보드 사용

<p align="center">
  <img src="docs/iphone_fullscreen_split.png" width="680" />
</p>

### 2. 외부 원격 접속 (6자리 코드 · 쌍방 영구 기기 등록)
- **영구 등록 연결**: Mac/PC 승인 팝업을 1회 수락하면 전용 신뢰 채널이 저장되어, 이후 6자리 코드 없이 자동 연결
- **1회성 연결 & 자동 재입력**: 임시 접속용 1회성 연결 지원, 연결 실패·만료 시 6자리 코드 재입력 창 자동 표시

| Mac `NooP` 로컬 제어 | Mac `NooP` 원격 코드 & 신뢰 기기 |
| :---: | :---: |
| <img src="docs/mac_app.png" width="420" /> | <img src="docs/mac_remote.png" width="420" /> |

### 3. 설정 & 데스크톱 편의 기능
- **화이트(기본) / 다크 테마 선택** (시스템 설정 미추종, 앱 내에서 직접 전환)
- **로그인 시 자동 실행 & 트레이/메뉴 막대 최소화**: 창 닫기(`X`) 시 백그라운드 유지, 앱 내 `앱 완전 종료` 버튼 제공
- **Mac 오른쪽 `⌘` → `F18` 한영키 커널 리매핑** & 로컬 4자리 PIN 보안 인증

| iPhone 설정 (`설정`) | Mac 보안 · 권한 & 오른쪽 ⌘ 한영키 리매핑 |
| :---: | :---: |
| <img src="docs/iphone_settings.png" width="210" /> | <img src="docs/mac_settings.png" width="480" /> |

---

## 설치 방법

1. [Releases](https://github.com/sungomi/NooP/releases/latest)에서 OS에 맞는 파일(**`NooP.dmg`** 또는 **`NooP-Setup.exe`**)을 다운로드합니다.
2. **Mac (`NooP`)**: `NooP.app`을 `Applications` 폴더로 드래그 → 첫 실행 시 오른쪽 클릭 → `열기` → **`손쉬운 사용`** 및 **`화면 및 시스템 오디오 녹음`** 권한 허용
3. **Windows (`NooP for pc`)**: `NooP-Setup.exe` 실행 (방화벽 규칙 및 로그인 시 자동 실행 자동 구성)
4. **iPhone (`NooP`)**: App Store 출시 후 설치 → 같은 Wi-Fi/블루투스로 로컬 연결 또는 6자리 코드로 원격 연결

---

## 제작자

**sungomi** · [github.com/sungomi](https://github.com/sungomi)  
© 2026 sungomi. All rights reserved. 자세한 내용은 [LICENSE](LICENSE)를 보세요.
