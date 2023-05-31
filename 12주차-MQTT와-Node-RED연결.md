# 목차
* 실습
  * 실습준비
  * Node-RED 노드 설정
  * 실습결과
* 번외
  * Node-RED->MQTT Broker->ESP32순으로 제어하는 방법(subscribe를 이용)
  * client.enableDebuggingMessages();을 빼고 실행한다면? 
* 후기


# 실습
## 실습준비
실습환경은 12주차와 동일함

[11주차 MQTT세팅보러가기](https://github.com/kimdohyun-developer/23_smartDevicePractice/wiki/11%EC%A3%BC%EC%B0%A8-DHT11%EA%B3%BC-MQTT-%EC%97%B0%EA%B2%B0)

## Node-RED 노드 설정
아래의 사진처럼 노드를 구성해주면 됨

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/f5a92d12-3f29-45ab-a980-b184b27ccf9a)

여기서 MQTT IN 노드를 세팅해줌

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/27262a83-4e34-4502-a832-dee25b7ab9d4)


## 실습 결과

https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/8cc16136-eb6d-4bc5-aae6-ae72fc2ca5c7

# 번외
## Node-RED->MQTT Broker->ESP32순으로 제어하는 방법(subscribe를 이용)
실습에서는 ESP32에서 Publish만 했었는데 갑자기 Subscribe는 어떻게 하는 지 궁금해져서 해보게 되었고 그 내용을 적음

### 노드 구성
DashBoard에서 Switch를 onOff하면 esp32에 연결된 LED도 꺼지고 켜지도록 하고 Slide바를 움직이면 밝기 조절도 하게 만들어보겠음.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/bfaf14e6-d76c-4d44-af75-002b01f8732f)

우선 위의 이미지처럼 노드를 구성해주고 아래사진처럼 MQTT Broker의 subscription에서 "sm/LED과 sm/LEDBright"라는 토픽을 만들고 연결해줌.

그럼 DashBoard에서 Switch와 Slide를 움직였을 때 아래처럼 MQTT Broker로 값이 보내짐.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/e39b1133-bc89-4748-aa60-d26bdace231e)

이제 ESP32에서 Subscribe를 해서 MQTT Broker의 메세지를 읽어와서 제어가 되도록 코드를 작성하면 완성됨.

### 코드

#include <EspMQTTClient.h>

int LEDOnOff = 0;

int bright = 255;

EspMQTTClient client(

  "SSID", // SSID

  "PW", // PW

  "broker.mqtt-dashboard.com", // MQTT Broker 서버 IP

  "MQTT_TestClient", // 클라이언트 이름

  1883 // MQTT 포트번호

);

void setup() {

  Serial.begin(115200);

  pinMode(13, OUTPUT);

  pinMode(12,OUTPUT);

  client.enableDebuggingMessages();

  client.enableLastWillMessage("TestClient/lastwill", "I am going offline");

}

void onConnectionEstablished() {

  // 켜짐여부를 받아올 subscribe함수

  client.subscribe("sm/LED", [](const String &payload) {

    Serial.println(payload);

    String p1 = payload;

    if (p1 == "true") {

      LEDOnOff = 255;

    } else {

      LEDOnOff = 0;

    }

  });

  // 밝기를 받아올 subscribe함수

  client.subscribe("sm/LEDBright", [](const String &payload) {

    Serial.println(payload);

    String p2 = payload;

     bright = p2.toInt();  //아두이노 IDE에서는 C++에서 쓰는 stoi()를 사용하지 못하므로 toInt()를 사용한다

  });

}

void loop() {

  client.loop();

  analogWrite(12,LEDOnOff);

  analogWrite(13,bright);

}

### 실행결과
Node-RED -> MQTT Broker -> ESP32 순으로 값을 보내고 잘 작동되는 것을 확인할 수 있음.

https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/f5b5f668-60bf-49be-b579-61455eb94faf




## client.enableDebuggingMessages();을 빼고 실행한다면? 

영상 강의에서 client.enableDebuggingMessages();을 빼면? 이라는 의문점이 생겨서 실제로 해보았음

https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/58be34e3-bf1b-4109-9709-327a959f68e5

아래의 사진과 같이

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1b4a108f-3ff8-4fa0-bd5a-8b8ef8aca2da)

MQTT로 어떤 값이 보내졌는지 알려주는 디버깅 메세지가 시리얼 모니터에 나타나지 않는 것을 확인할 수 있음




# 후기
라이브러리를 작성해 놓은 깃허브로 들어가서 코드를 보며 어떻게 사용하는 지 이해하는 과정이 시간은 오래 걸리지만 코드를 작성하는 데 굉장히 도움이 되었다. 그리고 subscibe()함수를 사용해보고 싶은 마음에 1시간 동안 라이브러리를 분석한 것도 좋은 경험이 된것 같다.

+개조식으로 작성을 해보았는데 가독성이 좋아진다는 것을 깨달음.