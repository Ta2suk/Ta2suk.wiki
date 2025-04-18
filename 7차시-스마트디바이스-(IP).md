# IP에 대해 알아보자.
👉 인터넷에서 정보를 주고받기 위한 규칙이다.

## 📌 IP의 핵심 요소
*  IP 주소 (IP Address)
1. 인터넷에 연결된 모든 기기는 고유한 IP 주소를 가진다.
2. 마치 집에 우편을 보내려면 주소가 필요한 것처럼, 기기들도 서로 통신하려면 주소(IP)가 필요하다.

## 🧭 IP 주소의 종류
![image](https://github.com/user-attachments/assets/084b2f5e-2fc5-4271-b5a3-e1838d9be29e)

# 실습을 해보자.

* DHT11 온/습도센서 제어
![image](https://github.com/user-attachments/assets/f982a135-358a-489d-aaf5-8e29c90bda5f)


* 실습 코드
```cpp
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}
```

* 실습 결과


https://github.com/user-attachments/assets/f96557d9-dfcd-4ac5-bf59-a6b520391ee3





