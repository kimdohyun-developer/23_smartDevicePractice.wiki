# 목차
* TCP/UDP
* MQTT
* 실습
  * HIVEMQ설정
  * 코드
  * 실습 결과
     * 스마트폰에서 MQTT확인
* 후기

# TCP/UDP
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/d14371f9-09ad-46d2-a384-a53cd09517c1)

**TCP와 UDP는 모두 OSI 7계층에서 4계층인 Transport(전송)계층에서 사용되는 프로토콜이다.**

## TCP(Transmission Control Protocol)란?
컴퓨터가 다른 컴퓨터와 데이터 통신을 하기 위한 규약(프로토콜)의 일종으로 직역하면 전송 제어 프로토콜이다. 주로 이메일이나 WWW.서비스처럼 **신뢰성과 순차**가 중요한 곳에 사용됨.

## TCP의 특징
* 연결형 서비스로 연결이 성공해야 통신이 가능
* 데이터의 경계를 구분하지 않음
* 데이터의 전송 순서를 보장 
* 신뢰성 있는 데이터를 전송
* 데이터 흐름 제어 및 혼잡 제어
* 연결의 설정(3-way handshaking), 해제(4-way handshacking)

## UDP(User Datagram Protocol )란?
 컴퓨터가 다른 컴퓨터와 데이터 통신을 하기 위한 규약(프로토콜)의 일종으로 비연결 지향적 프로토콜이다. 주로 축구 중계 방송처럼 **속도**가 중요한 곳에 사용됨.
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
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/485c81c3-1419-463d-a4a5-7622da0bab18)
* 2016년 국제 표준화 된 (ISO 표준 ISO/IEC PRF 20922) **발행-구독(Publish-Subscribe) 기반의 메시지 송수신 프로토콜**
* TCP/IP 프로토콜 위에서 동작하지만 동시에 굉장히 가벼우며, 많은 통신 제약들을 해결

## MQTT의 전체적인 형태

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/54e66b96-ceac-4b3d-ac22-9b8aff033273)

**모든 디바이스는 publish와 subscribe를 통해 데이터를 주고 받으며 모든 데이터는 브로커(broker)를 거침.**




## MQTT의 특징
* TCP를 사용하기 때문에 **연결지향적**임.
* 브로커를 통한 통신을 사용하기 때문에 **일대일, 일대다의 통신**이 가능함.
* **QoS(Quality of Service)**
* 메세지 송수신
* 다양한 개발언어(C/C++/Java/Node.js/Python/Arduino)의 **다양한 클라이언트 지원**

# 실습

## 라이브러리 설치
![스크린샷 2023-05-19 174807](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/c56f9c22-36b3-45a2-a24f-0ed3229a2640)

[라이브러리 공식문서 보러가기](https://github.com/plapointe6/EspMQTTClient)


## HIVEMQ설정

[HIVEMQ 클라이언트 바로가기](https://www.hivemq.com/demos/websocket-client/)

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/cca45ab5-68ae-476d-87ae-b73587ec6e18)

1. Connect 누르기(만약 username과 password를 설정하고 싶으면 해도 됨. 보안상 그게 더 좋다.)

2. topic이름 설정 → Qos를 2로 설정 → retain설정

3. publish

4. subscription에서 add new topic subsciption 클릭 → 위의 코드에서 설정한 sm/temp,sm/humid로 생성
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/adea142f-4572-45a9-9316-337a9d85fd99)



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

https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/de5d1a07-278f-4de8-a367-d832214a77e9

메세지가 잘 송신되는 것을 볼 수 있음.

### 스마트폰에서 MQTT 메세지 확인
![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1565b3fe-917f-4856-bd7c-00feb6cfcbca)

위의 앱을 설치한다. 

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/9fd9841f-b476-416f-974c-62961059dbe3)


그리고 subscribe에 가서 topic을 추가해주면 아래와 같이 메세지를 스마트폰에서도 볼 수 있다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/50ad1f7f-fb45-4355-98e0-30466253d767)

결과가 잘 나오는 것을 볼 수 있다.

# 후기
메세지 송수신으로도 제어를 할 수 있기 때문에 개발언어에 제약을 받지 않는 것이 장점이라고 생각한다. 또한 Node-RED와도 굉장히 잘 맞을 거라고 생각한다.
임베디드는 만드는 것도 중요하지만 사용자에게 친숙한 인터페이스를 만드는 것도 굉장히 중요하다고 생각하는 계기가 되었다. 
