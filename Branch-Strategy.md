
### 브랜치 형태
```
main
  └── dev
       ├── feat/***		
       ├── refactor/***
       └── test/***
``` 

- example: `feat/homeViewController`

### 각 브랜치 설명
- `main`: 배포 가능한 상태의 최종 버전 브랜치
- `dev`: 각자 작업한 코드를 리뷰하고 merge할 브랜치
- `feat`: 새로운 기능 개발을 위한 브랜치 (`dev`로부터 분기)
- `refactor`: 리팩토링을 위한 브랜치 (`dev`로부터 분기)
- `test`: 테스트 코드와 관련된 작업을 위한 브랜치 (`dev`로부터 분기)