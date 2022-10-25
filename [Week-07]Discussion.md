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

### PhotoEditVC의 "저장"버튼 터치로 AlbumVC의 albumCollectionView reload 유도하는 방법에 대한 고민
- 기존에 AlbumView -> PhotoEditView 화면 전환 상황에서 AlbumViewModel이 가지고 있는 (선택된 Cell의) Photo 데이터를 PhotoEditViewModel에 넘겨줄 때 모델 타입인 Photo를 넘겨주도록 했었음.
    
    하지만 다른 화면 전환 상황에서는 `BehaviorRelay` 참조 타입 변수를 전달하여, 이후 화면에서의 데이터 변경을 이전 화면의 ViewModel이 바로 받을 수 있도록 **Stream**을 만들고자 했기 때문에, 통일성을 위해 AlbumVM -> PhotoEditVM 간에도 BehaviorRelay 참조 타입 변수를 넘겨주고자 변경을 하려고 함.

- 이 때 PhotoEditView에서 "저장" 버튼을 눌러 이전 화면인 AlbumView로 돌아왔을 때 CollectionView의 reload를 어떻게 유도할 것인지에 대해 2가지 선택지가 있다고 판단함.
    
    > 선택지
    > 
    > 1. (기존에 사용하던 방법인) 저장 버튼을 눌러 AlbumView로 돌아왔음을 AlbumVM이 인지하게 되면 Repository에게 앨범 데이터를 새로 내려받기.
    > 2. PhotoEdit 도메인으로 `BehaviorRelay<Album.Item>` 참조 변수를 넘겨주어 **Stream**을 형성했음에서 착안하여, "저장" 버튼 터치로 인해 해당 변수에 새로운 데이터가 들어올 때 해당 데이터를 ViewModel.albumData에 집어넣어 reload를 유도함.
    
    **Stream**을 만들기 위해 BehaviorRelay를 넘겨주었기 때문에, 이를 활용하기 위해 최종적으로 2번 방법을 선택함.

- 아래의 코드로 첫 시도를 함.
    
    ```swift
     navigation.saveUpdatedPhoto
         .withLatestFrom(photoSelected)
         .withLatestFrom(indexSelected) { ($0, $1) }
         .withUnretained(self) { ($0, $1.0, $1.1) }
         .bind { viewModel, newData, indexPath in
             var albumData = viewModel.albumData.value
             albumData[indexPath.section].items[indexPath.item] = newData
     
             viewModel.albumData.accept(albumData)
         }
         .disposed(by: disposeBag)
    ```
    
    하지만 이 코드를 사용할 경우, `"저장" 버튼이 눌렸음`을 `새로운 데이터`보다 빠르게 인식하여, `withLatestFrom(photoSelected)`에는 **이전에 있던 이벤트**가 방출되어 바인딩 로직이 진행되기 때문에 타이밍 상 문제가 있다 판단하여 다음 시도를 진행함.

- `zip(navigation.saveUpdatedPhoto, photoSelected)` 오퍼레이터를 활용해 두 변수가 모두 바뀌어야 트리거되는 바인딩 로직을 만들었으나, 해당 오퍼레이터에 대해 이해가 부족하여 적절치 않은 오퍼레이터를 사용했다는 것을 깨달음.
    
    원래 `zip` 오퍼레이터의 동작은, 두 Observable이 모두 변경되면 두 Observable의 최신값을 가지고 바인딩 로직을 진행한다고 이해했지만, 실제로는 두 Observable이 모두 변경되면 두 Observable의 각각 들어온 순서에 맞는 데이터끼리 zip 하여 바인딩 로직을 진행하는 것이었음.
    
    ![https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202209282224952.jpg](https://raw.githubusercontent.com/Hansolkkim/Image-Upload/forUpload/img/202209282224952.jpg)
    
    ```swift
     Observable.zip(
         navigation.saveUpdatedPhoto,
         photoSelected
     )
     .withLatestFrom(indexSelected) { ($0.1, $1) }
     .withUnretained(self) { ($0, $1.0, $1.1) }
     .bind { viewModel, newData, indexPath in
         var albumData = viewModel.albumData.value
         albumData[indexPath.section].items[indexPath.item] = newData
     
         viewModel.albumData.accept(albumData)
     }
     .disposed(by: disposeBag)
    ```
    
- 이번에는 `photoSelected.skip(until: navigation.saveUpdatedPhoto)` 오퍼레이터를 활용하여 바인딩 로직을 만들어봤음.
    
    이 오퍼레이터의 경우에는 파라미터로 들어온 값(navigation.saveUpdatedPhoto)의 변경이 있기 전까지는 photoSelected로 인한 변경이 무시되도록 하는 오퍼레이터임.
    
    ```swift
    photoSelected
    	.skip(until: navigation.saveUpdatedPhoto)
    	.withLatedFrom(indexSelected) { ($0, $1) }
    	.withUnretained(self) { ($0, $1.0, $1.1) }
    	.bind { viewModel, newData, indexPath in
            var albumData = viewModel.albumData.value
            albumData[indexPath.section].items[indexPath.item] = newData
            
            viewModel.albumData.accept(albumData)
        }
    	.disposed(by: disposeBag)
    ```
    
    하지만, 저장이 한 번 일어나고 그 후로는 Cell을 터치하는 것만으로도 바인딩 로직이 계속 실행되어 CollectionView가 reload되는 문제가 있었음.
    
- 앞서 말한 기존에 사용했던 1번 방법을 사용하려고 생각하다가, `navigation.saveUpdatedPhoto` 변수를 제거하기러 하고 `photoSelected`의 변경만으로 CollectionView의 reload를 유도할 수 있지 않을까 생각함.
    
    `photoSelected`는 PhotoEditView에서 "저장" 버튼을 눌렀을 경우에만 변경된다고 생각했기 때문임.
    
    ```swift
    photoSelected
        .distinctUntilChanged()
        .withLatestFrom(indexSelected) { ($0, $1) }
        .withUnretained(self) { ($0, $1.0, $1.1) }
        .map { viewModel, newData, indexPath in
            var albumData = viewModel.albumData.value
            albumData[indexPath.section].items[indexPath.item] = newData
    
            return albumData
        }
        .bind(to: albumData)
        .disposed(by: disposeBag)
    ```
    
    하지만 Cell을 터치할 때에도 `photoSelected`는 변경되어, photoSelected로 트리거되는 로직이 부적합하다고 판단함.
    
- 다시 photoSelected로 트리거되는 바인딩 로직이 아니라, saveUpdatedPhoto로 트리거되는 바인딩 로직을 만드는게 더 적절할 것 같다고 판단하여, `AlbumNavigation.saveUpdatedPhoto`를 되살림.. 이름은 마음에 들지 않았던 터라 `didChangePhoto`로 살짝 변경.
    
    이전에 문제였던게, **`navigation.didChangePhoto`로 인한 바인딩 로직이 `photoStream`의 변경으로 인한 바인딩 로직보다 먼저 트리거된다**는 것이었음.
    
    현재 바인딩 로직을 정의해놓는 순서에 따라 실행되는 바인딩 로직의 순서도 결정된다는 것을 경험적으로 알게되어, PhotoEditViewModel에 있는 바인딩 메소드 호출 순서를 바꿈. (기존에는 navigation 바인딩 메소드 -> photoStream 바인딩 메소드 호출 순이었는데 이를 반대로 바꿈.)
    
    이렇게 했더니, `photoStream` 변경으로 인한 바인딩 로직이 `navigation.didChangePhoto` 로 인한 바인딩 로직보다 먼저 트리거됨을 확인할 수 있었고 원하는대로 동작하는 로직을 만들 수 있었음.
    
    ```swift
    navigation.didChangePhoto
        .withLatestFrom(photoSelected)
        .distinctUntilChanged()
        .withLatestFrom(indexSelected) { ($0, $1) }
        .withUnretained(self) { ($0, $1.0, $1.1) }
        .map { viewModel, newData, indexPath in
            var albumData = viewModel.albumData.value
            albumData[indexPath.section].items[indexPath.item] = newData
    
            return albumData
        }
        .bind(to: albumData)
        .disposed(by: disposeBag)
    ```

---
---

## 220930 회의록📝

### 진행할 내용

#### Jed
- Goal 정보 조회 화면 및 사진 촬영 화면 구현

#### Sol
- CalendarView에서 보이는 달력의 크기가 모든 디바이스에서 동일하게 보이도록 리팩토링

### BottomSheet에서 발견된 이슈
- BottomSheet의 hitTest를 조작한 탓인지는 모르겠지만, BottomSheet(또는 BottomSheet.contentView) 내에 아무런 UI가 없는 빈 부분을 터치하면 BottomSheet이 사라지는 문제가 발생합니다. 아마도 TopBar가 아니면 hitTest를 패스해버리고 상위 뷰한테 넘겨버리기 떄문인것 같습니다. ( 그 상위 뷰가 dimmedView라서, 터치되면 close되는것 같아요!)
    
    > 현재 달력뷰 위의 Swipe Down으로 인한 BottomSheet 사라지는 현상이 없어졌기 때문에 Button으로 달 이동을 해주는 부분을 제거하는 중인데, Button 달 이동 시에 정확히 그 Button 범위를 터치하지 않으면 BottomSheet이 그냥 닫혀버리더라구요,,
    
- TimeSelectView, PeriodeSelectView의 Save 버튼의 Contraints를 일부(Top, CenterAlignment)만 설정해주다보니, 버튼의 일부가 BottomSheet.ContentView 바깥에 위치하게 되어 그 부분을 터치하면 BottomSheet이 그냥 닫혀버리고 저장이 되지 않는 문제가 있습니다. Constraint 수정 또는 ContentView의 범위 확대가 필요할 것 같습니다.
    
    ![image](https://user-images.githubusercontent.com/92504186/197702160-f837e80f-8f3f-4450-be94-41f037a563d3.png)
