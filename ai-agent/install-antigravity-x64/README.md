# `install-antigravity-x64`

Google Antigravity 공식 저장소에서 사용 가능한 버전(2.x 이상) 목록을 조회하고, 현재 운영체제 및 CPU 아키텍처에 맞는 패키지를 다운로드하여 설치·업데이트하는 대화형 Bash 스크립트입니다.

## 개요

- **작성자**: `parkjunhong77@gmail.com`
- **버전**: `2026.11.04.1`
- **라이선스**: Apache License 2.0
- **지원 OS / 아키텍처**:
  - Linux (Ubuntu, RHEL, Oracle Linux, RockyOS, CentOS 등) — `x86_64` / `arm64`
  - macOS — `x86_64` / `arm64`
- **사전 요구사항**: `curl`, `python3`, `sudo` 권한, 인터넷 연결

### 파일 구성

| 파일 | 설명 |
| :--- | :--- |
| `install-antigravity-x64` | 메인 실행 스크립트 |
| `install-antigravity-x64.completion` | Bash 자동완성 스크립트 (Long 옵션 및 `--version` 후보 `2`, `2.24`, `2.24.0` 완성) |

## 적용 방법

### 1. 자동 설치 (`css-install`)

`css-install`이 설치되어 있다면 아래 명령으로 실행 스크립트(`~/.local/bin/install-antigravity-x64`)와 Bash 자동완성 파일(`~/.local/share/bash-completion/completions/install-antigravity-x64`)을 한 번에 설치할 수 있습니다.

```bash
css-install --script install-antigravity-x64
```

`css-install` 초기 설치 및 사용법은 저장소 루트 [README.md](../../README.md)를 참고하세요.

### 2. 수동 등록 (실행 파일)

```bash
chmod +x /path/to/custom-shell-script/ai-agent/install-antigravity-x64/install-antigravity-x64
mkdir -p ~/.local/bin
ln -sf /path/to/custom-shell-script/ai-agent/install-antigravity-x64/install-antigravity-x64 \
    ~/.local/bin/install-antigravity-x64
```

> `~/.local/bin`이 `PATH`에 등록되어 있지 않다면 `~/.bashrc`에 `export PATH="$HOME/.local/bin:$PATH"`를 추가한 뒤 `source ~/.bashrc`를 실행하세요.

### 3. 수동 등록 (Bash 자동완성)

```bash
mkdir -p ~/.local/share/bash-completion/completions
ln -sf /path/to/custom-shell-script/ai-agent/install-antigravity-x64/install-antigravity-x64.completion \
    ~/.local/share/bash-completion/completions/install-antigravity-x64
source ~/.local/share/bash-completion/completions/install-antigravity-x64
```

새 터미널을 열거나 위 `source` 명령을 실행하면 탭(Tab) 자동완성이 활성화됩니다.

## 사용법 및 옵션

```bash
install-antigravity-x64 [옵션]
```

| 옵션 | 설명 |
| :--- | :--- |
| `--version <버전>` | 원격 저장소에서 검색·기준으로 사용할 버전 식별자 지정 (예: `2`, `2.24`, `2.24.0`). 미지정 시 현재 설치 상태에 맞춰 최신 버전 목록을 출력 |
| `--version-matched` | `--version` 값과 접두사 일치(`startsWith`)하는 버전군만 필터링 |
| `--unlimited` | 구간별 최대 5개 목록 제한을 해제하고 조건에 맞는 전체 버전 목록 출력 |
| `--dry-run` | 실제 다운로드 및 시스템 변경 없이 실행될 명령어만 시뮬레이션 출력 |
| `--help` | 도움말 출력 후 종료 |

> 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으므로 반드시 Long 옵션을 사용하세요.

## 사용 예시

```bash
# 대화형 버전 목록에서 선택하여 설치/업데이트
install-antigravity-x64

# 2.24 버전군만 필터링하여 조회
install-antigravity-x64 --version 2.24 --version-matched

# 개수 제한 없이 전체 버전 목록 조회
install-antigravity-x64 --unlimited

# 실제 설치 없이 실행 명령만 시뮬레이션
install-antigravity-x64 --dry-run
```

## 플랫폼별 설치 구성

### Linux (`.tar.gz`)

- 설치 경로: `/opt/antigravity`
- 샌드박스 권한 설정: `/opt/antigravity/chrome-sandbox` (`root:root`, `4755`)
- CLI 심볼릭 링크: `/usr/local/bin/antigravity`
- 아이콘 및 데스크톱 항목:
  - `/opt/antigravity/icon.png` 및 `/usr/share/icons/hicolor/512x512/apps/antigravity.png`
  - `/usr/share/applications/antigravity.desktop`

### macOS (`.dmg`)

- 설치 경로: `/Applications/Antigravity.app`
- Gatekeeper 격리 속성 해제: `sudo xattr -cr /Applications/Antigravity.app`
- CLI 심볼릭 링크: `/usr/local/bin/antigravity`, `/usr/local/bin/agy`

## 주의사항

- 설치·업데이트 시 기존 Antigravity 설치 경로(`/opt/antigravity` 또는 `/Applications/Antigravity.app`) 및 기존 심볼릭 링크·데스크톱 항목을 정리한 뒤 새 버전을 배치합니다.
- 실행 중 생성된 임시 디렉터리와 macOS 마운트 볼륨은 종료·오류·중단 시 자동으로 정리됩니다.
- 테스트 등의 목적으로 플랫폼 감지를 강제해야 할 경우 `ANTIGRAVITY_FORCE_OS`, `ANTIGRAVITY_FORCE_ARCH` 환경변수를 사용할 수 있습니다.
