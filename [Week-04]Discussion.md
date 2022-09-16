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
    
### Jed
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
    
### Sol
#### Persistable 프로토콜 구현 및 채택
- Repository에서 `**Entity`타입을 받아오거나, ViewModel/Usecase가 Repository에게 Model 타입을 넘겨줄 때, Repository에서는 이를 다음 과정에 맞도록, Model 타입으로, `**Entity`타입으로 변환해야하는 일이 자주 발생함.
- 이를 위해, Model 타입에서 `**Entity`타입으로, `**Entity`타입에서 Model 타입으로의 변환을 위해 Model 타입이 특정 프로토콜을 채택하고, 해당 프로토콜에서는 각 변환을 위한 초기화생성자/ 메서드를 제공해주도록 함.
    
    ```swift
    import RealmSwift
    
    protocol Persistable {
        associatedtype Entity: RealmSwift.Object
    
        init(entity: Entity)
        func toEntity() -> Entity
    }
    ```
    
- 해당 프로토콜을 채택한 타입에서는 **`typealias`, `Generic`**을 이용하여 각자가 사용하고자하는 반환 타입, 매개변수 타입을 결정
    
    예시)
    ```swift
    extension Photo: Persistable {
        init(entity: PhotoEntity) {
            self.init(
                imageData: entity.imageData,
                date: entity.date,
                color: entity.color
            )
        }
    
        func toEntity<T: PhotoEntity>() -> T {
            return T(
                imageData: self.imageData,
                date: self.date,
                color: self.color
            )
        }
    }
    ```
#### `combineLatest(_:...)` 관련 트러블 슈팅

- 하나의 Observable의 변경으로 인한 트리거로 구독자에게 두 Observable 값을 이용해 변형한 어떤 데이터를 넘겨주려고 했으나, Operator에 대한 이해가 부족하여 먼저 `combineLatest(_:...)` 를 이용함.

- 하지만 이 Operator의 경우에는, 매개변수로 들어온 두 Observable  모두가 트리거 역할을 하게됨.
	만드려고 했던 로직은, **hexPhotoColor**의 변경이 감지되면 **hexPhotoColor + selectedPhotoData** 두 Observable의 value를 합성해서 **Photo** 타입의 데이터를 만들어 **selectedPhotoData**에게 알려주는 로직이었음.

	```swift
	let selectedPhotoData: BehaviorSubject<Album.Item> = ...
	let hexPhotoColor: BehaviorSubject<String> = ...
	
	Observable.combineLatest(selectedPhotoData, hexPhotoColor)
	    .map {
	        Album.Item(
	            imageData: $0.imageData,
	            date: $0.date,
	            color: $1
	        )
	    }
	    .bind(to: selectedPhotoData)
	    .disposed(by: disposeBag)
	```

- 하지만 위와 같이 코드를 작성하니, 구독자인 `selectedPhotoData`의 변경이 다시 해당 바인딩 로직을 트리거하면서 재귀적으로 무한히 바인딩 로직이 작동했음.

- Operator에 대해 더 살펴보다가, 비슷하지만 다른 역할을 하는 `withLatestFrom(_:_:)`에 대해서 알게됐음.

	이 Operator는 하나의 Observable이 트리거 역할을 하지만, 다른 Observable의 value와 합성하여 다른 타입의 데이터를 만들어주는 Operator였음.

	- Marbles 비교

		![withLatestFrom](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202209161625892.jpeg)

		![combineLatest](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202209161625254.jpeg)

- `withLatestFrom(_:_:)`을 이용해 원했던 동작을 하는 바인딩로직을 완성할 수 있었음.

	```swift
	hexPhotoColor
	    .withLatestFrom(selectedPhotoData) {
	        Album.Item(
	            imageData: $1.imageData,
	            date: $1.date,
	            color: $0
	        )
	    }
	    .bind(to: selectedPhotoColor)
	    .disposed(by: disposeBag)
	```

## 2022-08-26 회의록
### 공통 회의 내용
#### RealmRepository 이름 변경 및 공통 구조 확정
- 공통 구조 확장해서 각자 사용할 Repository에서 의존성 주입받아 사용
- RealmSwift의 Results 타입 extension하여 구현부도 적용
- RealmRepository를 추상화해서 Repository가 이에 의존하면 어떨까 생각됨.
    - SQLite, CoreData 등 다른 로컬 DB로의 마이크레이션이 용이해짐
    - 테스트 코드를 작성할 경우에는 직접 Realm에 접근할 필요없이 MockRealm을 사용할 수 있음.
    - 코드 모듈화에 용이

### Jed
#### BottomSheet 사용하기
```swift
import UIKit
import SnapKit

final class BottomSheet: UIView {
    
    private let topBar: UIView = {
        let view = UIView()
        view.backgroundColor = .systemGray5
        view.roundCorners(4)
        return view
    }()
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupViews()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func setupViews() {
        
        addSubview(topBar)
        topBar.snp.makeConstraints {
            $0.top.equalToSuperview().offset(10)
            $0.width.equalToSuperview().multipliedBy(0.5)
            $0.centerX.equalToSuperview()
            $0.height.equalTo(8)
        }
    }
}

//시트를 올리고 내리는 동작 수행을 UIView 내부로 책임 이동
extension BottomSheet {

    func move(upTo topConstraint: CGFloat,
              duration: CGFloat,
              animation: @escaping () -> Void,
              completion: @escaping (Bool) -> Void = { _ in }) {
        
				//외부에서 오토레이아웃에 필요한 값 파라미터로 받아서 오토레이아웃 재조정
        self.snp.remakeConstraints {
            $0.leading.trailing.bottom.equalToSuperview()
            $0.top.equalTo(topConstraint)
        }
        
				//애니메이션 실행
        UIView.animate(
            withDuration: duration,
            delay: 0,
            animations: animation,
            completion: completion
        )
    }
}
```

```swift
func showPeriodSheet() {
    
		dimmedView.isHidden = false
		isModalInPresentation = true
		
		periodSheet.move(
		    upTo: view.bounds.height*0.55,
		    duration: 0.2,
		    animation: self.view.layoutIfNeeded
		)
}
    
func hidePeriodSheet() {
	  guard let viewModel = viewModel else { return }
	  
	  isModalInPresentation = false
	  periodSheet.move(
	      upTo: view.bounds.height,
	      duration: 0.2,
	      animation: view.layoutIfNeeded
	  ) { _ in
				//애니메이션 실행 직후 처리할 액션 정의(completion에 해당)
				//여기서는 바텀 시트를 아래로 내리는 애니메이션이 끝난 후, 뷰를 dismiss하도록 했음
	      self.dimmedView.isHidden = true
	      viewModel.dimmedViewTouched.accept(())
	  }
}
```