```
아키텍쳐 그리던 도중에 도커랑 쿠버네티스 관련으로 간단하게 공부하면서 내용 공유해봅니다. 
혹시 잘못되거나 추가되었으면 좋겠다 하는 부분이 있으면 자유롭게 수정해주시면 감사하겠습니다 !
```

# Docker

## 1. 개요
```
가상화 기술을 기반으로 격리된 컨테이너를 만들어 어플리케이션을 실행할 수 있는 오픈소스 플랫폼.
사용자의 OS환경과 별개로 격리된 환경을 제공한다는 점에서 가상 머신(Virtual Machine)과 비슷하다고 생각할 수도 있지만 
VM은 환경 생성 시 Guest OS까지 설치해야 해서 설치 및 실행에 많은 컴퓨팅 자원이 필요한 반면 
Docker 컨테이너는 커널을 제외한 나머지 부분만을 가지고 실행되기 때문에 빠르고 가볍게 격리 환경을 만들어 낼 수 있음
```

![image](https://github.com/user-attachments/assets/68cb4f99-869c-4dbe-82fe-39e02099c100)
 
## 2. 키워드 
- 핵심이 되는 키워드는 `격리`, `호환성`, `편의성` 이라고 이해함 <br>

### 1) 격리
- 컨테이너를 사용하는데 핵심이 되는 개념 `독립된 환경`
- 독립된 환경을 사용하는 이유? 
  1. 사용하는 시스템 별로 필요 조건(다른 프로그램 혹은 의존성 등)이 다르다. 
    
  2. 시스템 구동에 있어서 같은 프로그램 혹은 의존성을 공유하지만 필요한 버전이 다를 수 있다. <br>
  ![image](https://github.com/user-attachments/assets/9f90cf06-44a9-480d-b0ea-f25976a9ea1f) <br>
  - App A와 App B가 모두 구동하는데 App C를 필요로 하지만, 필요로하는 버전이 다를 경우 <br>  
![image](https://github.com/user-attachments/assets/0463f020-0a6a-4ed0-a09a-54e07ab2a7ca)
  - 1.0을 선택하면 B를 사용하지 못하고, 2.0을 선택하면 A를 사용하지 못한다. <br>
![image](https://github.com/user-attachments/assets/5740be39-4297-4a52-94ec-780f16c8c35e)
  - 이런 상황을 피하기위해 격리된 컨테이너에서 각자가 필요한 의존성을 확보하여 실행에 문제가 없게 할 수 있다.     
   
### 2) 호환성
- Docker 이외에도 LXC, Solaris Zones, BSD Jail 같은 컨테이너 기술들이 존재하지만, 이런 기술들은 특정 OS(Solaris, FreeBSD)에서만 동작하기 때문에 <br>
어느 OS에서든 사용할 수 있는 도커가 표준으로 채택되었다.

### 3) 편의성 
- 호환성과 마찬가지로 다른 컨테이너 플랫폼에 비해서 러닝커브가 낮아 쉽게 사용이 가능하고, <br>
탄탄한 생태계를 바탕으로 많은 레퍼런스와 다양한 오픈 소스 및 상용 툴과의 통합을 지원한다(= 다양한 환경에서의 사용이 편하다).

## 3. 용어 
도커 관련 기본적인 용어 정리

### 1) Docker Image
- Docker Image는 특정 시점의 어플리케이션/환경을 정의하는 R/O파일로서 어플리케이션 실행에 필요한 소스 코드, 라이브러리, 종속성 등을 포함하고 있다. 
- 이미지는 읽기 전용 파일 이므로 변경이 불가능하고 이미지를 사용해 Container 생성시 R/W가 가능한 Container Layer를 만들어 쓰기 작업을 수행할 수 있다.
- Layer관련 참고 : [참고1](https://stackoverflow.com/questions/31222377/what-are-docker-image-layers) [참고2](https://docs.docker.com/storage/storagedriver/)
![docker.docs](https://docs.docker.com/storage/storagedriver/images/container-layers.webp)

### 2) Dockerfile 
- Dockerfile 은 도커 이미지를 빌드하기 위한 설정 파일(스크립트)이다. 
- Dockerfile 에 이미지 빌드를 위한 커맨드를 입력하면 build 시 파일에 기재된 순서대로 이미지를 빌드한다. 
- Dockerfile 예시 (더 자세한 내용은 공식 문서나 [참고 블로그](https://wooono.tistory.com/123)를 살펴볼 것)
```
FROM openjdk:17-alpine

# redis 및 tzdata 설치
RUN apk add --no-cache redis tzdata

# 타임존 설정
ENV TZ=Asia/Seoul
RUN cp /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# JAR 파일 복사
COPY build/libs/*.jar app.jar

# JASYPT_KEY ARG 및 ENV 설정
ARG JASYPT_KEY
ENV JASYPT_KEY=$JASYPT_KEY

# 포트 노출 - 생성된 컨테이너에 열어줄 이미지를 정의
EXPOSE 8080

# 애플리케이션 실행 // ENTRYPOINT - 무조건적인 실행, CMD - 실행 시의 옵션에 따라 변경 가능
ENTRYPOINT ["java", "-jar", "/app.jar"]
```
### 3) Container
- 컨테이너는 응용 프로그램이 서로 다른 컴퓨팅 환경에서 빠르고 안정적으로 실행되도록 코드와 모든 종속성을 패키지화하는 소프트웨어의 표준 단위이다.   
- 소프트웨어를 주위 환경으로부터 격리하고 개발과 스테이징 간의 차이에도 불구하고 균일하게 작동하도록 보장한다.

### 4) Registry
- 
- 

### 5) Docker Volume
-
- 

### 6) Docker Network
-
-

## 4. 사용법
도커 사용에 있어서 기본이 되는 커맨드들만 간단히 정리


이외에 필요한 커맨드가 있으면 공식문서 또는 구글링을 통해서 찾자.


# Docker-compose

## 1. 개요
```
docker-compose는 여러 개의 도커 컨테이너를 한 번에 정의하여 생성/삭제하게 해주는 도구이다.
docker-compose.yml 파일을 통해 사용할 이미지와 네트워크, 볼륨 등을 정의하여 다수의 컨테이너를 간단하게 배포 가능하게 해준다.  
```
## 2. 사용법
- docker-compose.yml 파일을 정의한 뒤, `docker-compose -f [docker-compose.yml 경로] up [option]` 명령어를 통해 사용한다.
- docker-compose.yml 파일의 이름은 변해서는 안되며, 하나의 폴더(디렉토리)에 하나의 docker-compose.yml 파일만이 존재해야한다.  
- docker-compose.yml 파일 예시 
```

```
- 기타 커맨드
  - `docker compose down` :
  docker-compose.yml에 정의된 컨테이너들을 정지하고 삭제시킨다.
  - `docker compose stop` :
  docker-compose.yml에 정의된 컨테이너들을 정지시킨다.
  - `docker compose start` :
  파일에 정의되어있지만 정지 상태인 컨테이너들을 실행시킨다. up을 사용해도 무방함.
  - `docker compose ps` :
  도커 컴포즈에 정의되어 실행 중인 컨테이너 목록을 출력한다. 
- 이외의 커맨드나 옵션들에 대해서는 [공식문서](https://docs.docker.com/compose/reference/)나 구글링을 통해서 찾아보기  

# Kubernetes

## 1. 개요
```
Kubernetese(k8s)는 컨테이너 오케스트레이션 도구로 다수의 컨테이너를 생성/삭제 해주고 컨테이너의 네트워크 및 관리를 자동화해주는 도구이다.
```
## 2. 키워드 
### 1) Ochestration
- k8s와 docker compose의 차이가 여기서 발생한다. 
- docker compose는 다수의 컨테이너를 애드훅하게 생성/삭제 하는 반면 <br>
k8s는 etcd에 등록된 manifest file을 기준으로 `이상적인 상태`를 기억, 해당 상태를 유지할 수 있도록 `자동`으로 `관리`해준다. 
- 컨테이너의 `배포`, `제어 및 모니터링`, `네트워킹`, `스케일링` 작업을 해결하기 위해 사용된다.   

## 3. 용어 
쿠버네티스 관련 기본적인 용어 정리
### 1) Cluster
### 2) Node
### 3) Pod
### 4) Service
### 5) ReplicaSet
### 6) Deployment
### 7) Manifest file

## 4. 사용법
