# 목차
* DHT11-온습도센서
  * DHT11 스펙
  * DHT11의 원리
* Liquid Crystal Display with I2C module
  *  Liquid Crystal Display with I2C module 스펙
  * LCD의 원리
  *  I2C 통신이란?
* LCD 주소 찾기
  * 코드
  * 실행결과
* 실습-DHT11
  * 코드
  * 실습 결과
  * DHT11 오류 해결 과정
  * serial plotter로 그래프 그리기
* 실습-LCD
  * 코드
  * 실습 결과
  * LCD 오류 해결 과정
* 실습-Both
  * 코드
  * 실습 결과
* 후기




# DHT11-온습도센서
## DHT11 스펙

![image](https://user-images.githubusercontent.com/103937366/229114099-8baf1ac2-ca1f-448e-ae5e-b125c4d4df90.png)

> 습도 측정 범위 : 20~90% RH

> 습도 오차 범위 : ±5% RH

> 측정 온도 범위 : 0~50 °C

> 온도 오차 범위 : ±2% °C

> 동작 전압 : 3~5V

> 소비 전력 : 저전력

## DHT11의 원리

![image](https://user-images.githubusercontent.com/103937366/229115738-2e9bbf5e-cf31-4048-a825-9dc0fad416ab.png)


DHT11은 두 전극 사이의 전기 저항을 측정하여 수증기를 감지한다

습도 감지 구성 요소는 전극이 표면에 적용된 수분 보유 기판이다.

수증기가 기판에 흡수되면 이온이 기판에 의해 방출되어 전극 사이의 전도성이 증가한다

두 전극 사이의 저항 변화는 상대 습도에 비례한다

상대 습도가 높을수록 전극 사이의 저항이 감소하고 상대적 습도가 낮으면 전극 사이의 저항이 증가한다

![image](https://user-images.githubusercontent.com/103937366/229116952-db81244f-7b2a-44eb-8ab2-422751fce551.png)

온도는 표면에 설치된  NTC 온도 센서 (thermistor)를 사용하여 온도에 따른 물질의 저항치 변화 값으로 온도를 측정 한다.

위의 사진을 참고하면서 보면 이해하기 쉽다.

 
# Liquid Crystal Display with I2C module
## Liquid Crystal Display with I2C module 스펙

![image](https://user-images.githubusercontent.com/103937366/229117524-92de4411-791f-484e-b71b-20eaa25419dc.png)

> 작동전압: 5v

> 전체 크기: 80mm x 37mm X 19mm

> 디스플레이 구성: 16칸, 2줄

> 통신방식: I2C

## LCD의 원리

![image](https://user-images.githubusercontent.com/103937366/229117791-f87acbca-ba98-4ed7-abcd-3a0f24135ba9.png)

LCD는 바로 빛이 직각 상태로 만나게 해 빠져나갈 수 없게 한 뒤 그 사이에 액정을 배치함으로써 액정의 움직임에 따라 빛의 각도를 틀어줘 빠져나가는 빛의 양을 조절하는 원리를 이용한다.

## I2C 통신이란? 
![image](https://user-images.githubusercontent.com/103937366/229119602-170ea3f9-5ce9-4cbe-b67d-f68e9f0c252b.png)

Inter-Integrated Circut(I2C)는 IC(집적회로-Integrated Circut) 사이 통신 링크를 제공하는 양방향 2와이어 직렬 버스 이다.

즉, 두 가닥(SDA,SCL)으로 직렬 통신을 하는 통신 프로토콜 이다.

![image](https://user-images.githubusercontent.com/103937366/229119044-f41eddd1-1e18-4374-aa0d-90e334e06381.png)

우리는 위의 모듈을 통해 I2C통신을 사용했고 그 덕분에 아래처럼 많은 핀에 연결을 할 필요가 없어졌다.

![image](https://user-images.githubusercontent.com/103937366/229121660-f938ab63-b86b-4d84-82da-8ecf36a82d69.png)

## LCD 주소 찾기
각 LCD마다 제조사가 다르기 때문에 LCD의 주소가 다를 수 있다. 그러므로 LCD의 주소를 확인해 보아야한다.
### 코드

#include <Wire.h>
 
void setup(){

    Wire.begin();

    Serial.begin(115200);

    Serial.println("\nI2C Scanner");

}
 
void loop(){

    byte error, address;

    int nDevices;

    Serial.println("Scanning...");

    nDevices = 0;

  for(address = 1; address < 127; address++ ){

    Wire.beginTransmission(address);

    error = Wire.endTransmission();

    if(error == 0) {

      Serial.print("I2C device found at address 0x");

      if(address<16){

        Serial.print("0");

      }

      Serial.println(address,HEX);

      nDevices++;

    }

    else if(error==4) {

      Serial.print("Unknow error at address 0x");

      if(address<16){

        Serial.print("0");

      }

      Serial.println(address,HEX);

    }    

  }

  if(nDevices == 0){

    Serial.println("No I2C devices found\n");

  }

  else{

    Serial.println("done\n");

  }

  delay(5000);    
      
}

### 실행결과
![image](https://user-images.githubusercontent.com/103937366/231701830-59dd7073-a20f-4615-89d5-863850d5794a.png)

위의 사진처럼 주소가 0x27로 나오는 것을 볼 수 있다.




# 실습-DHT11
## 회로구성
![image](https://user-images.githubusercontent.com/103937366/231514539-563bba4a-de2d-4038-b95f-2f8ebb4c5309.png)
## 코드

`#include <DHT.h>`

`#define DHTPIN 13`

`#define DHTTYPE DHT11`

`DHT dht(DHTPIN, DHTTYPE);`

`unsigned long timeVal =0;`


`void setup() {`

  `Serial.begin(9600);//시리얼 프린트 시작`

   `dht.begin();`

`}`

`void loop() {`
  
  `  if(millis()-timeVal>=1000){`

   `    float  t = dht.readTemperature(); //온도값을 대입`

   `    float  h = dht.readHumidity();   //습도값을 대입`

   `    Serial.print("Temperture: ");`

   `    Serial.print(t);`

   `    Serial.print(" C ");`

   `    Serial.print("Humidity: ");`

   `    Serial.print(h);`

   `    Serial.print(" %");`

   `    Serial.println("");`

   `    timeVal=millis();`

   `  }`

`}`

## 실습 결과


https://user-images.githubusercontent.com/103937366/229092617-c38eb4b9-9e03-4c4f-b1f1-cf204da319a1.mp4


## DHT11센서 오류 해결과정

아래와 같이 DHT11을 사용해서 값을 측정할 때 temperture와 humidity가 float형일 때는 nan, int형일 때는 2147483647로 

오류가 난다면
![image](https://user-images.githubusercontent.com/103937366/229090169-16bca61f-da11-4b02-8340-f8fddab6ee55.png)

 `dht.begin();`을 setup(){}에 추가한다. 그럼 정상으로 작동된다.

## Serial Plotter로 그래프 그리기
하나의 값이라면 `Serial.println(t)`로 하나만 그릴 수 있지만 온도와 습도를 둘다 그래프로 그리기 위해서는 

`Serial.print(t);`

`Serial.print(',');`

`Serial.println(h);`

위와 같은 코드를 바꾸어 주어야 한다. 그럼 다음과 같이 SerialPlotter에서 두 개의 변수로 그래프가 그려지는 것을 볼 수 있다. 

![image](https://user-images.githubusercontent.com/103937366/229091189-522d9622-2fd1-406d-aa01-849c27440425.png)



# 실습-LCD
## 회로구성
## ![image](https://user-images.githubusercontent.com/103937366/231517410-ecd09e9d-7301-416e-b4ac-305853cf5244.png)

## 코드
`#include<Wire.h>`

`#include<LiquidCrystal_I2C.h>`

`LiquidCrystal_I2C lcd(0x27,16,2);`

`unsigned long timeVal =0;`

`int a =0;`


`void setup() {`

  `  Serial.begin(9600);//시리얼 프린트 시작`

   `  //lcd 구현부`

  `  lcd.init(); //초기화`

  `  lcd.backlight();`


`}`

`void loop() {`
  
  `  if(millis()-timeVal>=1000){`

  `    lcd.setCursor(a,0);`

  `    lcd.print(" ");`

  `    lcd.setCursor(1+a,0);`

  `    lcd.print("Hello World!");`
 
  `    a++;`

  `    if(a==16)`

  `    {`

   `       a=0;`
    
  `    }`

   `  timeVal=millis();`

  `  }`

`}`

## 실습 결과
https://user-images.githubusercontent.com/103937366/229108781-779f90be-3a10-4cd7-a4aa-2bbe26392db2.mp4

## LCD연결 오류 해결 과정
다른 센서나 LED처럼 핀번호를 지정해주어 작동을 시키는 줄 알았는데 I2C를 위한 핀이 2개 존재한다.

![image](https://user-images.githubusercontent.com/103937366/229110287-e0a546b4-31f6-4af6-8ba7-e4a54fc4366f.png)

I2C통신을 위한 핀은 GPIO22,21번에 연결해주어야 한다.


# 실습- Both
## 회로구성



![image](https://user-images.githubusercontent.com/103937366/231518765-949875a9-f5d4-4e67-bbb8-86fe22b3eea6.png)

## 코드
`#include <DHT.h>`

`#define DHTPIN 13`

`#define DHTTYPE DHT11`

`DHT dht(DHTPIN, DHTTYPE);`


`#include<Wire.h>`

`#include<LiquidCrystal_I2C.h>`

`LiquidCrystal_I2C lcd(0x27,16,2);`

`unsigned long timeVal=0; //이전 시간`




`void setup() {`

  `  Serial.begin(9600);//시리얼 프린트 시작`

   `  dht.begin();`

   `  //lcd 구현부`

  `  lcd.init(); //초기화`

  `  lcd.backlight();`

`}`

`void loop() {`

 `  if(millis()-timeVal>=1000){`

   `    float  t = dht.readTemperature(); //온도값을 대입`

   `    float  h = dht.readHumidity();   //습도값을 대입`

   `    Serial.print("Temperture: ");`

   `    Serial.println(t);`

   `    Serial.print("Humidity: ");`

   `    Serial.print(h);`

   `    Serial.println(" %");`

   `    timeVal=millis();`

   

  `     lcdPrint(t,h); //매개변수로 온도, 습도를 받음.`
  
  `  }`


  
`}`

`//메소드로 한번에 관리.`

`void lcdPrint( float t, float h){`

  `  //온도`

   `  lcd.setCursor(0,0);`

  `  lcd.print(" ");`

  `  lcd.setCursor(1,0);`

  `  lcd.print("Temp: ");`

  `  lcd.setCursor(6,0);`

  `  lcd.print(t);`

  `  //습도`

  `  lcd.setCursor(0,1);`

  `  lcd.print(" ");`

  `  lcd.setCursor(1,1);`

  `  lcd.print("Hum: ");`

  `  lcd.setCursor(5,1);`

  `  lcd.print(h);`

  `  lcd.setCursor(10,1);`

  `  lcd.print("%");`
  
`}`

## 실습 결과


https://user-images.githubusercontent.com/103937366/229112999-30f3464b-f7c9-4635-8966-1b7187c45022.mp4


# 후기
온습도 센서의 원리와 LCD에 대해 알아보면서 각 부품의 원리에 대해 이해하게 되었고 특히, LCD의 I2C통신을 이해하게 되면서 통신에서의 Master와 Slave에 대한 개념이 잡히게 되었다. 또한 2개의 부품을 동시에 연결함으로써 효율적인 회로연결에 대해 생각해 보는 시간을 가졌다.



