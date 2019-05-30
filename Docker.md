## Quick Start

### Docker Basic

```
docker run -it ubuntu
docker run -itd ubuntu
docker attach <id>
docker ps
docker exec -it <id> bash
```

### Docker Machine

```
docker-machine create –driver=virtualbox machine1
docker-machine ls
docker-machine ssh machine1
inside machine1 run: docker run hello-world
```

### Restrict Memory

```
docker run --memory 512MB --name nginx3 -d nginx
```

### Restrict CPU

```
docker run --cpu-period=1000000 --cpu-quota=500000 --name cputest2 -it cento
```

### Resources

Spring Boot + Build Docker Image

http://www.ityouknow.com/springboot/2018/03/19/spring-boot-docker.html

Spring Boot + Build Docker Image Sample Project

https://github.com/carnellj/spmia-chapter1

MSSQL on docker

https://dotblogs.com.tw/swater111/2017/01/16/183653

Docker Introduction

https://philipzheng.gitbooks.io/docker_practice/content/data_management/volume.html