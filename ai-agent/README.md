# AI 에이전트 설치 스크립트 (`ai-agent`)

AI 에이전트 및 관련 데스크톱 도구의 조회·설치·업데이트를 자동화하는 Linux 쉘 스크립트 모음입니다. 각 스크립트는 하위 디렉터리 단위로 관리되며, 상세 설명과 사용법은 해당 디렉터리의 `README.md`를 참고해 주세요.

## 스크립트 목록

| 디렉터리 / 스크립트 | 설명 | 문서 |
| :--- | :--- | :--- |
| `install-antigravity-x64` | Google Antigravity 공식 저장소에서 버전(2.x 이상)을 조회·다운로드하여 설치·업데이트하는 대화형 스크립트 (Linux / macOS 지원) | [README.md](./install-antigravity-x64/README.md) |
| `install-claude-code` | Anthropic 공식 APT 저장소에서 Linux용 Claude Desktop(GUI, `claude-desktop`) 패키지를 조회·SHA256 검증·설치/업데이트하는 스크립트 (Debian / Ubuntu 지원) | [README.md](./install-claude-code/README.md) |

## 공통 안내

- 실행 스크립트는 `~/.local/bin/<script>`, Bash 자동완성 파일(선택)은 `~/.local/share/bash-completion/completions/<script>` 경로에 설치합니다.
- 자동 설치 도구(`css-install`)를 사용하면 `css-install --category ai-agent`로 이 디렉터리의 스크립트를 일괄 설치할 수 있습니다. 자세한 설치 및 `PATH` 설정 방법은 저장소 루트 [README.md](../README.md)를 참고하세요.
- 새로운 AI 에이전트 관련 스크립트를 추가할 때는 `ai-agent/<script>/<script>` 서브디렉터리 패턴(선택: `<script>.completion`, `README.md`)으로 구성하고, 위 스크립트 목록 표에 항목을 추가합니다.
