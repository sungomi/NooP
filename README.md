<h1>
  <img src="docs/noop_icon.png" width="44" align="absmiddle" alt="NooP" />
  &nbsp;NooP
</h1>

> **일어나지 마세요, 누워서 하세요.**

iPhone을 **무선 마우스 · 키보드 · 원격 미니 모니터**로 사용하는 경량 로컬 + 원격 제어 앱입니다.  
같은 Wi-Fi에서는 자동으로 초고속 연결되고, Wi-Fi가 없을 때는 **Bluetooth LE**, 외부(LTE/5G/외부 Wi-Fi)에서는 별도 VPN이나 포트포워딩 없이 **6자리 원격 코드(1회성 연결 / 쌍방 영구 기기 등록)**로 **종단간 암호화(E2EE)**되어 바로 연결됩니다.

> **다운로드 (`v1.3.0`)**: [최신 버전 다운로드 바로가기](https://github.com/sungomi/NooP/releases/latest)  
> - **Mac (`NooP`)**: `NooP.dmg` *(macOS 13.0+ · Apple Silicon `arm64`)*  
> - **Windows (`NooP for pc`)**: `NooP-Setup.exe` *(Windows 10/11 64비트 · 언인스톨러 포함)*  
> - **iPhone (`NooP`)**: **App Store 출시 예정** *(iOS 16.0+ · Coming Soon)*  
> - **무결성 검증**: 릴리스에 `SHA256SUMS` 및 SSH 서명(`SHA256SUMS.sig`)을 함께 제공합니다.
>   - 공개키: `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDGmV/oRlloOqmkemQ9azSrhuahmIzxIu4HrfUxQvTZG sungomi git signing`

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

### 2. 외부 원격 접속 & 종단간 암호화 (E2EE)
- **X25519 + HKDF-SHA256 + AES-256-GCM 종단간 암호화**: 원격 중계(MQTT)와 UDP P2P의 모든 키 입력·마우스·화면 프레임을 기기 단에서 직접 암호화하며, 미인증/평문 명령은 서버에서 100% 차단합니다.
- **같은 Wi-Fi 연결(`ws://:8765`)도 암호화 (v1.3.0~)**: 연결마다 새 X25519 키로 AES-256-GCM 세션을 만든 뒤에만 PIN·키 입력·화면을 주고받습니다. 카페·호텔 Wi-Fi에서 패킷을 엿보는 공격(수동 도청)을 막습니다. *로컬 경로는 상대 기기 인증(SAS)을 하지 않으므로 같은 네트워크의 능동 중간자 공격까지 막지는 않습니다.*
- **승인 팝업 남용 방지**: 원격 승인 창은 한 번에 1개, 30초 뒤 자동 거절, 기본 선택은 '거절', 1분에 3번 거절되면 5분간 요청 차단.
- **영구 등록 연결**: Mac/PC 승인 팝업을 1회 수락하면 전용 신뢰 채널과 시크릿이 저장되어, 이후 6자리 코드 없이 자동 연결됩니다.
- **1회성 연결 & 자동 재입력**: 임시 접속용 1회성 연결 지원, 연결 실패·만료 시 6자리 코드 재입력 창 자동 표시.

| Mac `NooP` 로컬 제어 | Mac `NooP` 원격 코드 & 신뢰 기기 |
| :---: | :---: |
| <img src="docs/mac_app.png" width="420" /> | <img src="docs/mac_remote.png" width="420" /> |

### 3. 설정 & 데스크톱 편의 기능
- **화이트(기본) / 다크 테마 선택** (시스템 설정 미추종, 앱 내에서 직접 전환)
- **로그인 시 자동 실행 & 백그라운드 시작**: 로그인 시 트레이/메뉴 막대로 조용히 시작할지 선택 가능, 창 닫기(`X`) 시 유지/종료 확인, Mac `⌘Q` 시 상단 메뉴 막대 유지
- **Mac 오른쪽 `⌘` → `F18` 한영키 리매핑**: macOS 내장 `hidutil` 사용자 키 매핑(`UserKeyMapping`)을 사용하며(별도 커널 확장 없음), 토글 해제 시 사용자 키 매핑을 초기화합니다.
- **로컬 4자리 PIN 인증**: 같은 Wi-Fi 첫 연결 시 4자리 PIN 검증(5회 실패 시 60초 잠금, PIN은 암호화된 채널로만 전송).
- **iPhone 기기 목록 통합**: Wi-Fi / 블루투스 / 원격을 기기당 한 줄로 묶고, 누르면 가장 빠른 경로(Wi-Fi → 블루투스 → 원격)로 자동 연결. 새 기기는 '추가' 창에서 검색합니다.

| iPhone 설정 (`설정`) | Mac 보안 · 권한 & 오른쪽 ⌘ 한영키 리매핑 |
| :---: | :---: |
| <img src="docs/iphone_settings.png" width="210" /> | <img src="docs/mac_settings.png" width="480" /> |

---

## 설치 방법

1. [Releases](https://github.com/sungomi/NooP/releases/latest)에서 OS에 맞는 파일(**`NooP.dmg`** 또는 **`NooP-Setup.exe`**)을 다운로드합니다.
2. **Mac (`NooP`)**: `NooP.app`을 `Applications` 폴더로 드래그 → 첫 실행 시 오른쪽 클릭 → `열기` → **`손쉬운 사용`** 및 **`화면 및 시스템 오디오 녹음`** 권한 허용 *(Apple Silicon macOS 13.0+)*
3. **Windows (`NooP for pc`)**: `NooP-Setup.exe` 실행 *(방화벽 규칙 `TCP 8765-8766` / `UDP 8764-8767, 5353` 및 언인스톨러 자동 등록)*
4. **iPhone (`NooP`)**: App Store 출시 후 설치 *(iOS 16.0+)* → 로컬 Wi-Fi/블루투스 또는 6자리 코드로 연결

---

## 제작자

**sungomi** · [github.com/sungomi](https://github.com/sungomi)  
© 2026 sungomi. All rights reserved. 자세한 내용은 [LICENSE](LICENSE)를 보세요.
