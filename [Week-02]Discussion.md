## 220811 회의록 📝
### 논의해볼 내용 정리
- UICollectionReusableView의 identifier이라는 static 속성을 extension으로 추가하자.
- **통일성**을 위해 CollectionViewCell, CollectionReusableView(Header)의 크기를 지정하는 방식을 서로 비교해보고 공통으로 사용할 방식을 도출하자
  -> 일관성있게 코드를 짜보자. (급한건 아님)
- ViewModel의 뼈대 또한 통일성있게 공통적인 부분을 도출해내서 정리해보면 좋겠다.
- 라이브러리 중 RxDataSource를 사용하게 된 이유, 사용하게 된 소감 등을 이야기 나눠보고 정리해보자.

### 회의 내용
#### 1. Generic을 사용해 코디네이터를 개선해볼 수 있지 않을까?
- iOS 스터디 진행하다가, Generic과 Protocol로 Static Method Dispatch를 강제해 앱 성능 개선이 가능함을 알게되었고, 이를 프로젝트에 적용해보면 어떨지에 대해 논의.
- Generic Method를 이용해 설정해줄 자식 Coordinator의 타입을 지정해준다면, Static Method Dispatch를 강제할 수 있게 될 것이고, 이를 통해 성능 개선이 될 것이라 예상.

[[참고 블로그]](https://lena-chamna.netlify.app/post/introduce_swift_generic/)
```swift
// ParentCoordinator
func setupCoordinator<T: ChidCoordinator>(coordinator: T) {
    coordinator.parentCoordinator = self
    childCoordinator.append(coordinator)
    coordinator.start()
}
```

#### 2. Coordinator 패턴을 사용한 이유가 무엇이었나?
- MVVM 디자인 패턴을 사용하게 됨으로 인해, VC의 비즈니스 로직의 책임을 VM으로 옮겼지만, VC에는 화면 전환을 위한 책임이 남아있게 됨. 이로 인해 **VC를 View로만 볼 수 없다고 생각됨.**
- 따라서 VC는 뷰로서의 책임 + 뷰와 뷰모델 바인딩 책임만을 가질 수 있도록, 화면 전환 책임을 맡는 Coordinator 객체가 존재하는 것이 적절하다 판단하여 Coordinator 패턴을 도입했음.

#### 3. ViewModel의 공통 양식 정하기
1안✅) Input, Output을 가지는 프로토콜 형태를 정의

    - Action, State보다, Input, Output으로 명명
    - 구체 타입이 아닌 프로토콜로 정의
    - 필요한 메소드, 속성 등을 선택적으로 채택가능하면 좋을 것 같음 (POP 관점에서!)
```swift
protocol xxViewModelInput {...}
protocol xxViewModelOutput {...}
protocol xxViewModelProtocol: xxViewModelInput, xxViewModelOutput { }
```

2안❎) Input, Output을 구조체 형태로 정의
- MVVM의 최대 장점은 Testable한 뷰를 구현한 것이라 생각함. (실제로 뷰를 테스트한다기 보다는, 직접 뷰를 테스트 하지않고 임의로 만들어낸 뷰에 의한 변경이 뷰모델로 어떻게 전달되는지를 VM의 프로퍼티, 메소드 만으로 판단할 수 있기 때문)
- 하지만 Input, Output을 Struct로 구현해버린다면, 원하는 뷰에 의한 변경에 대한 뷰모델의 반응(프로퍼티 변경)에 대한 테스트가 불가능하지 않나 생각됨.

### 이후 방향에 대한 중간 점검
1. 우선 프로토타입에 구현된 화면 그대로 계속 만듦 + Rx 공부 병행 + 중간중간 맞출 수 있는 내용 얘기해보면서 코드 스타일 맞추기
2. 원하는 화면이 다 만들어지면, Persistence Layer를 Relam 사용해서 구성하고, 거기서 Entity 넣고 빼도록 구성
3. Entity를 넣고 뺄 수 있게 되면, 나머지 인증샷 촬영 및 인증샷 카테고리별로 리스트 확인 등의 화면 어떻게 구성할 지 정해서 추가적으로 구현
4. `WeatherKit` 사용해서 날씨에 맞춰 화면 배경 UI 달리 보이게 하는 기능 논의
    - `Rest API` 방식을 사용하면 (학습한 바로는) iOS 16이 아니더라도 이전 버전에서 응답받아 사용 가능
    - `JWT 토큰`을 발급받고 관리하는게 좀 어렵겠지만, 학습해서 적용하면 좋은 어필이 될 것이라 생각했음
5. 위의 3가지가 완료되면, 대략적인 앱 형태는 꼭 필요한 기능은 갖춘 형태가 되지 않을까…(8월 동안ㅋ)
6. 그 다음에는, Moya + Firebase 사용해서 로그인이나.. 서버 DB에 인증샷 데이터 백업하는 기능 등을 추가 - (Firebase+ Apple ID Login)
7. 또 그다음에는, 배포 등에 대해 논의해봐도 좋을 것 같았음