# custom-shell-script

편의를 위해 개발한 Linux 쉘 스크립트 모음입니다.

## 디렉터리 구조 규칙

모든 스크립트는 `<category>/<script>/<script>` 서브디렉터리 패턴으로 관리합니다.

```text
custom-shell-script/
├── css-install
├── css-install.completion
├── IDE/
│   ├── README.md
│   └── install-eclipse-x64/
│       ├── install-eclipse-x64
│       ├── install-eclipse-x64.completion
│       └── README.md
├── ai-agent/
│   ├── README.md
│   ├── install-antigravity-x64/
│   │   ├── install-antigravity-x64
│   │   ├── install-antigravity-x64.completion
│   │   └── README.md
│   └── install-claude-code/
│       ├── install-claude-code
│       ├── install-claude-code.completion
│       └── README.md
├── env/
│   └── dev-env-setup/
│       ├── dev-env-setup
│       ├── dev-env-setup.completion
│       └── README.md
└── git/
    ├── git-log/
    │   └── git-log
    └── git-merge/
        └── git-merge
```

- 실행 스크립트: `<category>/<script>/<script>` → `~/.local/bin/<script>`
- Bash 자동완성 파일 (선택): `<category>/<script>/<script>.completion` → `~/.local/share/bash-completion/completions/<script>`

## 자동 설치 (`css-install`)

### 1. 초기 설치 (`--init`)

원격에서 바로 `css-install`과 Bash 자동완성 파일을 로컬 기본 경로(`~/.local/bin`, `~/.local/share/bash-completion/completions`)에 설치합니다.

```bash
curl -fsSL https://raw.githubusercontent.com/rebri99/custom-shell-script/main/css-install | bash -s -- --init
```

`~/.local/bin`이 `PATH`에 등록되어 있지 않다면 `~/.bashrc`에 아래 구문을 추가한 뒤 `source ~/.bashrc`를 실행하세요.

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2. 사용법

```bash
# 대화형 메뉴로 전체 / 폴더별 / 스크립트별 선택 설치
css-install

# 원격 스크립트 전체 목록 및 로컬 설치 여부 확인
css-install --list

# 특정 폴더(카테고리) 목록만 필터링 조회
css-install --list git
css-install --list env,git
css-install --list --category git

# 전체 스크립트 일괄 설치
css-install --all

# 특정 폴더(카테고리) 전체 설치
css-install --category env,git

# 특정 스크립트만 선택 설치
css-install --script dev-env-setup,git/git-log

# 설치된 스크립트 및 자동완성 제거
css-install --uninstall git-log,git-merge

# 실제 변경 없이 실행 계획만 시뮬레이션
css-install --dry-run --all

# css-install 자체 업데이트
css-install --init
```
