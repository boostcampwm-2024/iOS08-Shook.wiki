- 관련 PR: https://github.com/boostcampwm-2024/iOS08-Shook/pull/94

## 🔥 문제 상황
- 테이블뷰를 사용해서 뷰를 그리는데 원하는 대로 뷰가 나오지 않는 현상 발생했습니다.
  - 셀이 계속 겹쳐서 보이거나
  - 셀 안에 있는 textview 자체가 보이지 않는 등의 문제가 지속적으로 발생했습니다.
<image width="500" src="https://github.com/user-attachments/assets/8a2e21ee-c2cb-45cc-89c5-2a0a5ac43315">


문제 하나를 해결하면 다른 문제가 발생했기 때문에 어디선가 근본적으로 잘못된 곳이 있다고 판단했습니다.

## 🔍 접근 방법
- 처음에는 작성한 코드 내부에 문제가 있다고 생각하여 확인하였으나 특별하게 문제 될 게 없던 코드였습니다.
- 따라서 팀에서 직접 제작한 layout 관련 라이브러리인 easylayout을 살펴봤습니다.
- easylayout라이브러리에도 큰 문제가 없어 보여, 직접 작성한 코드와 라이브러리를 같이 보기 시작했습니다.

## 🤔 원인
그 결과 easylayout에서 문제 되는 코드를 발견할 수 있었습니다.

easylayout을 사용할 때는 다음과 같이 기준이 되는 뷰를 작성해 줍니다.
```Swift
원하는뷰.ezl.makeConstraint { 제약조건객체 in
   제약조건객체.top(to: 기준뷰)
      .size(with: 200)
}
```

이 부분이 구현되어 있는 easylayout 내부를 살펴보면 기준이 되는 뷰도 초기화를 진행하는 것을 확인할 수 있습니다.
```Swift
@discardableResult
public func top(to view: Anchorable, offset: CGFloat = 0) -> Self {
     top(to: view.ezl.top, offset: offset)
}
```
```Swift
extension Anchorable {
    public var ezl: EasyLayout {
        EasyLayout(EasyConstraint(self))
    }
}
```
그리고 초기화를 하면 translatesAutoresizingMaskIntoConstraints = false가 호출됩니다.

```Swift

public struct EasyConstraint {
    let baseView: Anchorable
    
    init(_ baseView: Anchorable) {
        self.baseView = baseView
        guard let view = baseView as? UIView else { return }
        view.translatesAutoresizingMaskIntoConstraints = false
    }
    // 생략
}
```

cell 내부 layout을 잡을 때 해당 라이브러리를 사용하였고, contentView를 기준으로 잡고자 했기에 기준이 되는 뷰에 contentView를 작성했습니다.
그러나 이럴 경우 해당 모듈에서 contentView의 translatesAutoresizingMaskIntoConstraints 속성을 false로 설정하기 때문에 UITableViewCell가 contentView를 제대로 관리하지 못하게 됩니다.

## 💡 해결 방법
따라서 기준이 되는 뷰는 translatesAutoresizingMaskIntoConstraints를 수정하지 않도록 라이브러리 코드를 개선했습니다.
EasyConstraint를 초기화하면 translatesAutoresizingMaskIntoConstraints가 변경되는 구조이기에 이미 만들어둔 YAnchor의 Edge 열거형을 활용했습니다.

```swift
@discardableResult
public func top(to view: Anchorable, offset: CGFloat = 0) -> Self {
     top(to: .top(view), offset: offset)
}
```

```swift
public struct YAnchor {
    enum Edge {
        case top(Anchorable)
        case bottom(Anchorable)
        
        var standard: NSLayoutYAxisAnchor {
            switch self {
            case let .top(view): view.topAnchor
            case let .bottom(view): view.bottomAnchor
            }
        }
    }
    
    let edge: Edge
    
    static func top(_ view: Anchorable) -> Self {
        YAnchor(edge: .top(view))
    }
    
    static func bottom(_ view: Anchorable) -> Self {
        YAnchor(edge: .bottom(view))
    }
}

```