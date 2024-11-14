# 📍 위치 설정
> 뷰를 원하는 위치에 정밀하게 배치할 시간입니다!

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
    $0.top(to: view.ezl.top)
      .size(with: 200)
}
```

![wiki](https://github.com/user-attachments/assets/ee11edee-e383-4a5a-b347-b3ef640842ef)


### 2. Bottom 위치 설정

- 상대 뷰의 기준면 기준으로 하단 위치를 설정할 수 있습니다.

```swift
bottom(to anchor: YAnchor, offset: CGFloat = 0)
```
예시: view의 bottom을 기준으로 firstView의 bottom을 맞춥니다. 이때 offset은 0입니다.
```swift
firstView.ezl.makeConstraint {
    $0.bottom(to: view.ezl.bottom)
      .size(with: 200)
}
```

![wiki33](https://github.com/user-attachments/assets/36f8a040-0933-43b1-8862-46c660d3345f)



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

### 7. 4면 위치 설정

- 상단과 하단, 왼쪽과 오른쪽 4면을 상대 뷰 기준으로 설정합니다
- padding을 통해 여백을 설정할 수 있습니다. 기본 padding은 0입니다.

```swift
diagonal(to view: Anchorable, padding: CGFloat = 0.0)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.diagonal(to: view)
}
```
![wiki5](https://github.com/user-attachments/assets/88e039bf-7ff5-4f3f-aadf-06d7be4bad1f)

### 8. Center X

- 상대 뷰의 X 축 기준으로 가운데 정렬합니다.

```swift
centerX(to view: Anchorable)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.centerX(to: view)
        .top(to: view.ezl.top)
        .size(200)
}
```
![wiki5](https://github.com/user-attachments/assets/f3781182-000b-4b88-8879-c88f3a57344a)

### 9. Center Y

- 상대 뷰의 Y 축 기준으로 가운데 정렬합니다.

```swift
centerY(to view: Anchorable)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.centerY(to: view)
       .leading(to: view.ezl.leading)
       .size(with: 200)
}
```

![wiki7](https://github.com/user-attachments/assets/12c3bbab-6f82-4fd6-b5d8-00fb25523c6b)

### 10. Center

- 상대 뷰의 가운데에 위치 시킵니다.

```swift
center(to view: Anchorable)
```

예시:

```swift
firstView.ezl.makeConstraint {
    $0.center(to: view)
      .size(200)
}
```
![wiki8](https://github.com/user-attachments/assets/1ba33498-5dd1-438c-9039-109a986a70b0)

