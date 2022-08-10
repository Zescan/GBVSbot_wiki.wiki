# git-for-windows 설치
* https://gitforwindows.org/ 참고

# tortoisegit 설치
> 필수는 아님
* https://tortoisegit.org/ 참고 

# 포크 생성 
* [기존 저장소](https://github.com/crew852/GBVSbot) 접속 
* 우측상단의 "Fork" 선택 
* "Create a new fork" 선택 

# 주요 git 관련 명령어
> 작업 위치에서 실행

`git checkout [URL]`
* github에 저장된 소스를 가져옴

`git status`
* 작업 내역과 저장소의 내역을 비교

`git add`
* 저장소에 파일 추가

`git commit [소스파일] -m "[내용]"`
* 저장소에 변경내역을 저장(반영은 하지 않음)

`git push`
* 저장소에 변경내역 반영

`git push heroku`
> heroku command line 및 저장소 설정이 되어야 실행 가능
* heroku 서버에 변경내역 반영한 뒤 빌드 및 서버 재기동

