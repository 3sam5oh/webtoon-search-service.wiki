# 🖥️ BE Convention
## 📁 Directory Structure

### Hexagonal Architecture의 domain
- 헥사고널 아키텍처에서의 도메인은 전통적인 mvc 아키텍처의 도메인의 개념과는 다르다.
- 아키텍처 도메인의 엔티티는 db와 연결되어야 하는 실제 필드값을 의미하며 ORM이 적용된다.
- 하지만 헥사고널 아키텍처의 도메인은 실제 서비스에서 일어나야 하는 action을 의미한다.
- 따라서 헥사고널 아키텍처의 model에 생성되는 엔티티는 데이터베이스에 연결되는 맵핑 클래스가 아닌 구현 메소드가 된다.
- 겉으로 보기에는 똑같이 필드값을 만들고 빌더 패턴을 활용하여 생성자를 만들지만 이는 비즈니스 로직에서 해결해야 하는 action을 정의 하는 과정이다
- 따라서 application 서비스에서는 해당 액션을 기반으로 비즈니스 로직이 생성된다. 예를 들어 웹툰 추천을 위한 검색이 서비스에서 구현되어야 한다면, 도메인에서는 추천 action (실제로는 method를 작성), 검색 action을 만들고 서비스에서는 해당 action을 조합하여 추천 검색이라는 비즈니스 로직을 구현한다.


### 헥사고널 아키텍처를 적용한 디렉토리 구조 예시

<details>

```
src/
└── main/
    └── java/
        └── org/
            └── samsamohoh/
                └── webtoonrecommendation/
                    ├── application/
                    │   ├── model/
                    │   │   ├── webtoon/
                    │   │   │   └── Webtoon.java
                    │   │   └── user/
                    │   │       └── User.java
                    │   ├── service/
                    │   │   ├── webtoon/
                    │   │   │   ├── WebtoonService.java
                    │   │   │   ├── WebtoonRecommendationService.java
                    │   │   │   └── WebtoonSearchService.java
                    │   │   └── user/
                    │   │       └── UserService.java
                    │   └── port/
                    │       ├── in/
                    │       │   ├── webtoon/
                    │       │   │   ├── RecommendWebtoonUseCase.java
                    │       │   │   └── SearchWebtoonUseCase.java
                    │       │   └── user/
                    │       │       └── ManageUserUseCase.java
                    │       └── out/
                    │           ├── webtoon/
                    │           │   ├── WebtoonPersistencePort.java
                    │           │   └── WebtoonSearchPort.java
                    │           └── user/
                    │               └── UserPersistencePort.java
                    └── adapter/
                        ├── in/
                        │   └── rest/
                        │       ├── dto/
                        │       │   ├── WebtoonDTO.java
                        │       │   └── UserDTO.java
                        │       ├── WebtoonController.java
                        │       └── UserController.java
                        └── out/
                            ├── persistence/
                            │   ├── webtoon/
                            │   │   └── JpaWebtoonPersistenceAdapter.java
                            │   └── user/
                            │       └── JpaUserPersistenceAdapter.java
                            └── search/
                                └── OpenSearchWebtoonAdapter.java
```
</details>

### 테스트 Hexagonal Architecture 예시

<details>

```

```
</details>

### 헥사고널 아키텍처 코드 스타일을 고려한 개선 버전

<details>

```
src/
└── main/
    └── java/
        └── org/
            └── samsamohoh/
                └── webtoonsearch/
                    ├── WebtoonSearchApplication.java
                    ├── domain/
                    │   └── SearchableWebtoon.java
                    ├── application/
                    │   ├── port/
                    │   │   ├── in/
                    │   │   │   └── SearchWebtoonUseCase.java
                    │   │   └── out/
                    │   │       └── LoadWebtoonPort.java
                    │   └── service/
                    │       └── SearchWebtoonService.java
                    ├── adapter/
                    │   ├── in/
                    │   │   └── rest/
                    │   │       └── SearchWebtoonController.java
                    │   └── out/
                    │       ├── opensearch/
                    │       │   └── OpenSearchWebtoonRepository.java
                    │       └── persistence/
                    │           └── JpaUserRepository.java  // 향후 구현
                    └── config/
                        └── OpenSearchConfig.java
```
</details>

#### 테스트 구조

```
## 🎨 Code Style