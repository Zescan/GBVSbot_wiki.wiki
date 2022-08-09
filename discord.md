# 안내 
* 로컬 환경에서 봇을 확인하려 할 필요가 있을 경우 봇을 등록하여 사용할 수 있습니다. 
* 저장소에 있는 .env 정보는 실 구동 중인 디코 서버의 토큰 및 채널 아이디 정보를 갖고 있습니다. 변경되지 않도록 주의 바랍니다. 

# 봇 등록 
* [Discord Developer Portal](https://discord.com/developers)에 접속
* 로그인
* Applications 탭 선택 
* New Application 버튼 선택 
* 봇 이름 입력 

# 봇 토큰 확인 
> 토큰은 생성 시점에서만 조회할 수 있기 때문에 .env에 기록한 뒤로는 새로 생성하지 않도록 주의 

* [Discord Developer Portal](https://discord.com/developers)에 접속
* 로그인
* Applications 탭 선택 
* 봇 선택 
* Bot 탭 선택 
* Reset Token 버튼 선택 후 토큰 확인 

# 채널 아이디 확인 
* 디코 채널에 우클릭 
* Copy ID 선택 
* .env 파일의 channel_id값에 붙여넣기 