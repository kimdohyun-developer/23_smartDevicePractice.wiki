# 목차
* Node-RED 
  * Node-RED란?
  * Node-RED의 장점
  * Node-RED설치
* Node-RED로 HelloWorld! 출력하기
* Node-RED의 대시보드 사용
* 후기

# Node-RED
## Node-RED란?
* 흐름 기반 프로그래밍 도구
* 웹브라우저 기반 플로우 편집기
* IBM에서 개발하여 2013년에 오픈소스화
## Node-RED의 장점
* 가볍다 -> 라즈베리파이같은 원보드 컴퓨터에서도 작동한다.
* 이해하기 쉬운 흐름기반 프로그래밍 도구
* 이벤트 기반 및 non-block 모델을 지원한다
* javaScript로 프로그램 가능
* NodeRed 대시보드(UI)를 제공한다
* 자신만의 UI를 제작할 수 있다(커스터 마이징 가능)
* 잘 정리된 개발 가이드 제공
* 필요한 노드를 직접 제작가능
* 이벤트 드리븐 작동방식 -> 동시 다발적인 이벤트가 발생해도 처리하는 데 어렵지 않음.
* 로우 코드(Low Code)
## Node-RED설치
**1. NodeJs 설치**

[NodeJs 설치하러 가기](https://nodejs.org/ko)

![image](https://user-images.githubusercontent.com/103937366/233536619-acf5b929-9512-4930-b52c-4c6311f21410.png)

**2. 관리자 모드로 cmd 시작**

![image](https://user-images.githubusercontent.com/103937366/233536879-69d11754-6fdf-495a-aed4-e8212d677385.png)

**3. Node-RED 설치**

명령어: `npm install -g --unsafe-perm node-red`

**4. windows용 파이썬, 비주얼스튜디오관련 의존성 처리**

명령어: `npm install --global --production windows-build-tools`

**5. 웹에디터의 관리자 비밀번호 설정**

명령어: `npm install -g node-red-admin`

**6. 실행 확인후 종료**

 명령어: `node-red`

![image](https://user-images.githubusercontent.com/103937366/233537309-186f695b-f061-436d-86d6-a7550376cd21.png)

이런 식으로 나오면 성공

**7. 비밀번호등록-해시값복사**

명령어:` node-red-admin hash-pw`

![image](https://user-images.githubusercontent.com/103937366/233537463-064f73b7-7aef-40f3-83bf-6a22ed65060e.png)

이런 식으로 나오는 데 여기에서 비밀번호를 입력하고 enter를 누르면 밑에 해시값이 나온다.
이 해시값을 복사해 놓는다.

**8. user폴더에 있는 Node-RED설치폴더의 setting.js 수정**

![image](https://user-images.githubusercontent.com/103937366/233537921-c2c6aaff-15e6-4dc7-894d-472695685c71.png)

js파일을 열어서 아래와 같은 코드를 찾는다.


adminAuth: {

       type: "credentials",

       users: [{

           username: "admin",

           password: "************************************",

           permissions: "*"

       }]

    },

이 코드가 주석처리가 되어있을 것이다. 주석처리를 해제하고 password에 아까 복사해둔 해시값을 넣고 저장한다.

**9. Node-RED 재실행**

명령어: `node-red`

![image](https://user-images.githubusercontent.com/103937366/233538526-de956ba9-5fb7-4c4b-8a5a-3bc9ef376396.png)

이런 식으로 나올 것이다. 여기서 흰색으로 가려놓은 부분에 자신의 Node-RED서버주소가 나온다.

그 서버로 들어가면 

![image](https://user-images.githubusercontent.com/103937366/233538800-d6325440-c32a-4aac-b1cc-793e3ea42552.png)

이렇게 창이 뜨는 데 사용자명에 admin, password에 자신이 설정한 비밀번호를 입력하면  

![image](https://user-images.githubusercontent.com/103937366/233538985-a66060c5-467d-42a1-b8b1-ea9e570ccd24.png)

이렇게 웹에디터에 접속할 수 있다.

# Node-RED로 HelloWorld! 출력하기

![image](https://user-images.githubusercontent.com/103937366/233539815-06229d67-bd0e-40f9-a5ba-9aa1ff6283c0.png)


왼쪽의 common창에서 inject와 debug 블럭을 가져와서 연결해준다.

그 다음 inject블럭을 눌러서 노드를 수정해준다.

![image](https://user-images.githubusercontent.com/103937366/233539546-c7756e2a-8e17-425b-947b-3d1d2ff68349.png)

string 타입으로 바꿔주고 HelloWorld!를 입력한다.

![image](https://user-images.githubusercontent.com/103937366/233539608-9f46bc4a-8aa5-4edd-bc7a-865ff0603786.png)

그리고 오른쪽 위의 배포하기 버튼을 클릭하고 inject블럭을 클릭하면 HelloWorld!메세지가 나온다. 아래의 사진 참고

![image](https://user-images.githubusercontent.com/103937366/233539716-7058554f-584a-46c9-9656-592541f27033.png)

# Node-RED의 대시보드 사용
일단 대시보드 사용을 위한 노드를 다운로드 받아야한다.

메뉴를 누르고 팔렛트 관리를 누른다. 아래 사진 참고

![image](https://user-images.githubusercontent.com/103937366/233541840-f8dfc430-4d2a-4a21-b4fd-ea9cad49ae1e.png)

그럼 여기서 dashboard를 검색하고 그 중 하나를 다운로드 받는다.

![image](https://user-images.githubusercontent.com/103937366/233541780-e3d2d6b4-7289-4fdc-ae41-c10d493df15d.png)

그럼 이제 대시보드 UI를 사용할 수 있다.

![image](https://user-images.githubusercontent.com/103937366/233542196-2fd4cfe9-0d21-457b-bfc0-367b7046e30f.png)


# 후기
Node-RED를 통해 쉽게 디바이스를 조작할 수 있다는 것을 배웠다. 이후에 센서로 측정한 값을 읽어와서 Node-RED를 사용해 대시보드를 만들어도 괜찮겠다는 생각이 들었다.
또한 나중에 프로젝트에서 프로토타입을 만들어야 할 때 Node-RED를 이용하여 개발을 한다면 더 나은 서비스를 제공하도록 만들 수 있을 것 같다. 


 












