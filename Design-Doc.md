Welcome to the Helmet-Recognition-AI wiki!

## 1. 팀 소개
팀 이름 : MSBT(머쉬벤팀)

팀원 : 박기덕(팀장), 김동용, 김웅수, 김효진

## 2. 문제인식
전동킥보드 대여 서비스 관련 사고가 급증하는 추세이다.

전동킥보드 관련 안전 규정 강화가 필요하다.

[관련기사](https://imnews.imbc.com/news/2020/econo/article/6033154_32647.html)

![image](https://user-images.githubusercontent.com/48934522/104151674-fb7ea600-5420-11eb-80c5-b823fbc4a9b8.png)

## 3. 아이디어 구현 및 설계
### 기능
사용자의 휴대폰 카메라를 사용하여 헬멧 착용 여부를 인식하고 이에 따라 전동 킥보드 탑승이 허가

목적지를 입력하면 목적지까지 경로를 표시, 예상 시간과 금액 표시

### Success scenario
1. 안드로이드 / ios (전면)카메라로 헬멧 인식 확인

2. Tensorflow YOLO로 헬멧 착용 Detection, 하는 동안 "잠시만 기다려주세요" 메세지 띄움

3. Detection 결과 헬멧이 인식되면 정상적으로 전동 킥보드 탑승 허가

4. 목적지를 입력하여 목적지 까지의 경로와 예상 시간, 금액 확인

5. 전동 킥보드를 대여 (기존 서비스 이용)

### Fail scenario
2-1. 얼굴 인식 불가

a. 대기

b. 실패할 경우 메세지를 띄우고 1.로 return

2-2. 헬멧 인식 불가

a. 실패할 경우 메시지를 띄우고 1.로 return

### Prototype App Design
![1](https://user-images.githubusercontent.com/48934522/104152051-e0f8fc80-5421-11eb-91b0-44f33c56c7ac.png)

![2](https://user-images.githubusercontent.com/48934522/104152054-e2c2c000-5421-11eb-873e-526c02a5cac7.png)

![3](https://user-images.githubusercontent.com/48934522/104152056-e2c2c000-5421-11eb-9aa9-fa84b5021e1d.png)

### 화면 구성
메인페이지 : 카메라 버튼을 통해 카메라 사용

![4](https://user-images.githubusercontent.com/48934522/104152058-e35b5680-5421-11eb-9864-0b257e261e4c.png)

기능 페이지1 : 헬멧 착용 확인

1. "헬멧이 인식되었습니다."메시지 팝업 후 기능 페이지3으로 이동

1-1.  "헬멧이 인식되었습니다."메시지 팝업 후 "목적지를 입력하시겠습니까?" "취소/확인" 팝업

![5](https://user-images.githubusercontent.com/48934522/104152060-e35b5680-5421-11eb-9a5c-03be123c5eda.png)

기능 페이지2 : 헬멧 미착용

1. "메인페이지로 돌아가겠습니까?" "취소/확인"

![6](https://user-images.githubusercontent.com/48934522/104152062-e3f3ed00-5421-11eb-9e8b-e0eae0aeb570.png)

기능 페이지3 : 목적지 입력

1. 목적지 검색 후 지도를 통해 경로 표시, 예상 시간 및 요금 팝업

![7](https://user-images.githubusercontent.com/48934522/104152063-e3f3ed00-5421-11eb-9011-19dbe686a548.png)

### Architecture
![8](https://user-images.githubusercontent.com/48934522/104152064-e48c8380-5421-11eb-94ed-9e5522dce019.png)

### 기술
1) Tensorflow

Helmet Detection - Tensorflow YOLOv3 [Github](https://github.com/rafiuddinkhan/Yolo-Training-GoogleColab)

![https://user-images.githubusercontent.com/10113553/55484056-6a707d80-5645-11e9-919f-089026e82136.gif](https://user-images.githubusercontent.com/10113553/55484056-6a707d80-5645-11e9-919f-089026e82136.gif)

2) Frontend - React Native(카메라)

- [Link1](https://coding-dahee.tistory.com/147)

- [Link2](https://github.com/react-native-camera/react-native-camera)

3) Real Time Image Classification with TensorFlow and React-Native

- [Link1](https://www.linkedin.com/pulse/real-time-image-classification-tensorflow-daniel-wind/?utm_campaign=React%2BNative%2BNow&utm_medium=web&utm_source=React_Native_Now_69)

- [Link2](https://medium.com/@namar/high-performance-image-classification-with-react-native-336db0a96cd)

4) Map 길찾기 API

- Kakao map : [Kakao](https://github.com/Musma/react-kakao-maps)

- Naver Direction API : [Naver](https://github.com/zeakd/react-naver-maps)

### 4. PoC
helmet classifying

![9](https://user-images.githubusercontent.com/48934522/104152065-e5251a00-5421-11eb-9bc1-654e1b0932ca.png)

### 5. 상업성
기존의 전동 킥보드, 자전거 대여 플랫폼에 기능 추가 문의.

### 6. 최종 목표
Tensorflow, YOLO v3를 활용하여 Helmet 착용 여부 확인하는 코드 작성

풀스택 개발을 통해 프로젝트 완성

목적지 입력시 경로와 예상 시간 및 요금 표시