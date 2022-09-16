## 220830 회의록📝
### 공통 회의 내용
#### MVVM + C with RxSwift 구조에서 ViewModel 간 데이터 전달 방법에 대한 논의
- 어떻게 데이터를 전달하는게 깔끔할지 고민됨..
- 뷰모델이 하위에 다른 뷰모델을 서브 뷰모델로 가질 수 있다는 점에 착안해서, 뷰모델이 서브 뷰모델의 속성을 구독하는 방식으로 뷰모델 간 데이터 전달을 구현해봄.
- MVVM CleanArchitecture에서는 뷰모델 간의 통신은 NotificationCenter를 통해 하라고 했는데, 별로 사용하고 싶지 않음..

1. ~~지금처럼 뷰모델이 하위 뷰모델을 가지고 있도록~~ (X)
    - Coordinator를 사용한다는(그리고 DIContainer를 사용하지 않는다는) 관점에서 보면, "화면 전환" 관련 로직은 Coordinator 객체에서 처리해주기 때문에(그리고 VM의 의존성 주입 또한 Coordinator에서 처리) ViewModel이 다음 VC를 위한 ViewModel을 소유하고 있음이 어색함..

2. ~~"다음 화면"에 해당하는 부분을 VC가 아니라 View로 상위 VC가 가지고 있도록~~ (X)
    - VM의 하위 VM이 존재하더라도 어색하지 않지만, 복잡한 로직이 많은 VC를 View로만 가지고 있으면 상위 VC의 역할이 너~무 거대해짐,, 따라서 해결책이 아니라고 판단됨.

3. **참조값 넘겨주기** (O)
    - VC간 전환 로직에 전달하고자 하는 데이터와 연관된 Observable 속성을 함께 넘겨주도록 함.
```swift
final class AlbumCoordinator {
    let showColorPickerView = PublishRelay<BehaviorRelay<String>>()
    ...

    func bind() {
        showColorPickerView
            .bind(onNext: presentColorPickerView(colorStream:))
            .disposed(by: disposeBag)
        ...
    }

    func presentColorPickerView(colorStream: BehaviorRelay<String>) {
        let viewModel = ColorPickerViewModel(
            colorStream: colorStream,
            navigation: self
        )
        ...
    }

final class PhotoEditViewModel {
    let hexPhotoColor = PublishRealy<String>()
    let colorPickerButtonTouched = PublishRelay<Void>()
    ...

    func bind(to navigation: PhotoEditNavigation) {
        colorPickerButtonTouched
            .withUnretained(self) { viewModel, _ in
                viewModel.hexPhotoColor
            }
            .bind(to: navigation.showColorPickerView)
            .disposed(by: disposeBag)
        ...
    }
}
```

#### PublishRelay, BehaviorRelay의 사용기준에 대한 고민
- 초깃값에 대한 이벤트를 바로 방출할지 말지에 따라 결정하는게 맞을것 같음.

### Sol
#### CollectionViewCell의 포커싱 효과 -> UX 개선
- 앨범 컬렉션 뷰의 Cell들이 화면에 나타날 때, 화면의 중심에 오는(포커싱 되는) Cell 외의 Cell들의 크기를 줄이고자 함.
    그리고 포커싱 될 때에 그 크기가 원래의 크기로 돌아오도록 하려고 함.
- `UICollectionViewCompositionalLayout`을 사용할 때, 현재 나타나고 있는 Cell의 정보(offset, environment, visibleItems)를 받아와 일련을 처리를 할 수 있도록 `visibleItemInvalidationHanlder`를 제공해줌.
    이 Handler를 이용하여 현재 포커싱된 Cell 외의 Cell들은 크기가 줄어들고, 포커싱 될 때에 그 크기가 원래의 크기로 돌아갈 수 있도록 처리할 수 있었음.
```swift
section.visibleItemsInvalidationHandler = { items, offset, env in
    items.forEach { item in

	// cell 외의 header에는 해당 로직이 적용되지 않도록하기 위한 필터(현재 header 밖에 없어, header만 걸러줌)
	guard item.representedElementKind != UICollectionView.elementKindSectionHeader else { return }

	let cellWidth = environment.container.contentSize.width
	let distanceFromCenter = abs((item.frame.midX - offset.x) - cellWidth / 2.0)

	let minScale: CGFloat = 0.7 // 축소될 크기의 배율
	let maxScale: CGFloat = 1.0 // 확대될 크기의 배율
	let scale = max(maxScale - (distanceFromCenter / cellWidth), minScale)

	item.transform = CGAffineTransform(scaleX: scale, y: scale)
    }
}
```

---

## 220902 회의록📝
### Jed
#### **ViewModel 간 데이터 전달 로직**에 대한 고민
- Closure를 이용해 데이터 전달 및 네비게이션 처리하려 했으나, RxSwift를 사용하는 만큼 `bind()` 메소드를 보는 것 만으로도 관련 로직을 모두 확인할 수 있는게 맞지 않겠나 생각하여,
    `PublishRelay<PublishRelay<Period>>` 타입의 프로퍼티를 이용해 데이터 전달 및 네비게이션 처리할 예정

#### BottomSheet의 제스처와 DatePickerView의 **제스처가 동시에 적용되는 문제** 발생
- BottomSheet의 **제스처 수용 범위를 일부분으로 축소**시키는 방향으로 개선할 예정

### Sol
#### 마찬가지로 **ViewModel 간 데이터 전달 로직**에 대한 고민
- 기존에는 VC가 VM과 바인딩된 Subject 프로퍼티를 소유하여, 이를 Coordinator가 다음 나올 View의 VM에게 넘겨주고 바인딩하는 방향으로 처리했으나, 
    View 단에 해당하는 VC가 데이터 스트림 관련 프로퍼티를 가지는게 적절하지 않다고 판단하여, 네비게이션 로직과 바인딩되어 있는 Coordinator의 프로퍼티 타입을 `PublishRelay<BehaviorRelay<String>>` 타입으로 변경하여, 해당 프로퍼티가 데이터 전달 및 네비게이션 처리를 담당하도록 함.

#### ColorPickerVC가 화면에 나타날 때, ColorStream에 실려있는 초깃값에 해당하는 Cell이 Selected 상태로 화면이 나타나도록 설정하고 싶음.
- `BehaviorRelay` 타입을 이용하여 데이터 스트림을 주고 받는 과정에서 초깃값을 소유하고 있도록 했음. 이 스트림을 받아 바인딩한 ColorPickerViewModel의 프로퍼티를 이용해 VC가 선택되어 있는 Color에 해당하는 Cell을 selec하도록 설정.

#### RxSwift의 Update 관련 로직 구현
- PrimeKey를 이용해, 같은 PrimeKey를 가지고 있는 데이터를 덮어쓰는 방식으로 Update 로직 구현.
- 만약 같은 PrimeKey를 가진 데이터가 없다면 새로운 데이터를 추가하도록 함.
```swift
func update<T: Object>(entity: T) throws {
    try? realm.write {
        realm.add(entity, update: .modified)
    }
}
```