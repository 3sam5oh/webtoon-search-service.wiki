# 🖥️ BE Convention
## 📁 Directory Structure

### 프로젝트 Hexagonal Architecture 예시
```
webtoon-recommendation-service/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── org/
│       │       └── samsamohoh/
│       │           └── projectname/
│       │               ├── config/
│       │               ├── domain/
│       │               │   ├── model/
│       │               │   └── exception/
│       │               ├── application/
│       │               │   ├── port/
│       │               │   │   ├── in/
│       │               │   │   └── out/
│       │               │   ├── service/
│       │               │   └── dto/
│       │               ├── adapter/
│       │               │   ├── in/
│       │               │   │   └── web/
│       │               │   └── out/
│       │               │       ├── persistence/
│       │               │       └── external/
│       │               ├── common/
│       │               │   ├── utils/
│       │               │   └── constants/
│       │               └── security/
│       │                   ├── config/
│       │                   ├── oauth2/
│       │                   ├── jwt/
│       │                   └── userdetails/
│       └── resources/
│
├── .github/
│   └── workflows/
│
├── docker/
│
├── k8s/
│
├── argocd/
│
├── monitoring/
│   ├── prometheus/
│   └── grafana/
│
├── terraform/
│   └── modules/
│
├── scripts/
│
├── build.gradle
├── settings.gradle
└── gradlew
```

### 테스트 Hexagonal Architecture 예시
```
src/
└── test/
    ├── java/
    │   └── org/
    │       └── samsamohoh/
    │           └── projectname/
    │               ├── domain/
    │               │   └── model/
    │               ├── application/
    │               │   └── service/
    │               ├── adapter/
    │               │   ├── in/
    │               │   │   └── web/
    │               │   └── out/
    │               │       └── persistence/
    │               ├── security/
    │               │   ├── oauth2/
    │               │   └── jwt/
    │               └── integration/
    └── resources/
```

### 헥사고널 아키텍처를 적용한 디렉토리 구조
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
│       │               │   ├── AppConfig.java
│       │               │   └── OpenSearchConfig.java
│       │               ├── domain/
│       │               │   ├── webtoon/
│       │               │   │   ├── Webtoon.java
│       │               │   │   └── WebtoonRepository.java
│       │               │   ├── user/
│       │               │   │   ├── User.java
│       │               │   │   └── UserRepository.java
│       │               │   └── exception/
│       │               │       ├── WebtoonNotFoundException.java
│       │               │       └── UserNotFoundException.java
│       │               ├── application/
│       │               │   ├── webtoon/
│       │               │   │   ├── port/
│       │               │   │   │   ├── in/
│       │               │   │   │   │   ├── RecommendWebtoonUseCase.java
│       │               │   │   │   │   └── SearchWebtoonUseCase.java
│       │               │   │   │   └── out/
│       │               │   │   │       └── WebtoonSearchPort.java
│       │               │   │   ├── service/
│       │               │   │   │   ├── WebtoonRecommendationService.java
│       │               │   │   │   └── WebtoonSearchService.java
│       │               │   │   └── dto/
│       │               │   │       ├── WebtoonDTO.java
│       │               │   │       └── WebtoonSearchDTO.java
│       │               │   └── user/
│       │               │       ├── port/
│       │               │       │   ├── in/
│       │               │       │   │   └── ManageUserUseCase.java
│       │               │       │   └── out/
│       │               │       │       └── UserPersistencePort.java
│       │               │       ├── service/
│       │               │       │   └── UserManagementService.java
│       │               │       └── dto/
│       │               │           └── UserDTO.java
│       │               ├── adapter/
│       │               │   ├── in/
│       │               │   │   └── web/
│       │               │   │       ├── v1/
│       │               │   │       │   ├── webtoon/
│       │               │   │       │   │   ├── WebtoonController.java
│       │               │   │       │   │   └── WebtoonSearchController.java
│       │               │   │       │   └── user/
│       │               │   │       │       └── UserController.java
│       │               │   │       └── v2/
│       │               │   │           ├── webtoon/
│       │               │   │           │   ├── WebtoonControllerV2.java
│       │               │   │           │   └── WebtoonSearchControllerV2.java
│       │               │   │           └── user/
│       │               │   │               └── UserControllerV2.java
│       │               │   └── out/
│       │               │       ├── persistence/
│       │               │       │   ├── webtoon/
│       │               │       │   │   └── JpaWebtoonRepository.java
│       │               │       │   └── user/
│       │               │       │       └── JpaUserRepository.java
│       │               │       └── search/
│       │               │           └── OpenSearchWebtoonRepository.java
│       │               ├── common/
│       │               │   ├── utils/
│       │               │   │   ├── DateUtils.java
│       │               │   │   └── StringUtils.java
│       │               │   └── constants/
│       │               │       └── AppConstants.java
│       │               └── security/
│       │                   ├── config/
│       │                   │   └── SecurityConfig.java
│       │                   ├── oauth2/
│       │                   │   ├── CustomOAuth2UserService.java
│       │                   │   └── OAuth2SuccessHandler.java
│       │                   ├── jwt/
│       │                   │   ├── JwtTokenProvider.java
│       │                   │   └── JwtAuthenticationFilter.java
│       │                   └── userdetails/
│       │                       └── CustomUserDetailsService.java
│       └── resources/
│           ├── application.yml
│           └── logback-spring.xml
│
├── build.gradle
├── settings.gradle
└── gradlew
```

#### 테스트 구조
```
src/
└── test/
    ├── java/
    │   └── org/
    │       └── samsamohoh/
    │           └── webtoonrecommendation/
    │               ├── domain/
    │               │   ├── webtoon/
    │               │   │   └── WebtoonTest.java
    │               │   └── user/
    │               │       └── UserTest.java
    │               ├── application/
    │               │   ├── webtoon/
    │               │   │   └── service/
    │               │   │       ├── WebtoonRecommendationServiceTest.java
    │               │   │       └── WebtoonSearchServiceTest.java
    │               │   └── user/
    │               │       └── service/
    │               │           └── UserManagementServiceTest.java
    │               ├── adapter/
    │               │   ├── in/
    │               │   │   └── web/
    │               │   │       ├── v1/
    │               │   │       │   ├── webtoon/
    │               │   │       │   │   ├── WebtoonControllerTest.java
    │               │   │       │   │   └── WebtoonSearchControllerTest.java
    │               │   │       │   └── user/
    │               │   │       │       └── UserControllerTest.java
    │               │   │       └── v2/
    │               │   │           ├── webtoon/
    │               │   │           │   ├── WebtoonControllerV2Test.java
    │               │   │           │   └── WebtoonSearchControllerV2Test.java
    │               │   │           └── user/
    │               │   │               └── UserControllerV2Test.java
    │               │   └── out/
    │               │       ├── persistence/
    │               │       │   ├── webtoon/
    │               │       │   │   └── JpaWebtoonRepositoryTest.java
    │               │       │   └── user/
    │               │       │       └── JpaUserRepositoryTest.java
    │               │       └── search/
    │               │           └── OpenSearchWebtoonRepositoryTest.java
    │               ├── security/
    │               │   ├── oauth2/
    │               │   │   └── CustomOAuth2UserServiceTest.java
    │               │   └── jwt/
    │               │       └── JwtTokenProviderTest.java
    │               └── integration/
    │                   ├── webtoon/
    │                   │   ├── WebtoonRecommendationIntegrationTest.java
    │                   │   └── WebtoonSearchIntegrationTest.java
    │                   └── user/
    │                       └── UserManagementIntegrationTest.java
    └── resources/
        └── application-test.yml
```
## 🎨 Code Style