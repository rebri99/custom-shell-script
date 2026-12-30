# `dev-env-setup`

Ubuntu 개발환경을 일괄 또는 모듈 단위로 자동 설치·초기화하는 독립 실행형 Bash 스크립트입니다.

## 개요

- **작성자**: 김현수 (`hskim@ymtech.co.kr`)
- **버전**: `1.0.0`
- **지원 OS**: Ubuntu 24.04 LTS (Noble Numbat) / Debian 계열
- **실행 권한**: `root` 계정이 아닌 **일반 사용자 계정(`sudo` 권한 보유)**으로 실행해야 합니다.
- **네트워크**: APT, GitHub Releases, Apache, Eclipse, Google Cloud Storage/Cloud Run 등에서 패키지와 아카이브를 다운로드하므로 인터넷 연결이 필요합니다.

### 파일 구성

| 파일 | 설명 |
| :--- | :--- |
| `dev-env-setup` | 메인 실행 스크립트 (18개 모듈 설치 지원) |
| `dev-env-setup.completion` | Bash 자동완성 스크립트 (옵션, 모듈명 콤마 다중 완성, `--node-version` 값 완성) |

## 적용 방법

### 1. 자동 설치 (`css-install`)

`css-install`이 설치되어 있다면 아래 명령으로 실행 스크립트(`~/.local/bin/dev-env-setup`)와 Bash 자동완성 파일(`~/.local/share/bash-completion/completions/dev-env-setup`)을 한 번에 설치할 수 있습니다.

```bash
css-install --script dev-env-setup
```

`css-install` 초기 설치 및 사용법은 저장소 루트 [README.md](../../README.md)를 참고하세요.

### 2. 수동 등록 (실행 파일)

저장소 루트의 `~/.local/bin` 경로 규칙을 따라 실행 권한을 부여하고 심볼릭 링크(또는 복사)로 등록합니다.

```bash
chmod +x /path/to/custom-shell-script/env/dev-env-setup/dev-env-setup
mkdir -p ~/.local/bin
ln -sf /path/to/custom-shell-script/env/dev-env-setup/dev-env-setup ~/.local/bin/dev-env-setup
```

> `~/.local/bin`이 `PATH`에 등록되어 있지 않다면 `~/.bashrc`에 `export PATH="$HOME/.local/bin:$PATH"`를 추가한 뒤 `source ~/.bashrc`를 실행하세요.

### 3. 수동 등록 (Bash 자동완성)

```bash
mkdir -p ~/.local/share/bash-completion/completions
ln -sf /path/to/custom-shell-script/env/dev-env-setup/dev-env-setup.completion \
    ~/.local/share/bash-completion/completions/dev-env-setup
source ~/.local/share/bash-completion/completions/dev-env-setup
```

새 터미널을 열거나 위 `source` 명령을 실행하면 탭(Tab) 자동완성이 활성화됩니다.

## 사용법 및 옵션

```bash
dev-env-setup [옵션]
```

| 옵션 | 설명 |
| :--- | :--- |
| `-a`, `--all` | 전체 모듈 설치 (기본값) |
| `-m`, `--modules <mod1,mod2>` | 지정한 모듈만 선택 설치 (콤마로 구분, 모듈명 자동완성 지원) |
| `--skip <mod1,mod2>` | 전체 설치 또는 선택 설치 시 제외할 모듈 지정 (콤마로 구분, 모듈명 자동완성 지원) |
| `--node-version <버전>` | NVM으로 설치할 Node.js 버전 지정 (기본값: `22`, 자동완성 후보: `22`, `20`, `lts`) |
| `-l`, `--list` | 설치 가능한 모듈 목록 출력 |
| `-n`, `--dry-run` | 실제 시스템 변경 없이 실행 계획만 시뮬레이션 출력 |
| `-y`, `--yes` | 확인 프롬프트 없이 자동 진행 |
| `-v`, `--version` | 버전 정보 출력 |
| `-h`, `--help` | 도움말 출력 |

> `--modules`와 `--skip`은 함께 사용할 수 있으며, `--skip`에 지정된 모듈은 최종 실행 계획에서 제외됩니다.

## 사용 예시

```bash
# 전체 모듈 설치 (실행 전 확인 프롬프트 표시)
dev-env-setup

# 확인 프롬프트 없이 전체 모듈 일괄 설치
dev-env-setup --yes

# 실제 설치 없이 실행 계획만 시뮬레이션
dev-env-setup --dry-run

# 지정한 모듈만 선택 설치
dev-env-setup --modules jdk,maven,eclipse

# 특정 모듈을 제외하고 전체 설치
dev-env-setup --skip mariadb,arcmenu --yes

# NVM으로 설치할 Node.js 버전 지정 (예: LTS)
dev-env-setup --modules nvm --node-version lts

# 설치 가능한 모듈 목록 확인
dev-env-setup --list
```

## 설치 가능 모듈 목록 (18개)

| 모듈명 | 설치 내용 | 설치 경로 / 저장소 | 비고 |
| :--- | :--- | :--- | :--- |
| `base` | 기본 CLI 및 빌드 도구 (`apt-transport-https`, `build-essential`, `ca-certificates`, `curl`, `file`, `git`, `gnupg`, `jq`, `lsb-release`, `python3`, `software-properties-common`, `tree`, `unzip`, `vim`, `wget`) | APT 기본 저장소 | |
| `jdk` | Adoptium Temurin 25 JDK | Adoptium 공식 APT 저장소 (`/usr/lib/jvm/temurin-25-jdk-amd64`) | `update-java-alternatives` 기본값 설정 및 `~/.bashrc`에 `JAVA_HOME` 추가 |
| `fcitx5` | 한글 입력기 (`fcitx5`, `fcitx5-config-qt`, `fcitx5-frontend-all`, `fcitx5-hangul`, `im-config`) | APT 기본 저장소 | `im-config -n fcitx5` 실행 및 `~/.bashrc`에 `FCITX5_IM` 블록 추가 |
| `fonts` | D2Coding 폰트(최신 릴리스) 및 Noto CJK 폰트 | `~/.local/share/fonts/D2Coding` + APT (`fontconfig`, `fonts-noto-cjk`, `unzip`) | GitHub `naver/d2codingfont` 최신 릴리스 다운로드 후 `fc-cache` 갱신 |
| `nvm` | NVM 최신 릴리스 및 Node.js | `~/.nvm` | 기본 Node.js 버전 `22` (`--node-version`으로 변경 가능) |
| `maven` | Apache Maven 최신 `3.9.x` (조회 실패 시 폴백 `3.9.14`) | `/opt/apache-maven-<버전>` (`/opt/apache-maven`, `/usr/local/bin/mvn` 심볼릭 링크) | `~/.bashrc`에 `MAVEN_HOME` 추가 |
| `mariadb` | MariaDB Server 및 Client | APT 기본 저장소 | `systemctl enable --now mariadb` 실행 |
| `glab` | GitLab CLI (`glab`) | APT 기본 저장소 | 설치 후 `glab auth login`으로 인증 |
| `chrome` | Google Chrome (`google-chrome-stable`) | Google 공식 APT 저장소 (`amd64`) | |
| `terminator` | Terminator 터미널 | APT 기본 저장소 | |
| `albert` | Albert 런처 | OBS 공식 APT 저장소 (`/etc/os-release`의 `VERSION_ID` 기준) | |
| `github-desktop` | GitHub Desktop (`amd64`) | GitHub `shiftkey/desktop` 최신 `.deb` | 다운로드 후 `apt-get install -y`로 설치 |
| `dbeaver` | DBeaver CE (`amd64`) | `dbeaver.io` 최신 `.deb` | 다운로드 후 `apt-get install -y`로 설치 |
| `arcmenu` | ArcMenu GNOME 확장 (`arcmenu@arcmenu.com`) | APT (`gnome-tweaks`, `gnome-shell-extension-manager`, `pipx`) + `gext` | GNOME Shell 감지 시 설치·활성화 요청 |
| `dash-to-panel` | Dash to Panel GNOME 확장 (`dash-to-panel@jderose9.github.com`) | APT + `gext` | GNOME Shell 감지 시 설치·활성화 요청 |
| `tiling-shell` | Tiling Shell GNOME 확장 (`tilingshell@ferrarodomenico.com`) | APT + `gext` | GNOME Shell 감지 시 설치·활성화 요청 |
| `antigravity` | Google Antigravity 2.x 앱 | `/opt/antigravity` (`/usr/local/bin/antigravity-app` 심볼릭 링크) | GCS/Auto-Updater에서 최신 버전 조회, `x64`/`arm` 아키텍처 지원, 기존 버전 제거, `chrome-sandbox` 권한(`root:root`, `4755`) 설정, 아이콘 추출 및 `/usr/share/applications/antigravity-app.desktop` 등록 |
| `eclipse` | Eclipse IDE for Enterprise Java & Web Developers (JEE) 최신 버전 | `/opt/eclipse` (`/usr/local/bin/eclipse` 심볼릭 링크) | `release.xml`에서 최신 버전 조회, `~/.local/share/applications/eclipse-jee.desktop` 생성 |

## `~/.bashrc` 자동 추가 블록

스크립트는 아래 마커 형식으로 환경변수 블록을 `~/.bashrc`에 추가합니다. 이미 동일한 마커(`# >>> <마커> >>>`)가 존재하면 중복 추가를 건너뜁니다.

| 마커 | 모듈 | 추가 내용 |
| :--- | :--- | :--- |
| `JAVA_HOME` | `jdk` | `JAVA_HOME="/usr/lib/jvm/temurin-25-jdk-amd64"` 및 `PATH` 추가 |
| `FCITX5_IM` | `fcitx5` | `GTK_IM_MODULE=fcitx`, `QT_IM_MODULE=fcitx`, `XMODIFIERS=@im=fcitx` |
| `MAVEN_HOME` | `maven` | `MAVEN_HOME="/opt/apache-maven"` 및 `PATH` 추가 |

> `nvm` 모듈은 NVM 공식 설치 스크립트(`install.sh`)를 실행하여 `~/.bashrc`에 NVM 초기화 구문을 등록합니다.

## 설치 완료 후 수동 작업 체크리스트

1. **로그아웃 후 재로그인(또는 재부팅)**
   - `fcitx5` 한글 입력기, GNOME 확장(`ArcMenu`, `Dash to Panel`, `Tiling Shell`), `~/.bashrc` 환경변수(`JAVA_HOME`, `MAVEN_HOME`, `nvm`) 반영
2. **한글 입력기 세부 설정**
   - `fcitx5-configtool` 실행 후 Hangul 입력기 추가 및 한/영 전환 키 설정
3. **MariaDB 초기 보안 설정** (`mariadb` 설치 시)
   - `sudo mariadb-secure-installation` 실행
4. **계정 로그인 및 인증**
   - Google Chrome, GitHub Desktop, Antigravity 로그인
   - GitLab CLI 인증: `glab auth login`
   - SSH 키 생성 및 등록: `ssh-keygen -t ed25519`

## 주의사항

- `root` 계정으로 직접 실행하면 오류 메시지와 함께 종료됩니다. 일반 사용자 계정으로 실행하세요.
- Ubuntu/Debian 계열이 아닌 OS에서는 경고 메시지가 출력되며 일부 APT 패키지가 동작하지 않을 수 있습니다.
- 실행 전 변경 사항을 미리 확인하려면 `--dry-run` 옵션을 사용하세요.
- `antigravity`, `eclipse` 모듈 재설치 시 기존 설치 디렉터리(`/opt/antigravity`, `/opt/eclipse`)를 제거한 뒤 새로 설치합니다.
