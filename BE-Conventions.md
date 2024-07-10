# 🖥️ BE Convention
## 📁 Directory Structure

### Hexagonal Architecture의 domain
- 헥사고널 아키텍처에서의 도메인은 전통적인 mvc 아키텍처의 도메인의 개념과는 다르다.
- 아키텍처 도메인의 엔티티는 db와 연결되어야 하는 실제 필드값을 의미하며 ORM이 적용된다.
- 하지만 헥사고널 아키텍처의 도메인은 실제 서비스에서 일어나야 하는 action을 의미한다.
- 따라서 헥사고널 아키텍처의 model에 생성되는 엔티티는 데이터베이스에 연결되는 맵핑 클래스가 아닌 구현 메소드가 된다.
- 겉으로 보기에는 똑같이 필드값을 만들고 빌더 패턴을 활용하여 생성자를 만들지만 이는 비즈니스 로직에서 해결해야 하는 action을 정의 하는 과정이다
- 따라서 application 서비스에서는 해당 액션을 기반으로 비즈니스 로직이 생성된다. 예를 들어 웹툰 추천을 위한 검색이 서비스에서 구현되어야 한다면, 도메인에서는 추천 action (실제로는 method를 작성), 검색 action을 만들고 서비스에서는 해당 action을 조합하여 추천 검색이라는 비즈니스 로직을 구현한다.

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
│       │               │ 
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
│       │               │   │       ├── WebtoonRecommendationService.java
│       │               │   │       └── WebtoonSearchService.java
│       │               │   │
│       │               │   │
│       │               │   │
│       │               │   └── user/
│       │               │       ├── port/
│       │               │       │   ├── in/
│       │               │       │   │   └── ManageUserUseCase.java
│       │               │       │   └── out/
│       │               │       │       └── UserPersistencePort.java
│       │               │       ├── service/
│       │               │       │   └── UserManagementService.java
│       │               │
│       │               │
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