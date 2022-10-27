## ViewController/ViewModel이 자신의 Coordinator 객체를 알고 있어야할까?

- 기존에 사용했던 Coordinator 패턴에서는 ViewModel이 Coordinator 객체를 (약하게) 참조하고 있고, 

	화면 전환 상황에서는 ViewModel에서 Coordinator의 특정 메소드를 사용해야 했습니다.

	```swift
	class SomeViewModel {
	    
	    weak var coordinator: Coordinator?
	    
	    let cellDidSelected = PublishRelay<Void>()
	
	    func bind() {
	        selectedCellData
	          .bind {
	            coordinator.showSomeView()
	          }
	          .disposed(by: disposeBag)
	    }
	}
	```

- 하지만 ViewModel 객체는 하위 모듈, Coordinator 객체는 상위 모듈인데 하위 모듈이 상위 모듈에게 무언가를 지시하는 상황이 어색하다고 느껴졌습니다.

- 이에 저희는 **Navigation**이라는 특정 프로퍼티를 가지고 있는 프로토콜을 만들고, 이 프로토콜을 Coordinator에서 채택하도록 하고 이 프로토콜 부분만을 ViewModel에게 넘겨주도록 했습니다.

	ViewModel은 화면 전환 상황이 되면 Navigation에 정의되어 있는 프로퍼티에게 상황을 알려줌으로써 Coordinator에게 화면 전환이 필요함을 알리고, Coordinator에서는 화면 전환을 실행하도록 했습니다.

	```swift
	protocol SomeNavigation {
	    var didSelectCell: PublishRelay<Void>
	}
	
	class SomeCoordinator: Coordinator, SomeNavigation {
	    
	    let didSelectCell = PublishRelay<Void>()
	
	    func start() {
	        let someViewModel = SomeViewModel(navigation: SomeNavigation)
	        let someViewController = SomeViewController(viewModel: someViewModel)
	        navigation.pushViewController(someViewController, animated: true)
	    }
	
	    func bind() {
	        didSelectCell
	          .bind(onNext: showNextViewController)
	          .disposed(by: disposeBag)
	    }
	
	    private func showNextViewController() {
	       // 다음 뷰컨트롤러 보여주는 로직
	    }
	}
	
	class SomeViewModel {
	    
	    let cellDidSelected = PublishRelay<Void>
	
	    init(navigation: SomeNavigation) {
	        bind(to: navigation)
	    }
	
	    func bind(to navigation: SomeNavigation) {
              // Cell이 터치됐을 때 이벤트를 받는 Observer와 navigation의 특정 프로퍼티를 바인딩
	      cellDidSelected                        
                .bind(to: navigation.didSelectCell)
                .disposed(by: disposeBag)
	    }
	}
	```

	또한 ViewModel에서 Coordinator 관련 프로퍼티를 가지고 있지 않도록 하여, 하위 모듈이 상위 모듈을 참조하지 않도록 했습니다.



## ViewModel 간의 데이터 전달

- Coordinator 패턴이 추가됨에 따라 다음 화면에 대한 ViewModel, ViewController를 현재 화면의 ViewModel, ViewController가 알 수 없는 상황이 발생했습니다.

	따라서 현재 화면에서 다음 화면에 넘겨주고 싶은 데이터를 직접적으로 전달할 수 없는 문제가 있었습니다.

- 해당 문제를 해결하기 위해 현재 화면의 VIewModel이 가지고 있는 Observable 프로퍼티를 Navigation 프로토콜의 프로퍼티에게 넘겨주고 해당 프로퍼티를 다음 화면의 ViewModel의 특정 Observable 프로퍼티가 바인딩하는 방법을 사용했습니다.

- 데이터만 넘겨줄 수도 있었지만, RxSwift를 사용함으로써 Stream을 형성하는 흐름을 이용하고자 **BehaviorRelay 프로퍼티를 직접 넘겨주는 방법**을 선택했습니다.

	Stream을 형성한다면 다음 화면에서 해당하는 프로퍼티에 새로운 이벤트를 넘겨주면 현재 화면의 프로퍼티도 같은 이벤트를 받게 되어 이것이 바로 이전 화면에도 적용되는 효과 또한 얻을 수 있을 것이라 판단했습니다.

	```swift
	protocol SomeNavigation {
	    var didSelectCell: PublishRelay<BehaviorRelay<SomeData>> // BehaviorRelay를 받는 Observable 프로퍼티
	}
	
	class SomeCoordinator: Coordinator, SomeNavigation {
	    
	    let didSelectCell =  PublishRelay<BehaviorRelay<SomeData>>()
	
	    func start() {
	        let someViewModel = SomeViewModel(navigation: SomeNavigation)
	        let someViewController = SomeViewController(viewModel: someViewModel)
	        navigation.pushViewController(someViewController, animated: true)
	    }
	
	    func bind() {
	        didSelectCell
	          .bind(onNext: showNextViewController(someStream:))
	          .disposed(by: disposeBag)
	    }
	
	    private func showNextViewController(someStream: BehaviorRelay<SomeData>) {
	        let nextViewModel = NextViewModel(stream: someStream)
	    }
	}
	
	class SomeViewModel {
	
	    let selectedData = BehaviorRelay<SomeData>(value: ...)
	    let cellDidSelected = PublishRelay<Void>
	
	    init(navigation: SomeNavigation) {
	        bind(to: navigation)
	    }
	
	    func bind(to navigation: SomeNavigation) {
	        cellDidSelected
                  .withUnretained(self) {
                    $0.selectedData      // stream을 형성할 Observable 프로퍼티를 넘겨줌
                  }
                  .bind(to: navigation.didSelectCell)
                  .disposed(by: disposeBag)
	    }
	}
	
	class NextViewModel {
	    
	    let someData: BehaviorRealy<SomeData>
	    let someButtonTouched: PublishRelay<Void>
	
	    init(stream: BehaviorRelay<SomeData>) {
	        someData.init(value: stream.value)   // BehaviorRelay.value를 이용해 곧바로 UI에 들어갈 데이터를 가져올 수 있도록 함.
	
	        bind(to: stream)
	    }
	
	    func bind(to stream: BehaviorRealy<SomeData>) {
		someButtonTouched
	          .withUnretained(self) { $0.someData }
	          .bind(to: stream)  // 변경된 데이터를 stream에 담아 보내어, 이전 화면에서도 곧바로 이벤트를 받을 수 있도록 함.
	          .disposed(by: disposeBag)
	    }
	}
	```

- 그리고 BehaviorRealy 타입을 넘겨주는 방법을 사용함으로써 `BehaviorRelay.value`로 곧바로 바인딩 이전 이벤트의 데이터를 사용할 수 있도록 하여,  다음 화면의 ViewController에서 넘겨받은 데이터를 UI에 바로 담아 보여줄 때 사용할 수 있도록 했습니다.



## CollectionView Cell의 포커싱 효과로 UX 개선에 대한 고민

- AlbumView라는 이름에 걸맞게, 보려고 하는 사진이 다른 사진에 비해 좀 더 포커싱되어 보인다면 사용자의 UX가 개선되지 않을까 생각했습니다.

- 따라서 현재 보고 있는 Cell에 대한 정보를 알아야 하는 필요성이 생겼습니다.

- AlbumViewController에서는 Compositional Layout을 사용해서 CollectionView를 그렸는데, 

	Compositional Layout에서 사용하는 `NSCollectionViewLayoutSection`에는 현재 보여지고 있는 Cell의 정보(item: `[NSCollectionLayoutVisibleItem]`, offset: `CGFloat`, environment: `NSCollectionLayoutEnvironment`)를 사용해 일련의 처리를 할 수 있도록 `NSCollectionLayoutSectionVisibleItemsInvalidationHandle`를 제공해줌을 이용하여 현재 보여지는 Cell에 포커싱 효과를 줄 수 있었습니다.

	```swift
	section.visibleItemsInvalidationHandler = { items, offset, env in
	  items.forEach { item in
	
	    // cell 외의 header에는 해당 로직이 적용되지 않도록하기 위한 필터(현재 header 밖에 없어, header만 걸러줌)
	    guard item.representedElementKind != UICollectionView.elementKindSectionHeader else { return }
	
	    let cellWidth = environment.container.contentSize.width
	    // 현재 화면의 center로 부터 item의 거리를 계산하여 포커싱될 Cell인지 아닌지를 판단.
	    let distanceFromCenter = abs((item.frame.midX - offset.x) - cellWidth / 2.0)
	
	    let minScale: CGFloat = 0.7 // 축소될 크기의 배율
	    let maxScale: CGFloat = 1.0 // 확대될 크기의 배율
	    let scale = max(maxScale - (distanceFromCenter / cellWidth), minScale)
	
	    item.transform = CGAffineTransform(scaleX: scale, y: scale)
	  }
	}
	```

	
