## 220923 회의록📝

### 진행할 내용
#### Sol
- PeriodPicker 도메인 작업 진행하면서 새로 배웠던 Rx Operator, 뷰모델 간 데이터 전달 로직을 활용해 Album 도메인 코드, 로직 수정
    - 현재 AlbumViewModel→PhotoEditViewModel 데이터 전달 시 모델 속성을 전달해주고 있는데, 이를 BehaviorRelay 타입의 속성을 전달해주도록 하는 방법 모색
        - `requestNextView: PublishRelay<Void>` 를 이용해 화면 전환 여부를 확인 받는 로직을 만들어보면 회의때 말했던 `selectedPhoto: BehaviorRelay<Album.Item>` 으로 인한 무한 화면 전환이 발생하지 않을 수도 있겠다고 생각중….
- CalendarView의 컬렉션 뷰 섹션 이동 로직에서 발견된 버그 해결
    - “다음 달” 버튼을 빠르게 연타할 경우 다음 달이 없는 경우에 nextButtonState가 바뀌기 전에 눌러지는 문제가 있음.
    - RxSwift의 Operator 중 `throttled(_:_:)`를 사용하여 문제 해결할 계획
- 한달이 5주로 구성된 달의 CalendarView가 특정 디바이스에서는 다 보이지 않는 문제 해결

#### Jed
- BottomSheet에서 레이아웃 관련 문제가 발생하는 원인을 알 수 없어, 오토레이아웃을 제거하는 식으로 해결
    - 애초에 Common 디렉토리에 별도 모듈처럼 사용하려고 구현해놨기 때문에 굳이 오토레이아웃 사용하지 않고 frame을 직접 계산하는 식으로 레이아웃을 설정해도 다른 코드에의 영향이 미미할 것 같음
    - 다음 주 까지 frame 기반으로 레이아웃 설정하도록 코드 고치고, 애니메이션 또한 frame값을 변경하는 식으로 바꿔서 화면 전환이 정상적으로 발생하는 지 확인해보기로 함
    - 우선은 오토레이아웃 대신 frame을 직접 계산하는 것이 Update Cycle을 고려했을 때 성능상 더 좋을 것으로 추측(?)됨
- BottomSheet의 contentView에서 위에서 아래 방향으로 스크롤 가능하도록 topBar 부분에 panGesture 적용하고, 기존의 BottomSheet 전체에 panGesture이 적용되있던 부분을 제거

