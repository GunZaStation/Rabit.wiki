## 221012 회의록📝

### 진행상황 공유

#### Jed
- AVFoundation을 활용한 사진 촬영 화면 구현
- 사진 촬영 후 정사각형 영역만큼 이미지 자르기

#### Sol
- StyleSelect 도메인 구현
- `share`를 사용함으로 인해 발생한 이슈 해결

### Observable.share 사용시, 구독 후 이벤트가 제대로(원하는대로) 방출되지 않는 이슈
- `Observable<UIImage>`를 정의하고, 이를 사용할 때에 아래와 같이 사용함
    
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
- 하지만 위와 같이 하나의 Observable에 대해 2번의 구독을 진행할 경우, 각각 Observable<UIImage>를 생성하게 되어(2번) UIImage의 메모리에 불필요한 로딩이 발생하고, UIImage 위에 Text를 얹는 과정에서 메모리 오버헤드가 예상됨.

    ![image](https://user-images.githubusercontent.com/92504186/197703595-f6eb6472-0a81-4323-a43c-995e235df2b1.png)
    
    (바라보는 Observable<UIImage>의 UIImage가 서로 다른 메모리에 할당되어 있음.)

- 이를 개선하기 위해 `share()` 오퍼레이터를 이용하여 두 구독자가 바라보는 Observable<UIImage>가 한 번만 생성되도록 하려 했으나, 두 구독자 중 먼저 바인딩된 구독자만 Event를 방출받는 문제가 발생했음이 확인됨.
    
    ![image](https://user-images.githubusercontent.com/92504186/197704128-61da4853-3118-4204-a4a6-2fa2cd712578.png)
    
    ![image](https://user-images.githubusercontent.com/92504186/197704159-83a13e21-8a36-40b4-a2fe-79c7bd16818b.png)
    
    (현재 이슈의 원인을 marbles로 나타낸 그림)
- 구독 시점이 차이가 나는 원인을 확인하기 위해 여러 시도를 했지만 파악할 수 없었고, 문제 해결방법 3가지를 생각했음.
    1. `share(replay: 1)`replay 매개변수 활용하여, 늦게 subscribe하더라도 같은 Event를 받을 수 있도록 하기.
    2. `didSet`을 가지는 프로퍼티를 VC에 생성하여 해당 프로퍼티에서 두 구독자가 하던 일을 처리해주기.
        - 코드 예시
            
            ```swift
            private var image: UIImage = UIImage() {
            	didSet {
            		photoImageView.image = image
            		self.resizePhotoImageView(with: image)
            	}
            }
            
            func bind() {
            	viewModel.selectedPhoto
            		.map(\.imageData)
            		.compactMap(UIImage.init)
            		.withLatestFrom(viewModel.selectedPhoto) {
            			$0.overlayText(of: $1)
            		}
            		.compactMap { $0 }
            		.withUnretained(self) { ($0, $1) }
            		.bind { viewController, updatedImage in
            			viewController.image = updatedImage
            		}
            		.disposed(by: disposeBag)
            }	
            ```
            
    3. share() 오퍼레이터 사용 대신, 처리된 UIImage를 받는 PublishRelay<UIImage> 프로퍼티를 VC에 생성하고, 해당 프로퍼티에 두 구독자 바인딩하기
        - 코드 예시
            
            ```swift
            private let updatedSelectedPhoto = PublishRelay<UIImage>()
            
            func bind() {
            	viewModel.selectedPhoto
            		.map(\.imageData)
            		.compactMap(UIImage.init(data:))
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
            			viewController.resizePhotoImageView(with: image)
            		}
            		.disposed(by: disposeBag)
            }
            ```
            
- 위 3가지 방법 중 1번 방법을 선택하기로 결정함.
    - 첫 번째 이유는, 구독 시점이 다르다고 원하는 Event를 받을 수 없다는 것이 일시적인 버그일 수도 있고, 기기 또는 환경마다 구독+이벤트방출 시점이 항상 이렇다는 것을 보장할 수 없다고 생각하여, 해당 Observable의 구독자들은 항상 같은 이벤트를 방출받도록 보장해주는게 필요하다고 판단했고, 이를 위해 `replay` 매개변수를 사용함이 가장 적절하다고 생각했기 때문입니다.
    - 두 번째 이유는 가벼운 VC가 되기 위해서는 VC가 부가적인 프로퍼티를 가지고 있는 것이 적절하지 않다고 생각했기 때문입니다.
        
        2, 3번 방법을 선택하게 되면 하나의 메소드에서 사용할 변수임에도 따로 빼내서 VC가 프로퍼티로 가지고 있어야하고, 이렇게 되면 VC가 불필요한 프로퍼티를 부가적으로 가지고 있게 된다고 보여 1번 방법을 사용하기로 결정했습니다.

### RxSwift를 사용하면서 ViewController의 self 순환 참조로 인한 메모리 누수 이슈
- 아래의 코드에서 self 순환참조로 인한 메모리 누수 발생
- 실제로 화면을 닫은 후에도 deinit이 호출되지 않고 있었음
- 코드 확인
    
    ```swift
    import UIKit
    import SnapKit
    import RxSwift
    import RxCocoa
    
    final class TimeSelectViewController: UIViewController {
        
        private let dimmedView: UIView = {
            let view = UIView()
            view.backgroundColor = .black.withAlphaComponent(0.6)
            view.isHidden = true
            return view
        }()
        
        private lazy var timeSelectSheet: BottomSheet = {
            let sheet = BottomSheet(view.bounds.height, view.bounds.height*0.65)
            sheet.backgroundColor = .white
            sheet.roundCorners(20)
            return sheet
        }()
        
        private let disposeBag = DisposeBag()
        private var viewModel: TimeSelectViewModel?
        
        convenience init(viewModel: TimeSelectViewModel) {
            self.init()
            self.viewModel = viewModel
        }
        
        override func viewDidLoad() {
            super.viewDidLoad()
            bind()
        }
    
        private func bind() {
            guard let viewModel = viewModel else { return }
            
            dimmedView.rx.tapGesture()
                .when(.recognized)
                .withUnretained(self)
                .bind { viewController, _ in
                    viewController.hideTimeSelectSheet()
                }
                .disposed(by: disposeBag)
        
        }
    }
    
    private extension TimeSelectViewController {
        
        func hideTimeSelectSheet() {
            guard let viewModel = viewModel else { return }
        
            timeSelectSheet.move(
                upTo: view.bounds.height,
                duration: 0.2,
                animation: view.layoutIfNeeded
            ) { _ in
                self.dimmedView.isHidden = true
                viewModel.closingViewRequested.accept(())
            }
        }
    }
    ```
    
- hideTimeSelectSheet() 내부의 UIView.animate의 completion으로 전달하는 클로저 내부에서 self의 강한참조가 있었음(…)
- UIView.animate 관련한 클로저라서 self 사용이 상관없을거라고 생각했는데, 애니메이션 클로저가 아닌 completion으로 사용하는 클로저이므로 신경써야 했음
- 사실 이런 식으로 비슷한 다른 뷰컨트롤러에서 동일하게 BottomSheet 관련 애니메이션 메소드를 중복해서 정의하고 있는데, 차라리 BottomSheetViewController을 따로 만들어서 중복되는 뷰 관련 함수들을 한 곳에 모아서 재사용하도록 수정해야 함