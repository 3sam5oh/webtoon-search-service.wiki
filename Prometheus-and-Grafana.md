```
로컬 테스트 단계에서 Metric Design 을 생각해보라 하셔서 정리하는 김에 위키 만들어 둡니다. 
```

# 🔥 Prometheus 
```
프로메테우스 
```
## 1. 개요 

## 2. 키워드 
### 2.1 Pull
Push형 vs Pull 형 모니터링 정리   

### 2.2 Scailibility
약함

### 2.3 추가 필요...

## 3. Metric
- 메트릭은 측정 가능한 무언가(어느 것이든)를 말한다. 
- 측정 가능한 데이터 포인트, 클라우드 인프라 환경의 모니터링에 사용된다. 
- 메트릭 디자인 : 

### 3.1 Metric Type
[metric type 참고 링크](https://prometheus.io/docs/concepts/metric_types/)
- 프로메테우스의 Metric Type에는 `Counter`, `Guage`, `Histogram`, `Summary` 네 유형이 있음. 
- `Counter` : 이벤트의 누적 카운팅. 카운터의 값은 감소할 수 없다.(증가하거나 서버 재시작시 0으로 리셋만 가능) <br>
에러나 usecase에 따른 task 발생 수를 측정하는데 사용 

- `Guage` : 메모리 사용량, 현재 연결 수 등의 최신 측정 값을 보여준다.(실시간 상태 반영) <br>
카운터와 다르게 게이지는 측정 된 엔드 포인트의 상태에 따라 값이 증가/감소 하는 게 가능하다. 

- `Histogram` : 사용자가 지정한 특정 구간(bucket)에서 발생한 이벤트의 횟수를 보여준다. <br>
`Apedx Score`를 계산하는데 사용될 수 있음. 

  - `Apdex Score` : 어플리케이션 성능 관리 기법(APM) 중 하나. 기준치보다 낮은 Apdex가 발생하면 알람을 발생시킬 수 있다. 
Apdex score는 응답 시간을 기준으로 산정 되는데, 
0~1 사이의 값으로 표현되며 0은 모든 요청이 불만족스러울 경우, 1은 모든 요청이 만족스러울 경우를 나타낸다. <br>
이상적인 스코어는 0.9 이상이 된다.<br>
단순히 score파악에서 그치는 것이 아니라 시간대 별로 Apdex score가 낮은 케이스에 대해서 분석하는 작업이 필요하다.<br><br> 
**주요 용어**<br>
S(Satisfied) : 응답 시간이 허용 기준치(T)보다 낮거나 같을 경우  
T(Tolerating) : 응답 시간이 허용 기준치보다는 느리지만 허용 불가 기준치(F)보다는 낮을 경우. F는 보통 T*4로 산정한다.
사용은 가능하지만 불편함을 느끼는 단계 
F(Frustrated) : 응답 시간이 허용 불가 기준치보다 높을 경우. 사용자의 작업이 불가능하다고 판단한다.  <br><br>
[Apdex 참고 링크](https://medium.com/wantedjobs/apdex-score-%EA%B7%B8%EA%B2%83%EC%9D%B4-%EC%95%8C%EA%B3%A0%EC%8B%B6%EB%8B%A4-bfdd27b8089d) 

```
http_request_duration_seconds_bucket{le="0.1"} 100
http_request_duration_seconds_bucket{le="0.5"} 200
http_request_duration_seconds_bucket{le="1"} 250
http_request_duration_seconds_bucket{le="+Inf"} 300

/*
http_request_duration_seconds은 http 요청을 처리하는데 걸리는 시간을 보여주는 메트릭이다. 
수집한 메트릭은 총 횟수가 300회이며, 
각각 0.1초 내에 응답 된 http request 가 100회, 
0.1 ~ 0.5초 사이에 응답 된 횟수가 100(200-100)회, 
0.5 ~ 1초 사이에 응답 된 횟수가 50(250-200)회, 
1초 이상 걸린 응답이 50회(300-250)임을 보여준다.
*/
```

- `Summary` : 전체 시행에서 사용자가 지정한 quntile(백분위)에 해당하는 값을 확인하여 보여준다.
```
http_request_duration_seconds{quantile="0.5"} 0.35
http_request_duration_seconds{quantile="0.9"} 0.85
http_request_duration_seconds{quantile="0.99"} 1.1

quantile 0.5: 백분위가 50인 값이 0.35, 전체 요청 중 50%의 요청이 0.35초 내에 처리되었음을 알려준다. 
0.9: 전체 요청 중 90%에 해당하는 값이 0.85초이며, 90%의 요청이 0.85초 내에 처리되었음을 알려준다. 
0.99 도 마찬가지. 
```

### 3.2 Custom Metric
- 사용자 정의 메트릭.
- Spring이 기본적으로 제공해주는 Metric 외에 특정 메소드 실행 횟수 등을 사용자가 정의하여 메트릭으로 내보낼 수 있다. 
- 어떻게 사용할 수 있을지? 

### 3.3 Metric Name
[Metric Naming 관련 문서](https://prometheus.io/docs/practices/naming/)

### 3.n Metric Design


## n.



# 🙈 Grafana
```
그라파나
```
## 1. 개요 

## 2. 키워드 

## 3. Metric


# Prometheus + Grafana + Spring Actuator (by Docker image)  

- Docker compose 파일 예시 
```
version: "3.8"

networks:
  monitoring:
    driver: bridge

services:    
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    volumes:
      - ./prometheus/config:/etc/prometheus
      - prometheus-data:/prometheus
    ports:
      - 9090:9090
    command:
      - '--storage.tsdb.path=/prometheus'
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: always
    networks:
      - monitoring

  grafana:
    image: grafana/grafana
    container_name: grafana
    ports:
      - 3000:3000
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning/:/etc/grafana/provisioning/
    restart: always
    depends_on:
      - prometheus
    networks:
      - monitoring

volumes:
  grafana-data:
  prometheus-data:
```

- prometheus.yml 파일 예시
```
global:
  scrape_interval: 10s
  evaluation_interval: 10s
scrape_configs:
  - job_name: 'spring-boot-server'
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['host.docker.internal:8080'] // targets에는 프로메테우스가 메트릭을 가져올 서버 주소를 적어준다.
```