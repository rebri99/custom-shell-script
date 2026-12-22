# `install-eclipse-x64`

Eclipse 공식 배포 저장소(`eclipse.org`)에서 Linux x86_64용 **Eclipse IDE for Enterprise Java and Web Developers (JEE)** 버전 목록을 조회하고, 선택한 버전을 다운로드·SHA512 무결성 검증 후 설치 또는 업그레이드하는 대화형 Bash 스크립트입니다.

## 개요

- **작성자**: `hskim`
- **버전**: `2026.12.11.1`
- **라이선스**: Apache License 2.0
- **지원 OS / 아키텍처**: Linux — `x86_64`
- **사전 요구사항**: `curl`, `python3`, `sha512sum`, `tar`, 인터넷 연결 (쓰기 권한이 없는 시스템 경로 지정 시 `sudo` 권한 필요)

### 파일 구성

| 파일 | 설명 |
| :--- | :--- |
| `install-eclipse-x64` | 메인 실행 스크립트 |
| `install-eclipse-x64.completion` | Bash 자동완성 스크립트 (Long 옵션, `--version` 후보 `latest`/연도, `--install-dir` 디렉터리 경로 완성) |

## 적용 방법

### 1. 자동 설치 (`css-install`)

`css-install`이 설치되어 있다면 아래 명령으로 실행 스크립트(`~/.local/bin/install-eclipse-x64`)와 Bash 자동완성 파일(`~/.local/share/bash-completion/completions/install-eclipse-x64`)을 한 번에 설치할 수 있습니다.

```bash
css-install --script install-eclipse-x64
```

`css-install` 초기 설치 및 사용법은 저장소 루트 [README.md](../../README.md)를 참고하세요.

### 2. 수동 등록 (실행 파일)

```bash
chmod +x /path/to/custom-shell-script/IDE/install-eclipse-x64/install-eclipse-x64
mkdir -p ~/.local/bin
ln -sf /path/to/custom-shell-script/IDE/install-eclipse-x64/install-eclipse-x64 \
    ~/.local/bin/install-eclipse-x64
```

> `~/.local/bin`이 `PATH`에 등록되어 있지 않다면 `~/.bashrc`에 `export PATH="$HOME/.local/bin:$PATH"`를 추가한 뒤 `source ~/.bashrc`를 실행하세요.

### 3. 수동 등록 (Bash 자동완성)

```bash
mkdir -p ~/.local/share/bash-completion/completions
ln -sf /path/to/custom-shell-script/IDE/install-eclipse-x64/install-eclipse-x64.completion \
    ~/.local/share/bash-completion/completions/install-eclipse-x64
source ~/.local/share/bash-completion/completions/install-eclipse-x64
```

새 터미널을 열거나 위 `source` 명령을 실행하면 탭(Tab) 자동완성이 활성화됩니다.

## 사용법 및 옵션

```bash
install-eclipse-x64 [옵션]
```

| 옵션 | 설명 |
| :--- | :--- |
| `--version <버전\|latest>` | 지정한 연도 또는 연도-월 접두사(예: `2026`, `2026-12`)와 일치하는 버전이나 최신 버전(`latest`)만 필터링. 미지정 시 최신 버전 목록 출력 |
| `--install-dir <경로>` | Eclipse를 설치할 대상 디렉터리 경로 지정 (기본값: `$HOME/.local/opt/eclipse`) |
| `--unlimited` | 최대 5개 목록 제한을 해제하고 조건에 맞는 전체 버전 목록 출력 |
| `--dry-run` | 실제 다운로드 및 시스템 변경 없이 실행될 명령어만 시뮬레이션 출력 |
| `--help` | 도움말 출력 후 종료 |

> 단축 옵션(`-v`, `-d`, `-h` 등)은 지원하지 않으므로 반드시 Long 옵션을 사용하세요.

## 사용 예시

```bash
# 대화형 버전 목록에서 선택하여 설치/업그레이드 (기본 경로: ~/.local/opt/eclipse)
install-eclipse-x64

# 2026으로 시작하는 버전만 필터링하여 조회
install-eclipse-x64 --version 2026

# 최신 버전만 조회
install-eclipse-x64 --version latest

# 사용자 지정 경로에 설치
install-eclipse-x64 --install-dir ~/apps/eclipse

# 개수 제한 없이 전체 버전 목록 조회
install-eclipse-x64 --unlimited

# 실제 설치 없이 실행 명령만 시뮬레이션
install-eclipse-x64 --dry-run
```

## 설치 및 업그레이드 구성

- **기본 설치 경로**: `~/.local/opt/eclipse` (`--install-dir` 옵션으로 변경 가능)
- **버전 마커 파일**: `<설치 경로>/.install-eclipse-version`
- **CLI 심볼릭 링크**: `~/.local/bin/eclipse` → `<설치 경로>/eclipse`
- **데스크톱 바로가기**: `~/.local/share/applications/eclipse.desktop`
- **기존 설치본 업그레이드 시 자동 보존 항목**:
  - `eclipse.ini`: 기존 `-vm`, `-Xms`, `-Xmx` 및 `-javaagent:`, `-D`, `-XX:`, `--add-opens`, `--add-exports` 사용자 옵션을 새 버전에 병합 (기존 파일은 `eclipse.ini.bak.<타임스탬프>`로 백업)
  - `dropins/`: 디렉터리 내 사용자 플러그인 일괄 이관
  - 설치 루트 JAR 파일: `lombok.jar` 등 설치 루트에 추가된 사용자 JAR 파일 보존
  - 사용자 설정 및 워크스페이스: `~/.eclipse`, `~/.p2` 및 설치 경로 외부의 워크스페이스 유지

## 주의사항

- **워크스페이스 위치**: 워크스페이스가 설치 경로 바깥에 있어야 업그레이드 시 보존됩니다. 설치 경로 내부에 둔 경우 디렉터리 교체 시 함께 삭제됩니다.
- **추가 설치 플러그인**: Eclipse Marketplace 또는 *Install New Software*로 설치한 플러그인은 업그레이드 후 재설치가 필요할 수 있습니다.
- **실행 중인 프로세스 종료**: 설정 손상을 방지하기 위해 설치 경로의 `eclipse`가 실행 중이면 설치가 중단되므로, 먼저 Eclipse를 종료한 뒤 실행하세요.
- **임시 파일 정리**: 다운로드 및 스테이징에 사용된 임시 디렉터리는 정상 종료·오류·중단 시 자동으로 삭제됩니다.
- **플랫폼 강제 지정(테스트용)**: 테스트 등의 목적으로 플랫폼 감지를 강제해야 할 경우 `ECLIPSE_FORCE_OS`, `ECLIPSE_FORCE_ARCH` 환경변수를 사용할 수 있습니다.
