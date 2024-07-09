# JAVA(JDK)

# Spring Boot

# Lombok

# MapStruct

# Spring Security

# JWT

# Sops

# DB MySQL

# OpenSearch(with dependency)

# Loki

# Redis / ElasticCache

# Nginx

# LogStash / Fluentbit

# Doker

# K8s

# Grafana, Prometheus

<br><br>

***

# Grafana k6

- version: 0.52.x
- CLI 도구로 설치해서 사용
- Javasccript 사용

[Grafana k6 공식 문서](https://grafana.com/docs/k6/latest/)

### 의견
- 사용 방법 스터디 필요

<br><br>

***

# Amazon S3(with dependency)
### Amazon S3
1. 주요 목적: 일반적인 데이터 저장 및 액세스
2. 액세스 속도: 즉시 또는 거의 즉시 액세스 가능 (밀리초 단위)
3. 비용: 고가용성 및 신속한 액세스를 제공하므로 비교적 높은 비용
4. 사용 사례: 자주 액세스해야 하는 데이터, 웹 사이트 콘텐츠, 데이터 백업 및 복구, 빅데이터 분석, 모바일 및 IoT 애플리케이션 데이터 저장소
5. 스토리지 클래스: 여러 스토리지 클래스가 있어 사용 패턴에 따라 비용 최적화 가능.
예를 들어, Standard, Standard-IA (Infrequent Access), One Zone-IA, Intelligent-Tiering 등

### Amazon S3 Glacier
1. 주요 목적: 장기 아카이빙 및 백업, 드물게 액세스하는 데이터 저장
2. 액세스 속도: 느린 액세스 시간. Standard, Bulk, Expedited 세 가지 복구 옵션이 있으며, 몇 분에서 몇 시간까지 걸릴 수 있음
3. 비용: 매우 저렴한 비용. 주로 장기 보관을 위한 저비용 스토리지
4. 사용 사례: 법적 규제 준수를 위한 데이터 보관, 디지털 자산 아카이빙, 로그 및 분석 데이터 장기 저장
5. 스토리지 클래스: Glacier 및 Glacier Deep Archive. Glacier Deep Archive는 Glacier보다 더 저렴하지만 복구 시간이 더 오래 걸림

<br>

**복구 시간**

Amazon S3 Glacier
- Expedited: 몇 분 이내에 액세스 가능
- Standard: 3~5시간 내에 액세스 가능
- Bulk: 5~12시간 내에 액세스 가능

Amazon S3 Glacier Deep Archive
- Standard: 12시간 이내에 액세스 가능
- Bulk: 48시간 이내에 액세스 가능

[S3 Pricing](https://aws.amazon.com/ko/s3/pricing/)

<img width="1140" alt="스크린샷 2024-07-09 오후 3 57 46" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/03a01df8-7d31-4aa9-8d29-0146e0fc19bd">
<img width="1140" alt="스크린샷 2024-07-09 오후 3 58 10" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/19e7975b-f0f2-4bb4-b538-4dca29fe3577">

### Dependencies
- implementation(platform("software.amazon.awssdk:bom:2.21.1"))
- implementation("software.amazon.awssdk:s3")

[aws-sdk-java-v2 Github](https://github.com/aws/aws-sdk-java-v2/blob/master/README.md)

[AWS SDK JDK 21 support](https://github.com/search?q=repo%3Aaws%2Faws-sdk-java-v2%20jdk&type=code)

<img width="419" alt="스크린샷 2024-07-09 오후 5 13 53" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/feb9e4df-b708-406c-935f-8d24b41a2a87">

### 의견
- 데이터 액세스가 잦지 않고 로그 파일 아카이빙 용도로 사용하기에 비용이 더 저렴한 Amazon S3 Glacier 사용이 적절할 듯 합니다.

<br><br>

***

# LLM - Open AI / Ollama(Llama3 8B)
### Open AI
- version: 4.0.0

[Open AI API Pricing](https://openai.com/api/pricing/)

<img width="700" alt="스크린샷 2024-07-09 오후 2 34 57" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/4fb0bbbe-c0d5-4d4a-87d4-949903a5bfd2">
<img width="700" alt="스크린샷 2024-07-09 오후 2 35 16" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/4a642b88-d95b-453b-a8a7-f50084145e36">


### Ollama(Llama3 8B)

[Ollama Github](https://github.com/ollama/ollama),
[Llama 3 Requirements](https://llamaimodel.com/requirements/)

<img width="647" alt="스크린샷 2024-07-09 오후 2 46 44" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/f41f3e77-a79d-4165-b97d-95e4fe062f3e">
<img width="1119" alt="스크린샷 2024-07-09 오후 2 46 21" src="https://github.com/3sam5oh/webtoon-recommendation-service/assets/45275759/d3df9e93-266f-4546-87bc-377f0df793a2">

### 의견
- 프로젝트 진행 시 사용 token은 100만건으로 충분할 듯하여 5달러 지불하고 GPT 사용하는게 좋아보입니다.