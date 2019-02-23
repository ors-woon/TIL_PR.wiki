#### docker study 

업무에서 Docker 를 쓰게 되어, 주말동안 공부를 해볼까 함.


#### 간단한 명령들 

#### search 

`docker search "something"`


docker hub 에서 image 를 검색할 수 있다.

#### pull 

docker hub 에서 image 를 pull 받을 수 있다.

`docker pull ubuntu:latest`

`:tag` 

tag 쪽에 version 을 적어두면, 해당 image를 가져온다. latest 는 가장 최근 이미지 라는 의미.


#### image 목록 

`docker images`

docker 의 이미지 목록을 출력함.

`docker images ubuntu` 를 하면 ubuntu 의 version 별로 이미지를 가져온다.


#### image 실행


`docker run -it ubunut /bin/bash`


-it 를 사용하면 실행한 컨테이너에 bash를 실행할 수 있음.

> --name 을 통해 container 에 이름을 붙일 수도 있다.

#### container 목록 확인

`docker ps -a`

> -a 를 주면 정지된 container 도 실행한다.

#### start 

`docker start "name"`

중지된 container 를 실행한다.


> name 에 id를 쓸 수도 있다. + restart 명령어도 사용 가능.


#### stop 

`docker stop`

실행 중인 container 를 정지 시킨다.


#### attach 

실행한 container 에 접속 할 수 있다.

`docker attach "id"`

bash 로 접근한다 .

#### exec 

도커 외부에서 명령어를 실행 시킬 수 있다.

`docker exec a2936795912d  ls`


도커가 정지된 상태에선 사용할 수 없다.

#### rm 

생성된 컨테이너 삭제 

`docker rm hello`

#### rmi 

이미지 삭제 

`docker rmi ubunut:latest`

만약 tag 를 사용하지않으면 ubuntu 로 된 모든 이미지가 삭제된다.



일단 여기까지 알면, image 생성 및 container 실행 들은 가능함.


2019.02.23

다음은 dockerFile을 생성하는 부분을 정리할 예정.


