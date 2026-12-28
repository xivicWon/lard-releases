# lard 설치 안내

| OS | 배포판 | 볼 곳 |
|---|---|---|
| macOS (Apple Silicon) | 있음 — 접속 기기·타깃 서버 | [macOS](#macos) |
| Windows (x64) | 있음 — 접속 기기. 타깃 서버로도 쓸 수 있으나 실제 기기에서는 아직 확인하지 못했다 | [Windows](#windows) |
| Linux (x86_64) | 있음 — 타깃 서버만. lard 앱은 없다 | [Linux](#linux) |
| macOS (Intel), Windows (ARM64), Linux (ARM64) | 아직 없음 | — |

**이 문서를 받은 Claude 는** 사용자의 OS 절을 골라 순서대로 실행하고, 각 단계의 "확인" 결과를 사용자에게 보고한다.
계정 비밀번호·sudo 비밀번호가 필요한 일, 계정 가입·계정 로그인은 직접 하지 않고 사용자에게 명령이나 할 일을 보여 준다. 아래 ["Claude 가 하지 않는 것"](#claude-가-하지-않는-것)을 지킨다.

받는 법:

```sh
curl -fsSL https://raw.githubusercontent.com/xivicWon/lard-releases/main/INSTALL.md
```

Windows PowerShell 에서는 `curl` 이 `Invoke-WebRequest` 의 별칭이라 위 옵션을 알아보지 못한다. `curl.exe` 라고 쓴다.

판 숫자는 이 문서에 적지 않는다. 설치 한 줄은 늘 **최신 정식 판**을 깐다. 무엇이 바뀌었는지는 [최신 릴리즈](https://github.com/xivicWon/lard-releases/releases/latest)에 있다.

---

## macOS

### 1. 사전 확인

```sh
uname -sm                     # 기대: Darwin arm64 — 다르면 멈추고 보고한다(인텔 맥 판은 없다)
sw_vers -productVersion       # 기록해 둔다. 화면 조작은 13 이상에서만 돈다
pgrep -lf 'Lard.app/Contents/MacOS/lard-desktop' || echo "lard 앱 없음"
```

- lard 앱이 떠 있으면 설치 스크립트가 아무것도 바꾸지 않고 멈춘다. 사용자에게 lard 앱을 끄도록(⌘Q) 부탁하고, 끈 뒤 다시 확인한다

### 2. 설치 (관리자 권한 없음)

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/xivicWon/lard-releases/releases/latest/download/install.sh | sh
```

- 깔리는 곳: `~/.cargo/bin/lard`(lard CLI), `~/Applications/Lard.app`(lard 앱)
- `~/.cargo/bin` 이 PATH 에 없으면 셸 설정 파일에 한 줄을 더한다(zsh 면 `~/.zshrc`). 더하지 않게 하려면 `curl … | LARD_NO_MODIFY_PATH=1 sh`
- 스크립트는 압축본을 체크섬(`SHA256SUMS`)과 대조한 뒤에만 놓는다. 맞지 않으면 아무것도 바꾸지 않고 멈춘다 — 그 출력을 그대로 보고한다
- 스크립트가 옛 설치본·옛 lard 홈에 대한 안내를 출력하면 그대로 사용자에게 보여 준다. `sudo` 가 든 안내는 사용자가 직접 한다

### 3. 확인

```sh
exec "$SHELL" -l              # 새 PATH 를 읽는다
command -v lard               # 기대: /Users/<사용자>/.cargo/bin/lard
lard --version                # 기대: 최신 릴리즈의 판과 같다
codesign --verify ~/Applications/Lard.app && echo "앱 서명 확인됨"
open ~/Applications/Lard.app  # lard 앱 창이 뜨는지 사용자에게 확인한다
```

- `command -v lard` 가 아무것도 내지 않으면 `export PATH="$HOME/.cargo/bin:$PATH"` 를 셸 설정에 더하고 3단계를 다시 한다
- `command -v lard` 가 `/usr/local/bin/lard` 이면 예전 설치본이 앞에 있다. 설치 스크립트가 출력한 `sudo rm …` 안내를 사용자가 직접 실행한다
- lard 는 Apple Developer ID 서명·공증이 없다(ad-hoc 서명). 처음 열 때 macOS 가 막으면 Finder 에서 `~/Applications/Lard.app` 을 우클릭 → [열기] 한다 — 사용자가 직접 한다

설치가 끝나면 [시작하기](docs/getting-started.md)로 계정을 만들고 연결한다.

---

## Windows

### 1. 사전 확인 (PowerShell)

```powershell
[System.Environment]::OSVersion.VersionString
$env:PROCESSOR_ARCHITECTURE        # 기대: AMD64 — ARM64 면 멈추고 보고한다(판이 없다)
Get-Process lard-desktop -ErrorAction SilentlyContinue   # 나오면 lard 앱이 떠 있다
```

- lard 앱이 떠 있으면 설치 스크립트가 아무것도 바꾸지 않고 멈춘다. 사용자에게 lard 앱을 끄도록 부탁한다
- Windows 10 1803 이상이어야 한다(내장 `tar.exe` 를 쓴다)

### 2. 설치 (관리자 권한 없음)

```powershell
irm https://github.com/xivicWon/lard-releases/releases/latest/download/install.ps1 | iex
```

- 깔리는 곳: `%LOCALAPPDATA%\Programs\lard\lard.exe`(lard CLI), `lard-desktop.exe`(lard 앱)
- 그 폴더가 사용자 PATH 에 없으면 더한다(관리자 권한 없음). 더하지 않게 하려면 먼저 `$env:LARD_NO_MODIFY_PATH = '1'`
- 압축본을 체크섬(`SHA256SUMS`)과 대조한 뒤에만 놓는다. 실패하면 그 출력을 그대로 보고한다
- 코드 서명(Authenticode)이 없다. 실행할 때 SmartScreen 이 경고하면 사용자가 [추가 정보] → [실행] 을 누른다

### 3. 확인

새 PowerShell 창을 연다(새 PATH 를 읽는다).

```powershell
Get-Command lard | Select-Object -ExpandProperty Source   # 기대: ...\AppData\Local\Programs\lard\lard.exe
lard --version                                            # 기대: 최신 릴리즈의 판과 같다
lard-desktop                                              # lard 앱 창이 뜨는지 사용자에게 확인한다
```

설치가 끝나면 [시작하기](docs/getting-started.md)로 계정 로그인하고 타깃 서버에 연결한다.

---

## Linux

리눅스는 **타깃 서버**로만 쓴다. lard CLI 하나만 깔리고, 화면은 맥·윈도의 lard 앱에서 본다. 데비안·우분투·페도라·알파인 컨테이너에서 설치까지 확인했고, 실제 서버에서 오래 돌리는 것은 아직 확인하지 못했다.

### 1. 사전 확인

```sh
uname -sm                     # 기대: Linux x86_64 — 다르면 멈추고 보고한다
id -u                         # 0(root)이면 멈춘다 — lard 를 쓸 일반 사용자로 한다
```

### 2. 설치 (관리자 권한 없음)

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/xivicWon/lard-releases/releases/latest/download/install.sh | sh
```

- 깔리는 곳: `~/.cargo/bin/lard`. PATH 처리와 체크섬 대조는 [macOS](#macos) 와 같다
- 정적 빌드라 리눅스 배포판의 glibc 판을 가리지 않는다

### 3. 확인

```sh
exec "$SHELL" -l              # 새 PATH 를 읽는다
command -v lard               # 기대: ~/.cargo/bin/lard 의 절대 경로
lard --version                # 기대: 최신 릴리즈의 판과 같다
```

설치가 끝나면 [시작하기 — 리눅스 타깃 서버](docs/getting-started.md#리눅스-타깃-서버--터미널에서)대로 계정 로그인하고 호스트 등록한다. 계정 비밀번호를 넣는 일은 사용자가 직접 한다.

---

## lard 업데이트

| 길 | 어디서 | 하는 일 |
|---|---|---|
| **앱 업데이트** | lard 앱 사이드바 아래 `새 판 … 업데이트`, 또는 설정 → 판 · 릴리즈 노트의 [업데이트 확인] | lard 앱과 lard CLI 를 바꾸고, 그 lard 를 쓰는 상주 호스트가 있으면 새 판으로 다시 띄운다(확인 창에 미리 적는다). 끝나면 [다시 시작] 을 사람이 누른다. lard 앱은 켤 때와 하루에 한 번 새 판을 본다 |
| **lard 업데이트** | 터미널 `lard update` | 같은 것을 바꾸고, 상주 호스트도 같이 다시 띄운다 |

```sh
lard update --check           # 새 판이 있는지만 본다
lard update                   # 물으면 y — 대화형이 아닌 셸에서는 lard update --yes
```

- 어느 길이든 **서명된 매니페스트**를 lard 에 박힌 공개키로 확인하고, 지금보다 높은 판일 때만, 체크섬이 맞을 때만 바꾼다. 이전 판은 `.prev` 로 옆에 남는다
- **상주 호스트가 있는 타깃 서버는 앱 업데이트나 `lard update` 를 쓴다.** 설치 한 줄을 다시 돌려도 파일은 바뀌지만 상주 호스트는 옛 판으로 계속 돈다
- 상주 호스트를 다시 띄우면 그 타깃 서버의 세션이 한 번 끝나고, 새 판이 같은 위치로 세션을 다시 띄운다(복구). 진행 중이던 claude 작업은 끊기므로 붙어 있는 세션이 있으면 먼저 마무리한다
- lard 앱이 `~/Applications/Lard.app` 밖에서 돌면 앱 업데이트 대신 설치 한 줄을 다시 하라고 안내한다
- 어떤 판이 누구에게 필요한지는 그 판 릴리즈 노트 맨 위의 "누가 업데이트해야 하나" 에 있다

## 지우기

lard 를 지우기 전에, 이 기기를 계정에서 빼려면 lard 앱 계정 메뉴의 [로그아웃] 으로 계정 로그아웃하거나, 다른 기기의 lard 앱 설정 → "기기" 탭에서 이 기기를 원격 계정 로그아웃한다. 계정 로그아웃하면 이 기기의 세션이 끝나고 기록이 지워진다.

### macOS

켜 둔 것을 먼저 거둔다 — 쓴 것만 하면 된다.

```sh
lard computer-use uninstall   # 화면 조작을 켰으면 — claude 사용자 설정의 등록과 Lard Computer Use 의 맥 권한을 지운다
lard voice uninstall          # 음성 입력을 썼으면 — 받은 음성 모델과 Lard Voice 의 마이크 권한을 지운다
lard hook uninstall           # hook 을 깔았으면 — ~/.claude/settings.json 에서 lard 항목만 지운다
lard hook uninstall --codex   # codex 의 hook 을 깔았으면 — ~/.codex/hooks.json 에서 lard 항목만 지운다
lard host uninstall           # 상주 호스트를 두었으면 — LaunchAgent 를 내리고 지운다(그 세션이 끝난다)
```

lard 앱을 끈 뒤 파일을 지운다.

```sh
rm -f ~/.cargo/bin/lard ~/.cargo/bin/lard.prev
rm -rf ~/Applications/Lard.app ~/Applications/Lard.app.prev
```

- `CLAUDE_CONFIG_DIR` 을 쓰면 `lard hook uninstall` 은 그 폴더의 설정만 고친다. `~/.claude` 에 깐 것은 `lard hook uninstall --settings ~/.claude/settings.json` 으로 지운다
- lard 홈 `~/.config/lard` 에는 기기 키·계정 정보·설정·로그·타깃 서버의 출력 이력이 있다. 다시 깔 일이 없으면 지운다: `rm -rf ~/.config/lard` — **되돌릴 수 없다.** Claude 는 사용자에게 보여 주고 사용자가 직접 한다
- 설치가 셸 설정에 더한 줄(`# lard 설치가 더함` 이 붙은 줄)은 손으로 지운다. `~/.cargo/bin` 을 다른 도구(rustup 등)도 쓰면 그대로 둔다

### Linux

켜 둔 것을 먼저 거둔 뒤 파일을 지운다.

```sh
lard hook uninstall           # hook 을 깔았으면
lard hook uninstall --codex   # codex 의 hook 을 깔았으면
lard host uninstall           # 상주 호스트를 두었으면 — systemd 사용자 유닛을 내리고 지운다(그 세션이 끝난다)
lard account logout           # 이 기기를 계정에서 뺀다
rm -f ~/.cargo/bin/lard ~/.cargo/bin/lard.prev
```

- `lard account logout` 이 계정 서비스에 알리지 못했다고 하면 `lard` 를 지우기 전에 다시 한다. 그래도 안 되면 다른 기기의 lard 앱 설정 → "기기" 탭에서 이 기기를 원격 계정 로그아웃한다
- `lard host uninstall` 이 `loginctl disable-linger` 를 안내하면 사용자에게 보여 준다. 같은 계정의 다른 서비스가 쓰고 있을 수 있어 lard 가 끄지 않는다
- lard 홈과 셸 설정에 더한 줄은 [macOS](#macos-1) 와 같다

### Windows

켜 둔 것을 먼저 거둔다 — 쓴 것만 하면 된다.

```powershell
lard hook uninstall           # hook 을 깔았으면
lard hook uninstall --codex   # codex 의 hook 을 깔았으면
lard host uninstall           # 앱을 닫아도 연결받게 두었으면 — 작업 스케줄러의 작업을 내리고 지운다(그 세션이 끝난다)
```

lard 앱을 끈 뒤:

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\Programs\lard"
```

- 사용자 PATH 에서 `%LOCALAPPDATA%\Programs\lard` 를 뺀다(설정 → 시스템 → 정보 → 고급 시스템 설정 → 환경 변수 → 사용자 변수 `Path`)
- lard 홈 `%USERPROFILE%\.config\lard` 에는 기기 키·계정 정보·설정·로그가 있다. 다시 깔 일이 없으면 지운다 — **되돌릴 수 없다.** 사용자가 직접 한다

## 문제가 나면 보고할 것

- 실패한 명령과 출력 전문
- 맥: `uname -sm`, `sw_vers -productVersion`, `echo $SHELL` / 리눅스: `uname -srm`, `cat /etc/os-release`, `echo $SHELL` / 윈도: `[System.Environment]::OSVersion.VersionString`, `$env:PROCESSOR_ARCHITECTURE`
- `lard --version`(되면)
- 로그: 맥·리눅스 `~/.config/lard/logs/`, 윈도 `%USERPROFILE%\.config\lard\logs\` 의 가장 최근 파일 끝 30줄
- 로그에는 기기 이름·IP 주소·경로가 들 수 있다. 공개된 곳(GitHub 이슈 등)에 올리기 전에 사용자가 보고 가린다
- 보안 문제로 보이면 공개 이슈가 아니라 [SECURITY.md](SECURITY.md)의 길로 알린다

일반 문제는 [Issues](https://github.com/xivicWon/lard-releases/issues)에 올리거나, 계정 로그인한 lard 앱의 피드백으로 보낸다.

## Claude 가 하지 않는 것

- `sudo` 명령 실행, 계정 비밀번호·확인 코드 입력, 계정 가입·계정 로그인
- 키체인·인증서 신뢰 설정, 시스템 보안 설정·개인정보 보호 권한 바꾸기
- lard 홈(`~/.config/lard`, 윈도 `%USERPROFILE%\.config\lard`) 아래 파일 지우기·고치기
- 설치 스크립트를 Git Bash·WSL 등 다른 셸에서 돌리거나, 배포판이 없는 OS 에서 소스를 받아 직접 빌드하기 — 판이 없으면 그 사실을 보고하고 멈춘다
