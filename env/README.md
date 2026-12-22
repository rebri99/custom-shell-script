# 개발환경 관련 스크립트 (`env`)

개발환경 구축 및 설정 자동화를 위한 Linux 쉘 스크립트 모음입니다. 각 스크립트는 하위 디렉터리 단위로 관리되며, 상세 설명과 사용법은 해당 디렉터리의 `README.md`를 참고해 주세요.

## 스크립트 목록

| 디렉터리 / 스크립트 | 설명 | 문서 |
| :--- | :--- | :--- |
| `dev-env-setup` | Ubuntu 24.04 LTS / Debian 계열 개발환경 일괄·모듈별 자동 구축(Bootstrap) 스크립트 | [README.md](./dev-env-setup/README.md) |

## 공통 안내

- 실행 스크립트는 `~/.local/bin/<script>`, Bash 자동완성 파일(선택)은 `~/.local/share/bash-completion/completions/<script>` 경로에 설치합니다.
- 자동 설치 도구(`css-install`)를 사용하면 `css-install --category env`로 이 디렉터리의 스크립트를 일괄 설치할 수 있습니다. 자세한 설치 및 `PATH` 설정 방법은 저장소 루트 [README.md](../README.md)를 참고하세요.
- 새로운 개발환경 스크립트를 추가할 때는 `env/<script>/<script>` 서브디렉터리 패턴(선택: `<script>.completion`, `README.md`)으로 구성하고, 위 스크립트 목록 표에 항목을 추가합니다.
