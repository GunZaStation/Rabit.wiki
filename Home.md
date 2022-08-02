# 커밋 메시지 규칙
- fix : 버그 수정에 대한 커밋
- build : 빌드 관련 파일 수정에 대한 커밋
- docs : 도큐먼트에 수정에 대한 커밋
- style : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
- refactor : 코드 리팩토링에 대한 커밋
- test : 테스트 코드 수정에 대한 커밋
- asset : 이미지, 사운드 등 추가 및 수정에 대한 커밋
- merge : 브랜치 충돌 해결 및 코드 병합
- chore : 그 외 자잘한 수정에 대한 커밋
- example : `feat: [#12] 카드 생성 기능 추가`
- commit message rule
    - 한글로 작성하도록 한다

# 브랜칭 전략
    
    ```
    main (Origin, Remote Repo? branch?)
      └── dev (Branch)
           ├── feat/***		// 예시
           └── refactor/***
           └── docs/***
    ```
    
    - example: `[{feat/ refactor/ docs/ test/...}]#{이슈번호}`

# Tech Stack
- Swift Package Manager
- RxSwift, RxCocoa
- Realm, Moya
- Snapkit