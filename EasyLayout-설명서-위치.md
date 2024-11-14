# 📍 위치 설정

## 위치 설정 목록

### 1. Top 위치 설정

- 상대 뷰의 기준면을 기준으로 상단 위치를 설정할 수 있습니다.
- `offset`을 통해 여백을 설정할 수 있습니다. 기본 offset은 0입니다.

```swift
top(to anchor: YAnchor, offset: CGFloat = 0)
```

예시: view의 top을 기준으로 firstView의 top을 맞춥니다. 이때 offset은 0입니다.
```swift
firstView.ezl.makeConstraint {
    $0.top(to: .top(view))
}
```
![wiki2](https://github.com/user-attachments/assets/9a9e5e23-41fa-4010-8029-3f1feaa0854b)

### 2. Bottom 위치 설정

- 상대 뷰의 기준면 기준으로 하단 위치를 설정할 수 있습니다.

```swift
bottom(to anchor: YAnchor, offset: CGFloat = 0)
```
예시: view의 bottom을 기준으로 firstView의 bottom을 맞춥니다. 이때 offset은 0입니다.
```swift
firstView.ezl.makeConstraint {
    $0.bottom(to: .bottom(view))
}
```

![wiki3](https://github.com/user-attachments/assets/7fbfdc1a-b917-4b1a-9fbc-7d800977b8d0)



### 3. Leading 위치 설정

- 상대 뷰의 기준면 기준으로 선행 위치를 설정할 수 있습니다.

```swift
leading(to anchor: XAnchor, offset: CGFloat = 0)
```
예시: view의 leading을 기준으로 firstView의 leading을 맞춥니다.
```swift
firstView.ezl.makeConstraint {
    $0.leading(to: view.ezl.leading)
      .size(with: 200)
}
```
![wiki1](https://github.com/user-attachments/assets/de046f07-6ea5-4740-91e1-96a71f9ad48b)

