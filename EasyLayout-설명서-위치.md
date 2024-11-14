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

### 4. Trailing 위치 설정

- 상대 뷰의 기준면 기준으로 후행 위치를 설정할 수 있습니다.

```swift
trailing(to anchor: XAnchor, offset: CGFloat = 0)
```

예시: view의 trailing을 기준으로 firstView의 trailing을 맞춥니다.

```swift
firstView.ezl.makeConstraint {
    $0.trailing(to: view.ezl.trailing)
      .size(with: 200)
}
```
![wiki2](https://github.com/user-attachments/assets/4cee8096-a3b6-4602-9e8b-a74d231061b5)

### 5. 수평 위치 설정

- 왼쪽과 오른쪽 기준면을 상대 뷰 기준으로 설정합니다.
- padding을 통해 여백을 설정할 수 있습니다. 기본 padding은 0입니다.

```swift
horizontal(to view: Anchorable, padding: CGFloat = 0.0)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.horizontal(to: view)
      .height(200)
}
```
![wiki3](https://github.com/user-attachments/assets/dc0797f8-e76d-4b74-a9ac-6aa97c933d8b)

### 6. 수직 위치 설정

- 상단과 하단의 기준면을 상대 뷰 기준으로 설정합니다.
- padding을 통해 여백을 설정할 수 있습니다. 기본 padding은 0입니다.

```swift
vertical(to view: Anchorable, padding: CGFloat = 0.0)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.vertical(to: view)
        .width(200)
}
```

![wiki4](https://github.com/user-attachments/assets/95f0c7c2-55d0-4c7e-8bec-db45f94faacf)

