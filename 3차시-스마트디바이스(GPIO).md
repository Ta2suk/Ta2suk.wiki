# GPIO에 대해 알아보자.
GPIO(General Purpose Input/Output)는 마이크로컨트롤러(MCU)나 싱글 보드 컴퓨터(SBC)에서 다목적으로 사용되는 입출력 핀을 의미합니다. GPIO는 하드웨어와 소프트웨어 간의 상호작용을 가능하게 하며, 다양한 전자 장치와 센서를 제어하는 데 사용된다.

# GPIO의 특징은?
* 디지털 신호 입출력: GPIO는 HIGH(1) 또는 LOW(0) 상태로 설정될 수 있다.
* 입력(Input) 모드: 외부 신호를 감지하는 용도로 사용된다.
* 출력(Output) 모드: LED, 모터 등의 장치를 제어하는 용도로 사용된다.
* 풀업(Pull-up) 및 풀다운(Pull-down) 저항: 입력 신호를 안정적으로 유지하기 위해 사용된다.
* PWM(Pulse Width Modulation) 지원: 일부 GPIO 핀은 PWM 신호를 출력하여 모터 속도 제어나 LED 밝기 조절에 활용된다.

# 주의사항에 대해
* GPIO 핀은 직접 높은 전압(예: 5V)과 연결하지 않도록 주의해야 한다.
* 충분한 전류 제한을 위해 저항을 사용하는 것이 좋다.
* 사용 후 GPIO.cleanup()을 호출하여 핀 상태를 초기화하는 것이 권장.


***


# 결론
GPIO는 간단한 입출력부터 복잡한 하드웨어 제어까지 다양한 용도로 활용될 수 있습니다. 이를 통해 프로젝트의 확장성과 가능성을 더욱 높일 수 있다.

***


# GPIO에 알아봤으니 실습을 해보자.

# 1. 디지털 출력 – LED 켜고 끄기

✅아래에 그림을 보고 똑같이 연결을 해준다.

![image](https://github.com/user-attachments/assets/d5803897-d06d-4460-9feb-51fd26d9f689)

✅그 후 아래에 있는 코드를 입력해주면

![image](https://github.com/user-attachments/assets/b81e2d01-5d4d-457c-a3f5-e03660f0e81c)

✅이러한 결과가 나오게 된다. (실습)


https://github.com/user-attachments/assets/21c88b75-e44a-4c49-a10d-3d8b33a77eec

# 2. 디지털 입력 – 버튼을 이용한 LED 끄기

✅아래에 그림을 보고 똑같이 연결을 해준다.

![image](https://github.com/user-attachments/assets/96293431-1aff-46c7-bac2-594a6db98865)

✅그 후 아래에 있는 코드를 입력을 해주면

![image](https://github.com/user-attachments/assets/41530153-e843-4045-98da-4c9b68fdea75)

✅이러한 결과가 나온다 (실습)



https://github.com/user-attachments/assets/00d5da56-b1d4-4cfe-a92d-ec11c63d7c24

# 3. 코드를 바꾸어서 활용하면 반대로 킬 수 있다.



https://github.com/user-attachments/assets/2910a48f-1dbd-47ea-a29c-b4c37367cf18











