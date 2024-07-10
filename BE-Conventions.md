# 🖥️ BE Convention
## 📁 Directory Structure

### 전체 프로젝트 구조는 예시
```
webtoon-recommendation-service/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── org/
│       │       └── samsamohoh/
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
    │   └── org/
    │       └── samsamohoh/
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

### 헥사고널 아키텍처를 적용한 디렉토리 구조
```

webtoon-recommendation-service
└── src
    └── main
        ├── java
        │   └── com
        │       └── yourcompany
        │           └── webtoonrecommendation
        │               ├── config
        │               │   └── AppConfig.java
        │               ├── domain
        │               │   ├── model
        │               │   │   ├── webtoon
        │               │   │   │   ├── Webtoon.java
        │               │   │   │   └── WebtoonRepository.java
        │               │   │   └── user
        │               │   │       ├── User.java
        │               │   │       └── UserRepository.java
        │               │   └── exception
        │               │       ├── WebtoonNotFoundException.java
        │               │       └── UserNotFoundException.java
        │               ├── application
        │               │   ├── webtoon
        │               │   │   ├── dto
        │               │   │   │   └── WebtoonDTO.java
        │               │   │   ├── port
        │               │   │   │   ├── in
        │               │   │   │   │   └── RecommendWebtoonUseCase.java
        │               │   │   │   └── out
        │               │   │   │       └── WebtoonSearchPort.java
        │               │   │   └── service
        │               │   │       └── RecommendWebtoonService.java
        │               │   └── user
        │               │       ├── dto
        │               │       │   └── UserDTO.java
        │               │       ├── port
        │               │       │   ├── in
        │               │       │   │   └── ManageUserUseCase.java
        │               │       │   └── out
        │               │       │       └── UserDatabasePort.java
        │               │       └── service
        │               │           └── ManageUserService.java
        │               ├── adapter
        │               │   ├── in
        │               │   │   └── web
        │               │   │       ├── v1
        │               │   │       │   ├── webtoon
        │               │   │       │   │   └── WebtoonController.java
        │               │   │       │   └── user
        │               │   │       │       └── UserController.java
        │               │   │       └── v2
        │               │   │           ├── webtoon
        │               │   │           │   └── WebtoonControllerV2.java
        │               │   │           └── user
        │               │   │               └── UserControllerV2.java
        │               │   └── out
        │               │       ├── persistence
        │               │       │   ├── webtoon
        │               │       │   │   └── JpaWebtoonRepository.java
        │               │       │   └── user
        │               │       │       └── JpaUserRepository.java
        │               │       └── search
        │               │           ├── ElasticSearchWebtoonRepository.java
        │               │           └── ElasticSearchClientConfig.java
        │               ├── common
        │               │   ├── utils
        │               │   │   ├── DateUtils.java
        │               │   │   └── StringUtils.java
        │               │   └── constants
        │               │       └── AppConstants.java
        │               ├── security
        │               │   ├── oauth
        │               │   │   ├── CustomOAuth2UserService.java
        │               │   │   ├── OAuth2SuccessHandler.java
        │               │   │   └── OAuth2FailureHandler.java
        │               │   ├── config
        │               │   │   └── SecurityConfig.java
        │               │   └── util
        │               │       └── JwtTokenProvider.java
        │               └── Application.java
        └── resources
            ├── application.yml
            └── logback-spring.xml

```

## 🎨 Code Style