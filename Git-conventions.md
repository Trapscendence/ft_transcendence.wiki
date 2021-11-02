# Commit message

### Commit Type

- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 수정
- `style` : 코드 포맷팅
- `refactor` : 코드 리팩토링
- `test` : 테스트 코드 관련
- `build` : npm 관련
- `ci` : Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
- `perf` : 성능 향상
- `chore` : 빌드 업무 수정, 패키지 매니저 수정
- 자세한 설명
    - **build**: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)
    - **ci**: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs)
    - **docs**: Documentation only changes
    - **feat**: A new feature
    - **fix**: A bug fix
    - **perf**: A code change that improves performance
    - **refactor**: A code change that neither fixes a bug nor adds a feature
    - **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
    - **test**: Adding missing tests or correcting existing tests
- `tmp` : 연습을 위한 커밋 (되도록 새로 브랜치를 만들고 **main에 PR할 브랜치에는 남기지 않도록 한다**)

### 작성 예시

- `feat: Login 기능 구현`
- `fix: 버그 수정`

# Issues & Branch & Pull Requests

> 이슈, 브랜치, 풀리퀘의 분리가 뭔가,,, 애매-모호...하다...고 생각합니다 -gmoon (나중에 제가 지움)
> 

## **Issue**

- 제목은 `[BE/FE/CM] <기능> - <Title>`
    
    > 이렇게 바꿔야 할까요?? 기능별로?? -gmoon
    > 
    
    ex) `[BE] 로그인 - 기능 구현`
    
    ex) `[FE] 채널 - 컴포넌트 무한 새로고침 문제 해결`
    
    ex) `[CM] docker-compose 작성`
    
- 본문은 어떤 작업을 할 것인지
- 적절한 라벨 사용하기
    
    `enhancement` `bug` `documentation` 등등...
    

## Branch

- `fe/feat/#issue/name`
- `be/feat/#issue/name`
- `be/fix/#issue/name`

## **Pull Request**

- 간단한 풀리퀘 제목은 `fe/feat/#issue/name`
- 복잡한 풀리퀘 제목은 `(feat/fix) #issue #issue: title`
- 본문에 `Close #issue` 사용