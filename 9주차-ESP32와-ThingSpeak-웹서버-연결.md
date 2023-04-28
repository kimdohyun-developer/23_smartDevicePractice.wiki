# ThingSpeak
## ThingSpeak란?
* IoT 클라우드 서비스
* IoT 애플리케이션 개발 플랫폼으로, 빠르고 쉽게 IoT 기기에서 수집한 데이터를 수집, 저장, 분석, 시각화할 수 있는 기능을 제공
* MathWorks에서 MATLAB을 기반으로 구축

## HTTP protocol 
![image](https://user-images.githubusercontent.com/103937366/235118057-fa602530-c66f-4638-bacd-95c306acc0ab.png)

* 하이퍼텍스트(HTML) 문서를 교환하기 위해 만들어진 **protocol(통신 규약)**
* **request(요청)/response(응답)** 구조로 되어있음
* 클라이언트가 **HTTP request**를 서버에 보내면 서버는 **HTTP response**를 보내는 구조
* 클라이언트와 서버의 모든 통신이 요청과 응답으로 이루어 짐.



## esp32와 ThingSpeak가 통신을 하는 원리
### HTTP request
HTTP request에는 **GET**방식과 **POST**방식이 있다. 이중 ESP32가 서버로 값을 보낼 때 사용하는 방식은 **POST**이다

![image](https://user-images.githubusercontent.com/103937366/235121069-1e9b1b1b-dd6c-4175-8aaf-a526c6ed3846.png)

**Post방식**
* POST는 웹 브라우저가 웹 서버에 일정 크기 이상의 데이터를 보내야 할 때 사용

* 서버로 보내기 전에 인코딩하고, 전송 후 서버에서는 다시 디코딩 작업을 함.

* 주소탕에 전송하는 데이터의 정보가 노출되지않아 GET방식에 비해 보안성이 높음.

* 속도가 GET방식 보다 느림.

* String 데이터 전송 가능.

* 데이터를 Body에 담음.

### 코드를 보면서 이해해 보기
                         
    String postStr = apiKey;
    postStr +="&field1=";
    postStr += String(h);
    postStr += "&field2=";
    postStr += String(t);
    postStr += "\r\n\r\n";

    client.print("POST /update HTTP/1.1\n");
    client.print("Host: api.thingspeak.com\n");
    client.print("Connection: close\n");
    client.print("X-THINGSPEAKAPIKEY: "+apiKey+"\n");
    client.print("Content-Type: application/x-www-form-urlencoded\n");
    client.print("Content-Length: ");
    client.print(postStr.length());
    client.print("\n\n");
    client.print(postStr);

이런 식으로 postStr이라는 String타입의 변수에 값을 더하는 식으로 전송한다.

이 코드가 한번 실행되면 돌았을 때에는 아래와 같은 형식으로 요청을 보내게 되는 것이다.

![image](https://user-images.githubusercontent.com/103937366/235124274-36fd9ab1-7d41-4f06-a980-530cda9cd324.png)


 
# ESP32와 ThingSpeak 연결 실습
## ThingSpeak세팅
계정을 생성한 후 Channel을 만들어 볼 것이다. 
![image](https://user-images.githubusercontent.com/103937366/235125255-c5570e75-712d-40ef-92e5-e4b1e614070a.png)

Channels버튼을 누르고 다음 창으로 넘어간다.

![image](https://user-images.githubusercontent.com/103937366/235125483-be87c68e-d8f9-4bda-939e-46406dc51935.png)

New Channel을 눌러 새로운 채널을 생성한다.

![image](https://user-images.githubusercontent.com/103937366/235125704-87604ced-4c1d-41ce-be8c-7a9f3469fdcc.png)

이름, 설명, 사용할 필드 등을 설정하고 다음으로 넘어간다.

![image](https://user-images.githubusercontent.com/103937366/235125889-b8c83e0a-d251-42fe-ac70-dba64a964d4d.png)

이러한 화면이 나오면 Channel을 만드는 데 성공한 것이다. 
여기서 Channel ID와 API키를 복사해두자.
![image](https://user-images.githubusercontent.com/103937366/235126483-12a7f92c-0e23-4a27-afc4-54dba120e40b.png)

## 라이브러리 추가
라이브러리를 이용하여 코드를 사용한다면 아래와 같은 라이브러리를 설치해준다.
![image](https://user-images.githubusercontent.com/103937366/235128590-3fb8014c-4039-442d-a61c-c7bb503b3d47.png)


## 코드

#include <WiFi.h>

#include "secrets.h"

#include "ThingSpeak.h" 

char ssid[] = SECRET_SSID;   // WIFI 이름 설정

char pass[] = SECRET_PASS;   // WIFI 비밀번호 설정

int keyIndex = 0;            // your network key Index number (needed only for WEP)

WiFiClient  client;

unsigned long myChannelNumber = SECRET_CH_ID; //Channel ID 설정

const char * myWriteAPIKey = SECRET_WRITE_APIKEY; //APIkey 설정

int number = 0;

void setup() {

  Serial.begin(115200);  

  while (!Serial) {

    ; // wait for serial port to connect. Needed for Leonardo native USB port only

  }
  
  WiFi.mode(WIFI_STA);   

  ThingSpeak.begin(client);  

}

void loop() {

  // Connect or reconnect to WiFi

  if(WiFi.status() != WL_CONNECTED){

    Serial.print("Attempting to connect to SSID: ");

    Serial.println(SECRET_SSID);

    while(WiFi.status() != WL_CONNECTED){

      WiFi.begin(ssid, pass); 

      Serial.print(".");

      delay(5000);     

    } 

    Serial.println("\nConnected.");

  }

  int x = ThingSpeak.writeField(myChannelNumber, 1, number, myWriteAPIKey);

  if(x == 200){

    Serial.println("Channel update successful.");

  }
  else{

    Serial.println("Problem updating channel. HTTP error code " + String(x));

  }
  
  // 1씩 카운트.

  number++;

  if(number > 99){

    number = 0;

  }
  
  delay(20000); //통신속도가 너무 빠르면 서버가 값을 읽는데 문제가 생김.

}

## 결과

https://user-images.githubusercontent.com/103937366/235128163-223b6691-aabd-4096-ad1d-de711dd97edb.mp4

서버와 20초마다 통신하며 그래프를 그린다.

###번외- delay()을 쓰는 것이 옳을 까?



