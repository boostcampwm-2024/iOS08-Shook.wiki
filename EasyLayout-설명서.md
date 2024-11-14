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

## 📐 사이즈 설정
> 사이즈 설정은 아래에서 확인가능합니다.

[사이즈설명서](https://github.com/boostcampwm-2024/iOS08-Shook/wiki/EasyLayout-설명서-사이즈)


## 📍 위치 설정
> 위치 설정은 아래에서 확인가능합니다.

[위치설명서](https://github.com/boostcampwm-2024/iOS08-Shook/wiki/EasyLayout-설명서-위치)
