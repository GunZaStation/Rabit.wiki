## 220802 회의록 📝
### 전반적인 MVVM+C 구조를 간단한 도식으로 나타내보기

[[프로젝트 구조 설계]](https://github.com/GunZaStation/Rabit/wiki/프로젝트-구조-설계)

|Present Layer|Domain Layer|Data Layer|
|---|---|---|
|**View** + **ViewModel**|**Usecase** 혹은 **ViewModel** <br />(모델 관리 비즈니스 로직이 너무 복잡해지면 Usecase를 ViewModel으로부터 분리)|**Repository**<br />**Persistance Repository** + **Network Repository**| 


### 공통으로 사용할 코디네이터 구조 짜보기
무엇이 필요할까?
  - Coordinator 프로토콜
  - SceneDelegate에서 탭바 넣는 형식? -> SceneDelegate에서 TabBar를 사용하는 Coordinator를 호출하는 걸로.
  - Coordinator -> ViewController의 화면 전환 담당

### 내일 계획
짝프로그래밍으로 Coordinator 구현해보고, 그 이후에 개별 VC로 나눠서 분담하자

---


## 220803 회의록 📝
### 고민해 볼 거리
- **자식 코디네이터가 부모 코디네이터의 참조를 가지고 있어야 하는가?**
  - 자식 코디네이터의 화면에서 작업한 데이터(혹은 자식 코디네이터의 화면에서의 노티)를 부모 코디네이터로 전달해야하는 상황이 있을 수도 있기 때문에 자식 코디네이터에서 부모 코디네이터의 참조를 가지고 있어야 할 것이라 판단했음.

- **부모 코디네이터로부터 네비게이션 컨트롤러를 무조건 넘겨받아야 할까?**
  - Coordinator Pattern을 공부해본 바로는, 보통 부모 코디네이터가 자식 코디네이터를 생성할 때 본인의 네비게이션 컨트롤러를 넘겨주는게 일반적이었음.
  - 하지만 TabBarController를 가지고 있는 부모 코디네이터를 생각해보면, 각 Tab마다 동일한 네비게이션 컨트롤러를 가지도록 하는게 적절하지 않아 보임.
    
    따라서 각각의 Tab을 담당하는 Coordinator의 네비게이션 컨트롤러는 직접 생성하도록 하는게 맞다고 판단했음.
    (예를 들어, 화면의 버튼이 터치된 입력을 VC가 받고, 이를 최상위 코디네이터가 받아서 다른 자식 코디네이터로 화면 전환이 필요할 수도 있음)

- **TabBar의 각 Tab을 담당하는 코디네이터의 start()에서도 `navigationController.pushViewController`를 해야할까?**
  - 애플 공식 문서를 참고해보니, [[setViewControllers]](https://developer.apple.com/documentation/uikit/uinavigationcontroller/1621861-setviewcontrollers) 메서드는 네비게이션 컨트롤러가 관리하고 있는 VC를 **설정**해주는 메서드라고 함.
    
    따라서 push보다는 set이 더 적절한 메서드가 아닐까 생각이 됨.

    (아니면 `UINavigationController.viewControllers = [{첫 화면 VC}]` 처럼 설정도 가능함)
---