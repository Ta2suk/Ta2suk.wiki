# Node-Red에 대해 알아보자.
* Node-RED는 비전문가도 손쉽게 IoT 시스템이나 자동화 워크플로우를 개발할 수 있도록 설계된 플로우 기반 프로그래밍 도구며, 주로 JavaScript 런타임인 Node.js 위에서 실행되며, 브라우저 기반의 시각적 인터페이스를 통해 프로그램을 블록처럼 구성할 수 있게 해준다.

## 🔧 Node-RED의 주요 특징
![image](https://github.com/user-attachments/assets/d1443f03-e07d-4cd7-92a4-9205c4169e83)

## 📦 Node-RED 기본 구성 요소

1. 노드(Node): 기능 단위의 블록 (입력, 처리, 출력 등). 예: inject, function, mqtt, debug
2. 플로우(Flow): 노드들이 연결되어 하나의 동작을 수행하는 전체 흐름.
3. 대시보드(Node-RED Dashboard): 버튼, 슬라이더, 그래프 등을 이용해 웹 UI를 생성할 수 있는 플러그인.

## 📚 사용 예시
* 스마트홈 자동화 (센서 + 알림)
* MQTT 브로커와 연동하여 IoT 장비 제어
* API 호출 및 데이터 가공
* CSV/Excel 데이터 처리 자동화

# 📚실습을 해보자.
✅ 하기 전 방법.

1. [Node.js](https://nodejs.org/en/) 홈페이지에 접속 후 다운로드 및 설치한다.
2. cmd 실행 후 npm install -g --unsafe-perm node-red 입력하면 
![image](https://github.com/user-attachments/assets/ddd4bdfe-9044-41b8-a276-4b12faa3388e)
 URL 주소 클릭 후 node-red 실습 진행한다.


## 실습!
* inject 노드 실습
* inject 인사 실습
![image](https://github.com/user-attachments/assets/9012030f-ed48-437f-ab6d-a03c48ef43ef)

![image](https://github.com/user-attachments/assets/492cd943-3ef6-4710-bcc0-29e8eefc0864)

## 반말로 인사실습

![image](https://github.com/user-attachments/assets/8e74a5c6-455f-4657-8092-07eb67ca8688)

## 숫자 덧셈 실습
![image](https://github.com/user-attachments/assets/1db877ee-9251-4d75-9bbd-5b02eb675343)

![image](https://github.com/user-attachments/assets/8342b7cf-c6c3-4146-838f-0ad646eef31a)

![image](https://github.com/user-attachments/assets/857b137a-bae7-449f-93cf-eae049f031cb)