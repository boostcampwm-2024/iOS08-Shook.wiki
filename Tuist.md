
<p align = "center" ><img height = 400 src = "https://github.com/user-attachments/assets/046fb385-1a75-4c3f-83d3-6af665ef11a8"> </p>

## **Tuist란?**

tuist 공식문서를 살펴보면 다음과 같이 정의 되어있다.

-   CLI 툴
-   프로젝트 생성
-   대규모 모듈화 프로젝트의 유지보수 및 최적화
-   스위프트로 작성

정리하면 모듈화 프로젝트를 유지보수 및 최적화 하는 프로젝트 생성 CLI 툴이다.  

---

## **장점**

-   swift로 모듈간의 의존성 관계를 정의할 수 있다.
-   Project.swift를 통해 tuist를 통해 실행할 때 마다 xcodeproj파일을 생성하므로 협업 시  
    xcodeproj로 관련 충돌이 일어나지 않는다.
-   별도의 자동화를 쉽게할 수 있다.
-   그래프를 통해 모듈간 의존성을 시각적으로 보여줄 수 있다.
-   tuist의 또 다른 장점은 프로젝트를 생성할때 Resources/ 안에 파일 확장자에 따라  다음과 같이 enum을 통해  
    쉽게 접근할 수 있게 제공해준다는 점이다. 

---

## **설치**

tuist 4.0부터 mise을 이용해서 설치하는 것을 권장한다.

mise는 여러 버전의 개발 런타임을 관리하는 도구로 간단하게 brew 같은 느낌으로 생각하면된다.

### **1.mise 설치**

```
curl https://mise.run | sh # 설치
 ~/.local/bin/mise --version # 버전 확인
 
 echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc #  bash에서 mise 활성화
 
 echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc # zsh에서 mise 활성화
```

### **2\. tuist 설치**

```
mise install tuist # 최근 버전 설치

mise install tuist@x.y.z # 특정 버전 설치: x.y.z 버전
```



```
mise use -g tuist@4.12.1
```

---

## ****프로젝트 생성****

주의할 점은 tuist 생성 시 반드시 그 폴더는 비어있어야한다. 


```
tuist init --platform ios // UIKit
tuist init --platform ios --template swiftui // SwiftUI
```

---

## Tuist의 사용 전 xcode 프로젝트 관련 사전 지식

**Tuist를 사용하기 전 Xcode 프로젝트를 만들 때 필요한 여러 개념들을 학습해보자**


- [사전 지식](https://hamp.tistory.com/112)
- [library vs framework](https://hamp.tistory.com/113)


## 참고 
- [Tuist란?](https://hamp.tistory.com/111)
