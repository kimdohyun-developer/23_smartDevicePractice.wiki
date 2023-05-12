# 목차
* 실습
  * 코드
  * 결과
* 번외-추가로 알게된것
* 후기

# 실습
## 코드
#include <WiFi.h>

#include <HTTPClient.h>

#include <DHT.h>

#define DHTPIN 13          // DHT 센서 데이터 핀

#define DHTTYPE DHT11     // DHT11 센서 사용


const char* ssid = "SSID"; // WiFi 네트워크 이름

const char* password = "PASS"; // WiFi 네트워크 비밀번호

const char* server = "api.thingspeak.com"; // Thingspeak API 서버

const String apiKey = "APIKEY"; // Thingspeak API 키


WiFiClient client;

DHT dht(DHTPIN, DHTTYPE);


void setup() {

  Serial.begin(115200);

  dht.begin();

  WiFi.begin(ssid, password);

  Serial.print("Connecting to WiFi...");

  while (WiFi.status() != WL_CONNECTED) {

    delay(1000);

    Serial.print(".");

  }

  Serial.println("Connected to WiFi");

}

void loop() {

  float temperature = dht.readTemperature(); // 온도 측정

  float humidity = dht.readHumidity(); // 습도 측정

  if (isnan(temperature) || isnan(humidity)) { // 센서 값이 유효하지 않은 경우

    Serial.println("Failed to read from DHT sensor!");

    delay(1000);

    return;

  }

  String url = "/update?api_key=" + apiKey;

  url += "&field1=" + String(temperature, 2);

  url += "&field2=" + String(humidity, 2);

  Serial.print("Sending data to Thingspeak: ");

  Serial.println(url);

  if (client.connect(server, 80)) { // Thingspeak 서버에 연결

    client.print(String("GET ") + url + " HTTP/1.1\r\n" +

                 "Host: " + server + "\r\n" +

                 "Connection: close\r\n\r\n");

    delay(1000);

  }

  else {

    Serial.println("Failed to connect to Thingspeak!");

    delay(1000);

    return;

  }

  while (client.available()) {

    String line = client.readStringUntil('\r');

    Serial.print(line);

  }

  Serial.println();

  client.stop(); // 연결 종료

  delay(20000); // 20초 대기

}



## 결과


https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1e5365ea-529e-46bb-9e8c-6a5d7e3e0b83

# 번외-추가로 알게 된 것들
최근 임베디드 시스템을 따로 공부하면서 수업에서 배운 것과 연관 있다고 생각되는 것을 적어 놓겠다.(조금 어려운 이야기 일 수 도 있다.)
+**틀린 부분도 있을 수 있다!**
##  왜 학교 WIFI나 집에 있는 WIFI로 ESP32에 WIFI연결을 시도하면 연결되지 않을까.

**결론부터 이야기하자면 우리가 쓰는 5GHz WIFI와 다르게 ESP32 개발보드에 내장된 통신모듈이 2.4GHz로 통신을 하게 되어있어서 그렇다.**

ESP32의 데이터 시트를 보면 아래와 같이 나와있다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/dff4d50b-45e5-402a-83a2-d8b378fee980)

2.4GHz receiver(수신기)와 transmitter(송신기)를 사용하기 때문에 그런것이다. 

**결론적으로 우리가 사용하는 WIFI는 공유기에서 대역폭을 설정할 수 있는데 학교나 집에서 사용하는 5G WIFI는 5GHz 대역폭이므로 ESP32가 통신할 수 있는 대역폭과는 맞지 않다. 그래서 학교 WIFI나 집에 있는 WIFI는 연결이 안되었던 것이다.**
> 핫스팟같은 경우는 대역폭을 설정할 수 있게 되어있다. 물론 공유기도 설정을 바꾸면 대역폭을 바꿀 수 있다. 혹은 공유기중에 **듀얼 밴드** 라고 해서 2.4GHz와 5GHz를 동시에 지원하는 기능이 있는 데 이걸 이용해 대역폭을 나눠서 WIFI를 사용할 수 있다.


## 왜 센서는 제조사마다 라이브러리가 존재할까?

**결론부터 이야기하자면 제조사마다 센서의 값을 측정하고 읽어오는 부분(PWM)에서 임계값(기준)이 다르기 때문이다.**

우리가 센서에서 값을 읽어 들여올 때 사용하는 A0,A1..등의 핀은 사실 디지털 핀과는 다르게 **PWM(Pulse Width Modulation)** 방식을 사용한다.

**PWM(Pulse Width Modulation)** 이란 펄스 변조의 일종으로 신호의 크기에 따라 펄스의 폭을 변조하는 방식이다.(아래의 사진으로 더 쉽게 이해하자.)

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/60554d25-92d6-402a-90a3-4f4046ef279f)

> 센서는 저항 변화로 값을 측정하지만 **저항의 변화는 곧 전압의 변화(옴의 법칙)** 이기 때문에  PWM을 적용시켜서 값을 측정할 수 있다.

PWM을 이용해 0,1로 데이터를 전송할 수 있는 것이다. 실제 제품의 데이터 시트를 보면 다음과 같다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1e2b73a6-f318-4442-9966-cb70751838b3)

중국회사인 AOSONG에서 만든 DHT11의 데이터 시트이다. 보는 것처럼 0과 1로 된 8비트 데이터를 통신함으로써 값을 보낸다.

이제 여기서 가장 중요한 건 **전압으로 0과 1을 보내는 것** 인데 **어떤 임계값(기준)으로 0과 1을 나누느냐** 이다.

예를 들어, 5V의 전압 신호를 읽을 때, 임계값을 2.5V로 설정하면, 전압이 2.5V 이상이면  1로 해석된다. 반대로 전압이 2.5v이하면 0으로 해석된다.

> 그렇다면 왜 임계값이 존재할까? 그 이유는 제조사 별로 센서에서 내보내는 **전압의 범위가 다르기 때문** 이다.

**결론적으로 제조사별로 센서가 내보내는 전압의 범위가 다르기 때문에 임계값이 달라서 라이브러리가 다르다는 것이다.**
> 제조사 별로 센서의 전압 범위가 다름-> 임계값이 제조사마다 다르게 설정됨 -> 제조사마다 라이브러리가 존재. 

## 코드 업로드시 터미널에서 나오는 코드들은 뭘까?

우리가 아두이노IDE에서 개발보드에 코드를 업로드할 때 

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/4b5aefa7-837e-428c-9d51-15adf51033dd)

이런 화면을 볼 수 있다.

결론부터 이야기하자면 개발보드의 정보와 개발보드에 어떻게 코드가 올라가는 가를 보여주는 것이다.

분석해보자면 

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1c7baa77-27c8-405e-9d49-abca4a3c61c8)

위의 부분은 칩, 특징, 크리스탈 오실레이터(발진기: 원하는 주파수로 주기적 파형을 생성하는 전자 회로), MAC주소(물리주소)를 나타낸다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/82059e97-4168-48fa-ab86-ab3f66b7fcaf)

위의 부분은 코드를 메모리에 올리는 과정을 보여준다. 여기에서 보여지는 16진수는 메모리 주소이다.

MCU보드에서 코드가 작동하는 과정은  **메모리-> PC(program counter)->....etc** 이기 때문에 메모리에 코드를 올리는 과정을 거쳐야 한다.

우리가 코드를 업로드하면 컴파일을 통해 기계어로 바뀌고 이 기계어들이 메모리 위에 올라가게 되는 데 이 과정을 보여주는 것이다. 

**결론적으로 코드를 업로드하는 과정을 보여주는 것이다.**

# 후기
임베디드 시스템은 생각보다 많은 부분을 알아야한다. 전자공학, PCB, 아트웍, 웹, 통신방법(BT, WIFI, RS-485..etc)들을 알아야 임베디드 시스템과 실시간으로 상호작용할 수 있고 또한 개발하는 제품에 따라서도 그 제품의 분야의 지식이 필요하다.(예를 들어 스마트팜이면 농업지식이 필요하고 보안시스템이면 보안 지식이 필요하다.) 이러한 점에서 본다면 임베디드 시스템은 굉장히 매력적인 분야라고 생각한다.








 








