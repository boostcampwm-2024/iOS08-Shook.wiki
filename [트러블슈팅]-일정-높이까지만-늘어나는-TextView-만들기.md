이슈: #101

## 🔥 문제 상황

`TextView`의 `isScrollEnabled` 속성을 통해 스크롤을 비활성화 및 높이가 동적으로 늘어나도록 설정

채팅 입력 창의 경우 일정 사이즈 이상으로 늘어나지 않고, 스크롤을 활성화시켜야 하기 때문에 아래와 같이 `UITextViewDelegate`를 통해 텍스트 입력 시 `contentSize`의 높이가 일정 사이즈를 넘어가면 스크롤이 활성화 되도록 구현

```swift
extension ChatInputField: UITextViewDelegate {
    func textViewDidChange(_ textView: UITextView) {
        /// ..중략
        
        textView.isScrollEnabled = textView.contentSize.height >= 100
    }
}
```

하지만, 텍스트를 지웠을 때 다시 높이가 줄어들지 않는 버그가 발생

<img src="https://github.com/user-attachments/assets/afd75991-6810-446a-8a76-3ec1474b44e3" width=200>


## 🤔 원인

`isScrollEnabled`가 true 인 경우 더 이상 높이를 동적으로 조절하지 못함

## 💡 해결 과정 

### `isScrollEnabled` 대신 높이 제약 조건 업데이트를 통해 동적으로 사이즈를 조절

1. textView의 최대 높이 설정
```swift
inputField.ezl.makeConstraint {
    $0.vertical(to: clipView, padding: 10)
        .leading(to: clipView, offset: 16)
        .trailing(to: sendButton.ezl.leading, offset: -12)
        .height(max: 100) // 요기
}
```
2. 높이 제약 조건은 낮은 우선순위로 설정하여 레이아웃 충돌이 발생하지 않도록

```swift
inputFieldHeightContraint = inputField.heightAnchor.constraint(equalToConstant: 20)
inputFieldHeightContraint.priority = .defaultLow
inputFieldHeightContraint.isActive = true
```

3. `contentSize`를 통해 textView의 높이 설정 및 레이아웃 업데이트

```swift
    func textViewDidChange(_ textView: UITextView) {
        ///..중략
        
        inputFieldHeightContraint.constant = textView.contentSize.height
        
        layoutIfNeeded()
    }
```

## 🗒️ 추가 정보 (Optional)

<!-- 추가적인 정보 -->