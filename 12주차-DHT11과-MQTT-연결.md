# 목차
* TCP/UDP
* MQTT
* 실습
  * 코드
  * 실습 결과
* 번외
* 후기

# TCP/UDP
## TCP(Transmission Control Protocol)란?
컴퓨터가 다른 컴퓨터와 데이터 통신을 하기 위한 규약(프로토콜)의 일종으로 직역하면 전송 제어 프로토콜이다. 주로 이메일이나 WWW.서비스처럼 정확성이 중요한 곳에 사용됨.

## TCP의 특징
* 연결형 서비스로 연결이 성공해야 통신이 가능
* 데이터의 경계를 구분하지 않음
* 데이터의 전송 순서를 보장 
* 신뢰성 있는 데이터를 전송
* 데이터 흐름 제어 및 혼잡 제어
* 연결의 설정(3-way handshaking), 해제(4-way handshacking)

## UDP(User Datagram Protocol )란?
 컴퓨터가 다른 컴퓨터와 데이터 통신을 하기 위한 규약(프로토콜)의 일종으로 비연결 지향적 프로토콜이다. 주로 축구 중계 방송처럼 속도가 중요한 곳에 사용됨.
## UDP의 특징
* 비연결형 서비스로 연결 없이 통신이 가능하며 데이터그램 방식을 제공
* 데이터그램 방식
> 데이터그램 방식은 데이터 전송 전에 송/수진자 사이에 가상 회선이라 불리는 논리적 경로를 설정하지 않고, 패킷들이 각기 독립적으로 전송되는 방식이다.(주로 OSI7계층 중 네트워크 계층에서 사용)
* 데이터 경계를 구분(데이터그램 서비스)
* 정보를 주고 받을때 정보를 보내거나 받는다는 신호절차를 거치지 않음
* 신뢰성 없는 데이터를 전송함.
* 패킷관리가 필요
* 패킷 오버헤드가 적어 네트워크 부하가 감소되는 장점이 있음
* 상대적으로 TCP보다 전송속도가 빠름

# MQTT
## MQTT(Message Queueing Telemetry Transport)란?
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/733dc183-f5c6-43de-b0b3-1c9c0a758c9b)

* 2016년 국제 표준화 된 (ISO 표준 ISO/IEC PRF 20922) 발행-구독(Publish-Subscribe) 기반의 메시지 송수신 프로토콜
* TCP/IP 프로토콜 위에서 동작하지만 동시에 굉장히 가벼우며, 많은 통신 제약들을 해결

## MQTT의 특징
* TCP를 사용하기 때문에 **연결지향적**임.
* 브로커를 통한 통신을 사용하기 때문에 **일대일, 일대다의 통신**이 가능함.
* **QoS(Quality of Service)**
* 메세지 송수신
* 다양한 개발언어(C/C++/Java/Node.js/Python/Arduino)의 **다양한 클라이언트 지원**

# 실습
## 코드

#include <EspMQTTClient.h> 

#include <DHT.h> 

#define DHTTYPE DHT11 

DHT dht(13, DHTTYPE); 

float temp1,humid1;

char temp[10]; 

char humid[10];

EspMQTTClient client(

"WIFI-ID", // SSID

"PASSWORD", // PW

"broker.mqtt-dashboard.com", // MQTT Broker 서버 IP

"MQTT_TestClient", // 클라이언트 이름

1883// MQTT 포트번호

);

void setup()

{

Serial.begin(115200); 

dht.begin();

client.enableDebuggingMessages(); 

client.enableLastWillMessage("TestClient/lastwill", "I am going offline");

}

void onConnectionEstablished(){ 

}

void loop() {

  client.loop();
  
  temp1 = dht.readTemperature(); 

  humid1 = dht.readHumidity(); 

  sprintf(temp, "%.2f" ,dht.readTemperature());

  sprintf(humid, "%.2f" ,dht.readHumidity());

  Serial.print(F("Humidity : "));

  Serial.println(humid1);

  Serial.print(F("Temperature : "));

  Serial.println(temp1);
  
  client.publish("sm/temp", temp);

  client.publish("sm/humid", humid);

  delay(5000);

}

## 실습 결과

# 번외

# 후기
