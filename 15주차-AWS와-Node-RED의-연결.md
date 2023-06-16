# 목차
* 통신에서 String 전처리를 하는 이유
* AWS IoT Core:MQTT
* AWS와 Node-RED연결
   * 코드
   * Node-RED플로우 구성
* 번외-Wifi나 BlueTooth외에 IoT에서 사용할 수 있는 통신 방법
* 후기(한학기 수업을 마치며)


# 통신에서 String 전처리를 하는 이유 

**1. 데이터 유효성 검사**: 수신한 문자열 데이터가 올바른 형식인지 검사

**2. 보안 및 취약점 방지**: 악의적인 공격이나 취약점을 이용한 공격을 방지

**3. 인코딩 및 디코딩**: 통신에서는 인코딩을 통해 데이터를 전송할 수 있고 디코딩을 하여 복원함

**4. 문자열 형식 맞추기**: 서로 다른 시스템간 데이터 교환에서는 문자열을 맞추는 것이 중요함

**5. 성능 개선**: 문자열 데이터의 크기를 줄이거나 특정 문자열의 작업을 효율적으로 수행

# AWS IoT Core:MQTT

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/d46d673c-f607-4dfd-b79d-fce7e93aefa3)

 AWS IoT Core는 MQTT 프로토콜과 MQTT over WSS 프로토콜을 사용하고 클라이언트 ID로 식별되는 디바이스 연결을 지원함.

# AWS와 Node-RED의 연결 

실습을 할 여건이 되지 않아 이번 보고서에는 AWS와 Node-RED의 연결 방법과 코드를 정리하겠음.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/21702e7d-3e94-450d-9bbc-4c7b2092573d)

위의 사진과 같은 구조로 연결이 됨.

이전의 실습에서는 외부에서 제공하는 HIVEMQ라는 MQTT서비스를 사용하여 Node-RED와 연결해보았음.

이번에는 AWS에서 제공하는 AWS IoT Core의 MQTT기능을 사용하여 Node-RED와 연결해보는 실습임. 

## 코드

`#include "secrets.h" `

`#include <WiFiClientSecure.h>`

`#include <MQTTClient.h>`

`#include <ArduinoJson.h>`

`#include "WiFi.h"`

`// The MQTT topics that this device should publish/subscribe`

`#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"`

`#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"`

`WiFiClientSecure net = WiFiClientSecure();`

`MQTTClient client = MQTTClient(256);`

`void connectAWS()`

`{`

  `WiFi.mode(WIFI_STA);`

  `WiFi.begin(WIFI_SSID, WIFI_PASSWORD);`

  `Serial.println("Connecting to Wi-Fi");`

  `while (WiFi.status() != WL_CONNECTED){`

   `delay(500);`

   `Serial.print(".");`

  `}`

  `// Configure WiFiClientSecure to use the AWS IoT device credentials`

  `net.setCACert(AWS_CERT_CA);`

  `net.setCertificate(AWS_CERT_CRT);`

  `net.setPrivateKey(AWS_CERT_PRIVATE);`

  `// Connect to the MQTT broker on the AWS endpoint we defined earlier`

  `client.begin(AWS_IOT_ENDPOINT, 8883, net);`

  `// Create a message handler`

  `client.onMessage(messageHandler);`

  `Serial.print("Connecting to AWS IOT");`

  `while (!client.connect(THINGNAME)) {`

  `Serial.print(".");`

  `delay(100);`

 `}`

 `if(!client.connected()){`

 `Serial.println("AWS IoT Timeout!");`

 `return;`

 `}`

 `// Subscribe to a topic`

 `client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);`

  `Serial.println("AWS IoT Connected!");`

`}`

`void publishMessage()`

`{`

  `StaticJsonDocument<200> doc;`

 `doc["time"] = millis();`

 `doc["sensor_a0"] = analogRead(0);`

 `char jsonBuffer[512];`

 `serializeJson(doc, jsonBuffer); // print to client`

 `client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);`

`}`

`void messageHandler(String &topic, String &payload) {`

 `Serial.println("incoming: " + topic + " - " + payload);`

`//  StaticJsonDocument<200> doc;`

`//  deserializeJson(doc, payload);`

`//  const char* message = doc["message"];`

`}`

`void setup() {`

 `Serial.begin(9600);`

 `connectAWS();`

`}`

`void loop() {`

 `publishMessage();`

`client.loop();`

`delay(1000);`

`}`

## Node-RED 플로우 구성

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/2c236c3b-515c-4d90-8416-b061ccd8b2e1)

12주차 실습과 같이 MQTT IN 노드와 payload를 연결하고 이외에 dashBoard의 UI를 구성하면 됨.

# 번외-Wifi나 BlueTooth외에 IoT에서 사용할 수 있는 통신 방법

## 시리얼 통신
* RS-422: 전이중(Full Duplex) 통신방식
* RS-485: 반이중(Half-duplex)통신방식

> 이외에도 RS-232C, RS-423 도 있음.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/6bae789f-42aa-4231-a3c6-0cf9e5307c3c)


## ZigBee
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/0fb5e42d-67cb-4970-9a85-b0c71f79f446)

ZigBee는 스마트홈에 사용되는 근거리 무선 통신 기술 프로토콜 중 하나로 단거리 양뱡향 통신 이라는 점에서 BlueTooth와 비슷하지만 IoT에 특화되어 반응속도가 훨씬 빠름.

이런 장점때문에 IoT뿐만아니라 드론에도 지그비 통신이 사용됨.
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/935b99f7-1880-493b-ad76-a5144d16053d)

## Lora

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/b2ca6b5e-90b5-4bd1-bdb7-53b4e3faa92b)

Semtech에서 개발한 저전력 통신변조 기술임.

 IoT통신을 위해 만들어진 통신 규격으로 다른 통신규격과 다르게 초장거리 연결과 저전력으로 환경이 좋다면 최대 16km(서울시에서 광명시 정도 되는 거리) 정도의 통신이 가능함.

각 전자기기마다 노드 번호를 할당해서 통신하기 때문에 유심이 필요없다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/6c3a9132-47a9-4642-9751-163c7f14ab74)
> Lora통신모듈

# 후기(한학기 수업을 마치며)
15주차 동안  ESP32를 사용하면서 임베디드시스템에 대한 지식을 쌓을 수 있었고 앞으로 컴퓨터 공학과에 재학하면서 임베디드 시스템을 공부해볼 계획이다. 이번 학기 수업에서는 임베디드 개발 보드에 코드를 올리는 것까지만 해보았지만 앞으로 대학교에 다니면서 ESP32나 Arduino가 아닌 STM32를 사용해서 임베디드시스템을 공부해보고 싶은 욕심이 생겼다. 또한 소프트웨어 뿐만 아니라 하드웨어적 측면(PCB, 아트웍, 전자공학 등등)으로도 공부해보고 싶다. 





