# 목차
* AWS IoT Core:MQTT
* AWS와 Node-RED연결
   * 코드
   * Node-RED플로우 구성
*번외-Wifi와 BlueTooth외의 연결 방법

* 후기(한학기 수업을 마치며)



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

# 후기(한학기 수업을 마치며)
15주차 동안  ESP32를 사용하면서 임베디드시스템에 대한 지식을 쌓을 수 있었고 앞으로 컴퓨터 공학과에 재학하면서 임베디드 시스템을 공부해볼 계획이다. 이번 학기 수업에서는 임베디드 개발 보드에 코드를 올리는 것까지만 해보았지만 앞으로 대학교에 다니면서 ESP32나 Arduino가 아닌 STM32를 사용해서 임베디드시스템을 공부해보고 싶은 욕심이 생겼다. 또한 소프트웨어 뿐만 아니라 하드웨어적 측면(PCB, 아트웍, 전자공학 등등)으로도 공부해보고 싶다. 





