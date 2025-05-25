# 아두이노 클라우드에 대해 알아보자

## ✅ 주요 기능

### 1.장치 연결
* 다양한 아두이노 보드(Wi-Fi/Bluetooth 지원 보드)를 클라우드에 연결 가능
* ESP8266, ESP32, Arduino MKR, Nano 33 IoT 등 지원

### 2.데이터 모니터링
* 센서값, 입력값 등을 실시간으로 클라우드에 전송하여 시각화 가능
* 대시보드에서 그래프, 토글 스위치, 슬라이더 등 위젯으로 표현

### 3.원격 제어
* 웹/모바일 앱으로 원격에서 장치 제어 가능
* 예: 집 밖에서 스마트 전등 켜기

### 4.자동화 및 스케줄링
* 특정 조건에 따라 장치를 자동으로 동작하도록 설정 가능
* 예: 온도가 30도 이상이면 팬 자동 작동

### 5.통합된 보안
* TLS/SSL 암호화된 통신
* 장치별 보안 인증 자동 관리

# 실습을 해보자
1. Arduino Cloud 접속 이후 회원가입/로그인을 한다.
2. 로그인 이후 왼쪽 메뉴에서 Things 선택, CREATE THING 클릭 후 프로젝트 이름 설정 
ADD을 클릭 후 
led_state / boolean / read & write / on change
temperature / float / read only / periodically / every 1
3. Associated Device Section에서 Select Device 버튼을 클릭한다.
4. THird party device에서 ESP32, DOIT ESP32 DEVKIT V1 메뉴 선택, Device 이름 설정 후
Device ID 와 Security Key 기억해둔다.
5. Network Section에서 네트워크 이름, 암호, Security Key 입력 후 저장한다
6. Sketch 탭에서 실습 코드 입력

* 코드값

```cpp
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```
# 실습결과

https://github.com/user-attachments/assets/6de3c670-ab27-49fc-90d0-6031b8c0b041








