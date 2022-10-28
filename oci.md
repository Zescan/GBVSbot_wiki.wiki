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

# 인스턴스 기본 환경 구성

`sudo apt update`
* 패키지 갱신

`sudo apt upgrade`
* 패키지 버전업

`sudo apt install python3-pip`
* 파이썬 pip 설치

# GIT 소스 가져오기
`git init`
* 초기화

`git config --global user.name "USER NAME"`
`git config --global user.email "USER EMAIL"`
* 유저 정보 입력

`git clone 깃허브 repository 주소`
* 깃허브 소스 가져오기

# 파이썬 구동 환경 구성

> 작업 위치에서 실행

`pip install discord.py==1.7.2`

`pip install discord-py-interactions==3.0.2`

`pip install python-dotenv`

`pip install pynacl`

`pip install asyncio`

`pip install numpy`

* 봇 구동시 필요한 파이썬 패키지 설치

# bot 토큰, 채널 ID 환경변수 설정

> 작업 위치에서 실행

`vi .env`
* .env 생성 및 편집

`channel_id=채널ID`
`Bot_token=봇 토큰`
* channel id, 봇 토큰 입력 후 저장

# 봇 호스팅
> 작업 위치에서 실행

`tmux`
* 작업 터미널 실행. tmux를 사용하여 실행시 인스턴스 접속 종료해도 실행한 코드는 종료되지 않음

`python3 bot.py`
* 디스코드 봇 24시간 호스팅