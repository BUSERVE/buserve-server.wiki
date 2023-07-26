Welcome to the buserve-server wiki!

# 브랜치 전략
![image](https://github.com/BUSERVE/buserve-server/assets/55042337/3ee5117f-63b9-4ac3-b441-df41e6a7327d)
## main 
* 제품으로 출시될 수 있는 브랜치

## develop
* 개발 중인 기능들이 모이는 브랜치
* main 브랜치에서 배포하기 전까지 develop 브랜치 기준으로 배포할 예정


## feature
* 각 기능을 개발하는 브랜치
* develop 브랜치로부터 "feature/기능" 브랜치를 만들어 기능을 개발한다.
* ex) 예약 기능을 만들 시 "feature/reservation"
* 기능 개발이 끝나면 develop branch로 PR을 보낸다.
