# `install-claude-code`

Anthropic 공식 APT 저장소에서 사용 가능한 Linux용 Claude Desktop(GUI, `claude-desktop`) 버전 목록을 조회하고, 현재 시스템 아키텍처에 맞는 `.deb` 패키지를 다운로드·SHA256 검증하여 설치 및 업데이트하는 대화형 Bash 스크립트입니다.

## 개요

- **작성자**: `hskim`
- **버전**: `2026.12.07.1`
- **라이선스**: Apache License 2.0
- **지원 OS / 아키텍처**: Debian / Ubuntu 계열 Linux (`amd64` / `x86_64`, `arm64` / `aarch64`)
- **사전 요구사항**: `curl`, `python3`, `apt-get`, `dpkg-query`, `sudo`(또는 `root`) 권한, 인터넷 연결

### 파일 구성

| 파일 | 설명 |
| :--- | :--- |
| `install-claude-code` | 메인 실행 스크립트 |
| `install-claude-code.completion` | Bash 자동완성 스크립트 (Long 옵션 및 `--version` 후보 `latest`, `18`, `6`, `5`, `1` 완성) |

## 적용 방법

### 1. 자동 설치 (`css-install`)

`css-install`이 설치되어 있다면 아래 명령으로 실행 스크립트(`~/.local/bin/install-claude-code`)와 Bash 자동완성 파일(`~/.local/share/bash-completion/completions/install-claude-code`)을 한 번에 설치할 수 있습니다.

```bash
css-install --script install-claude-code
```

`css-install` 초기 설치 및 사용법은 저장소 루트 [README.md](../../README.md)를 참고하세요.

### 2. 수동 등록 (실행 파일)

```bash
chmod +x /path/to/custom-shell-script/ai-agent/install-claude-code/install-claude-code
mkdir -p ~/.local/bin
ln -sf /path/to/custom-shell-script/ai-agent/install-claude-code/install-claude-code \
    ~/.local/bin/install-claude-code
```

> `~/.local/bin`이 `PATH`에 등록되어 있지 않다면 `~/.bashrc`에 `export PATH="$HOME/.local/bin:$PATH"`를 추가한 뒤 `source ~/.bashrc`를 실행하세요.

### 3. 수동 등록 (Bash 자동완성)

```bash
mkdir -p ~/.local/share/bash-completion/completions
ln -sf /path/to/custom-shell-script/ai-agent/install-claude-code/install-claude-code.completion \
    ~/.local/share/bash-completion/completions/install-claude-code
source ~/.local/share/bash-completion/completions/install-claude-code
```

새 터미널을 열거나 위 `source` 명령을 실행하면 탭(Tab) 자동완성이 활성화됩니다.

## 사용법 및 옵션

```bash
install-claude-code [옵션]
```

| 옵션 | 설명 |
| :--- | :--- |
| `--version <버전\|채널>` | 원격 저장소에서 검색·기준으로 사용할 버전(예: `18`, `18.35363`, `18.35363.2`) 또는 채널(`latest`). 미지정 시 현재 설치 상태에 맞춰 최신 버전 목록 출력 |
| `--version-matched` | `--version` 값과 접두사 일치(`startsWith`)하는 버전군만 필터링 |
| `--unlimited` | 구간별 최대 5개 목록 제한을 해제하고 조건에 맞는 전체 버전 목록 출력 |
| `--dry-run` | 실제 다운로드 및 시스템 변경 없이 실행될 명령어만 시뮬레이션 출력 |
| `--help` | 도움말 출력 후 종료 |

> 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으므로 반드시 Long 옵션을 사용하세요.

## 사용 예시

```bash
# 대화형 버전 목록에서 선택하여 설치/업데이트
install-claude-code

# 최신(latest) 버전 기준 조회
install-claude-code --version latest

# 18.x 버전군만 필터링하여 조회
install-claude-code --version 18 --version-matched

# 실제 설치 없이 실행 명령만 시뮬레이션
install-claude-code --dry-run
```

## 설치 구성 및 동작

- **공식 APT 저장소**: `https://downloads.claude.ai/claude-desktop/apt/stable`
- **GPG 키 등록**: `https://downloads.claude.ai/claude-desktop/key.asc` → `/usr/share/keyrings/claude-desktop-archive-keyring.asc`
- **APT 소스 목록**: `/etc/apt/sources.list.d/claude-desktop.list`
  - 저장소가 등록되므로 설치 이후 `sudo apt update && sudo apt upgrade`를 통한 시스템 업데이트도 지원합니다.
- **무결성 검증 및 설치**: 선택한 `.deb` 패키지의 SHA256 체크섬을 검증한 뒤 `claude-desktop` 패키지를 설치/교체합니다.
- **사용자 설정 보존**: 기존 사용자 설정(`$HOME/.config/Claude` 등)은 보존되며 패키지 버전만 교체됩니다.
- **실행 방법**: 설치 완료 후 터미널에서 `claude-desktop`을 실행하거나 데스크톱 애플리케이션 런처에서 `Claude`를 실행합니다.

## 주의사항

- 스크립트 파일명은 `install-claude-code`이나, 실제 설치 대상은 Anthropic 공식 Linux용 Claude Desktop(GUI) 패키지(`claude-desktop`)입니다.
- 다운로드된 임시 `.deb` 파일 및 임시 디렉터리는 종료·오류·중단 시 자동으로 정리됩니다.
- 테스트 등의 목적으로 플랫폼 감지를 강제해야 할 경우 `CLAUDE_DESKTOP_FORCE_OS`, `CLAUDE_DESKTOP_FORCE_ARCH` 환경변수를 사용할 수 있습니다.
