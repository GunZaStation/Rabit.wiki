## 2022-08-23회의록

### RxGesture 사용 관련
- 화면에 Gesture Recognizer을 적용해야 하는 상황이 있는데, RxCocoa를 사용한 데이터 바인딩을 이미 많이 사용하기 때문에,
  추가로 RxGesture을 사용하면 여러 사용자 입력 처리와 관련한 데이터 바인딩을 `rx` 문법을 사용해서 일관적으로 처리할 수 있을 것 같음

### Compositional Layout 사용 시에, 레이아웃 관련 인스턴스를 리턴하는 싱글톤 Factory 클래스 사용
- 여러 화면에서 컬렉션뷰를 사용하는데, Compositional Layout을 사용하는 케이스가 몇 군데 보였음
- Compositional Layout 관련 코드는 상대적으로 길기 때문에, thread-safe한 싱글톤 Factory 클래스를 만들어서 원하는 레이아웃 인스턴스를 바로 리턴받으면,
  View Controller의 상태가 더욱 깔끔해질 것 같음
    - Compositional Layout 생성 관련 코드가 다른 객체로 옮겨가기 때문