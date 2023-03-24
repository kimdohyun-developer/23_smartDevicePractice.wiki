# GPIO 부팅시퀀스 부트로더

# 스마트폰으로 제어하는 방법

# 회로 구성
## 회로도

![image](https://user-images.githubusercontent.com/103937366/227477137-2a730e52-1ce9-462b-8c91-684f15a6cd78.png)

3주차 실습처럼 발광 다이오드에 저항을 연결하여 부품의 손상을 예방함. 
GND는 하나만 쓰고 제어를 할 GPIO23,22에 연결함.

## 실제 사진
![image](https://user-images.githubusercontent.com/103937366/227478088-a7dab864-f0f5-438b-8de1-d9d724815b25.png)


# 코드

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

# 실험 결과

https://user-images.githubusercontent.com/103937366/227449468-c982c349-1db1-4754-8506-a1cad1bed99f.mp4


두개의 LED가 번갈아가며 점멸하는 것을 확인할 수 있다.

# 번외-LED에 똑같은 방식의 연결을 했는데 왜 밝기가 다른가.
실습을 하면서 위와 같은 의문이 들었고 이를 기억하기 위해 번외로 추가함.


