# 목차
* 부트로드(BootLoad)-GPIO0
* ESP32의 부트로더(BootLoader)와 부팅 시퀀스(Booting Sequence)
* LED 2개 점멸 실습
* 실습결과
* 번외-같은 방법의 연결일 때 다이오드의 종류에 따라 밝기 차이가 다른 이유는?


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

# **LED 2개 점멸 실습**
## 회로도

![image](https://user-images.githubusercontent.com/103937366/231511934-d3615652-131c-494d-841d-5c2f70fe77da.png)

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

# **실습 결과**

https://user-images.githubusercontent.com/103937366/227449468-c982c349-1db1-4754-8506-a1cad1bed99f.mp4


두개의 LED가 번갈아가며 점멸하는 것을 확인할 수 있다.

# **번외-같은 방법의 연결일 때 다이오드의 종류에 따라 밝기 차이가 다른 이유는?**

일단 발광 다이오드의 원리를 알아야 한다. 쉬운 이해를 위해 에너지 준위에 대해 알아보고 가도록 하자.
![image](https://user-images.githubusercontent.com/103937366/228599445-f9d80e5a-849d-43c2-b9d9-6363d27c4142.png)

위의 사진이 에너지 준위를 설명하기 위한 자료이다. n=1, n-2..등의 선은 전자 궤도를 나타낸다. 위 그림은 한 전자 궤도에서 다른 전자 궤도로 이동하려면 에너지를 받아 n=1 -> n=2로 이동하거나 에너지를 방출해서 n=2 -> n=1로 이동해야 한다는 것을 의미한다. 이때 바깥 궤도에서 안쪽 궤도로 전자가 이동할 때 방출되는 에너지가 빛 에너지로 바뀌며 빛을 내는 것이다. 이 빛의 색은 에너지에 크기에 따라 파장이 달라지므로 원소마다 색이 다르다.  다시 돌아와서 반도체의 원리도 이와 같다. 

![image](https://user-images.githubusercontent.com/103937366/228601000-fb94029c-15de-4842-9593-19828c003ff4.png)

발광 다이오드는 p형 반도체와 n형 반도체가 붙어있는 형태이다. 전기가 흐를 때 p형 반도체와 n형 반도체 내부에서는 p-n접합 부분으로 전자가 이동하고 공유 결합을 유지하기 위해 전자가 p형 반도체의 양공(정공)을 채운다. 이 과정에서 위 사진처럼 전자가 이동하면서 에너지를 방출하게 되는데 이 에너지는 빛으로 전환된다.

정리하자면 에너지 준위와 위의 사진에서 설명한 것처럼 **전자가 양공(정공)을 채우면서 에너지를 방출하게 되는 데 이때 방출된 에너지는 빛으로 전환이 된다는 것이고 그 빛의 색은 원소에 따라 다르다는 것이다.** 이것은 아래의 사진의 왼쪽 자료로 쉽게 이해하자.

![image](https://user-images.githubusercontent.com/103937366/228604190-2996ea30-7f76-4bda-aa60-763100751ead.png)

결론적으로  같은 방법의 연결일 때 다이오드의 종류에 따라 밝기 차이가 다른 이유는 **"발광 다이오드의 색에 따라 필요한 에너지가 다르기"** 때문이다. 위의 사진의 오른쪽 자료를 보면 실제로 필요한 전압이 다르다.

# 후기
2023년 1월에 아두이노 호환보드를 사용해 본 적이 있는 데 잘못된 회로 연결로 인해 다이오드가 타면서 코드가 업로드가 안된 경험이 있다. 그때는 다이오드가 타면서 부트로딩이 안된 것까지만 알았지 왜 안됬는 지를 몰랐다. 하지만 이번 기회를 통해 부트로딩에 대해 알게 되면서  그 궁금증이 해소되었다.



 



