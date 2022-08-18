## 220816 회의록 📝
### 각자 일정 확인
#### Jed
- 정한 공통 양식에 맞게 뷰모델 수정
- 화면 추가 (팝업 + 카테고리 추가 모달)
#### Sol
- Album 모듈을 위한 Repository 구체타입 구현
- AlbumViewModel 완성

### 논의할 거리
- AlbumView의 CollectionView Section 기준에 대해
  - 현재 AlbumView CollectionView는 **날짜**를 기준으로 section을 나누고 있는데,
    추후 CollectionView Cell의 데이터 관리 측면에서 보면, 날짜 기준보다는 GoalList Cell과 동일한 Category를 기준으로 하는게 적절해보임
-> Realm을 이용한 Persitence Layer 구현 전까지 모델 점검하고 필요한 속성 정리해보기러 결정.

- 뷰모델의 공통 양식
  - 앞서 결정한 Input, Output을 기반으로 한 뷰모델의 공통 속성이 있다면, 이걸 추상화해보기러 결정.

### 회의 내용
#### 1. 뷰모델이 Coordinator 참조값을 가지고 있어야 할까?
- Coordinator 패턴에서는 Coordinator -> ViewController -> ViewModel 순으로 상위, 하위 개념임.
- 문제는, 화면 전환 시에 현재에는 뷰모델이 delegate 패턴과 유사하게 Coordiantor를 (약한)참조값으로 가지고 있고 그것의 메소드를 호출하는 방식을 사용 중.
  이렇게 되면, 결과적으로 하위 객체가 상위 객체를 알고, 상위 객체에게 명확한 **지시**를 내리는 흐름이 됨.