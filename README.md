<h1>
  <img src="docs/noop_icon.png" width="44" align="absmiddle" alt="NooP" />
  &nbsp;NooP
</h1>

> **일어나지 마세요, 누워서 하세요.**

[![최신 버전](https://img.shields.io/github/v/release/sungomi/NooP?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84)](https://github.com/sungomi/NooP/releases/latest)

iPhone 하나로 Mac·Windows PC를 조작하세요. **마우스, 키보드, 화면**이 손안에 들어옵니다.

- **집에서**: 같은 Wi-Fi면 앱을 켜는 순간 연결
- **Wi-Fi가 없어도**: 블루투스로 연결
- **밖에서도**: 6자리 코드만 입력하면 어디서든 연결 (VPN·포트포워딩 필요 없음)
- **모든 연결 암호화**: 입력과 화면은 내 기기끼리만 볼 수 있습니다

## 다운로드

| 플랫폼 | 받기 | 지원 |
| --- | --- | --- |
| Mac | [`NooP.dmg`](https://github.com/sungomi/NooP/releases/latest) | macOS 13 이상 · Apple Silicon |
| Windows | [`NooP-Setup.exe`](https://github.com/sungomi/NooP/releases/latest) | Windows 10/11 64비트 |
| iPhone | App Store 출시 예정 | iOS 16 이상 |

---

## 한눈에 보기

| 홈 | 화면 + 키보드 | 화면 + 트랙패드 | 원격 접속 |
| :---: | :---: | :---: | :---: |
| <img src="docs/iphone_home.png" width="195" alt="홈" /> | <img src="docs/iphone_screen_connected.png" width="195" alt="화면과 키보드" /> | <img src="docs/iphone_trackpad.png" width="195" alt="트랙패드" /> | <img src="docs/iphone_remote.png" width="195" alt="원격 접속" /> |

---

## 기능

### 화면 보면서 바로 조작
- PC 화면을 iPhone에서 실시간으로 보고, 화면을 직접 눌러 클릭·드래그·스크롤
- 화질 4단계: 초고화질 · 고화질 · 균형 · 절약
- **트랙패드**: 한 손가락 이동, 탭 클릭, 두 손가락 스크롤·우클릭, Mission Control·데스크톱 전환·핀치 줌
- **키보드**: 영문·한글·기호, `F1`~`F12`, 복사·붙여넣기 같은 단축키, 미디어 키. 손가락이 살짝 빗나가도 가까운 키로 맞춰 줍니다
- **가로 분할 키보드**: 가로로 눕히면 양손으로 치는 분할 키보드

<p align="center">
  <img src="docs/iphone_fullscreen_split.png" width="680" alt="가로 분할 키보드" />
</p>

### 어디서든 원격 연결
- PC에 뜬 **6자리 코드**를 iPhone에 입력하면 연결
- **기기 등록**을 해 두면 다음부터는 코드 없이 자동 연결
- iPhone의 기기 목록에서 한 번만 누르면 Wi-Fi → 블루투스 → 원격 중 가장 빠른 길로 알아서 연결

| Mac 앱 | 원격 코드 · 등록된 기기 |
| :---: | :---: |
| <img src="docs/mac_app.png" width="420" alt="Mac 앱" /> | <img src="docs/mac_remote.png" width="420" alt="원격 코드와 등록된 기기" /> |

### 편의 기능
- 화이트 / 다크 테마
- 로그인할 때 자동 실행, 창을 닫아도 메뉴 막대·트레이에서 계속 대기
- **Mac 한영키**: 오른쪽 `⌘`를 한영 전환 키로 (macOS 기본 기능 사용, 끄면 원래대로)

| iPhone 설정 | Mac 설정 |
| :---: | :---: |
| <img src="docs/iphone_settings.png" width="210" alt="iPhone 설정" /> | <img src="docs/mac_settings.png" width="480" alt="Mac 설정" /> |

---

## 보안

키 입력과 화면이 오가는 앱이라 보안을 처음부터 신경 썼습니다.

- **모든 연결 암호화**: Wi-Fi·블루투스·원격 모두 암호화됩니다. 원격 연결은 중계 서버를 거쳐도 내용은 내 기기끼리만 풀 수 있습니다.
- **처음 연결할 때 확인 번호 비교**: iPhone과 PC에 같은 6자리 번호가 뜹니다. 번호가 같을 때만 승인하세요. 중간에서 가로채는 공격을 막습니다.
- **한 번 등록하면 끝**: 등록한 기기는 다음부터 확인 없이 안전하게 자동 연결됩니다.
- **승인 없이는 아무것도 못 합니다**: PC에서 승인하기 전에는 마우스·키보드 입력이 전혀 전달되지 않습니다.
- **모르는 요청 자동 차단**: 승인 창은 30초 뒤 자동으로 거절되고, 같은 곳에서 거절이 반복되면 잠시 요청을 막습니다. 등록한 내 기기는 영향을 받지 않습니다.
- **개인정보 수집 없음**: NooP는 화면이나 입력 내용을 저장하거나 수집하지 않습니다.

> 직접 연결을 시도하지 않았는데 승인 창이 뜨면 **거절**하세요.

---

## 설치

**Mac**
1. `NooP.dmg`를 열고 `NooP`를 `응용 프로그램` 폴더로 끌어 놓습니다.
2. 처음 열 때 경고가 뜨면 창을 닫고 `시스템 설정 → 개인정보 보호 및 보안` 아래쪽에서 **`그래도 열기`** 를 누릅니다.
3. `시스템 설정 → 개인정보 보호 및 보안`에서 **손쉬운 사용**과 **화면 녹음** 권한을 켭니다.

이전 버전에서 바꿨다면 권한 목록에 있던 예전 NooP를 지우고 다시 켠 뒤, 기기를 다시 등록하세요.

**Windows**
1. `NooP-Setup.exe`를 실행합니다. 방화벽과 자동 실행은 알아서 설정됩니다.
2. 파란 경고 창이 뜨면 **`추가 정보` → `실행`** 을 누릅니다.

**iPhone**
App Store 출시 후 설치하고, 목록에 뜬 PC를 누르면 끝입니다.

---

## 자주 묻는 질문

| 증상 | 해결 |
| --- | --- |
| Mac에서 마우스·키보드가 안 먹혀요 | `손쉬운 사용`에서 NooP를 켜고 앱을 다시 실행하세요 |
| 화면이 까맣게 나와요 | `화면 녹음`에서 NooP를 켜고 앱을 다시 실행하세요 |
| 같은 Wi-Fi인데 PC가 안 보여요 | 게스트 Wi-Fi는 기기끼리 연결이 막혀 있을 수 있어요. 블루투스나 6자리 코드로 연결해 보세요 |
| 6자리 코드가 안 돼요 | PC에 지금 떠 있는 코드를 다시 입력하세요 |

**삭제**: 앱에서 `앱 완전 종료`를 누른 뒤, Mac은 `응용 프로그램`에서 지우고, Windows는 `설정 → 앱`에서 제거하세요. Mac에서 한영키를 켰다면 먼저 끄세요.

<details>
<summary>다운로드 파일 검증 (선택)</summary>

릴리스마다 `SHA256SUMS`와 서명 파일 `SHA256SUMS.sig`가 함께 올라갑니다.

```bash
echo 'sungomi ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDGmV/oRlloOqmkemQ9azSrhuahmIzxIu4HrfUxQvTZG' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I sungomi -n file -s SHA256SUMS.sig < SHA256SUMS
```

Mac 파일은 v1.3.0부터 따로 확인합니다: `shasum -a 256 -c NooP.dmg.sha256`

Windows에서는 `Get-FileHash NooP-Setup.exe` 결과를 `SHA256SUMS`의 값과 비교하세요.
</details>

---

[변경 내역](CHANGELOG.md) · [모든 릴리스](https://github.com/sungomi/NooP/releases)

**sungomi** · [github.com/sungomi](https://github.com/sungomi)
© 2026 sungomi. All rights reserved. [LICENSE](LICENSE)
