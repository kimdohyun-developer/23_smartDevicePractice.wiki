# **부트로드(BootLoad)-GPIO0**
![image](https://user-images.githubusercontent.com/103937366/227496589-a998e04d-3e9f-4ff0-8609-0ed946ebbcaf.png)

GPIO0의 input이 low면 esp32는 컴퓨터와 연결된 상태이고 프로그램을 업로딩 할 수 있다.

반대로 GPIO0의 input이 high이면 프로그램이 플래시 메모리에 저장되어 컴퓨터와 연결되지 않은 상태에서 실행되는 것.
 즉, 개발이 끝난 상태에서 프로그램이 돌아가는 것이다. 


# **ESP32의 부트로더(BootLoader)와 부팅 시퀀스(Booting Sequence)**
**※인터넷에서 조사하고 정리한 내용이므로 어딘가 틀린 부분이 있을 수 도 있으니 양해 부탁드립니다.**
## **ESP32의 부트로더(BootLoader)**

부트로더(BootLoader): 운영 체제가 작동하기 전에 미리 실행되면서 커널이 올바르게 작동되기 위해 필요한 모든 관련 작업을 마무리하고 최종적으로 운영 체제를 작동시키기 위한 목적을 가진 프로그램

ESP32의 부트로더(BootLoader)는 2개가 있다고 한다.

첫번째 부트로더(BootLoader)는 1st stage bootloader(ROM BootLoader)이며 칩안에 있다고 한다.

![image](https://user-images.githubusercontent.com/103937366/227497551-4859d817-277a-4045-8fd5-6c5dcf2ae85d.png)

초기화(reset)와 관련된 작업을 진행하고 보안관련 부팅(EX: Secure boot)에 대한 판단을 한다. 마지막으로 두번째 부트로더(BootLoader)로 로딩을한다.

두번째 부트로더(BootLoader)는 2nd stage bootloader이고 Secure boot, Flash encryption(암호화)를 처리한다.

## **ESP32의 부팅 시퀀스(Booting Sequence)**
![image](https://user-images.githubusercontent.com/103937366/227499477-0d64957b-7c48-4b8d-9320-afe420cef71f.png)

이런 형태로 부팅이 진행된다.

# **스마트폰으로 제어하는 방법**

# **회로 구성**
## 회로도

![image](https://user-images.githubusercontent.com/103937366/227477137-2a730e52-1ce9-462b-8c91-684f15a6cd78.png)

3주차 실습처럼 발광 다이오드에 저항을 연결하여 부품의 손상을 예방함. 
GND는 하나만 쓰고 제어를 할 GPIO23,22에 연결함.

##  **실제 사진**
![image](https://user-images.githubusercontent.com/103937366/227478088-a7dab864-f0f5-438b-8de1-d9d724815b25.png)


# **코드**

`int LED1 =23;`

`int LED2 =22;`

`void setup() {`

  `pinMode(LED1, OUTPUT);`

  `pinMode(LED2, OUTPUT);`

`}`

`void loop() {`

  `digitalWrite(LED1, HIGH);  `

  `delay(1000);                      `

  `digitalWrite(LED1, LOW);   `

  `delay(1000);   `

  `digitalWrite(LED2, HIGH);  `

  `delay(1000);                      `

  `digitalWrite(LED2, LOW);   `

  `delay(1000);                      `

`}`

# **실험 결과**

https://user-images.githubusercontent.com/103937366/227449468-c982c349-1db1-4754-8506-a1cad1bed99f.mp4


두개의 LED가 번갈아가며 점멸하는 것을 확인할 수 있다.

# **번외-LED에 똑같은 방식의 연결을 했는데 왜 밝기가 다른가.**
실습을 하면서 위와 같은 의문이 들었고 이를 기억하기 위해 번외로 추가함.


