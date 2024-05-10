# 브랜치 전략 : Git Flow
![](blob:https://velog.io/3c152b33-aa2e-4b56-9262-684fe1a1b2ae)
Git Flow 전략 : 항상 유지되는 `main`, `develop` 과 merge 후 사라지는 `feature`, `release`, `hotfix` 로 구성
### main
- 제품을 출시하는 버전을 관리합니다.
- 항상 안정적이고 실행 가능한 상태여야 합니다.

### develop
- 다음 출시 버전을 준비하기 위한 브랜치입니다.
- 모든 기능 개발이 완료되고 테스트를 거쳐 안정성이 확보된 코드만 main 브래니로 병합됩니다.

### feature
- 각 기능 개발을 위해 생성됩니다.
- 작업이 시작되는 이슈나 기능 별로 다음과 같은 형식을 따릅니다.
`feature/#{issueNumber}`

### hotfix
- 출시된 제품에서 긴급하게 발생한 버그를 수정하기 위한 브랜치입니다.
- 필요한 수정을 빠르게 main/develop 브랜치에 반영하도록 합니다.
<br><br>


# Git Type
`Feat` : 새로운 기능 추가<br>
`Fix` : build 관련 파일 수정에 대한 커밋<br>
`Build` : 빌드 관련 파일 수정에 대한 커밋<br>
`Docs` : 문서 관련<br>
`Format` : 스타일 변경(수정, 들여쓰기 추가)<br>
`Refactor` : 코드 리팩토링<br>
`Test` : 테스트 관련 코드<br>
`Env` : 설정 정보, 환경 변수 등 수정<br>
`CI` : CI 설정 파일 수정/ 빌드 관련 파일 수정<br>
`Perf` : 성능 개선<br>
`Chore` : 그 외 기타 사항<br>
`Style` : 코드 스타일 혹은 포맷 등에 관한 커밋<br>
```
<type> : <title> (<#issueNumber>)

body[optional]
-description

footer[optional] // 이슈 트래킹이 필요한 경우 <type>: <#issueNumber>
```

# PR guideline
```
[#<issueNumber>] <title>
<PR Template>
```
- 신규 개발 건은 develop 브랜치에서 파생하여 `feature/#{ issueNumber }`의 브랜치 명으로 생성한 후 작업 PR 요청
- 개발 진행 중인 경우 `In Progress`라벨
- 코드 리뷰가 필요한 경우 `Asking for Review`
- 리뷰 후 리펙토링이 필요한 경우 `refactoring`라벨
<br><br>

## 메소드 명 규칙
C : `create{ Name }`<br>
R : `get{ Name }`<br>
U : `update{ Name }`<br>
D : `delete{ Name }`<br>

