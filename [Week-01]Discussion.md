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

## 220805 회의록 📝
### 논의할 것들
- **뷰컨트롤러에서 속성 변경 및 서브뷰 넣는 로직에 대한 공통의 코드 컨벤션 적용 논의**
  - 뷰컨트롤러를 각자 만들더라도 결국에는 큰 틀에서 서브 뷰를 넣거나, 뷰컨트롤러의 속성을 넣는 정도의 함수들을 주로 만들지 않을까 생각됨.
  - 따라서 이런 식의 함수들에 대해서는 함수명이나 지역 변수 작성 방식(?) 같은 것들을 통일하면 서로의 코드를 더 알아보기 쉽지 않을까 생각됨.
  - 일단 UI들의 AutoLayout이나 간단한 View들의 속성, addSubview를 위한 메소드의 이름은 `setupViews()`를 컨벤션으로 하기러 결정

- **컬렉션뷰 사용시 RxDataSource 라이브러리 적용 관련 논의**
  - Header와 Footer 관련해서 RxDataSource에 대해서 말씀하셨는데, 저는 우선 라이브러리 사용에 찬성입니다.
  - 더불어, 섹션이 여러 개인 경우에도 CollectionView.items와 같은 바인딩을 할 때 RxDataSource를 사용하는 것 같더라구요! 이 부분에 대해서 같이 얘기해보면 좋을 것 같아요.
  - Header를 Goal, Album 두 군데에서 모두 사용할 예정이고, RxDataSource를 사용하지 않으면 CollectionView의 각 Section에 대한 설정은 불가능하다고 하네요. RxDataSource 라이브러리 사용하는걸로 결정!

- RxSwift를 적용한 뷰모델 사용 관련 논의
  - 뷰모델을 간단히 만들어봤는데(완전 조악함..) 위에 뷰컨트롤러에 대해 얘기한 것과 비슷하게 뷰모델도 뭔가 비슷한 양식으로 작성하지 않을까 생각이 됩니다.
  - 그래서 뷰모델 관련해서도 공통적인 부분은 코드 컨벤션을 만들면 좋겠다고 생각했습니다.
  - Output, Input 나눴던 방식으로 하는건 어떨까요?

### RxDatasource 사용

- 헤더, 푸터 넣기에 용이
- 섹션 기반으로 셀을 그리기에 용이
- 사용방법을 공부해야 함

- UICollectionReusableView extension해서 `identifier` 가지도록 하기
    
    ```swift
    extension UICollectionReusableView {
    	static var identifier: String {
    		return .init(describing: self)
    	}
    }
    ```
### Extensions 관련

- UIColor extension 정의해놓기
- `setupViews()` 를 UI Auto-Layout 등을 설정하는 메소드로 컨벤션 설정
    - addSubview, snp.makeConstraints, view.backgroundColor 등을 설정할 때 쓰이는 메소드
- 디렉토리 정렬 기준 정하기
    - 도메인별로 폴더 만들고, 하위에 Views에는 뷰컨트롤러에 들어갈 서브 뷰들을, Models에는 사용할 모델들을 넣도록 함

### RxDataSource에서 사용할 Model 관련

- RxDataSource는, SectionModelType의 items.count 만큼의 **Cell을 자동으로 만들어주는데**,
    
    AlbumCollectionView의 Section당 Cell은 CollectionView를 포함한 Cell 1개만 만들어져야 했음.
    
    items의 개수를 1개로 유지하면서 원하는 ThumbnailPictureCell을 만들기 위해 2차원 배열을 쓸 수 밖에 없었음.
    
    `items: [[UIImage?]]` 형태를 만들면서 AlbumCollectionView의 Section 당 Cell을 1개가 되도록 할 수 있었음.
    

### MainCoordinator 없애고 AppCoordinator에 합치기

- 사실상 중복되기 때문에 AppCoordinator에 MainCoordinator의 기능을 합치는 것이 나아보임

## 담주 화까지 어떤거 할 계획?

- 오늘까지 하던 리스트 화면 완성
- RxDataSource, RxSwift 사용한 부분 학습
- 뷰모델 컨벤션 논의