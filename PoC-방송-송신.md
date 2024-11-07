> 앱의 Proof of Concept 과정을 기록합니다.

## 🎯 목표

1. [RTMP 프로토콜에 맞게 인코딩 및 전송](#RTMP-프로토콜에-맞게-인코딩-및-전송)
2. [디바이스에서 실시간 영상 및 오디오 데이터 수집](#디바이스에서-실시간-영상-및-오디오-데이터-수집)

## 🏃‍♂️ 과정

### RTMP 프로토콜에 맞게 인코딩 및 전송

- 참고 라이브러리: [HaishinKit](https://github.com/shogo4405/HaishinKit.swift)
- PoC를 위해 우선 서드파티 라이브러리를 참고하여 송출이 가능한지 확인해 보고자 했습니다.

#### HaishinKit 버전 문제
- `HaishinKit` 에서 `Swift 6` 대응을 하고 있고 최근에도 활발하게 수정사항이 발생하고 있었습니다.

<img width="800" alt="스크린샷 2024-11-05 09 44 04" src="https://github.com/user-attachments/assets/eb66f55b-7736-4c91-b84d-b21dd6a1bf34">

- `HaishinKit` `README` 에 있는 예시 코드는 최근 `release` 된 버전이 아닌 `main` 브랜치 기준의 설명이었기 때문에 예시코드를 따라하는 과정에서 조금 어려움이 있었습니다. 😭

#### 방송 송출 성공
- 우선 `HaishinKit` 의 `main` 브랜치의 소스코드를 가져와서 우선 구현을 해보기로 했습니다.
- `main` 브랜치의 코드를 가지고 `HaishinKit` 예시 코드를 참고하여 방송 송출에 성공했습니다.

|구현한 화면|권한 부분 캡쳐|
|--|--|
|<img width="250" src="https://github.com/user-attachments/assets/0f142371-ae4a-4c40-b024-9fb0ad4cd571">|<img width="250" src="https://github.com/user-attachments/assets/8c0cf72c-00ec-41c9-8582-da5abb8b8f4c">|

```swift
class ViewController: UIViewController {
    /// 방송에 필요한 타입들
    var mixer: MediaMixer!
    var connection: RTMPConnection!
    var stream: RTMPStream!
    
    var isStreaming: Bool = false
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        /// 권한 요청
        AVCaptureDevice.requestAccess(for: .video) { _ in }
        AVCaptureDevice.requestAccess(for: .audio) { _ in }
        
        mixer = MediaMixer()
        connection = RTMPConnection()
        stream = RTMPStream(connection: connection)
        
        Task {
            do {
                /// mixer 에 Device 추가
                try await mixer.attachVideo(AVCaptureDevice.default(.builtInWideAngleCamera, for: .video, position: .back))
                try await mixer.attachAudio(AVCaptureDevice.default(for: .audio))
            } catch {
                print(error.localizedDescription)
            }
            
            await mixer.addOutput(stream)
        }

        let playButton = UIButton()
        // 버튼 세팅 생략
        view.addSubview(playButton)
    }
    
    /// 방송 시작, 종료 toggle
    @objc func toggle(sender: UIButton) {
        if isStreaming {
            stopStreaming()
            sender.setTitle("Start Streaming", for: .normal)
            sender.backgroundColor = .systemBlue
        } else {
            startStreaming(rtmpURL: "RTMP_URL", streamKey: "STREAM_KEY")
            sender.setTitle("Stop Streaming", for: .normal)
            sender.backgroundColor = .systemRed
        }

        isStreaming.toggle()
    }
    
    func startStreaming(rtmpURL: String, streamKey: String) {
        Task {
            do {
                try await connection.connect(rtmpURL)
                try await stream.publish(streamKey)
            } catch {
                print(error.localizedDescription)
            }
        }
    }
    
    func stopStreaming() {
        Task {
            do {
                try await stream.close()
                try await connection.close()
            } catch {
                print(error.localizedDescription)
            }
        }
    }
}
```

#### 송출 결과 캡쳐

- 네이버 클라우드 Live Station 콘솔
<img width="800" src="https://github.com/user-attachments/assets/9524b581-d62f-4e77-8f95-f7f0e104090c">

- 방송 송출 화면
<img width="800" src="https://github.com/user-attachments/assets/8e3c776b-f0d7-4c21-a04d-5a981f4197ea">

### 디바이스에서 실시간 영상 및 오디오 데이터 수집

- 앱내에서 디바이스 화면 수집은 `ReplayKit` 을 활용하여 `RPScreenRecorder` 로 쉽게 가능하고 송출도 가능했습니다.
- 하지만 앱을 나가게 되면 화면 공유가 되지 않았습니다.

```swift
import AVFoundation
import ReplayKit
import UIKit

class ViewController: UIViewController {
    var mixer: MediaMixer!
    var connection: RTMPConnection!
    var stream: RTMPStream!
    
    var isStreaming: Bool = false
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        AVCaptureDevice.requestAccess(for: .video) { _ in }
        AVCaptureDevice.requestAccess(for: .audio) { _ in }
        
        mixer = MediaMixer(multiCamSessionEnabled: false, multiTrackAudioMixingEnabled: true)
        connection = RTMPConnection()
        stream = RTMPStream(connection: connection)
        
        Task {
            do {
                // ReplayKit 은 메모리에 민감하여 세부 설정
                await mixer.setVideoRenderingMode(.passthrough)
                await stream.setVideoInputBufferCounts(5)
                try await mixer.attachAudio(AVCaptureDevice.default(for: .audio))
                await mixer.addOutput(stream)
            } catch {
                print("장치 연결 오류: \(error)")
            }
        }
        
        let playButton = UIButton()
        /// 버튼 설정 생략
        view.addSubview(playButton)
    }
    
    @objc func toggle(sender: UIButton) {
        if isStreaming {
            stopStreaming()
            stopScreenRecording()
        } else {
            startStreaming(rtmpURL: "RTMP_URL", streamKey: "STREAM_KEY")
            startScreenRecording()
        }

        isStreaming.toggle()
    }
    
    func startStreaming(rtmpURL: String, streamKey: String) {
        Task {
            do {
                try await connection.connect(rtmpURL)
                try await stream.publish(streamKey)
                print("스트리밍 시작")
            } catch {
                print("스트리밍 오류: \(error.localizedDescription)")
            }
        }
    }
    
    func stopStreaming() {
        Task {
            do {
                try await stream.close()
                try await connection.close()
                print("스트리밍 종료")
            } catch {
                print("스트리밍 종료 오류: \(error.localizedDescription)")
            }
        }
    }
    
    func startScreenRecording() {
        let recorder = RPScreenRecorder.shared()
        recorder.isMicrophoneEnabled = true
        
        recorder.startCapture { [self] (sampleBuffer, bufferType, error) in
            if let error = error {
                print("화면 녹화 오류: \(error.localizedDescription)")
                return
            }
                        
            if bufferType == .video {
                if CMSampleBufferIsValid(sampleBuffer) {
                    /// mixer 에 들어가지 않는 부분
                    Task { await mixer.append(sampleBuffer) }
                }
            }
        } completionHandler: { error in
            if let error = error {
                print("화면 녹화 시작 오류: \(error.localizedDescription)")
            } else {
                print("화면 녹화 시작")
            }
        }
    }
    
    func stopScreenRecording() {
        RPScreenRecorder.shared().stopCapture { error in
            if let error = error {
                print("화면 녹화 중지 오류: \(error)")
            } else {
                print("화면 녹화 중지됨")
            }
        }
    }
}
```

#### 화면 방송 송출 결과
- 앱을 나가도 이 화면이 유지 되었습니다.
- 테스트 결과 앱을 나가도 이 앱의 화면만을 녹화하는 것으로 판단되었습니다.
- 앱에 다시 돌아오게 되면 화면의 변경이 정상적으로 작동합니다

|앱 초기 화면|방송 시작|Test 버튼 클릭시|
|--|--|--|
|<img width="250" src="https://github.com/user-attachments/assets/ac644374-3de5-45a3-92a7-e78cea8eb4de">|<img width="250" src="https://github.com/user-attachments/assets/8a2428a5-da81-46d6-9690-a367f8abd426">|<img width="250" src="https://github.com/user-attachments/assets/46808b74-7c23-418d-a27e-cf06fc06890e">|
||<img width="400" src="https://github.com/user-attachments/assets/16068337-0cfc-4f37-9f54-47b0f6f7fcaf">|<img width="400" src="https://github.com/user-attachments/assets/7fd63e3c-da01-4ff4-bc02-7e57c4d79b04">|

### 방송 화면 송출

- 기존의 앱 화면의 경우 `ReplayKit` 을 `ViewController` 에서 바로 `recorder.startCapture` 으로 가능했지만 디바이스의 화면 녹화를 할 경우 `Broadcast Upload Extension` 을 추가하여 화면을 송출해야 했습니다.
- `Broadcast Upload Extension` 을 추가하여 아래와 같은 코드로 화면 송출에 성공했습니다.

```swift
import Logboard
import ReplayKit

final class SampleHandler: RPBroadcastSampleHandler, @unchecked Sendable {
    private var mixer = MediaMixer(multiCamSessionEnabled: false, multiTrackAudioMixingEnabled: true)
    private var connection = RTMPConnection()
    private lazy var stream = RTMPStream(connection: connection)

    override func broadcastStarted(withSetupInfo setupInfo: [String: NSObject]?) {
        Task {
            do {
                await stream.setVideoInputBufferCounts(5)
                await mixer.setVideoRenderingMode(.passthrough)
                try await mixer.attachAudio(AVCaptureDevice.default(for: .audio))
                await mixer.addOutput(stream)
                
                try await connection.connect("RTMP_URL")
                try await stream.publish("STREAM_KEY")
                print("스트리밍 시작")
            } catch {
                print("스트리밍 오류: \(error.localizedDescription)")
            }
        }
    }

    override func processSampleBuffer(_ sampleBuffer: CMSampleBuffer, with sampleBufferType: RPSampleBufferType) {
        if CMSampleBufferIsValid(sampleBuffer) {
            Task {
                await mixer.append(sampleBuffer)
            }
        }
    }
}
```

#### processSampleBuffer

- `sampleBufferType` 의 경우 `video`, `audioApp`, `audioMic` 종류가 있는데, 화면의 움직임이 없다면 `audioApp` 만 들어가게 됩니다.
- `await mixer.append(sampleBuffer)` 로 `sampleBuffer` 가 append 되지 않으면 연결이 끊기게 됩니다. 
  - broadcast 특성 상 계속 데이터를 보내주지 않으면 약 5~7초 이후 연결이 끊기는 것으로 확인했습니다. 

```swift
    override func processSampleBuffer(_ sampleBuffer: CMSampleBuffer, with sampleBufferType: RPSampleBufferType) {
        if CMSampleBufferIsValid(sampleBuffer) {
            Task {
                await mixer.append(sampleBuffer)
            }
        }
    }
```

|방송 시작 탭|방송 시청 탭|
|--|--|
|<img width="250" src="https://github.com/user-attachments/assets/8d411496-47cc-4f8d-9ef2-f0d10d53d57d">|<img width="250" src="https://github.com/user-attachments/assets/0846e97f-aae7-4489-b684-943564af84a4">|

|방송 화면|네이버 클라우드 화면|
|--|--|
|<img width="250" src="https://github.com/user-attachments/assets/a3e2ccde-a07e-49b2-994a-8f995393b288">|<img width="500" src="https://github.com/user-attachments/assets/0ec5f391-2757-42eb-a813-4d954fb6614e">|

