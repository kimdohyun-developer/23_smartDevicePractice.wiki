# 목차
* BlueTooth
  * BlueTooth란?
  *  BlueTooth의 장점
* BlueTooth로 외부 LED제어 실습
  * 회로도
  * 코드
  * 코드 설명
  * 스마트폰과 ESP32를 연결하는 방법
* 실습 결과
* 후기

# BlueTooth
## BlueTooth란?
블루투스는 근거리 무선 통신의 일종이다.

2021년 7월 13일에 발표된 5.3버전이 최신버전이다.

통신은 주로 slave, master로 구분되며 master-slave, master-master, slave-slave의 통신도 가능하다.

* **master**: 다른 장치나 프로세스를 제어하는 장치나 프로세스
* **slave**: 다른 장치(master)에 의해 제어되는 장치나 프로세스(즉, slave라고 BlueTooth로 값을 보낼 수 없는 것은 아님)

![image](https://user-images.githubusercontent.com/103937366/231993295-60dfd943-7322-45a5-83cf-5732204fe4fc.png)

이러한 특징을 이용해 BlueTooth Mesh NetWork를 구성한다면 근거리 무선통신이지만 장거리까지도 통신이 가능하다. 
![image](https://user-images.githubusercontent.com/103937366/231993776-5fe320c2-0e21-4ba3-9d60-512ee243de02.png)

## BlueTooth의 장점
1. **무선 통신 기술**:  블루투스는 무선으로 연결되어 있기 때문에, 케이블이나 전선 등의 복잡한 연결 작업 없이도 기기들 간에 데이터를 손쉽게 전송할 수 있습니다.

2. **범용성**:  블루투스는 많은 종류의 기기들(스마트폰, 노트북, 태블릿, 스피커, 이어폰, 마우스, 키보드 etc...) 간에 사용될 수 있다. 

3. **저전력**:  블루투스는 저전력으로 동작하기 때문에, 배터리 수명이 길고 전력 소모가 적다.

4. **안정성**:  블루투스는 안정적으로 동작하며, 데이터 전송 중에 발생할 수 있는 오류를 감지하여 자동으로 복구할 수 있다

5. **적은 비용**:  블루투스는 비교적 저렴한 가격에 사용할 수 있다.(실제로 Bluetooth모듈은 4000원대로 저렴하게 구입이 가능하고 wifi와 비교했을 때 통신비를 지불하지 않아도 됨)

# BlueTooth로 외부 LED제어 실습
## 회로도
![image](https://user-images.githubusercontent.com/103937366/232003226-484ec84f-6940-4a51-83f3-25b98814f94e.png)

2주차와 동일하다.

## 코드
`#include "BluetoothSerial.h"`

`const char *pin = "1234"; `

`String device_name = "ESP32-BT-Slave";`

`#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)`

`#error Bluetooth is not enabled! Please run `make menuconfig` to and enable it`

`#endif`

`#if !defined(CONFIG_BT_SPP_ENABLED)`

`#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.`

`#endif`

`BluetoothSerial SerialBT;`

`int LED = 23; //LED를 제어할 PIN`

`void setup() {`

  `  Serial.begin(115200);`

  `  SerialBT.begin(device_name); //Bluetooth device name`

  `  Serial.printf("The device with name \"%s\" is started.\nNow you can pair it with Bluetooth!\n", device_name.c_str());`
 
  `  #ifdef USE_PIN`

  `  SerialBT.setPin(pin);`

  `  Serial.println("Using PIN");`

  `  #endif`

  `  pinMode(LED,OUTPUT);`

`}`

`void loop() {`

  `    if(Serial.available()){`

  `      SerialBT.write(Serial.read());`

  `    }`
  
  `    if (SerialBT.available()) {`
    
  `      char txt = SerialBT.read();`

  `    if(txt == 'o'){`

  `      digitalWirte(LED,HIGH);`

  `      //o를 입력하면 LED를 킴`
       
  `    } `

  `    else if(txt=='x'){`

  `      digitalWirte(LED,LOW);`

  `      //x를 입력하면  LED를 끔`
  
  `    }`

  `  }`

  `  delay(20);`
 
  `}`
## 코드 설명
`#if !defined(CONFIG_BT_ENABLED) || !defined(CONFIG_BLUEDROID_ENABLED)`

`#error Bluetooth is not enabled! Please run  "make menuconfig" to and enable it`

`#endif`

**→** **CONFIG_BT_ENABLED**와 **CONFIG_BLUEDROID_ENABLED**가 정의되어 있는지 체크하고 정의되어있지 않다면 
" Bluetooth is not enabled! Please run " make menuconfig " to and enable it"이라는 에러메세지를 출력한다.
("CONFIG_BT_ENABLED"와 "CONFIG_BLUEDROID_ENABLED"는 블루투스를 사용하기 위해 활성화해야 하는 것이다.)

에러가 난 경우, make menuconfig를 실행하여 블루투스 기능을 활성화해야 한다는 뜻이다.

`#if !defined(CONFIG_BT_SPP_ENABLED)`

`#error Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip.`

`#endif`

**→** **CONFIG_BT_SPP_ENABLED**가 정의되어 있지 않은 경우를 체크하고 정의되어있지 않다면 "Serial Bluetooth not available or not enabled. It is only available for the ESP32 chip."이라는 에러메세지를  출력한다.
("CONFIG_BT_SPP_ENABLED"는 ESP32에서 시리얼 블루투스 프로파일(SPP)를 사용하기 위해 활성화해야 한다.)

이 경우. 사용자가 ESP32칩에서만 시리얼 블루투스 기능을 사용할 수 있다는 의미이다. 

**SPP(Serial Prot Profile)**: 블루투스 프로파일 중 하나로, 블루투스를 통해 시리얼 통신을 할 수 있도록 하는 프로파일

## 스마트폰과 ESP32를 연결하는 방법
![image](https://user-images.githubusercontent.com/103937366/232017176-11ca1ddc-f3a7-4b24-aaf8-3e4963162155.png)

1. 앱 설치

2. 블루투스 연결 -> 블루투스 기기 등록

3. 앱에 들어가서 메뉴버튼 누르고 디바이스 관리 들어가기

4. ESP32 선택

5. connected가 뜨면 성공
 

## 실습 결과

https://user-images.githubusercontent.com/103937366/232002520-34254752-c207-440e-a320-5ff8a7606d74.mp4

# 후기
평소에 공모전 준비 때문에 BlueTooth통신에 대해 공부하고 있었는데 BlueTooth실습을 통해 더 많은 아이디어를 생각해 낼 수 있었다. 또한 전자출결의 원리도 블루투스를 이용한 것이라는 것을 알게 되면서 BlueTooth의 활용이 
더 와닿게 되었다.

