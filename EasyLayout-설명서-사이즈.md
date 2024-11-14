# 📐 사이즈 설정
> 이제 당신의 뷰에 딱 맞는 사이즈를 부여할 시간입니다! 사이즈를 설정해 주는 강력한 스킬을 마스터해 보세요!

## 사이즈 설정 목록
### 1. 너비 설정
- 뷰의 너비를 원하는 만큼 고정합니다.
- 설정하고 싶은 값을 파라미터로 넘겨줍니다.

```swift
width(_ width: CGFloat)
```
예시:
```swift
view.ezl.makeConstraint {
    $0.width(200)
}
```

### 2. 높이 설정
- 뷰의 높이를 원하는 만큼 고정합니다.
- 설정하고 싶은 값을 파라미터로 넘겨줍니다.

```swift
height(_ height: CGFloat)
```
예시:
```swift
view.ezl.makeConstraint {
    $0.height(200)
}
```

### 3. 정사각형 사이즈 설정
- 뷰의 너비와 높이를 같은 값으로 설정하여 정사각형 형태로 만듭니다.
- 원하는 크기를 파라미터로 넘겨줍니다.

```swift
size(with size: CGFloat)
```
예시:
```swift
view.ezl.makeConstraint {
    $0.size(with: 200)
}
```

![wiki](https://github.com/user-attachments/assets/08de7060-4464-422d-bc29-a2b3f2e17d0c)