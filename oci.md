# 오라클 클라우드 계정 설정
* 해외결제 가능한 신용카드 필요 - 인증용, 사용은 무료
* https://www.oracle.com/kr/cloud/free/

# 환경 구성 절차
* 오라클 클라우드 접속 후 create a VM instance 메뉴를 통해 새 인스턴스 생성

* image를 ubuntu 22.04로 설정

* add SSH keys 항목에서 private key, public key 둘 다 다운로드

# SSH 접속 환경 구성
* PuTTY 설치 https://www.putty.org/

* PuTTYgen 사용하여 private key를 변환

* PuTTY로 오라클 클라우드 instance IP와 변환된 key를 사용하여 접속

* `ubuntu` 로 로그인

# 인스턴스 배포 환경 구성
* `sudo apt update` 패키지 갱신

* `sudo apt upgrade` 패키지 버전업

* `sudo apt install python3-pip` 파이썬 pip 설치

# GIT 소스 가져오기
* `git init`

* `git config --global user.name "USER NAME"

* `git config --global user.email "USER EMAIL"

* `git clone 깃허브 repository 주소`


# bot 토큰, 채널 ID 환경변수 설정
* `vi .env`

* `channel_id=채널ID
Bot_token=봇 토큰` 입력


 

> 작업 위치에서 실행

`heroku login`
* heroku 서버에 적용을 준비하기 위한 로그인

`git push heroku`
* github 저장소에 적용된 내역을 heroku 서버에 적용한 뒤 빌드 및 서버 재실행