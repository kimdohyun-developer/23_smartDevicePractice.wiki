# 목차
* NodeRED로 이해하는 HTTP프로토콜
* 실습
  * 플로우 구성
  * 각 노드 설정
* 결과
* 후기

# NodeRED로 이해하는 HTTP프로토콜
일단 Node-RED는 Node.js위에서 작동되므로 Node.js에서 웹에 get을 요청하는 방법을 알아봤으면 한다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/1dc60e7d-64bc-46ee-a636-3159c52c2819)

위의 예시처럼 JavaScript로 get()메소드를 사용해서 request를 보내고 response를 받는다. 이것은 Node-RED에서도 똑같이 적용된다.

아래의 이미지는 이번 실습에서 사용할 Node-RED의 플로우를 가져왔다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/6aa402b1-bb0e-4eda-b93c-2bba5b6cf836)

이 플로우를 보면 /update-sensor를 브라우져에 입력하면 GET메소드로 요청하고 값을 받는다는 것을 시각적으로 볼 수 있다.

정리하자면 Node-RED는 아래의 이미지 처럼 작동하는 것이다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/dfc89495-db0b-4dc7-a546-a9342d41069e)



# 실습
## 플로우 구성

이번 실습은 브라우저에서 값을 보내면 Node-RED에서 그 값을 읽고 그 값이 디버그창에 나타나는 것을 보며 HTTP프로토콜의 전체적인 메커니즘을 보는 것이다.

우선 cmd에 `node-red`를 입력하여 Node-RED를 실행시키고 아래와 같은 플로우를 구성해준다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/56ce0fa6-8cc0-47f4-a6ee-f9d08dd54190)

## 각 노드 설정

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/d5b53f4b-2dbb-4ba3-95c5-9c71c694e355)

HTTP IN 노드는 아래처럼 설정해준다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/4b24014f-23e7-4b0b-b4c9-a4d7af09fe4a)

***

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/effeb78b-61ea-4d17-b209-cbedc0f64679)

Function 노드는 아래의 코드를 넣어준다.

`msg.payload = msg.payload.temperature;`

`return msg;`

***

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/ada4cc19-2b6f-4069-b513-a11bd2eecd5c)

HTTP Response 노드는 HTTP에서 request가 성공했음을 알려주는 상태코드이다. 간단하게 상태에 200을 입력해준다.

***

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/ae74818d-8c69-4617-b3e3-dd61ad18e88e)

Dedug 노드는 아래와 같이 대상을 msg로 설정해주고 디버그 창을 체크해준다.

![image](https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/84b44e4b-3e7b-4679-b287-cacc781204e5)

# 결과
https://github.com/kimdohyun-developer/23_smartDevicePractice/assets/103937366/964e5a23-25f6-4a3e-aa9b-bbf68e8daab2

# 후기
방학때 공부했던 웹프로그래밍이 웹의 작동원리를 이해하는 데 도움을 주어서 쉽게 이해할 수 있었다. 또한 최근에는 임베디드 시스템을 공부하고 있는데 어떤 제품을 만드느냐에 따라 다르겠지만 웹과의 연동을 필요로 하는 제품을 만들 수 도 있기 때문에 웹에 대한 지식도 필요하다는 것을 느꼈다. 