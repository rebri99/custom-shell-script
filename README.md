# custom-shell-script
편의를 위해 개발한 Linux 쉘 스크립트

## 적용 방법
### 1. 폴더 생성
`/home` 디렉토리 밑에 `/bin` 폴더를 생성합니다.

### 2. 경로 지정
`sudo vim ~/.bashrc`를 실행하여 아래 구문을 추가합니다.
```bash
export PATH=$PATH:$HOME/bin
```
