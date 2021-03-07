## 프로젝트 개요
  카메라로 촬영한 영상 및 사진에서 중심 인물을 제외한 사람들의 얼굴을 자동으로 모자이크하는 애플리케이션 개발

## 기술 스택
- face detection 사용 
  1) 얼굴 인식 모델 논문과 구현 코드 
    https://paperswithcode.com/task/face-detection
  2) MediaPipe - Face detection
    https://google.github.io/mediapipe/solutions/face_detection.html

- MediaPipe 활용 : https://google.github.io/mediapipe/
- Tensorflow / Pytorch : 모바일 연동 (Tensorflow Lite / Pytorch Mobile)
- 앱 : React native

## 프로젝트 기능
- 기본 카메라 기능
  * 촬영 및 기본설정 조절

- 배경인물 모자이크 또는 자동채우기 기능
  * 불필요한 배경인물을 지워줌

- 이미지 필터 기능
  * 기본적인 이미지 필터 사용

- 사진 공유 기능
  * 촬영한 사진을 SNS로 공유

<br>

<hr>

### Reference
▶ 앱 개발
   - React Native App에 머신러닝 추가하는 방법 (Tensorflow 및 Expo 사용) : https://www.youtube.com/watch?v=2T86798r9cs

   - 안드로이드 개발 튜토리얼 (Face Detect with Python and OpenCV) : https://www.youtube.com/watch?v=b7VkbAUqMqM

   - 카메라를 사용한 안드로이드 Face Detection : https://www.youtube.com/watch?v=Zo4pXQhrcVo

▶  딥러닝 Computer Vision 실전 프로젝트
https://www.inflearn.com/course/%EB%94%A5%EB%9F%AC%EB%8B%9D-%EB%AA%A8%EB%B0%94%EC%9D%BC-ComputerVision#

▶  MediaPipe Face Detection
https://google.github.io/mediapipe/solutions/face_detection.html

▶  MediaPipe on Android
https://google.github.io/mediapipe/getting_started/android.html

▶  pytorch-mobile-kit
https://github.com/cedrickchee/pytorch-mobile-kit
