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
```swift
final class CategoryAddViewModel {
    ...
    let closeButtonTouched = PublishRelay<Void>()
    ...
    weak var navigation: GoalNavigation? <-- Coordinator 객체 참조 속성

    private func bind() {
        ...
        closeButtonTouched.
            .withUnretained(self)
            .subscribe(onNext: { viewModel, _ in
                viewModel.navigation?.closeCategoryAddView() <--
            }
            .disposed(by: disposeBag)
    }
}
```

- 이런 어색한 흐름을 고쳐야 함. 우선적으로 하위 객체가 상위 객체를 알지 못 해야함.
- **대안 1: RxSwift로 생성자 호출 시에 코디네이터 속성과 뷰모델 속성 간 데이터 바인딩을 하고, 뷰모델은 코디네이터의 참조값을 속성으로 가지지 않도록 함.**
- ~~대안 2: action 클로저를 뷰모델 초기화 시에 넘겨, 해당 클로저를 사용해 네비게이션에 이용.~~
```swift
protocol GoalNavigation {
    var closeCategoryAddView: PublishRelay<Void> { get }
}

final class GoalCoordinator: Coordinator, GoalNavigation {
    ...
    let closeCategoryAddView = PublishRelay<Void>()
    ...
    private func bind() {
        ...
        closeCategoryAddView
            .bind(onNext: dismissCategoryAddViewController)
            .disposed(by: disposeBag)
    }
    ...
    private func presentCategoryAddViewController() {
        let viewModel = CategoryAddViewModel(navigation: self)
        let viewController = CategoryAddViewController(viewModel: viewModel)
        viewController.modalPresentationStyle = .overCurrentContext
        navigationController.present(viewController, animated: false)
    }
    
    private func dismissCategoryAddViewController() {
        
        navigationController.presentedViewController?.dismiss(animated: false)
    }
}

```
---

## 220817 회의록 📝
### 회의내용
#### 1. Repository에서 Observable을 반환하는 방식
- **Single** 타입을 사용해서 Observable 기반 타입을 리턴하는 메소드 형식으로 구현하면 될듯함.
- 이후에는 Repository 관련 프로토콜 구현할 때 제네릭으로 리턴할 타입을 받는 식으로 추상화할 수 있을 것 같음.

#### 2. CompositionalLayoutFactory에서 레이아웃 인스턴스 한꺼번에 관리하기
- 우선은 AlbumCollectionLayoutFactory 내부에 GoalListCollectionView의 레이아웃 인스턴스를 반환하는 메소드를 하나 더 추가하는 방식으로 구현.
- 추후 해당 팩토리를 모든 컬렉션뷰의 레이아웃을 관리하는 싱글톤 객체처럼 사용할 수 있도록 수정하면 될 것 같음.