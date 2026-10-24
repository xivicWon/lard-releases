# lard 설치 매뉴얼 (macOS, Apple Silicon)

이 문서를 받은 Claude 는 아래 순서대로 실행하고, 각 단계의 "확인" 결과를 사용자에게 보고한다.
비밀번호·sudo 가 필요한 단계는 직접 하지 않고 사용자에게 명령을 보여 준다.

받는 법:

```sh
curl -fsSL https://raw.githubusercontent.com/xivicWon/lard-releases/main/INSTALL.md
```

## 1. 사전 확인

```sh
uname -sm                     # 기대: Darwin arm64 (다르면 멈추고 보고 — 지금은 맥 Apple Silicon 만 지원)
ls -l /usr/local/bin/lard /Applications/Lard.app 2>&1   # 예전 pkg 판이 남아 있는지
```

- 둘 중 하나라도 있으면 → **2단계** (사용자가 직접)
- 둘 다 "No such file" 이면 → 3단계

## 2. 예전 pkg 판 지우기 — 사용자가 직접 실행 (sudo 비밀번호)

Claude 는 아래 명령을 사용자에게 보여 주고, 실행했다는 답을 받은 뒤 1단계 확인을 다시 한다.

```sh
sudo rm -f /usr/local/bin/lard
sudo rm -rf /Applications/Lard.app
```

## 3. 설치 (관리자 권한 없음)

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://github.com/xivicWon/lard-releases/releases/latest/download/install.sh | sh
```

- 깔리는 곳: `~/.cargo/bin/lard`, `~/Applications/Lard.app`
- 0.1.3 부터 셸 설정(zsh 면 `~/.zshrc`)에 `~/.cargo/bin` PATH 줄을 스스로 더한다. 더하지 않게 하려면 `LARD_NO_MODIFY_PATH=1` 을 앞에 붙인다
- 설치 스크립트가 서명된 매니페스트와 체크섬을 확인한다. 실패하면 아무것도 바꾸지 않고 멈춘다 — 그 출력을 그대로 보고

## 4. 확인

```sh
exec zsh -l                   # 새 PATH 를 읽는다 (bash 면 exec bash -l)
which lard                    # 기대: /Users/<사용자>/.cargo/bin/lard
lard --version                # 기대: lard 0.1.3 이상
xattr -l ~/Applications/Lard.app/Contents/MacOS/lard-desktop   # 기대: com.apple.quarantine 이 없다
open ~/Applications/Lard.app  # 앱 창이 뜨는지 사용자에게 확인
```

- `which lard` 가 `/usr/local/bin/lard` 를 가리키면 → 2단계가 안 된 것
- `lard: command not found` 이면 → `export PATH="$HOME/.cargo/bin:$PATH"` 를 `~/.zshrc` 에 더하고 다시 4단계

## 5. 이후 업데이트

```sh
lard update --check           # 새 판이 있는지만 본다
lard update                   # 물으면 y — 비대화형 셸에서는 lard update --yes
```

- CLI 와 `~/Applications/Lard.app` 을 함께 바꾸고, 이전 판은 `~/.cargo/bin/lard.prev` 에 남긴다
- 이 기기에 상주 호스트가 있으면 다시 띄운다(붙어 있던 세션은 끊기고 출력 이력은 남는다)

## Claude 가 하지 않는 것

- sudo 명령 실행, 비밀번호·등록 키 입력
- 키체인·인증서 신뢰 설정, 시스템 보안 설정 변경
- `~/.config/lard*` 아래 파일 지우기·고치기
- 로그인·호스트 등록(설치 뒤 단계) — 사용자가 앱에서 한다

## 문제가 나면 보고할 것

- 실패한 명령과 출력 전문
- `uname -sm`, `sw_vers -productVersion`, `echo $SHELL`
- 로그: `ls ~/.config/lard/logs/` 의 최근 파일 끝 30줄 (`tail -30`)
