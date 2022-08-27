## 2022-08-23 회의록
### 공통 회의 내용
#### RxGesture 사용 관련
- 화면에 Gesture Recognizer을 적용해야 하는 상황이 있는데, RxCocoa를 사용한 데이터 바인딩을 이미 많이 사용하기 때문에,
  추가로 RxGesture을 사용하면 여러 사용자 입력 처리와 관련한 데이터 바인딩을 `rx` 문법을 사용해서 일관적으로 처리할 수 있을 것 같음

#### Compositional Layout 사용 시에, 레이아웃 관련 인스턴스를 리턴하는 싱글톤 Factory 클래스 사용
- 여러 화면에서 컬렉션뷰를 사용하는데, Compositional Layout을 사용하는 케이스가 몇 군데 보였음
- Compositional Layout 관련 코드는 상대적으로 길기 때문에, thread-safe한 싱글톤 Factory 클래스를 만들어서 원하는 레이아웃 인스턴스를 바로 리턴받으면,
  View Controller의 상태가 더욱 깔끔해질 것 같음
    - Compositional Layout 생성 관련 코드가 다른 객체로 옮겨가기 때문
    
## 2022-08-24 회의록
### 공통 회의 내용
#### Realm 적용하기
- 우선은 Realm 객체를 사용하는 싱글톤 객체를 (임시로) 만들고, 여기에 접근해서 데이터를 읽고 쓰는 기능을 의도한대로 적용할 수 있는 지 확인
- 우선 구현한 싱글톤 객체를 Persistence Layer로 간주해서, Repository가 여기에 접근해서 데이터를 추가하고 수정하는 기능을 우선 구현해보도록 함
    
#### Entity - DTO를 서로 분리
- Realm에서 사용할 Entity 객체는 아래와 같은 형식이어야 함
```swift
@objcMembers
class GoalEntity: Object {
    
    dynamic var category: String = ""

    convenience init(category: String) {
        self.init()
        self.category = category
    }
}
```
- 클래스 형태여야 할 뿐더러 `@objc`를 선언해야 하는 등, 기존에 Model로 사용하던 구조체 형식과는 상이한 부분이 많기 때문에 Model 구조체를 그대로 Realm에서 사용할 Entity로도 사용하기에는 무리가 있음
- 따라서 Persistence Layer에서만 사용할 Entity를 따로 정의하도록 하고, Repository -> ViewModel로 갈 때는 Entity를 DTO, 즉 기존에 사용하던 Model 구조체로 바꿔서 넘겨주는 방식으로 둘을 서로 분리하는 것이 나을 것이라고 판단
    - 하나의 타입이 여러 계층 및 모듈에 모두 의존해야 하면 그만큼 타입 하나를 변경했을 때, 이에 대한 영향을 받는 범위가 너무 넓어지기 때문
    
### Persistable 프로토콜 구현 및 채택
