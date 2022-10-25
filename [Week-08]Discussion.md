## 221005 회의록📝

### 진행상황 공유

#### Jed
- BottomSheet에서 발생한 버그 해결
    - 기존에는 BottomSheet을 Swipe-Down할 때 실제 View의 Height-Constraint가 변경되었지만 이로 인해 BottomSheet의 Subview들의 Constraints 변경으로 인해 `layoutSubivews`가 무한호출되는 현상이 있었음.
    - 따라서 현재는 Swipe-Down 상황에서 Height-Constraint를 변경하지 않고 뷰를 화면 밖으로 내린 후 사라지도록 하는 방향으로 버그 해결
- BottomSheet가 Swipe-Down으로 인해 dismiss될 수 있는 범위 제한
- Goal 저장 기능 구현
    - 기존에 Goal 모델에 있던 `pregress` 프로퍼티를 Integer 값으로 가지고 있기 보다는 현재 Goal에 포함되어있는 Photo의 개수를 이용해 진행 정도를 알고 있도록 개선할 예정.
    - 또한 Goal 모델에 있던 `target`프로퍼티를 period, certTime을 이용해 계산하는 방향으로 개선할 예정.

#### Sol
- CalendarView 달 이동 로직 변경
    - 기존에 Bottom의 Swipe-Down 이벤트가 calendarCollectionView의 달 이동을 위한 Swipe-Down 이벤트와 겹치는 문제가 있어 버튼을 이용해 달을 이동하는 로직을 구현.
    - 하지만 이럴 경우 각 디바이스 크기마다 보여질 달에 맞게 BottomSheet의 크기를 달리해야하는 문제가 있어 복잡하다 판단하던 차에, 제드가 BottomSheet Swipe-Down 범위를 제한해주셔서 calendarCollectionView의 달 이동 로직을 다시 Swipe-Down으로 변경.
- AlbumVM → PhotoEditVM 간에 참조타입인 `BehaviorRelay<Photo>`를 주고 받도록 수정
    - 기존에 Photo 모델 타입을 주고 받았지만, stream을 형성하여 PhotoEditView에서의 Photo 변경을 곧바로 AlbumView에서도 적용하고자 참조타입을 주고 받도록 변경.
- StyleSelectView 구현 중..
    - 현재 Cell의 reload 타이밍과 configure 타이밍이 맞지 않는 문제가 있어 수정 필요

### StyleSelectCell의 reload가 원할하지 않는 문제
- StyleSelectCell에서 변경된 폰트 스타일을 적용시켜 보여주려고 했을 때, Cell의 configure에서 시간이 상당히 소요되어 styleSelectCollectionView의 reload 타이밍과 맞지 않다고 생각함.
    
    ```swift
    func createImageWithLabelOverlay(style: Style) -> UIImage? {
            let imageSize = self.previewImageView.frame.size
            UIGraphicsBeginImageContextWithOptions(CGSize(width: imageSize.width, height: imageSize.height), false, 1.0)
            let currentView = UIView(frame: CGRect(x: 0, y: 0, width: imageSize.width, height: imageSize.height))
            let currentImage = UIImageView()
            currentImage.frame = CGRect(x: 0, y: 0, width: imageSize.width, height: imageSize.height)
            currentView.addSubview(currentImage)
    
            let label = UILabel()
            label.frame = currentView.frame
    
            let fontSize: CGFloat = 34
            let font = UIFont(name:"Noteworthy-Light" , size: fontSize)
            let attributedStr = NSMutableAttributedString(string: style.rawValue)
            attributedStr.addAttribute(NSAttributedString.Key(rawValue: kCTFontAttributeName as String), value: font ?? .init(), range: (text as NSString).range(of: text))
            attributedStr.addAttribute(NSAttributedString.Key.foregroundColor, value: UIColor.white, range: (text as NSString).range(of: text))
    
            label.attributedText = attributedStr
            label.numberOfLines = 0
            label.textAlignment = .center
            label.text = text
            label.center = currentView.center
            currentView.addSubview(label)
    
            guard let currentContext = UIGraphicsGetCurrentContext() else {
                return nil
            }
            currentView.layer.render(in: currentContext)
            let img = UIGraphicsGetImageFromCurrentImageContext()
            UIGraphicsEndImageContext()
            image = img
            return img
        }
    ```
    
- 디버거를 이용해서 문제의 원인을 파악했는데, 해당 메소드가 StyleCell의 `confiure(with:)`메소드에서 호출 될 때, `imageSize`를 선언하는 타이밍에 `previewImageView`의 **size**가 제대로 결정되지 않기 때문임을 발견했음.
- 따라서 `imageSize`를 previewImageView로 부터가 아니라, Cell의 frame으로부터 구하도록 수정했더니 문제가 해결됨.
- 또한 불필요하게 currentView등을 생성하여 원하는 뷰들을 addSubview하기 보다는 `UIView.draw(in:)` 메소드를 활용해 ImageContext 내에서 그리도록 수정.
    
    ```swift
    func createImageWithOverlayedText(style: Style) -> UIImage? {
        let previewText = """
            2022.07.26
            12:00
        """
        let textColor = UIColor.black
        let fontSize: CGFloat = 34
        let imageSize = CGSize(width: self.frame.width, height: self.frame.width) // <- imageSize를 구하는 방식 변경
        let textFont = UIFont(name: "Noteworthy-Light", size: fontSize) ?? UIFont.systemFont(ofSize: 34)
        let attributesString = NSMutableAttributedString(string: previewText)
        attributesString.addAttributes(
            [NSAttributedString.Key.font: textFont,
             NSAttributedString.Key.foregroundColor: textColor],
            range: (previewText as NSString).range(of: previewText))
        let image = UIImage()
        UIGraphicsBeginImageContextWithOptions(imageSize, false, 1.0)
    
        image.draw(in: CGRect(origin: .zero, size: imageSize))
        let label = UILabel()
        label.numberOfLines = 0
        label.textAlignment = .center
        label.attributedText = attributesString
        label.drawText(in: CGRect(origin: .zero, size: imageSize))
    
        let newImage = UIGraphicsGetImageFromCurrentImageContext()
        UIGraphicsEndImageContext()
        return newImage
    }
    ```