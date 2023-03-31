
# DHT11
## DHT11 스펙

![제목 없음](https://user-images.githubusercontent.com/103937366/229048522-95159a0f-31d6-4877-b952-35d59740c655.png)


> 습도 측정 범위 : 20-90% RH

> 습도 오차 범위 : ±5% RH

> 측정 온도 범위 : 0-50 °C

> 온도 오차 범위 : ±2% °C

> 동작 전압 : 5V

> 소비 전력 : 저전력

## DHT11의 원리

DHT11은 두 전극 사이의 전기 저항을 측정하여 수증기를 감지합니다. 

습도 감지 구성 요소는 전극이 표면에 적용된 수분 보유 기판입니다. 

수증기가 기판에 흡수되면 이온이 기판에 의해 방출되어 전극 사이의 전도성이 증가합니다

두 전극 사이의 저항 변화는 상대 습도에 비례합니다. 

상대 습도가 높을수록 전극 사이의 저항이 감소하고 상대적 습도가 낮 으면 전극 사이의 저항이 증가합니다

온도는 표면에 설치된  NTC 온도 센서 (써미스터)를 사용하여 온도에 따른 물질의 저항치 변화값으로 온도를 측정 합니다

 
# Liquid Crystal Display I2C

![image](https://user-images.githubusercontent.com/103937366/229041631-4c8dc2fa-0f50-409e-814e-1a4e54de153b.png)

## LCD의 원리 

![image](https://user-images.githubusercontent.com/103937366/229041867-44dd45d4-c062-4c0b-a390-fde8b3dd140f.png)

LCD는 바로 빛이 직각 상태로 만나게 해 빠져나갈 수 없게 한 뒤 그 사이에 액정을 배치함으로써 액정의 움직임에 따라 빛의 각도를 틀어줘 빠져나가는 빛의 양을 조절하는 원리를 이용합니다.

## I2C 통신이란? 
![image](https://user-images.githubusercontent.com/103937366/229047408-044a2ad1-e284-4c1c-b1a5-a9b92025da2d.png)



# 실습-DHT11
## 회로구성
![image](https://user-images.githubusercontent.com/103937366/229083388-850c035a-aac0-4ff0-9ce8-579fb1b6ecb4.png)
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

## 실행


https://user-images.githubusercontent.com/103937366/229092617-c38eb4b9-9e03-4c4f-b1f1-cf204da319a1.mp4


## DHT11센서 오류 해결과정

아래와 같이 DHT11을 사용해서 값을 측정할 때 temperture와 humidity가 float형일 때는 nan, int형일 때는 2147483647로 오류가 난다면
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
![스크린샷 2023-03-31 183730](https://user-images.githubusercontent.com/103937366/229085739-9b142d54-2c4b-4456-91b4-976de912b66f.png)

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

## 실행
https://user-images.githubusercontent.com/103937366/229108781-779f90be-3a10-4cd7-a4aa-2bbe26392db2.mp4

## LCD연결 오류 해결 과정
다른 센서나 LED처럼 핀번호를 지정해주어 작동을 시키는 줄 알았는데 I2C를 위한 핀이 2개 존재한다.

![image](https://user-images.githubusercontent.com/103937366/229110287-e0a546b4-31f6-4af6-8ba7-e4a54fc4366f.png)

I2C통신을 위한 핀은 GPIO22,21번에 연결해주어야 한다.


# 실습- Both
## 회로구성

![image](https://user-images.githubusercontent.com/103937366/229085653-51b55715-d99f-46da-900c-b4ca4e395743.png)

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

   

  `     lcdPrint(t,h); //매개변수로 각자 움직일 초, 온도, 습도를 받음.`
  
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

## 실행


https://user-images.githubusercontent.com/103937366/229112999-30f3464b-f7c9-4635-8966-1b7187c45022.mp4





