# 🖥️ Port & Adapter Architecture
## 📁 Directory Structure

### Port & Adapter Architecture의 domain
- 헥사고널 아키텍처에서의 도메인은 전통적인 mvc 아키텍처의 도메인의 개념과는 다르다.
- 전통적인 mvc 아키텍처 도메인의 엔티티는 db와 연결되어야 하는 실제 필드값을 의미하며 ORM이 적용된다.
- 하지만 헥사고널 아키텍처의 도메인은 실제 서비스에서 일어나야 하는 action을 정의한다.
- 따라서 헥사고널 아키텍처의 domain(model)에 생성되는 엔티티는 데이터베이스에 연결되는 맵핑 클래스가 아닌 구현 메소드가 된다.
- 겉으로 보기에는 똑같이 필드값을 만들고 빌더 패턴을 활용하여 생성자를 만들지만 이는 비즈니스 로직에서 해결해야 하는 action을 정의 하는 과정이다
- 따라서 application 서비스에서는 해당 액션을 기반으로 비즈니스 로직이 생성된다. 예를 들어 웹툰 추천을 위한 검색이 서비스에서 구현되어야 한다면, 도메인에서는 추천 action (실제로는 method를 작성), 검색 action을 만들고 서비스에서는 해당 action을 조합하여 추천 검색이라는 비즈니스 로직을 구현한다.
- 물론 헥사고널 아키텍처의 domain에도 orm을 통한 db와 통신을 할 수 있는 엔티티로 만드는 것은 가능하지만 그렇게 되는 경우 특정 영속성 레이어에 종속이 되기 때문에 권장되지 않는다.

#### Port & Adapter Architecture 도입 전 고려 사항
- 헥사고널 아키텍처는 기존의 mvc 아키텍처와는 다르게 대부분의 통신을 추상화를 통해서 이루어지기 때문에 화면과 db의 영향을 받지 않고 서비스 로직을 만들 수 있다는 장점이 있다.
- 하지만 이러한 추상화는 가독성이 낮아진다는 단점이 있으며, 이러한 이유로 간단하거나 또는 유지 보수를 하기 위한 인원이 자주 교체 되는 서비스에는 헥사고널 아키텍처를 도입 하게 된다면 후임자가 코드를 이해하기 위해서 많은 리소스를 사용해야 한다.
- 따라서 헥사고널 아키텍처를 도입하기 전에는 서비스 로직이 자주 변경되는지, 유지 보수를 위한 인원이 자주 교체되는지, 간단한 서비스를 구현하기 위한 프로그램인지를 고민하고 도입 하는 것을 추천한다.
- 여러 화면과 db 연결을 고려한다면 헥사고널 아키텍처는 좋은 선택이 될 수 있다. 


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
webtoon-search/      // root 디렉토리
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── samsamohoh/
│                   └── webtoonsearch/
│                       ├── WebtoonSearchApplication.java
│                       ├── adapter/
│                       │   ├── in/
│                       │   │   └── rest/
│                       │   │       ├── SearchWebtoonController.java     // controller
│                       │   │       └── dto/
│                       │   │           └── WebtoonSearchResponseDto.java
│                       │   └── out/
│                       │       ├── opensearch/
│                       │       │   └── OpenSearchWebtoonRepository.java // 외부 db 연결
│                       │       └── persistence/
│                       │           └── JpaUserRepository.java        // 향후 구현을 위한 자리 표시
│                       ├── application/
│                       │   ├── domain/
│                       │   │   ├── SearchableWebtoon.java            // Serivce layer 구현을 위한 action 정의
│                       │   │   └── User.java                         // 향후 구현을 위한 자리 표시
│                       │   ├── port/
│                       │   │   ├── in/
│                       │   │   │   └── SearchWebtoonUseCase.java     // interface 추상화
│                       │   │   └── out/
│                       │   │       └── LoadWebtoonPort.java          // interface 추상화
│                       │   └── service/
│                       │       └── SearchWebtoonService.java         // UseCase 구현 클래스
│                       └── config/
│                           └── OpenSearchConfig.java                 // 외부 설정
├── build.gradle
└── docker-compose.dev.yml       // local 개발용 opensearch image pull
```
</details>

### 헥사고널 아키텍처 코드 스타일을 고려한 개선 버전 2

<details>

```
webtoon-search/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── samsamohoh/
│       │           └── webtoonsearch/
│       │               ├── WebtoonSearchApplication.java
│       │               ├── adapter/
│       │               │   ├── in/
│       │               │   │   └── web/
│       │               │   │       ├── SearchWebtoonController.java
│       │               │   │       └── vo/
│       │               │   │           └── SearchWebtoonResponseVO.java
│       │               │   └── out/
│       │               │       └── persistence/
│       │               │           ├── OpenSearchWebtoonAdapter.java
│       │               │           ├── OpenSearchWebtoonRepository.java
│       │               │           └── entity/
│       │               │               └── SearchableWebtoonEntity.java
│       │               └── application/
│       │                   ├── domain/
│       │                   │   └── SearchableWebtoon.java
│       │                   ├── dto/
│       │                   │   └── SearchWebtoonResultDTO.java
│       │                   ├── port/
│       │                   │   ├── in/
│       │                   │   │   └── SearchWebtoonUseCase.java
│       │                   │   └── out/
│       │                   │       └── LoadWebtoonPort.java
│       │                   └── service/
│       │                       └── SearchWebtoonService.java
│       └── resources/
│           └── application.yml
└── build.gradle
```
</details>

### 헥사고널 아키텍처 코드 스타일을 고려한 개선 버전 3

<details>

```
webtoon-search/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── samsamohoh/
│       │           └── webtoonsearch/
│       │               ├── WebtoonSearchApplication.java
│       │               ├── adapter/
│       │               │   ├── in/
│       │               │   │   └── web/
│       │               │   │       ├── SearchWebtoonController.java
│       │               │   │       └── vo/
│       │               │   │           └── SearchWebtoonResponseVO.java
│       │               │   └── out/
│       │               │       └── persistence/
│       │               │           ├── OpenSearchWebtoonAdapter.java
│       │               │           ├── OpenSearchWebtoonRepository.java
│       │               │           └── entity/
│       │               │               └── SearchableWebtoonEntity.java
│       │               └── application/
│       │                   ├── domain/
│       │                   │   └── SearchableWebtoon.java
│       │                   ├── dto/
│       │                   │   └── SearchWebtoonResultDTO.java
│       │                   ├── port/
│       │                   │   ├── in/
│       │                   │   │   └── SearchWebtoonUseCase.java
│       │                   │   └── out/
│       │                   │       └── LoadWebtoonPort.java
│       │                   └── service/
│       │                       └── SearchWebtoonService.java
│       └── resources/
│           └── application.yml
└── build.gradle
```
</details>

## 🎨 Code Style
- 추후 추가 예정
