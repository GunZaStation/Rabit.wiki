## 220906 회의록📝
### Jed
- 인증 시간 설정 화면 구현 -> Custom Slider 활용
- ViewModel간 데이터 전달 로직 변경
  - 기존에는 ViewModel이 하위 ViewModel을 가지고 있고, 이를 Coordinator에게 전달하는 방식을 사용
  - Coordinator에서 Observable 참조 타입을 받아주는 메서드/프로퍼티를 제공하여, ViewModel에서 프로퍼티를 해당 메소드에 담아주어 다음 ViewModel에게 넘겨주는 방식으로 변경
- 인증 가능 시간 설정 화면에서 필요한 모델 정의 및 수정

### Sol
- ColorPicker 도메인 추가 구현 -> 해당 화면이 나타날 때 ColorStream 상에 선택되어 있는 Color에 해당하는 Cell이 Selected 상태로 표시
- ColorPicker 화면을 BottomSheet을 이용하여 나타나도록 수정 및 ColorPicker 화면의 **저장** 버튼 구현
- UIButton extension으로 `.normal`, `.selected`, `.disabled` 등의 버튼 상태에 따라 **backgroundColor**를 설정해줄 수 있는 `UIButton.setBackgroundColor(_:for:)` 메서드 추가
```swift
func setBackgroundColor(_ color: UIColor?, for state: UIControl.State) {
    UIGraphicsBeginImageContext(CGSize(width: 1.0, height: 1.0))

    guard let context = UIGraphicsGetCurrentContext(),
          let color = color else { return }

    context.setFillColor(color.cgColor)
    context.fill(CGRect(x: 0.0, y: 0.0, width: 1.0, height: 1.0))

    let backgroundImage = UIGraphicsGetImageFromCurrentImageContext()
    UIGraphicsEndImageContext()

    self.setBackgroundImage(backgroundImage, for: state)
}
```

### 공통 회의 내용
#### Sharing state between ViewModels in MVVM
- ViewModel 간 Stream을 형성하기 위해 사용하는 방법인 `PublishRelay<PublishRelay<someType>>` 을 사용하는게 적절한지 며칠동안 검색해봤는데, 관련 내용이 있어 정리하고자 함.
- 해당 글에서 제시한 방법은 서비스 계층/ 캐시 계층을 만들어 이를 DI 담당 객체가 소유하고, 여러 뷰모델의 DI 시에 해당 뷰모델에 필요한 데이터를 함께 주입해준다는 내용이었음.
    
  헷갈렸던 원인이 결국은 **DIContainer의 부재** 때문이었던 것으로 생각됨.. DIContainer가 존재한다면 공유하길 원하는 참조값(PublishRelay)을 소유하고 있다가 공유받는 대상에게 DI해주면 되는데, 따로 DIContainer가 존재하지 않아 PublishRelay를 가지고 있을 객체가 없어 헤멨던 것 같음..
[[참고 사이트]](https://www.reddit.com/r/swift/comments/ciwdmr/sharing_state_between_viewmodels_in_mvvm_app/)

- 그런데 현재 프로젝트에서는 DIContainer를 사용하지 않기도 하고, 해당 방법을 고민하다가 `PublishRelay<PublishRelay>>` 라는 해결 방법을 찾았으니 큰 의미가 있는게 아닐까 생각됨ㅎㅎ

---

## 220914 회의록📝
### Jed
- TimeSelectView의 시간, 요일 선택하는 기능 구현
- 요일 선택을 위한 Day, Days 타입 별도로 구현해서 사용
- 기존에 선택한 요일 정보를 기억하기위해 `isSelected` 속성 사용 계획중
#### UICollectionViewCell의 `isSelected` 사용에 대한 고민

- Cell이 선택됐음을 나타내기 위해, Cell의 `isSelected` 프로퍼티를 Programatically하게 조작하려고 함.
    
    하지만 해당 프로퍼티를 **true**로 변경하면 곧바로 **false**로 변경되는 문제가 있음.
    
- 검색 결과, 해당 프로퍼티를 Programatically하게 조작하면 안된다는 내용이 있었음.
- 따라서 Cell의 Select처리를 위해서 해당 프로퍼티를 조작하지 않고, Cell을 Configure 할 때 필요한 모델 내에 select와 관련된 프로퍼티를 추가하고, 해당 프로퍼티에 따라 Cell의 Selected State를 표시해줄 수 있는 로직을 추가해 문제를 해결할 수 있었음.
    - 하지만 이렇게 처리할 경우에 선택된 Cell이 코드 상으로는 `isSelected == true` 상태가 아니기 때문에 실제로는 선택되지 않은 상태가 되어 실제로 이 부분을 처리할 필요가 있는지에 대한 추가 고민이 필요할 것 같음.

#### 인증시간 초기값이 제대로 설정되지 않는 문제

- 코디네이터에서 뷰모델 인스턴스를 먼저 생성하고, 뷰컨트롤러 인스턴스를 생성하고 있음
- 이럴 경우 뷰모델의 바인딩 메소드가 먼저 호출되고 뷰컨트롤러의 바인딩 메소드가 이후에 호출됨
- 문제는 뷰컨트롤러가 가지고 있는 RangeSlider의 leftValue, rightValue 초기값을 뷰모델이 전달받은 timeStream(BehaviorRelay)이 가지고 있는 기존에 설정된 startTime, endTime 값으로 각각 대응시켜야 하는데, 의도한대로 초기값이 설정되지 않는다는 점임
- 원인은 뷰모델 → 뷰컨트롤러 순서로 인스턴스가 생성되는데, 이후 RangeSlider이 초기화되면서 이것의 생성자 호출로 인해 timeRangeSlider.rx.leftValue, timeRangeSlider.rx.rightValue의 값 변경으로 인해 뷰컨트롤러의 바인딩 메소드가 호출되면서, 뷰모델의 속성값이 생성자에서 설정한 최솟값과 최댓값으로 다시 바뀌기 때문임
    - 뷰모델의 바인딩 메소드가 먼저 호출될 때까지는 의도한대로 timeStream이 방출한 초기값이 뷰모델의 /속성에 올바르게 바인딩 됨
    - 하지만 이후 뷰컨트롤러가 초기화되면서 RangeSlider의 생성자가 호출되는데, 이 때 leftValue, rightValue값이 각각 기본 최솟값과 최댓값으로 결정되고, 이에 맞춰 RangeSlider내부에서 `didSet` 연산에 따라 레이아웃이 변경됨
    - 또한 뷰컨트롤러의 viewDidLoad()가 호출되면서 바인딩 메소드도 호출되는데 이 때 아래와 같은 바인딩으로 인해 뷰모델의 속성 또한 최솟값과 최댓값으로 다시 바뀌는 것

```swift
//RangeSlider 인스턴스의 leftValue, rightValue 값이 변할 때마다 뷰모델의 속성이 이를 관찰
timeRangeSlider.rx.leftValue
		.bind(to: viewModel.selectedStartTime)
		.disposed(by: disposeBag)
        
timeRangeSlider.rx.rightValue
		.bind(to: viewModel.selectedEndTime)
		.disposed(by: disposeBag)
```

- 이를 해결하기 위해서는 우선 뷰컨트롤러 인스턴스를 먼저 생성하고, 뷰모델을 이후에 생성하는 방식을 고려해볼 수 있음
    - 하지만 이럴 경우 뷰모델 인스턴스의 생성자 주입이 불가능하기 때문에, 뷰컨트롤러가 뷰모델 속성을 private으로 가지고 있지 못하게 됨
    - 우선은 팀 내부에서 뷰모델 타입 속성을 뷰컨트롤러 외부에서 알지 못하도록 합의했기 때문에 해당 부분은 섣불리 적용하면 안될 것 같음
- 두번째로 아래와 같이 뷰컨트롤러를 뷰모델 생성 이후에 생성하는 시점에, RangeSlider의 생성자 호출 후, 강제로 이것의 leftValue, rightValue값을 뷰모델이 가지고 있는 값으로 바꿔줄 수도 있음
    - 뷰모델 내부에서 selectedTime 등의 속성은 모두 `BehaviorRelay` 이기 때문에 가능한 것
    - 하지만 예외적으로 특정 속성만 구독 혹은 바인딩 없이 이런 식으로 강제로 값을 읽어들여 초기화하는 것이 현재로서는 조금 어색해보임

```swift
timeRangeSlider.leftValue = Double(viewModel?.selectedTime.value.start.toSeconds() ?? 0)
timeRangeSlider.rightValue = Double(viewModel?.selectedTime.value.end.toSeconds() ?? 0)
```

- 결국 2번째 안이 최적의 대안인 상태이지만, 우선은 뷰모델→뷰컨트롤러 순서로 인스턴스 생성 순서를 유지하면서, 최초 1회만 초기화시킬 수 있는 방법을 찾아야 함


### Sol
- 캘린더 뷰 구현 -> PeriodVC 내에 CalendarCollectionView를 이용해 구현
  - 해당 뷰의 로직을 뷰모델에서 처리하기에는 비즈니스 로직이 너무 많고 복잡한 문제가 있어, 해당 비즈니스 로직을 처리하기 위한 Usecase 선언
- CalendarCollectionViewCell의 selected 관련 로직에 대한 고민과 적용
## 이전의 뷰모델로부터 넘어온 Data를 이용해 Selected Cell을 그려주는 로직에 대한 고민

- 이전 ColorPickerView에서의 Selected Cell 처리는 아래와 같은 흐름으로 진행했음.
    1. EditPhotoViewModel로부터 Selected Photo에 대한 데이터를 ColorPickerViewModel이 넘겨 받음.
    2. 넘겨받은 데이터를 초깃값으로 가지는 BehaviorRelay인 ColorPickerViewModel의 `selectedColor`속성을 정의.
    3. 해당 속성의 초깃값을 ColorPickerViewController에서 그에 맞는 Cell의 IndexPath를 구해서 UICollectionView의 `selectItem(at:animated:scrollPosition:)`메소드를 이용해 선택되도록 설정.
- 하지만 위의 방법을 사용하면 IndexPath를 찾는 과정이 상당히 복잡하고, 또한 해당 IndexPath에 해당하는 뷰모델의 특정 속성의 값을 바꾸어줘야하기 때문에 로직이 상당히 복잡해진다는 문제가 있었음.
- 그래서 선택한 방법은, RxSwift의 CollectionView Cell을 Configure해주는 로직에서 제일 처음 상태에서만 SelectedCell을 찾아서 해당 Cell의 Model의 `selected`관련 프로퍼티를 **true**로 변경해주는 방법임.

#### `combineLatest + filter`에 대한 고민

- 아래와 같이 사용.
    
    ```swift
     let selectedStartDay = BehaviorRelay<Day?>(value: nil)
     let selectedEndDay = BehaviorRelay<Day?>(value: nil)
     
     Observable.combineLatest(selectedStartDay, selectedEndDay)
         .filter { $0 != nil && $1 != nil }
         .bind(...)
    ```
    
- 여기서 날짜를 선택하면 특정 로직에 의해 두 프로퍼티가 nil을 받을수도, Day 타입을 받을 수도 있음. (받고 해당 로직에 의해 바로 방출함.)
    
    나는 `filter`를 이용함으로써, 둘 중 하나라도 **nil**일 경우에는 아래의 바인딩 내용이 시작되지 않을거라고 생각했음.
    
- 하지만 예상과 달리 둘 중 하나가 `nil`일 경우 nil **이전**에 가지고 있던 타입을 방출하는 것이었음.
- `combineLatest + filter` 가 아닌 `withLatestFrom + filter`를 사용했더니 원하는 대로 동작하는 것을 확인할 수 있었음.
    
    ```swift
     selectedEndDay
         .withLatestFrom(selectedStartDay) { ($1?.date, $0?.date) }
         .filter { $0 != nil && $1 != nil }
         .bind(...)
    ```

### 공통 회의 내용
#### Day/ Days 모델의 네이밍 관련

- 제드는 `요일`을 의미한다는 뜻에서 해당 이름의 모델을 사용했는데, 제가 사용한 Calendar의 `일자`를 의미하는 모델의 이름과 겹치는 상황 발생.
- 일단 제가 먼저 Day → CalendarDate로 모델 이름을 수정했으나, 일자를 나타내기 위한 이름으로는 Day가 더 적합해보이긴 함.
- 제드가 찾아본 레퍼런스에서는 요일을 뜻하는 모델 이름을 **DOW**(Day Of Week)으로 사용하는 경우가 있다고 하여, 추후 머지하고 난 후에 다시 모델 네이밍이 대해 생각해볼 예정.

#### 뷰모델의 Input, Output 프로토콜이 가지고 있는 속성의 ‘용도'에 관한 고민

- 현재 모든 input, output 내부에서는 `PublishRelay` 혹은 `BehaviorRelay` 중 하나를 사용하고 있음
    - 해당 타입들은 모두 `Subject` 인데, Observable이면서 Observer의 역할을 모두 수행하는 타입임
- 일부 `PublishRelay` 타입의 속성은 뷰모델과 뷰컨트롤러에서 모두에서 Observer, Observable의 역할을 모두 수행하는 상황이 일부 존재하고 있음
    - 값을 관찰하고, 관찰된 값을 방출해서 다른 속성에 영향을 끼치는 행위를 모두 수행

```swift
//뷰에서 사용자가 선택된 시간 입력값을 전달받는 속성을 뷰모델에 input으로 정의
var selectedStartTime: PublishRelay<Double> { get }

//뷰컨트롤러 내부의 바인딩 코드
// selectedStartTime의 값 업데이트에 맞춰서 timePreviewLabel이라는 뷰의 출력 이벤트 수행하도록 바인딩
viewModel.selectedStartTime
          .map { $0.description }
          .bind(to: timePreviewLabel.rx.text)
          .disposed(by: disposeBag)

//timeRangleSlider이라는 뷰의 leftValue 속성값 변화에 따라 뷰모델의 selectedStartTime이 관찰하는 값을 바꾸도록 바인딩
timeRangeSlider.rx.leftValue
          .bind(to: viewModel.selectedStartTime)
          .disposed(by: disposeBag)

//결국.. selectedStartTime은 사용자가 입력한 값을 전달받는 input의 기능을 수행하지만,
//동시에 뷰의 출력 결과에도 영향을 미치는 output의 역할을 모두 수행하는 상황인 것!
```

- 회의 결과 Input의 경우는 Observable의 역할만 사실상 수행해야 되고, 뷰의 출력을 위한 Observer는 사실상 Output에서 책임을 지는 것이, 논리적으로 맞다고 결론냈음
- 추후 Subject 계열 타입을 무분별하게 사용한 부분을 다시 살펴보고, 위의 상황에 맞춰서 Observer 혹은 Observable 중 하나의 역할만을 ‘분명하게' 수행하는 식으로 개선해야 할 것 같음
- 혹은 불가피하게 Subject 타입이 필요한 경우라 하더라도 용도상 Input 혹은 Output 중 하나로만 기능하도록 확실히 해야 할 것 같음