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
사용자가 웹 브라우저에서 웹캠을 사용하여 헬멧 착용 여부를 인식

### Architecture
![8](https://user-images.githubusercontent.com/48934522/106883289-252aa480-6723-11eb-8ce0-3b44fb7c7b9b.png)

### 기술
1) YOLO v5

Helmet Detection - YOLOv5 [Github](https://github.com/ultralytics/yolov5)

2) Frontend - React

- [Link1](https://coding-dahee.tistory.com/147)

- [Link2](https://github.com/react-native-camera/react-native-camera)

### 4. PoC
helmet classifying

![9](https://user-images.githubusercontent.com/48934522/104152065-e5251a00-5421-11eb-9bc1-654e1b0932ca.png)

### 5. 상업성
기존의 전동 킥보드, 자전거 대여 플랫폼에 기능 추가 문의.

### 6. 최종 목표
Pytorch, YOLO v5를 활용하여 Helmet 착용 여부 확인하는 코드 작성

풀스택 개발을 통해 프로젝트 완성