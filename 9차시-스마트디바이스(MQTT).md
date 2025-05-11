# MQTT에 대해 알아보자.

## ✅ MQTT의 핵심 개념

1. Publisher / Subscriber 모델
* Publisher: 메시지를 발행하는 쪽 (예: 센서가 온도 데이터를 보냄)
* Subscriber: 특정 주제(topic)를 구독하는 쪽 (예: 앱이 온도 데이터를 수신함)
* Broker: 메시지를 중개하는 서버 (모든 메시지는 브로커를 거쳐 전달됨)

2. Topic
* 메시지가 발행되는 채널 이름 (예: home/livingroom/temperature)
* 구독자는 관심 있는 토픽을 선택해서 해당 메시지만 수신함

3.QoS (Quality of Service) – 전송 품질 수준
* 0: At most once (최대 1번 전송, 보장 없음)
* 1: At least once (최소 1번 전송, 중복 가능)
* 2: Exactly once (정확히 1번 전송, 가장 안전하지만 느림)

## ✅ MQTT의 특징

* 경량 프로토콜: TCP/IP 기반으로 작동하지만 헤더가 작아서 네트워크 자원을 적게 씀
* 실시간 통신: 낮은 지연 시간으로 빠른 메시지 전송
* 연결 유지: 연결 상태를 지속적으로 확인 (Keep Alive)
* 비동기 통신: 장치들이 서로 독립적으로 메시지를 주고받을 수 있음

## ✅ 사용 사례

* IoT 장비 (스마트 홈, 공장 자동화)
* 센서 데이터 수집 및 처리
* 모바일 앱과 서버 간 실시간 알림
* 실시간 차량 위치 추적 시스템

# 실습

## 1. 초음파 센서 측
* 코드값
```cpp
const int trigPin = 12;  // 초음파 센서의 트리거 핀
const int echoPin = 14;  // 초음파 센서의 에코 핀

long duration;          // 음파의 왕복 시간(마이크로초)
float distanceCm;       // 거리(cm)
float distanceInch;     // 거리(인치)

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (통신 속도: 115200bps)
  pinMode(trigPin, OUTPUT);  // 트리거 핀을 출력으로 설정
  pinMode(echoPin, INPUT);   // 에코 핀을 입력으로 설정
}

void loop() {
  digitalWrite(trigPin, LOW);           // 트리거 핀 LOW로 초기화
  delayMicroseconds(2);                 // 2 마이크로초 대기
  digitalWrite(trigPin, HIGH);          // 트리거 핀 HIGH로 설정하여 초음파 송신
  delayMicroseconds(10);                // 10 마이크로초 동안 
  digitalWrite(trigPin, LOW);           // 초음파 송신 종료
  
  duration = pulseIn(echoPin, HIGH);     // 에코 핀에서 초음파의 왕복 시간 측정
  
  distanceCm = duration * 0.034/2; // 거리 계산
  
  distanceInch = distanceCm * 0.393701; // 인치로 변환
  
  Serial.print("Distance: ");
  Serial.print(distanceCm);              // 거리 (cm)
  Serial.print("(cm)  ");
  Serial.print(distanceInch);            // 거리 (인치)
  Serial.println("(inch)");
  
  delay(1000);                           // 1초 대기
}
```

https://github.com/user-attachments/assets/ab939546-54c3-4198-bbed-a527fb9eb26f






