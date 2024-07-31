> Prometheus / Grafana 모니터링 아키텍쳐 구성하면서 관련 내용들 정리해봅니다. 내용 추가 환영

# 🔥 Prometheus
[Prometheus Helm Chart](https://github.com/prometheus-community/helm-charts)


# 🦖 Grafana
[Grafana Helm Chart](https://github.com/grafana/helm-charts)


# ⚒️ 구현
> [!Note] Helm Chart를 사용하여 구현하였습니다. Helm 관련 위키는 별도로 정리 예정

### 1. 설계

### n. 에러
> 프로젝트 진행 중 발생한 에러 정리
#### 1. Kube Prometheus Stack
> 처음 스택을 구현할 때는 Prometheus/Grafana 각각 구현하지 않고, Kube Prometheus Stack 을 사용하여 한 번에 구현하려고 하였음.
문제점 정리하기 
