# ⚙️ Ground Rule
## collaboration
우리 팀은 효율적인 협업을 위해 다음 도구들을 활용합니다

1. **GitHub Discussions:**
> - 프로젝트 관련 토론 및 아이디어 공유
> - 주간 회의 안건 및 결과 정리 (일일 회의)
> - 기술적 의사결정 기록 (멘토링 일지)

2. **GitHub Projects:**
> - 스프린트 계획 및 작업 항목 관리
> - 각 작업의 진행 상황 추적
> - 마일스톤 및 릴리스 계획 수립

3. **Discord:**
> - 실시간 커뮤니케이션 및 빠른 의사결정
> - 기술 지원 및 문제 해결을 위한 채널 운영

## Git Commit Convention
### Commit Structure
커밋 메시지 작성 시 주의사항:
> 1. 제목은 50자 이내로 제한
> 2. 제목의 형식: \<type>(\<scope>) \<short summary>
>    - type과 scope는 반드시 영문 소문자로 작성
>    - summary는 첫 글자만 대문자로 시작
> 3. 제목 끝에 마침표 생략
> 4. 제목 작성 규칙:
>    - 영문: 동사 원형으로 시작하는 명령문으로 작성 (예: "Add feature", "Fix bug")
>    - 한글: 명사형으로 끝나도록 작성 (예: "기능 추가", "버그 수정")
> 5. 본문은 한글 또는 영문으로 작성 가능하며, 20자마다 줄바꿈 (적절 길이를 유지해 주세요!)
> 6. 본문은 "어떻게"보다 "무엇을", "왜"에 초점을 맞춰 작성
> 7. 이슈 참조는 다음 키워드를 사용하여 작성:
>    - 관련 이슈 언급 시: "Related to #이슈번호"
>    - 이슈 해결 시: "Closes #이슈번호" 또는 "Fixes #이슈번호"
> 9. 여러 이슈 참조 시 쉼표로 구분 (예: "Closes #42, #45")
>    - 본문과 이슈 참조 사이에는 빈 줄을 삽입하여 구분 

#### 예시(영문)
```
feat(user) Implement createUser method

- Add createUser method in UserService
- Implement input validation for user data
- Create unit tests for createUser method

Related to #23
```

#### 예시(한글)
```
feat(user) CreateUser 메소드 구현

- UserService에 createUser 메소드 추가
- 사용자 데이터에 대한 입력 유효성 검사 구현
- createUser 메소드에 대한 단위 테스트 작성

Related to #23
```

#### 예시(한글-영문 혼합)
```
feat(user) UpdateUser 메소드 성능 최적화

- Implement caching for frequently accessed user data
- 데이터베이스 쿼리 최적화로 응답 시간 50% 단축
- Add logging for tracking update operations

Closes #42, #45
```

### Commit Types
[Commit Types에 대한 내용]

## Branching Strategy
### Git Flow
[Git Flow에 대한 내용]

## Pull Request Guidelines
### PR Writing Tips
[PR Writing Tips에 대한 내용]

### Code Review Process
[Code Review Process에 대한 내용]

### PR Template Example
[PR Template Example]