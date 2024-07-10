# 🖥️ BE Convention
## 📁 Directory Structure

### 전체 프로젝트 구조는 예시
```
webtoon-recommendation-service/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── yourcompany/
│       │           └── webtoonrecommendation/
│       │               ├── config/
│       │               ├── domain/
│       │               │   ├── model/
│       │               │   └── exception/
│       │               ├── application/
│       │               │   ├── port/
│       │               │   ├── service/
│       │               │   └── dto/
│       │               ├── adapter/
│       │               │   ├── in/
│       │               │   │   └── web/
│       │               │   └── out/
│       │               │       ├── persistence/
│       │               │       └── external/
│       │               └── common/
│       │                   ├── utils/
│       │                   └── constants/
│       └── resources/
│           ├── application.yml
│           └── logback-spring.xml
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
│
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── configmap.yaml
│
├── argocd/
│   └── argocd-app-config.yaml
│
├── monitoring/
│   ├── prometheus/
│   │   └── prometheus-config.yml
│   └── grafana/
│       ├── dashboards/
│       │   └── webtoon-dashboard.json
│       └── datasources/
│           └── prometheus-datasource.yml
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── backend.tf
│   └── modules/
│       ├── eks/
│       │   └── ...
│       └── rds/
│           └── ...
│
├── scripts/
│   ├── setup-environment.sh
│   └── deploy.sh
│
├── build.gradle
├── settings.gradle
└── README.md

```

### 테스트 코드의 구조 예시
```

src/
└── test/
    ├── java/
    │   └── com/
    │       └── yourcompany/
    │           └── webtoonrecommendation/
    │               ├── domain/
    │               │   ├── model/
    │               │   │   ├── WebtoonTest.java
    │               │   │   └── UserTest.java
    │               │   └── exception/
    │               │       ├── WebtoonNotFoundExceptionTest.java
    │               │       └── UserNotFoundExceptionTest.java
    │               ├── application/
    │               │   ├── port/
    │               │   │   ├── in/
    │               │   │   │   ├── RecommendWebtoonUseCaseTest.java
    │               │   │   │   └── ManageUserUseCaseTest.java
    │               │   │   └── out/
    │               │   │       ├── WebtoonSearchPortTest.java
    │               │   │       └── UserDatabasePortTest.java
    │               │   ├── service/
    │               │   │   ├── RecommendWebtoonServiceTest.java
    │               │   │   └── ManageUserServiceTest.java
    │               │   └── dto/
    │               │       ├── WebtoonDTOTest.java
    │               │       └── UserDTOTest.java
    │               ├── adapter/
    │               │   ├── in/
    │               │   │   └── web/
    │               │   │       ├── WebtoonControllerTest.java
    │               │   │       └── UserControllerTest.java
    │               │   └── out/
    │               │       ├── persistence/
    │               │       │   ├── WebtoonRepositoryAdapterTest.java
    │               │       │   └── UserRepositoryAdapterTest.java
    │               │       └── external/
    │               │           └── ExternalRecommendationServiceAdapterTest.java
    │               ├── common/
    │               │   └── utils/
    │               │       ├── DateUtilsTest.java
    │               │       └── StringUtilsTest.java
    │               └── integration/
    │                   ├── WebtoonRecommendationIntegrationTest.java
    │                   └── UserManagementIntegrationTest.java
    └── resources/
        ├── application-test.yml
        └── test-data.sql

```

## 🎨 Code Style