# satisfactory arm 데디섭 자동화 (ARM64)

본 프로젝트는 arm 아키텍처를 사용하는 서버에서의 satisfactory dedicated server를 구축하는 것을 목표로 한다.

## 준비물
- arm 서버
- docker (docker hub에서 이미지를 pull 해야하기에 회원가입 & 로그인 필요)
- git

## 시작 전 준비

- 서버에 Git, Bash, Docker, Docker Compose v2가 필요
- **7777/TCP, 7777/UDP, 8888/TCP** 인바운드 연결을 허용 필요

## 서버 설치 및 실행

서버 터미널에서 아래 명령을 실행

```bash
git clone https://github.com/geo0326/satisfactory-docker-arm.git
cd satisfactory-docker-arm
./run_server.sh
```

-  run_server.sh: 서버 설정 도우미 파일

설치 및 실행 여부를 물으면 `y` 입력후 `enter`. 처음에는 Docker 이미지와 게임 서버 파일을 다운로드하므로 시간이 다소 소요됩니다.

## 게임에서 접속하기

1. Satisfactory 메인 메뉴에서 **서버 관리자(Server Manager)** 를 열고 **서버 추가(Add Server)**를 선택
2. 서버 IP 주소와 포트 `7777`을 입력. (클라우드 서버인경우 **private ip가 아닌** public ip를 입력해야 합니다)
3. 처음 접속한 관리자는 화면 안내에 따라 서버 이름과 관리자 비밀번호를 설정하고 새 게임을 즐기면 됩니다

## 서버 관리

프로젝트 폴더에서 `./run_server.sh`를 다시 실행하면 관리메뉴가 나옵니다

| 메뉴 | 기능 |
| --- | --- |
| 상태 | 서버 컨테이너의 실행 상태 확인 |
| 시작 / 중지 / 재시작 | 서버 실행 제어 |
| 로그 | 최근 로그와 실시간 로그 확인 (`q`로 돌아가기) |
| 삭제 | 컨테이너만 삭제하거나 Docker 이미지까지 함께 삭제 |

서버를 시작할 때마다 게임 서버 파일을 업데이트하고 검증.

## 세이브 백업

세이브와 설정은 프로젝트 폴더의 `server_save_file/`에 저장됩니다. 백업하려면 메뉴에서 서버를 중지한 뒤 이 폴더 전체를 다른 위치에 복사하면 됩니다.

도우미의 **삭제** 메뉴를 사용해도 세이브와 설정이 담긴 `server_save_file/`과 게임 서버 설치 파일이 담긴 `server_file/`은 유지됩니다.
