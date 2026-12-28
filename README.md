# lard

**지금 쓰는 터미널 작업 방식 그대로, claude 가 도는 자리만 다른 컴퓨터(타깃 서버)로 옮기는 도구입니다.**

내 노트북은 보고 입력하는 창일 뿐이고, claude 는 타깃 서버에서 돕니다. 세션을 여러 개 띄우고 그 자리에서 새 세션을 열어 이어 가는 흐름은 그대로입니다. 노트북을 덮거나 연결이 끊겨도 타깃 서버의 세션은 계속 돌고, 다시 붙으면 그동안의 출력을 이어서 봅니다. claude 화면을 그대로 전달하므로 Claude Code 가 업데이트되어 새 기능·새 슬래시 명령이 생겨도 lard 를 고치지 않고 그대로 씁니다.

이 저장소에는 배포물(실행 파일·서명된 매니페스트)과 사용자 문서만 있습니다. 소스 저장소는 비공개입니다.

<p align="center">
  <img src="docs/images/main-window.png" alt="처음 연 lard 앱 창 — 왼쪽 사이드바에 [원격 연결] 과 세션 목록, 가운데에 새 세션 안내" width="720">
</p>

## 어떻게 동작하나

```mermaid
flowchart LR
    subgraph you["접속 기기 (내 노트북)"]
        app["lard 앱"]
    end
    subgraph server["타깃 서버"]
        host["lard<br/>(호스트 프로세스)"]
        claude["claude 세션"]
        host --- claude
    end
    laauth["laauth<br/>계정 · 기기 증명서"]
    lahub["lahub<br/>소개만"]

    app -. "① 계정 로그인 → 기기 증명서" .-> laauth
    host -. "① 계정 로그인 · 헬스체크" .-> laauth
    app -. "② 이 타깃 서버 어디 있나?" .-> lahub
    host -. "② 호스팅 켜짐 등록" .-> lahub
    app == "③ 직접 QUIC 연결 (종단 간 암호화)<br/>기기 증명서를 연결마다 확인" ==> host
```

| 구성 | 하는 일 | 화면·입력이 지나가나 |
|---|---|---|
| **lard** | 타깃 서버와 접속 기기에 같은 것을 깝니다. 타깃 서버에서는 세션을 띄워 들고 있고, 접속 기기에서는 lard 앱으로 그 세션을 보여 줍니다 | — |
| **laauth** (계정 서비스) | 계정을 만들고, 계정에 든 기기마다 "이 기기는 이 계정의 것" 이라는 기기 증명서를 서명해 줍니다 | 지나가지 않습니다 |
| **lahub** (소개 서버) | 호스팅을 켠 타깃 서버와 접속 기기가 서로를 찾도록 주소만 소개합니다 | 지나가지 않습니다 |

같은 계정으로 계정 로그인한 기기끼리만 붙습니다. 타깃 서버는 연결마다 기기 증명서와 계정의 기기 목록을 확인하고, 화면과 입력은 두 기기 사이의 직접 연결로만 오갑니다. 자세한 것은 [보안 구조](docs/security-overview.md)에 있습니다.

## 지원하는 곳

| OS | 접속 기기 (lard 앱으로 보고 입력) | 타깃 서버 (세션이 도는 곳) | 화면 조작 |
|---|---|---|---|
| macOS (Apple Silicon) | 됩니다 | 됩니다 | 됩니다 (macOS 13 이상, lard 앱의 로컬 세션에서 확인) |
| Windows (x64) | 됩니다 | 배포판이 있습니다. 실제 윈도 기기에서의 호스팅은 아직 확인하지 못했습니다 | 없습니다 |
| Linux (x86_64) | 없습니다 — lard 앱을 배포하지 않습니다 | 배포판이 있습니다. 설치까지 확인했고 실제 서버에서의 사용은 아직 확인하지 못했습니다 | 없습니다 |
| macOS (Intel) · Windows (ARM64) · Linux (ARM64) | 아직 배포판이 없습니다 | 아직 배포판이 없습니다 | 없습니다 |

화면 조작은 세션 안의 claude 가 그 맥의 화면을 보고 다른 앱을 누르고 입력하게 하는 기능입니다([시작하기](docs/getting-started.md#화면-조작-켜기-맥)).

## lard 설치

관리자 권한 없이 사용자 폴더에 깝니다. 자세한 순서·확인·문제 해결은 [INSTALL.md](INSTALL.md)입니다.

**macOS · Linux (터미널)**

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/xivicWon/lard-releases/releases/latest/download/install.sh | sh
```

맥에는 `~/.cargo/bin/lard` 와 `~/Applications/Lard.app` 이, 리눅스에는 `~/.cargo/bin/lard` 만 깔립니다.

**Windows (PowerShell)**

```powershell
irm https://github.com/xivicWon/lard-releases/releases/latest/download/install.ps1 | iex
```

`%LOCALAPPDATA%\Programs\lard\` 에 `lard.exe` 와 `lard-desktop.exe`(lard 앱)가 깔립니다. 코드 서명(Authenticode)이 없어 SmartScreen 이 경고하면 [추가 정보] → [실행] 을 누릅니다.

## lard 업데이트

- **lard 앱**: 새 판이 나오면 사이드바 아래에 `새 판 … 업데이트` 가 뜹니다. 누르면 릴리즈 노트를 보고 바꿉니다
- **터미널**: `lard update`

어느 쪽이든 상주 호스트가 있으면 그것도 새 판으로 다시 띄웁니다(그 타깃 서버의 세션은 같은 위치로 복구됩니다).

새 판의 서명을 확인한 뒤에만 바꿉니다. 자세한 것은 [INSTALL.md](INSTALL.md#lard-업데이트)입니다.

## 지우기

[INSTALL.md — 지우기](INSTALL.md#지우기)에 OS 별 순서가 있습니다.

## 릴리즈 노트

[최신 판의 릴리즈 노트](https://github.com/xivicWon/lard-releases/releases/latest) — 맨 위에 요약 세 줄과 "누가 업데이트해야 하나" 가 있습니다. 지난 판은 [Releases](https://github.com/xivicWon/lard-releases/releases)에 있습니다.

## 문서

| 문서 | 내용 |
|---|---|
| [INSTALL.md](INSTALL.md) | OS 별 설치·확인·업데이트·지우기, 문제가 나면 보고할 것 |
| [시작하기](docs/getting-started.md) | 계정 만들기 → 타깃 서버에서 호스팅 켜기 → 접속 기기에서 연결 → 세션 열기 |
| [보안 구조](docs/security-overview.md) | 연결을 믿는 네 단계, 서비스가 보는 것과 못 보는 것, 받아들인 위험 |
| [SECURITY.md](SECURITY.md) | 보안 취약점을 비공개로 알리는 법 |

<p align="center">
  <img src="docs/images/account-login.png" alt="lard 앱의 계정 로그인 창" width="360">
</p>
