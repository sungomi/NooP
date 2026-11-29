<h1>
  <img src="docs/noop_icon.png" width="44" align="absmiddle" alt="NooP" />
  &nbsp;NooP
</h1>

> **일어나지 마세요, 누워서 하세요.**

[![최신 릴리스](https://img.shields.io/github/v/release/sungomi/NooP?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84)](https://github.com/sungomi/NooP/releases/latest)

iPhone을 Mac·Windows PC의 **무선 마우스 · 키보드 · 미니 모니터**로 쓰는 앱입니다.

- **같은 Wi-Fi**: 자동으로 찾아서 바로 연결
- **Wi-Fi가 없을 때**: Bluetooth LE로 연결
- **밖에서(LTE/5G/다른 Wi-Fi)**: VPN이나 포트포워딩 없이 **6자리 코드**로 연결 (종단 간 암호화)

## 다운로드

[**Releases 최신 버전**](https://github.com/sungomi/NooP/releases/latest)에서 받으세요.

| 플랫폼 | 파일 | 요구 사항 |
| --- | --- | --- |
| Mac | `NooP.dmg` | macOS 13 이상, Apple Silicon(M1 이상) 전용 |
| Windows | `NooP-Setup.exe` | Windows 10/11 64비트 |
| iPhone | — | iOS 16 이상 · **App Store 출시 예정** |

릴리스마다 `SHA256SUMS`와 SSH 서명 파일 `SHA256SUMS.sig`가 함께 올라갑니다. 받은 파일이 원본인지 확인할 때 쓰세요.

<details>
<summary>파일 검증 방법</summary>

설치 파일, `SHA256SUMS`, `SHA256SUMS.sig`를 같은 폴더에 받은 뒤 실행합니다.

```bash
# 1) 서명 확인: SHA256SUMS를 sungomi가 만들었는지
echo 'sungomi ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDGmV/oRlloOqmkemQ9azSrhuahmIzxIu4HrfUxQvTZG' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I sungomi -n file -s SHA256SUMS.sig < SHA256SUMS

# 2) 해시 확인: 받은 설치 파일이 SHA256SUMS와 같은지
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Windows PowerShell에서는 `Get-FileHash NooP-Setup.exe -Algorithm SHA256`의 결과를 `SHA256SUMS`의 값과 비교하세요.

서명 공개키: `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDGmV/oRlloOqmkemQ9azSrhuahmIzxIu4HrfUxQvTZG`
</details>

> [!IMPORTANT]
> iPhone 앱은 아직 App Store에 없습니다. 지금은 데스크톱 앱만 설치해도 iPhone에서 연결할 수 없습니다.

---

## 한눈에 보기

| 홈 | 화면 공유 · 키보드 | 화면 공유 · 트랙패드 | 원격 접속 |
| :---: | :---: | :---: | :---: |
| <img src="docs/iphone_home.png" width="195" alt="홈 화면" /> | <img src="docs/iphone_screen_connected.png" width="195" alt="화면 공유와 키보드" /> | <img src="docs/iphone_trackpad.png" width="195" alt="트랙패드" /> | <img src="docs/iphone_remote.png" width="195" alt="원격 접속" /> |

---

## 주요 기능

### 1. 실시간 화면 공유와 키보드·트랙패드
- **화질 4단계**: 초고화질(2560px) · 고화질(2200px) · 균형(1600px) · 절약(1280px)
- **키보드**: 영문 QWERTY, 한글 두벌식, 기호, `F1`~`F12`, `⌘C` `⌘V` `⌘Z` `⌘A` `⌘W` 단축키, 미디어 키, 가운데 커서 핸들과 좌/우 클릭
- **트랙패드**: 한 손가락으로 이동(가속 지원), 탭으로 클릭, 두 손가락으로 스크롤·우클릭
- **제스처 모드**: Mission Control, 데스크톱 전환, 핀치 줌
- **가로 전체화면 분할 키보드**: 오른쪽 아래 전체화면 버튼을 누르면 가로 화면에서 양손 분할 키보드를 쓸 수 있습니다

<p align="center">
  <img src="docs/iphone_fullscreen_split.png" width="680" alt="가로 전체화면 분할 키보드" />
</p>

### 2. 밖에서 연결하기 (6자리 코드)
- **종단 간 암호화**: 키 입력·마우스·화면은 iPhone과 Mac/PC에서 직접 암호화되어, 중계 서버는 암호문만 전달합니다
- **1회성 연결**: 데스크톱 앱에 표시된 6자리 코드를 iPhone에 입력하고, Mac/PC에 뜨는 승인 창에서 보안 확인 번호를 확인한 뒤 수락하면 연결됩니다
- **기기 등록**: 처음 한 번 Mac/PC에 뜨는 승인 창을 수락하면, 다음부터는 코드 없이 자동으로 연결됩니다. 코드가 바뀌거나 재부팅해도 유지되고, 어느 한쪽에서 등록을 해제하면 즉시 끊깁니다
- **보안 확인 번호**: 등록할 때 iPhone 화면 위쪽과 Mac/PC 승인 창에 6자리 번호(`123 456` 형태)가 뜹니다. **두 번호가 같을 때만 승인하세요.** 다르면 누군가 중간에서 연결을 가로채고 있을 수 있습니다
- 연결이 실패하거나 만료되면 코드 입력 창이 자동으로 다시 뜹니다

| Mac 로컬 제어 | Mac 원격 코드 · 등록된 기기 |
| :---: | :---: |
| <img src="docs/mac_app.png" width="420" alt="Mac 앱 로컬 제어" /> | <img src="docs/mac_remote.png" width="420" alt="Mac 앱 원격 코드와 등록된 기기" /> |

### 3. 설정과 편의 기능
- **화이트 / 다크 테마**: 시스템 설정과 상관없이 앱에서 직접 고릅니다
- **로그인 시 자동 실행**: 로그인할 때 창 없이 메뉴 막대·트레이에서 조용히 시작하도록 고를 수 있습니다. 창을 닫으면(`X`) 계속 실행할지 종료할지 묻고, Mac에서 `⌘Q`를 눌러도 메뉴 막대에는 남습니다. 완전히 끄려면 앱의 `앱 완전 종료` 버튼을 누르세요
- **Mac 한영키**: 오른쪽 `⌘`를 `F18`(한영 전환)로 바꾸는 옵션. macOS 기본 기능인 `hidutil` 키 매핑을 쓰며 커널 확장은 설치하지 않습니다. 끄면 사용자 키 매핑이 초기화됩니다
- **4자리 PIN**: 같은 Wi-Fi에서 처음 연결할 때 확인합니다. 암호화된 연결로만 보내고, 5번 틀리면 60초 동안 잠깁니다
- **iPhone 기기 목록**: Wi-Fi·블루투스·원격 연결을 기기마다 한 줄로 묶었습니다. 누르면 Wi-Fi → 블루투스 → 원격 순으로 가장 빠른 경로로 연결하고, 새 기기는 `추가` 창에서 찾습니다

| iPhone 설정 | Mac 보안 · 권한 · 한영키 |
| :---: | :---: |
| <img src="docs/iphone_settings.png" width="210" alt="iPhone 설정" /> | <img src="docs/mac_settings.png" width="480" alt="Mac 보안과 권한 설정" /> |

---

## 보안 · 개인정보

NooP는 키보드 입력과 화면을 다른 기기로 보내는 앱이라 연결 방식마다 보호 방식이 다릅니다.

| 연결 방식 | 보호 | 설명 |
| --- | --- | --- |
| 원격 6자리 코드 중계 | ✅ 종단 간 암호화 | 모든 입력·화면을 기기에서 직접 암호화합니다. 중계 서버는 내용을 볼 수 없습니다 |
| 원격 UDP P2P | ✅ 종단 간 암호화 | 위와 같은 암호화. 연결된 상대의 주소에서 온 패킷만 받습니다 |
| 원격 직접 연결 (TLS) | ✅ TLS | 기기별 인증서(SHA-256 지문)를 쓰는 TLS 연결 |
| Bluetooth LE | ✅ BLE 암호화 | iOS·macOS 기본 BLE 링크 암호화 |
| 같은 Wi-Fi | ⚠️ 암호화 (상대 인증 없음) | 연결마다 새 키로 암호화한 뒤에만 PIN·입력·화면을 주고받아 엿보기는 막습니다. 다만 상대 기기를 확인 번호로 인증하지 않아, 같은 네트워크에서 중간에 끼어드는 공격까지는 막지 못합니다 |

- **암호화 방식**: X25519 키 교환, HKDF-SHA256 키 유도, AES-256-GCM 암호화. 등록된 기기는 등록 때 저장한 시크릿을, 1회성 연결은 6자리 코드를 키 유도에 함께 씁니다. 같은 패킷을 다시 보내는 재전송 공격도 막습니다.
- **중간자 공격 방지**: 기기를 등록할 때 양쪽에 같은 보안 확인 번호가 떠야 하며, 번호를 확인하고 승인해야만 등록 시크릿이 발급됩니다.
- **암호화되지 않은 명령은 실행하지 않습니다**: 중계 서버에 누가 평문 제어 명령을 보내도 Mac/PC 앱이 버립니다.
- **중계 서버**: 원격 연결 중계에는 공용 MQTT 브로커(`broker.emqx.io`)를 씁니다. NooP는 별도의 서버를 운영하지 않고, 연결 데이터를 따로 수집하거나 저장하지 않습니다.
- **승인 창 남용 방지**: 원격 승인 창은 한 번에 하나만 뜨고, 30초 안에 답하지 않으면 자동으로 거절됩니다. 기본 선택은 `거절`이고, 1분 안에 3번 거절되면 5분 동안 새 요청을 받지 않습니다. **직접 연결을 시도하지 않았는데 승인 창이 뜨면 거절하세요.**
- **권장 사항**: 공용 Wi-Fi(카페, 호텔 등)에서는 같은 Wi-Fi 연결 대신 원격 코드 연결이나 블루투스를 쓰세요.
- **Mac 권한**: 마우스·키보드 제어에는 `손쉬운 사용`, 화면 공유에는 `화면 및 시스템 오디오 녹음` 권한이 필요합니다. 쓰지 않을 때는 시스템 설정에서 언제든 끌 수 있습니다.

---

## 설치 방법

### Mac
1. `NooP.dmg`를 열고 `NooP.app`을 `응용 프로그램` 폴더로 끌어 놓습니다.
2. 처음 실행할 때 "확인되지 않은 개발자" 경고가 뜨면, 앱을 **오른쪽 클릭 → `열기`** 로 실행합니다.
3. `시스템 설정 → 개인정보 보호 및 보안`에서 **`손쉬운 사용`** 과 **`화면 및 시스템 오디오 녹음`** 권한을 허용합니다.

### Windows
1. `NooP-Setup.exe`를 실행합니다. 로그인 시 자동 실행과 방화벽 규칙(`TCP 8765-8766`, `UDP 8764-8767, 5353`)이 함께 설정됩니다.
2. "Windows의 PC 보호" 창이 뜨면 **`추가 정보` → `실행`** 을 누릅니다.

### iPhone
App Store 출시 후 설치합니다. 같은 Wi-Fi나 블루투스로 바로 연결하거나, 밖에서는 6자리 코드로 연결합니다.

---

## 연결이 안 될 때

| 증상 | 확인할 것 |
| --- | --- |
| 마우스·키보드가 Mac에서 안 먹힘 | `손쉬운 사용` 권한에서 NooP가 켜져 있는지 확인하고, 앱을 다시 실행하세요 |
| 화면이 검게 나옴 | `화면 및 시스템 오디오 녹음` 권한을 켠 뒤 앱을 다시 실행하세요 |
| 같은 Wi-Fi인데 기기가 안 보임 | 두 기기가 정말 같은 공유기에 있는지, 게스트 Wi-Fi(기기 간 통신 차단)는 아닌지 확인하세요. Windows는 방화벽에서 NooP가 허용되어 있는지 확인하세요 |
| 6자리 코드 연결 실패 | 데스크톱 앱에 표시된 최신 코드를 다시 입력하세요 |

## 삭제 방법

- **Mac**: 한영키 옵션을 켰다면 먼저 끄세요. `앱 완전 종료` → `응용 프로그램`에서 `NooP.app` 삭제 → 시스템 설정의 권한 목록에서 NooP를 지웁니다.
- **Windows**: `앱 완전 종료` 후 `설정 → 앱`에서 NooP를 제거합니다. 설치할 때 추가된 방화벽 규칙도 함께 지워집니다.

---

## 변경 내역

버전별 변경 사항은 [CHANGELOG.md](CHANGELOG.md)와 [Releases](https://github.com/sungomi/NooP/releases)에 있습니다.
v1.0.x 릴리스는 이전 이름(**AirPad**, **TouchDeck**)으로 배포되었습니다.

## 제작자

**sungomi** · [github.com/sungomi](https://github.com/sungomi)
© 2026 sungomi. All rights reserved. 자세한 내용은 [LICENSE](LICENSE)를 보세요.
