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



 
## 