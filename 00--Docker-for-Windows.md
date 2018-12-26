Docker for Windows
* https://blog.hanumoka.net/2018/04/28/docker-20180428-windows10pro-install-docker/
* https://hub.docker.com/editions/community/docker-ce-desktop-windows

[Docker] 개발 환경으로써 Docker 이용해 보기 
* https://blog.naver.com/koys007/221083689383 

> docker run hello-world
powershell
docker pull continuumio/miniconda3

docker run -i -t continuumio/miniconda3 /bin/bash
python3 -c "print(3*5)"

exit

docker ps -a

bbf4eec6c91d

docker commit bbf4eec6c91d mlearn:init  <--- 이미지 저장 명령
docker images

docker run -i -t mlearn:init /bin/bash

docker attach 977abd71790d     <-- 다시 콘솔로 들어 간다


docker start 977abd71790d   <-- exit 로 중지한 컨테이너 start
docker attach 977abd71790d <-- 콘솔로 들어 간다

호스트 os 홈폴더 마운트하기
docker run -i -t -v C:\Users\kusun\my_dir:/my_dir  continuumio/miniconda3 /bin/bash

* $HOME:$HOME 은 윈도우의 경우 	c:\Users\사용자이름
* kusun 밑에 쓸데 없는 폴더가 많다.
docker run -i -t -v $HOME:$HOME  continuumio/miniconda3 /bin/bash  <--안됨
C:\Users\kusun\my_dirvim

(base) root@b514cb0e9e9a:/# cd /my_dir
(base) root@b514cb0e9e9a:/my_dir# ls
1111.txt
