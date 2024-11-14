EasyLayout에 오신 개발자님 환영합니다
> 지금부터, 간편하고 유연하게 레이아웃을 구성해 보세요!

# 🏆 기본설명서
## 1. Auto Layout 설정은 EasyLayout에게 맡겨주세요!
- 더 이상 `translatesAutoresizingMaskIntoConstraints = false`를 입력하지 않아도 됩니다. EasyLayout이 자동으로 설정해 줄 거니까요!

## 2. 하지만! 직접 뷰는 추가해야 한다는 점, 잊지 마세요!
- EasyLayout은 레이아웃을 설정해 주는 조력자일 뿐, 뷰 자체를 생성하거나 추가해 주진 않아요.
- 뷰는 아래와 같이 직접 추가해 주세요:
```swift
view.addSubview(원하는뷰)
```

## 3. 간편하게 Layout을 설정하고 싶다면?

- Easy하게 Layout을 설정하고 싶다면 설정을 원하는 뷰를 기준으로 아래와 같이 작성해 주세요.
```swift
원하는뷰.ezl.makeConstraint { 제약조건객체 in
}
```

예시:
```swift
view.ezl.makeConstraint {
}
```
---
<br/>
<br/>
<br/>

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
