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
