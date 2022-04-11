#Convention
깃랩 커밋/푸시, 파일 디렉토리 등의 컨벤션 룰을 정리한 페이지입니다.

## Commit Rule
***git flow*** 방식을 이용해 아래와 같은 규칙으로 커밋 메세지를 만들었습니다.

(이모지 참조: https://gist.github.com/parmentf/035de27d6ed1dce0b36a)
- ✨ **feat:** A new feature [ 기능개발 + 기능개선 ]
- 🐛 **fix:** A bug fix
- 🔥 **remove:** Remove files
- 📚 **docs:** Changes to documentation [README]
- 🎨 **style:** Formatting, missing semi colons, etc; no code change [ 코드 가독성 ]
- 🔨 **refactor:** Refactoring production code .. [ 코드 성능 개선 ]
- 🧪 **test:** Adding tests, refactoring test; no production code change
- 🗑️ **chore:** Updating build tasks, package manager configs, etc; no production code change [ 주석 제거 및 안쓰는코드 처리 등 잡일 ]

```shell
# 기본 틀
[티켓넘버]_[FE or BE]_[이모티콘]type:_작업 내용(타이틀)

# 예시
[S12112407-2] [FE] :sparkles: feat: OO 페이지 완성
```

## Branch
```shell
master
└──── develop
         └───── feature
                   └───── backend
                   └───── frontend
         └───── hotfix
                   └───── backend
                   └───── frontend
         └───── release
                   └───── backend
                   └───── frontend
```

```shell
# 예시
git branch feature/FE-emergency_sevice
```

# Jira Rule
**1) 스토리포인트**

1, 2, 3, 5, 8, 20, 40 으로 단위를 만들어 중요하고 오래 걸리는 티켓일 수록 높은 값을 할당했습니다.

**2) 스택 별 에픽 할당**

크게 **FE, BE, 기획, DEVOPS, 설계** 에픽으로 나눠 스토리/태스크에 맞는 태그로 부여했습니다.

**3) 1~2주의 스프린트 기간**

진행 상황에 따라 스프린트의 기간을 1~2주간 진행했고 만약 해당 스프린트에서 끝내지 못한 이슈가 있다면 백로그로 보낸 후 다음 스프린트에 재배치해서 진행했습니다.

**4) 버전 관리**

스프린트에 따라 버전을 1.0.0과 1.0.1로 구분했으며, 버전별로 개발 진행도를 확인할 수 있게 태그를 따로 붙였습니다.


# Directory
```shell
.
└── main
    ├── generated
    ├── java
    │   └── com
    │       └── SeoulEmergency
    │           ├── api
    │           │   ├── controller
    │           │   ├── service
    │           │   ├── queryrepository
    │           │   ├── exception
    │           │   │   └── handler
    │           │   ├── dto
    │           │   │   ├── request
    │           │   │   └── response
    │           ├── core
    │           │   ├── domain
    │           │   │   ├── user
    │           │   │   ├── sel
    │           │   │   └── board
    |           │   └── repository
    │           ├── aop
    │           │   ├── aspect
    │           │   ├── annotation
    │           │   └── logtrace
    │           └── config
    └── resources
```