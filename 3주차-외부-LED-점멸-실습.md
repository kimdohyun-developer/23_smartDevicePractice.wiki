# 목차
* 프로세서의 종류와 특징
* ESP32의 핀맵
* 외부 LED 점멸 실습
  * 회로도
  * 저항을 사용하는 이유
  * 코드
* 실습 결과
* 번외-저항을 다르게 하면 어떻게 바뀌는가
* 후기


# **프로세서의 종류와 특징**
* MPU: Micro Processor Unit으로 CPU의 기능만 수행하는 칩입니다. MPU는 메모리나 입출력 장치와 같은 주변 장치를 별도로 연결해야 한다.
* MCU: Micro Controller Unit으로 CPU의 기능을 하는 핵심 장치와 그 주변 장치들을 포함하고 있는 통합형 칩셋이다
* SoC: System on Chip으로 하나의 칩에 여러 가지 기능이 통합된 형태입니다. SoC에는 CPU, GPU, 메모리 등이 한 칩에 모두 들어 있다.
* AP: Application Processor로 스마트폰의 두뇌라고 불립니다. AP는 다양한 기능이 하나의 칩으로 통합된 형태로 SoC의 일종이다.


# **ESP32의 핀맵**
![image](https://user-images.githubusercontent.com/103937366/227430617-7eb62933-9430-40b3-a311-642856db5c93.png)

이 핀맵을 보며 브레드 보드 위에 배선을 해야 쉽다. 그리고 GND는 -극이라는 점을 기억해두자.

# 외부 LED 점멸 실습
## 회로도
![image](https://user-images.githubusercontent.com/103937366/231509704-f251dbfa-856a-4e37-89f5-340cafe427b0.png)


## 회로 설명
발광 다이오드의 +극을 23번 핀에 연결하고 -극을 GND에 연결한다. 이때 GND에 연결한 선을 저항에 연결한다. 마지막으로 발광 다이오드의 -극을 저항과 연결한다.
## 저항을 사용하는 이유
발광 다이오드가 견딜 수 있는 최대 전류는 제품마다 다르지만 20~30mA정도이다. 반면에 ESP32가 내보내는 전류는 발광 다이오드에게 순간적으로 과전류를 주고 다이오드가 타버릴 수 있기 때문에 저항을 줌으로서 전류를 낮추는 것이다.
# 코드 작성
`int LED =23;`

`void setup() {`

  `pinMode(LED, OUTPUT);`

`}`

`void loop() {`

  `digitalWrite(LED, HIGH);  `

  `delay(1000);                      `

  `digitalWrite(LED, LOW);   `

  `delay(1000);                      `

`}`

발광 다이오드를 제어할 선을 PIN 23에 연결했으므로 PIN값을 23으로 정의한다.

그리고 2주차 실습처럼 delay를 주고 digitalWrite로 상태설정을 하면 점멸이 가능해진다.

![image](https://user-images.githubusercontent.com/103937366/225844456-86110eee-4d7a-43e3-9f20-32e028b900cf.png)

업로드한다.


# 실습 결과

https://user-images.githubusercontent.com/103937366/225843686-019e8bb4-4219-4832-b025-36cab85f6bbc.mp4

1초 간격으로 점멸이 잘 되는 것을 볼 수 있다


#  번외-저항을 다르게 하면 어떻게 바뀌는가.

앞서 사용한 저항은 120옴 정도의 저항이라 발광 다이오드의 빛이 밝다. 반면에 330옴 정도의 저항을 이용한다면 옴에 법칙에 의해 전류가 작아지면서 빛의 세기가 약해지게 된다. 아래의 영상으로 확인해 보자.

https://user-images.githubusercontent.com/103937366/225844618-62ac723f-74fe-4f86-94f7-afdd4f26e7bd.mp4

# 후기
PIN을 통해 LED를 제어함으로써 임베디드 보드가 어떻게 장치를 제어하는 가에 대한 전체적인 틀을 배울 수 있었다. 또한 LED에 맞는 전류가 있다는 것을 배우게 되면서 부품에 적정량의 전류를 전달해야 손상없이 부품을 사용할 수 있다는 것을 깨달았다.
