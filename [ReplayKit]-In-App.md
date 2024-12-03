해당 글은 [노션](https://gorgeous-tibia-3b6.notion.site/ReplayKit-de31b663cf2541a6b67b0c42dfec23cf?pvs=4)에서도 확인 가능합니다.

---

# 개요

Broadcast upload extension을 추가하면 자동으로 ReplayKit이 추가됩니다.

tuist에서 Broadcast upload extension을 추가할 때 이 부분을 알지 못해 ReplayKit을 추가하지 않았습니다.

그래서 직접 tuist로 추가해주려 했으나 문득 ReplayKit이 무엇이기에 추가되어 있는지 궁금했습니다.

<img width="800" src="https://github.com/user-attachments/assets/dfee858b-5108-4c54-86d4-4ef0f44c4ecc">

**ReplayKit**은 무엇이기에 필요한 걸까요?


# **ReplayKit은 무엇일까?**

화면영상, 오디오, 마이크를 레코딩(녹화)하거나 스트리밍할 수 있는 프레임워크입니다.

그리고 이러한 `영상, 오디오, 마이크` 등을 `이메일, 메시지, 소셜 미디어`를 통해 다른 사용자와 공유할 수 있습니다.

그럼 ReplayKit을 사용하면 왜 레코딩과 스트리밍이 가능한 걸까요?

내부적으로 어떻게 처리하고 있는지 살펴보겠습니다.

## **ReplayKit을 사용하여 레코딩을 처리하는 방법**

### 레코딩 시작하기

ReplayKit을 사용하고 있는 애플리케이션은 `RPScreenRecorder`를 호출하여 `공유 레코더 인스턴스`를 가져옵니다.

<img width="800" src="https://github.com/user-attachments/assets/bf4432a5-3e71-4c33-9cab-0ffeb63d72c7">

RPScreenRecorder이 뭔지 살펴보겠습니다.

공식문서에 의하면 ‘**앱의 오디오 및 비디오를 레코딩하는 기능을 제공하는 공유 레코더 개체입니다.’**라고 되어있네요.

<img width="800" src="https://github.com/user-attachments/assets/0e7f9ea3-8eb8-46cf-bce3-0a1890ab3551">

아래 설명을 더 읽어보니 각 앱은 자체 `RPScreenRecorder 인스턴스`를 가지고 있다고 합니다.

타입 메소드인 shared를 사용해 레코딩을 시작하고 멈추는 기능을 구현할 수 있습니다.

<img width="800" src="https://github.com/user-attachments/assets/21526eaf-109c-45a9-9345-bc74159c3529">

하지만 기기에서 한 번에 한 앱만 레코딩기능을 사용할 수 있고, AVPlayer로 재생 중인 영상은 레코딩할 수 없습니다.

그렇다면 위 설명에서 `RPScreenRecorder를 호출하여 공유 레코더 인스턴스를 가져온다`는 것은 shared메소드를 실행해서 RPScreenRecorder 인스턴스를 가져온다는 말이 되겠네요.

궁금증이 해결 되었으니, 다시 레코딩을 어떻게 하는지 이어서 보겠습니다.

RPScreenRecorder의 인스턴스 메소드들을 보면 start로 시작하는 메소드들이 보입니다.

<img width="800" src="https://github.com/user-attachments/assets/4cfa33a4-5fa5-481b-a76e-8597370ef5a8">

이렇게 `공유 레코더 인스턴스에 대한 레코딩 시작을 호출하면` replay daemon(재생 데몬)이 애플리케이션의 오디오, 비디오, 마이크 콘텐츠 캡처를 시작합니다.

그리고 애플리케이션 전용 동영상 파일을 생성 및 관리합니다. (아래 이미지에서 원형 Movie입니다)

<img width="800" src="https://github.com/user-attachments/assets/007c3fa1-a8b8-4877-b32e-963fc91b37fb">

Replay Daemon은 무엇일까요? Deamon이란?

백그라운드에서 실행되어 사용자와 직접 상호작용을 하지 않고 다양한 작업을 수행하는 컴퓨터 프로그래밍 유형입니다.

즉, 우리가 레코딩 시작을 호출하면 ‘백그라운드’에서 무언가 작업이 실행되는 것입니다.

### 레코딩 종료하기

공유 레코더 인스턴스에서 레코딩 중지를 호출하면 replay daemon(재생 데몬)이 공유 및 미리보기 확장과 통신하고 RPPreviewViewController를 인스턴스화합니다.

<img width="800" src="https://github.com/user-attachments/assets/149af208-591b-49fb-8bf1-68784f7dc555">

RPPreviewViewController를 애플리케이션에 다시 전달해서 사용자에게 표시할 수 있도록 하고, 사용자가 애플리케이션에서 방금 만든 레코딩을 검토, 편집, 저장, 공유할 수 있습니다.

RPPreviewViewController는 무엇일까요?

공식 문서를 보면 ReplayKit으로 생성한 화면 레코드를 사용자가 미리 보고(Preview) 편집하는 사용자 인터페이스를 표시하는 객체라고 친절하게 설명이 작성되어 있습니다.

<img width="800" src="https://github.com/user-attachments/assets/609c18b0-7db4-45d1-91c0-dc9c3560de40">

Replay Daemon이 만들어서 앱에 제공을 하니, 따로 생성해 줄 필요는 없습니다.

실제로 RPScreenRecorder의 stopRecording메서드 파라미터를 보면 핸들러로 RPPreviewViewController를 전달하는 것을 보실 수 있습니다.

<img width="800" src="https://github.com/user-attachments/assets/097e5509-e11a-4527-857d-c63f5cfaf762">

## 구현해 보기

레코딩을 시작하고 중단하는 실제 예시를 보겠습니다.

지금까지 흐름을 순차적으로 차례대로 작성했습니다.

```swift
import ReplayKit // 1. ReplayKit을 사용하고 있는 애플리케이션은

class ViewController: UIViewController {
    let screenRecorder = RPScreenRecorder.shared() //2. RPScreenRecorder를 호출하여 공유 레코더 인스턴스를 가져옵니다.

    override func viewDidLoad() {
        super.viewDidLoad()
        
        //버튼 그리는 코드 생략
    }
    
    // 버튼이 눌리면 실행되는 코드
     @objc func toggleRecording() {
        if screenRecorder.isRecording {
            stopRecording()
        } else {
            startRecording()
        }
    }
    
    // 현재 레코딩 중이 아닐 때 레코딩을 시작하는 코드
    func startRecording() {
        screenRecorder.startRecording { error in //3. 공유 레코더 인스턴스에 대한 레코딩 시작을 호출
            guard error == nil else {
                print("녹화를 시작할 수 없습니다 \(error)")
                return
            }
            print("녹화 중...")
        }
    }
    
    // 현재 레코딩 중일 때 레코딩을 종료하는 코드
    func stopRecording() {
        screenRecorder.stopRecording { _, error in // 4. 공유 레코더 인스턴스에서 레코딩 중지를 호출
            guard error == nil else {
                print("녹화를 멈출 수 없습니다 \(error)")
                return
            }
            
            print("녹화 종료")
     }
	}
}
```

이제 레코딩을 중지했을 때 RPPreviewViewController를 준다고 했는데, 어떻게 받아서 사용하는지 예시를 보겠습니다.

아래 코드는 위에서 만든 `stopRecording`에 내용을 추가한 코드입니다.

녹화 종료 메서드가 호출되면 핸들러를 통해 RPPreviewViewController를 받을 수 있고, 옵셔널로 옵니다.

```swift
class ViewController: UIViewController {
  //생략
	func stopRecording() {
	    screenRecorder.stopRecording { previewController, error in
	          guard error == nil else {
	              print("녹화를 멈출 수 없습니다 \(error)")
	              return
	          }
            
	          print("녹화 종료")
	            
	          if let previewController = previewController {
	              previewController.previewControllerDelegate = self
	              self.present(previewController, animated: true, completion: nil)
	        }
	    }
	}
}

extension ViewController: RPPreviewViewControllerDelegate {
    func previewControllerDidFinish(_ previewController: RPPreviewViewController) {
        dismiss(animated: true, completion: nil)
    }
}
```

`previewControllerDelegate`의 델리게이트를 현재 뷰컨트롤러로 설정하고, previewController를 present합니다. 그러면 아래 사진과 같이 previewController가 보입니다.

<img width="300" src="https://github.com/user-attachments/assets/07eb5d36-fe29-4615-9a14-45c6ea850be7">

여기서 사용자가 저장버튼을 누르면 `previewControllerDidFinish`가 호출됩니다.

즉, dismiss됩니다. 저장된 레코딩은 사진 앱에 저장됩니다.

(좌측에 있는 취소를 누르면 당연히 저장이 안됩니다!)

## **ReplayKit을 사용하여 In-App Screen Capture**

지금까지는 레코딩을 알아봤다면 이제 In-App Screen Capture에 대해 알아보겠습니다.

In-App Screen Capture은 레코딩과 마찬가지로 RPScreenRecorder를 호출하여 공유 레코더 인스턴스를 가져옵니다.

그러나 이제부터 레코딩과 조금 차이가 발생합니다.

공유 레코더 인스턴스의 캡처 시작을 호출하면 재생 데몬이 콘텐츠 캡처를 시작합니다. 그리고 해당 오디오 및 비디오 `샘플을 RPScreenRecorder에 바로 백업`합니다. 레코딩이 동영상 파일을 생성하고 관리하는 것과는 차이가 나는 부분이죠.

<img width="800" src="https://github.com/user-attachments/assets/f17580bb-e155-42e4-a07a-4d8f84c527e0">

그리고 오디오 및 비디오 샘플을 바로 애플리케이션으로 보내게 됩니다.

<img width="800" src="https://github.com/user-attachments/assets/26f51c68-1664-40dd-85ca-c87e1f645ef5">


## 구현해 보기

이 부분 역시 구현해 보겠습니다.

startCapture 메소드는 captureHandler블럭과 completionHandler블록 2개를 사용합니다.

<img width="800" src="https://github.com/user-attachments/assets/3d2cc277-20fc-4f62-97a5-b35de7619c00">

captureHandler블록은 ReplayKit이 애플리케이션에 샘플을 전달할 준비가 될 때마다 호출됩니다.

captureHandler는 CMSampleBuffer, RPSampleBufferType, Error 총 3개를 제공합니다.

completionHandler는 startCapture가 완료되면 호출되고 startCapture 도중에 오류가 발생했는지 여부를 Error로 제공합니다.

이제 진짜 구현을 해보겠습니다.

```swift
class ViewController: UIViewController {
    let screenRecorder = RPScreenRecorder.shared()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // 버튼 추가하는 코드
    }
    
    @objc func toggleScreenCapture() {
        if screenRecorder.isRecording {
            stopScreenCapture()
        } else {
            startScreenCapture()
        }
    }
    
    // 화면 캡처를 시작하는 메서드
    func startScreenCapture() {
        screenRecorder.startCapture(handler: { (sampleBuffer, sampleType, error) in
            guard error == nil else {
                print("캡처를 시작할 수 없습니다 \(error!)")
                return
            }
            
            // 비디오 및 오디오 샘플을 처리
            switch sampleType {
            case .video:
                print("비디오 샘플 처리 중...")
                // 여기서 비디오 샘플을 앱 내에서 처리 가능
            case .audioApp:
                print("앱 오디오 샘플 처리 중...")
                // 앱 오디오 샘플 처리
            case .audioMic:
                print("마이크 오디오 샘플 처리 중...")
                // 마이크 오디오 샘플 처리
            default:
                break
            }
        }) { error in
            guard error == nil else {
                print("캡처를 시작할 수 없습니다 \(error!)")
                return
            }
            print("화면 캡처 시작...")
        }
    }
    
    // 화면 캡처를 종료하는 메서드
    func stopScreenCapture() {
        screenRecorder.stopCapture { error in
            guard error == nil else {
                print("캡처를 멈출 수 없습니다 \(error!)")
                return
            }
            print("화면 캡처 종료")
        }
    }
}

```

실행해 보면 아래와 같이 실행됩니다.

<img width="300" src="https://github.com/user-attachments/assets/8eec7e41-d9c7-4698-b5f5-f369c1913048">

이때 좌측에 있는 화면 기록을 누르면 완료 핸들러가 먼저 호출되고 비디오, 오디오 샘플이 들어오는 것을 확인할 수 있습니다.
<img width="800" src="https://github.com/user-attachments/assets/3177a5ca-827c-4b87-b997-57bcb16f9234">
<img width="800" src="https://github.com/user-attachments/assets/88a743e7-2efa-41c1-9990-858a063cb85d">


레코딩과 가장 큰 차이라면 앱이 직접 오디오와 비디오 같은 콘텐츠에 엑세스 할 수 있다는 것입니다.

이렇게 되면 접근한 콘텐츠를 직접 인코딩하고, 개인 서버로 보낼 수 있게 됩니다.

<img width="800" src="https://github.com/user-attachments/assets/252daf44-cf40-4f7c-9984-5f8d8b61f415">

그러나 결국 In-App이기 때문에 앱을 벗어난 시점이 있다면 레코딩과 캡처 모두 불가능합니다.

앱을 나간 시점에 레코딩에 녹화된 영상은 깜빡거리는 부분만 생기고, 캡처는 captureHandler가 실행되지 않습니다.

https://github.com/user-attachments/assets/53fde41f-e098-4e4e-9f1e-5bbbce8707f7

그러면 현재 사용하고 있는 앱을 나가서도 어떻게 유지할 수 있는지,

앱이 3자 방송 서비스로 콘텐츠를 스트리밍 할 수 있는지에 대한 내용은 아래 링크에서 보실 수 있습니다.

- [앱이 3자 방송 서비스로 콘텐츠 스트리밍하기](https://github.com/boostcampwm-2024/iOS08-Shook/wiki/%5BReplayKit%5D-Another-APP)

