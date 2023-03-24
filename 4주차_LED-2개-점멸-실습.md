# GPIO 부팅시퀀스 부트로더

# 스마트폰으로 제어하는 방법

# 다이오드와 트렌지스터로 집적회로 만드는 것에 대한 글

# 회로 구성

집가서 그림판으로 그리기

GND는 하나 +는 두개를 써서 제어.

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

# 번외-LED에 같은 세기의 전류를 줬는데 왜 밝기가 다른가.

다이오드의 원리와 에너지 준위 차이를 예로 들며 설명하기

