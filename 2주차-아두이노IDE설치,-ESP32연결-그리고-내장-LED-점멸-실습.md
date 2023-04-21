# 목차
* 아두이노IDE 설치
* ESP32 연결
     * 1단계
     * 2단계
     * 3단계
* 내장 LED 점멸 실습
   * 코드
   *  에러 발생과 해결과정
* 후기

# **아두이노IDE 설치**

아두이노IDE는 다음의 사이트에서 설치할 수 있다.

https://www.arduino.cc/en/software
![image](https://user-images.githubusercontent.com/103937366/224275689-4460c223-24cb-41ad-b438-ecc6403670ec.png)

# **ESP32 연결**
### **1단계**
ESP32를 연결하려면 우선 추가 보드 관리자에 ESP32를 추가해야한다.
![image](https://user-images.githubusercontent.com/103937366/224276533-9b93f411-b78e-4cb0-b70d-e001ae0903a0.png)
![image](https://user-images.githubusercontent.com/103937366/224276786-07f32ade-7168-43f0-8180-c8bf296fb4c4.png)
이런식으로 아래와 같은 URL을 넣고 확인을 눌러주면 된다.

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
### **2단계**
보드매니저에서 ESP32를 다운로드 받는다.
![image](https://user-images.githubusercontent.com/103937366/224277628-9eb73c49-8385-4be2-96f4-d9c7f3589601.png)
### **3단계**
컴퓨터와 ESP32를 USB케이블로 연결하고 다음과 같이 세팅한다.
![image](https://user-images.githubusercontent.com/103937366/224277919-aa73eccd-81ad-474b-b5af-5bb74ad20f57.png)

알수없음 COM1을 누르고 

![image](https://user-images.githubusercontent.com/103937366/224278405-373264e7-7a90-44b4-8f90-ff059ec0d275.png)

위와 같은 창에서 ESP32 Dev Module을 선택해준다.

![image](https://user-images.githubusercontent.com/103937366/224278779-ceb48fac-0d06-413a-8937-70bb5f43d4f3.png)

# **내장 LED 점멸 실습**

### **코드**

오늘의 실습은 내장 LED 점멸이다.

`int LED_BUILTIN = 2; //내장 LED의 번호는 2 이다.`

`void setup() { //초기에 한번만 실행`
  
  `pinMode(LED_BUILTIN, OUTPUT);`

`}`


`void loop() { // 계속 실행`
  `digitalWrite(LED_BUILTIN, HIGH);  //LED 켬`

  `delay(1000); //1초 딜레이`

  `digitalWrite(LED_BUILTIN, LOW);   //LED 끔`

  `delay(1000);`

`}`

이런 식으로 코드를 구성해주고 ->버튼을 올려 업로드 해주면 된다. 업로드 중 connecting...이 나타나면 ESP32의 5pin포트 기준으로 오른쪽의 버튼을 2초 이상 눌러준다.

정상적으로 업로드가 되었다면 아래처럼 파란색 LED가 점멸할 것이다.

https://user-images.githubusercontent.com/103937366/224285552-1a1192bd-f325-400f-9f29-37d0b9d172c3.mp4


### **에러 발생과 해결과정(중요★★★★★)**

만약 코드를 업로드 시켰는 데

![image](https://user-images.githubusercontent.com/103937366/224279290-ce167bdf-9579-43b7-9e1a-91b0e8c7d2f4.png)

위와 같은 화면이 나타난다면 아래의 단계를 추가적으로 진행한다.

우선 장치 관리자에 들어가서 포트 부분을 확인해본다.

![image](https://user-images.githubusercontent.com/103937366/224279543-e86ac9ba-67a2-4529-b46f-e58a47013f41.png)

잘 연결되었다면 이렇게 나타날 것이고 잘 나타나지 않는다면 맨 위에 경고 아이콘과 같이 나타날 것이다.

문제의 원인은 CP1202의 드라이버가 설치되지 않았기 때문이다. 

문제를 해결하기 위해 https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads 에 들어가서 

![image](https://user-images.githubusercontent.com/103937366/224280533-056adb34-550b-4dad-b069-eece280b3e8b.png)

위처럼 다운로드에 들어가 파일을 다운로드 받고 압축풀기를 해준다.

이제 다시 장치 관리자에 가서 경고 아이콘이 있는 cp1202 USB UART Bridge를 우클릭 해주고 드라이브 업데이트를 눌러준다. 

그럼 아래와 같은 창이 뜨는 데 여기서 내 컴퓨터에서 드라이버 찾아보기를 눌러주고

![image](https://user-images.githubusercontent.com/103937366/224282158-58f9d1b3-86fa-4ffc-92b9-124b98b2994b.png)

 아까 압축을 풀어둔 드라이버의 경로를 넣어주면 된다.

![image](https://user-images.githubusercontent.com/103937366/224282346-6177c5a6-312a-4979-910b-a9623a2dcd4e.png)

설치를 완벽하게 끝냈다면 아두이노IDE에 들어가 포트를 다시 설정하고 실행해본다면 정상적으로 작동할 것이다.

# 후기
아두이노와 다르게 WIFI와 BlueTooth를 지원한다는 점이 Esp32를 굉장히 매력적으로 만들었다. 또한 새로운 보드를 이용하면서 생기는 오류들을 통해 각 보드에 맞는 드라이버 설치, 아두이노IDE사용법등을 배웠다. 오류를 마주하는 것은 답답하고 때로는 화가 날 때도 있지만 그 덕분에 더 깊게 공부할 수 있었다.









