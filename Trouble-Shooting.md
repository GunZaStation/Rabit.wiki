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



## CollectionView Cell의 포커싱 효과로 UX 개선에 대한 고민 해결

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

## share 오퍼레이터 활용에 대한 고민

-   AlbumView의 photoImageView에 들어갈 이미지를 위한 `Observable<UIImage>`를 정의하고 사용할 때 처음에는 아래와 같이 사용했습니다.

    ```swift
    let updatedSelectedPhoto = viewModel.selectedPhoto
    	.map(\.imageData)
    	.compactMap(UIImage.init)
    	.withLatestFrom(viewModel.selectedPhoto) {
            $0.overlayText(of: $1)
        }
    	.compactMap { $0 }
    
    updatedSelectedPhoto
    	.bind(to: photoImageView.rx.image)
    	.disposed(by: disposeBag)
    
    updatedSelectedPhoto
    	.bind(to: self.resizePhotoImageView(with:))
    	.disposed(by: disposeBag)
    ```

-   하지만 위와 같이 하나의 Observable에 대해 2번의 구독을 진행할 경우, 각각 Observable\<UIImage>를 (2번) 생성하여, 메모리에 UIImage 로딩이 불필요하게 2번 발생하고, UIImage 위에 Text를 얹는 오버헤드가 큰 작업이 2번 실행되므로 메모리에 부담이 갈 것으로 예상했습니다.

    -   바라보는 Observable\<UIImage>의 UIImage가 서로 다른 메모리에 할당되어 있음을 확인.

    ![image-20221031150632761](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210311506329.png)

    

-   이를 개선하기 위해 `share()` 오퍼레이터를 활용해 두 구독자가 바라보는 Observable\<UIImage>가 한 번만 생성되도록 하려 했으나, 두 구독자 중 먼저 구독한 구독자만 Event를 방출받는 문제가 발생했습니다.

    ```swift
    let updatedSelectedPhoto = viewModel.selectedPhoto
    	.map(\.imageData)
    	.compactMap(UIImage.init)
    	.withLatestFrom(viewModel.selectedPhoto) {
            $0.overlayText(of: $1)
        }
    	.compactMap { $0 }
    	.share() // <-- 코드 추가
    
    updatedSelectedPhoto
    	.bind(to: photoImageView.rx.image)
    	.disposed(by: disposeBag)
    
    updatedSelectedPhoto
    	.bind(to: self.resizePhotoImageView(with:))
    	.disposed(by: disposeBag)
    ```

    

    -   늦게 구독하는 구독자가 구독하기 전에 이벤트 방출이 발생하는 문제 확인.

    ![image-20221031150810196](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210311508280.png)

    -   현재 이슈의 원인을 marbles로 나타낸 그림

    ![image-20221031150923218](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210311509290.png)

-   구독 시점이 차이가 나는 원인을 확인하기 위해 여러 시도를 했지만 확인할 수 없었고, 해당 이슈를 해결하기 위한 3가지의 방법을 생각했습니다.

    1.   `share(replay: 1)`와 같이, share 오퍼레이터의 replay 매개변수를 활용하여, 늦게 구독하더라도 같은 이벤트를 방출받을 수 있도록 하기.

    2.   `didSet`을 가지는 프로퍼티를 VC에 생성하여 해당 프로퍼티에서 두 구독자가 처리하던 일을 처리해주기

         <details>
             <summary>코드 예시</summary>


         ```swift
         private var image: UIImage = UIImage() {
         	didSet {
             	photoImageView.image = image
             	self.resizePhotoImageView(with: image)
             }
         }
             
         func bind() {
             viweModel.selectedPhoto
             	.map(\.imageData)
             	.compactMap(UIImage.init)
             	.withLatestFrom(viewModel.selectedPhoto) {
             		$0.overlayText(of: $1)
             	}
             	.withUnretained(self) { ($0, $1) }
             	.bind {	viewController, updatedImage in
             		viewController.image = updatedImage
             	}
             	.disposed(by: disposeBag)
             }
         }
         ```
    </details>
    
    3.   share() 오퍼레이터 사용 대신, 처리된 UIImage를 받는 PublishRealy\<UIImage> 프로퍼티를 VC에 생성하고, 해당 프로퍼티에 두 구독자 바인딩하기
    
         <details>
             <summary>코드 예시</summary>


         ```swift
         private let updatedSelectedPhoto = PublishRelay\<UIImage>()
         
         func bind() {
         	viewModel.selectedPhoto
             	.map(\.imageData)
             	.compactMap(UIImage.init)
             	.withLatestFrom(viewModel.selectedPhoto) {
             		$0.overlayText(of: $1)
         	    }
             	.compactMap { $0 }
             	.bind(to: updatedSelectedPhoto)
             	.disposed(by: disposeBag)
         
             updatedSelectedPhoto
             	.bind(to: photoImageView.rx.image)
             	.disposed(by: disposeBag)
         
             updatedSelectedPhoto
             	.withUnretained(self)
             	.bind { viewController, image in
             		viewcontroller.resizePhotoImageView(with: image)
             	}
             	.disposed(by: disposeBag)
         }
         ```
    </details>


​         

-   위 3가지 방법 중 1번 방법을 사용하기러 결정했습니다.

    -   첫 번째 이유는, 구독 시점이 다르다고 원하는 Event를 받을 수 없다는 것이 일시적인 버그일 수도 있고, 기기 또는 환경마다 구독 + 이벤트 방출 시점이 항상 위의 사진과 같다는 보장을 할 수 없다고 판단하여, 해당 Observable에 대한 구독자들은 항상 같은 이벤트를 방출받도록 보장해주는게 필요하다고 생각했기 떄문입니다.

    -   두 번째 이유는, 가벼운 VC가 되기 위해서는 VC가 부가적인 프로퍼티를 최대한 적게 가지고 있는 것이 적절하다고 판단했기 때문입니다.

        2, 3번 방법을 선택하면 하나의 메소드 내에서 사용할 변수임에도 따로 메소드 밖으로 빼내어 VC가 프로퍼티로 가지고 있어야 하고, 이렇게 되면 VC가 불필요한 프로퍼티를 가지고 있게 된다고 보여 1번 방법을 사용하기러 결정했습니다.

-   수정한 코드는 아래와 같습니다.

    ```swift
    let updatedSelectedPhoto = viewModel.selectedPhoto
    	.map(\.imageData)
    	.compactMap(UIImage.init)
    	.withLatestFrom(viewModel.selectedPhoto) {
            $0.overlayText(of: $1)
        }
    	.compactMap { $0 }
    	.share(replay: 1)
    
    updatedSelectedPhoto
    	.bind(to: photoImageView.rx.image)
    	.disposed(by: disposeBag)
    
    updatedSelectedPhoto
    	.bind(to: self.resizePhotoImageView(with:))
    	.disposed(by: disposeBag)
    ```

    

## 이미지와 메모리 최적화에 대한 고민

- 기존에는 아래와 같은 로직으로 AlbumCollectionView의 Cell과 StyleSelectCollectionView의 Cell 내에 있는 UIImageView에 이미지를 넣었습니다.

	```swift
	func configure(with photo: Photo) {
	    let image = UIImage(data: photo.imageData)
	
	    thumbnailImageView.image = image
	}
	```

	하지만, `Data` 타입을 이용해 UIImage를 렌더링하는 초기화 생성자가 스레드에 상당한 부담을 준다는 사실을 확인(여러 이미지를 보여주는 AlbumView에서 사용 메모리가 120MB까지 튀는 현상이 있었음)하여, 다른 스레드를 사용해 메인 스레드에서의 부담을 줄여주어 메모리 사용량을 개선할 수 있었습니다.

	```swift
	func configure(with photo: Photo) {
	    DispatchQueue.global(qos: .userInteractive).async {
	        let image = UIImage(data: photo.imageData)
	
	        DispatchQueue.main.async {
	            self.thumbnailImageView.image = image
	        }
	    }
	}
	```

- 하지만 추후 이미지에 Text를 얹어 보여주는 기능을 추가함에 따라 메모리 부담이 다시 늘어났습니다. 

	이미지에 Text를 얹어 보여주는 기능은 아래의 메소드를 사용했습니다.

	```swift
	extension UIImage {
	    func overlayText(of photoData: Photo) -> UIImage? {
	        let text = DateConverter.convertToDateString(date: photo.date)
	        let textColor = UIColor(hexRGB: photo.color) ?? .clear
	        let fontSize: CGFloat = 0.1 * self.size.height
	        let imageSize = CGSize(width: size.width, height: size.height)
	        let textFont = UIFont(name: photo.style.name, size: fontSize) ?? UIFont(name: Style.none.rawValue, size: fontSize) ?? .systemFont(ofSize: 0)
	
	        let attributedString = NSMutableAttributedString(string: text)
	        attributedString.addAttributes(
	            [NSAttributedString.Key.font: textFont,
	             NSAttributedString.Key.foregroundColor: textColor],
	            range: (text as NSString).range(of: text)
	        )
	    
	        UIGraphicBeginImageContextWithOptions(imageSize, false, 1.0)
	        self.draw(in: CGRect(origin: .zero, size: imageSize)
	
	        let label = UILabel()
	        label.numberOfLines = 0
	        label.textAlginment = .center
	        label.attributedText = attributedString
	        label.drawText(in: CGRect(origin: .zero, size: imageSize))
	
	        let newImage = UIGraphicsGetImageFromCurrentImageContext()
	        UIGraphicsEndImageContext()
	
	        return newImage
	    }
	}
	```

	해당 메소드 내에서 UILabel을 사용하고 있기 때문에 메인 큐 외의 다른 큐로 해당 작업을 보낼 수 없어 메인 큐에서 작업을 진행하도록 했는데,

	UILabel을 사용하지 않고 `NSString.draw(in:)` 메소드를 사용하여 작업을 다른 큐에서 진행하도록 할 수 있어 코드를 아래와 같이 수정했지만 메모리 사용량에 개선이 없었습니다.

	```swift
	extension UIImage {
	    func overlayText(of photoData: Photo) -> UIImage? {
	        let text = DateConverter.convertToDateString(date: photo.date)
	        let textColor = UIColor(hexRGB: photo.color) ?? .clear
	        let fontSize: CGFloat = 0.1 * self.size.height
	        let imageSize = CGSize(width: size.width, height: size.height)
	        let textFont = UIFont(name: photo.style.name, size: fontSize) ?? UIFont(name: Style.none.rawValue, size: fontSize) ?? .systemFont(ofSize: 0)
	        let paragraph = NSMutableParagraphStyle()
	        paragraph.alignment = .center
	
	        let attributedString = NSMutableAttributedString(string: text)
	        attributedString.addAttributes(
	            [NSAttributedString.Key.font: textFont,
	             NSAttributedString.Key.foregroundColor: textColor,
	             NSAttributedString.Key.paragraphStyle: paragraph]
	            range: (text as NSString).range(of: text)
	        )
	    
	        UIGraphicBeginImageContextWithOptions(imageSize, false, 1.0)
	        self.draw(in: CGRect(origin: .zero, size: imageSize)
	
	        attributedString.draw(in: CGRect(origin: .zero, size: imageSize)) // <--
	
	        let newImage = UIGraphicsGetImageFromCurrentImageContext()
	        UIGraphicsEndImageContext()
	
	        return newImage
	    }
	}
	```

	따라서 추후 Photo.Style을 현재 사용하고 있는 글씨체(UIFont) 변경 기능 외에 추가로 여러 모양을 가지는 UIView를 추가할 예정이고, 메모리 개선에 영향이 없었기 때문에 억지로 다른 큐에서 해당 기능을 하도록 할 필요가 없다고 생각하여 처음의 코드를 그대로 사용하기러 결정했습니다.

- 또한, 위의 코드에서 이미지를 렌더링하는 때에 사용한 `UIGraphicsBeginImageContextWithOptions`의 경우 sRGB format의 색영역 사용을 강제한다는 한계가 있어, 

	메모리 사용량 개선을 위해 iOS10부터 사용 가능한(WWDC에서 권장한) `UIGraphicsImageRenderer`를 사용해 컴파일러가 적절한 색영역을 사용할 수 있도록 하여 메모리 사용을 개선할 수 있을 것이라 판단하여 아래와 같이 코드를 수정했습니다.

	```swift    
	extension UIImage {
	    func overlayText(of photoData: Photo) -> UIImage? {
	        let text = DateConverter.convertToDateString(date: photo.date)
	        let textColor = UIColor(hexRGB: photo.color) ?? .clear
	        let fontSize: CGFloat = 0.1 * self.size.height
	        let imageSize = CGSize(width: size.width, height: size.height)
	        let textFont = UIFont(name: photo.style.name, size: fontSize) ?? UIFont(name: Style.none.rawValue, size: fontSize) ?? .systemFont(ofSize: 0)
	
	        let attributedString = NSMutableAttributedString(string: text)
	        attributedString.addAttributes(
	            [NSAttributedString.Key.font: textFont,
	             NSAttributedString.Key.foregroundColor: textColor],
	            range: (text as NSString).range(of: text)
	        )
	    
	        let renderer = UIGraphicsImageRenderer(size: imageSize)
	        return renderer.image { context in
	            self.draw(in: CGRect(origin: .zero, size: imageSize))
	
	            let label = UILabel()
	            label.numberOfLines = 0
	            label.textAlignment = .center
	            label.attributedText = attributedString
	            label.drawText(in: CGRect(origin: .zero, size: imageSize))
	        }
	    }
	}
	```

	하지만 해당 메소드에서는 여러 색이 필요한 UIImage도 렌더링하기 때문에 sRGB 색영역을 사용할텐데 컴파일러가 사용할 색 영역을 선택하는 과정에서의 메모리 부하가 발생하여 기존보다 메모리 사용량이 크게 늘어나는 문제가 발생한다고 판단하여 해당 코드 또한 사용하지 않기로 했습니다.
	| `UIGraphicsBeginImageContextWithOptions` 사용시              | `UIGraphicsImageRenderer` 사용시                             |
	| ------------------------------------------------------------ | ------------------------------------------------------------ |
	| ![SS2022-10-20PM09.54.41](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210202210713.jpg) | ![SS2022-10-20PM10.08.07](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210202210834.jpg) |
	
- 마지막으로 제가 생각한 개선의 여지는 UIImage를 만들 때 `UIImage(data:)` 초기화 생성자가 아닌, Data에 있는 이미지 정보를 CGImage 단계에서 적절한 크기의 이미지로 Downsampling한 후에 UIImage에 넣어주는 방법입니다. 이미지를 Downsampling 해주는 코드는 아래의 코드를 사용했습니다.

	```swift
	extension Data {
	    func toDownsampledImage(pointSize: CGSize, scale: CGFloat) -> UIImage? {
	        let imageSourceOptions = [kCGImageSourceShouldCache: false] as CFDictionary
        	guard let imageSource = CGImageSourceCreateWithData(self as CFData, imageSourceOptions) else {
            	return nil
        	}
        	let maxDimensionInPixels = Swift.max(pointSize.width, pointSize.height) * scale
        	let downsampleOptions = [
	            kCGImageSourceCreateThumbnailFromImageAlways: true,
	            kCGImageSourceShouldCacheImmediately: true,
	            kCGImageSourceCreateThumbnailWithTransform: true,
	            kCGImageSourceThumbnailMaxPixelSize: maxDimensionInPixels
	        ] as CFDictionary

	        if let downsampledImage = CGImageSourceCreateThumbnailAtIndex(imageSource, 0, downsampleOptions) {
	            return UIImage(cgImage: downsampledImage)
	        }
		
	        return nil
	    }
	}
	```
	
	> 위에서 사용한 downsampleOptions는 아래와 같은 의미를 가집니다.
	>
	> 1. `kCGImageSourceCreateThumbnailFromImageAlways`
	>
	>     - 원본 이미지 소스 파일에 Thumbnail이 있는지, 원본 이미지에서 Thumbnail을 새로 만들어야하는지를 설정하는 옵션입니다.
	>
	>     - 해당 값을 true로 설정하면 `kCGImageSourceThumbnailMaxPixelSize`에 지정된 제한에 따라 full image로부터 Thumbnail을 만들고, `kCGImageSourceThumbnailMaxPixelSize`를 지정하지 않으면 최대 원본 이미지 크기만큼의 Thumbnail을 만듭니다.
	>
	> 2. `kCGImageSourceShouldCacheImmediately`
	>     * Thumbnail 생성을 요청 하는 시점에 Core Graphics에게 이미지 디코딩을 시작하라는 알림을 주는 옵션입니다.
	>     * false로 설정할 경우(default), 이미지 데이터 객체를 생성할 뿐이니 이미지 소스에 대한 참조만 생성하고, 곧바로 이미지 디코딩을 시작하지 말라는 의미의 옵션입니다.
	>
	> 3. `kCGImageSourceThumbnailMaxPixelSize`
	>
	>     * Thumbnail의 최대 픽셀을 지정하는 옵션입니다.
	>
	> 4. `kCGImageSourceCreateThumbnailWithTransform`
	>
	>     - 원본 이미지의 방향 및 종횡비에 따라 Thumbnail을 회전 및 스케일링해야하는지를 설정하는 옵션입니다.
	>
	>     - 해당 옵션을 true로 설정함으로써 Core Graphics에게 원본 이미지와 Downsampling된 이미지의 orientation이 같도록 설정할 수 있습니다.
	
	위의 코드를 사용한 Downsampling 방법으로 이미지 렌더링으로 인한 메모리 사용량을 개선할 수 있었습니다. 
	
	또한 Downsampling된 이미지를 사용할 경우, 메모리가 순간적으로 큰 값으로 튀는 상황도 어느 정도 제어할 수 있었기 때문에 그로 인한 개선도 할 수 있었습니다.
	| Downsampling 이전                                            | Downsampling 이후                                            |
	| ------------------------------------------------------------ | ------------------------------------------------------------ |
	| ![SS2022-10-20PM09.54.41](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210202201675.jpg) | ![SS2022-10-20PM09.48.39](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202210202252556.jpg) |
