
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



# 코드

`#include <DHT.h>`

`#define DHTPIN 13`

`#define DHTTYPE DHT11`

`DHT dht(DHTPIN, DHTTYPE);`



`#include<Wire.h>`

`#include<LiquidCrystal_I2C.h>`

`LiquidCrystal_I2C lcd(0x27,16,2);`




`int a=0;`

`int b=0;`

`unsigned long timeVal=0; //이전 시간`

`void setup() {`

  `Serial.begin(9600);//시리얼 프린트 시작`

   `dht.begin();`


   `//lcd 구현부`

  `lcd.init(); //초기화`

  `lcd.backlight();`

`}`

`void loop() {`

 `float  t = dht.readTemperature(); //온도값을 대입`

 `float  h = dht.readHumidity();   //습도값을 대입`

  `Serial.print("Temperture: ");`

  `Serial.println(t);`

  `Serial.print(" C ");`

  `Serial.print("Humidity: ");`

  `Serial.print(h);`

  `Serial.println(" %");`


`//delay없이 초세기-> a를 기준으로 b도 움직일 수 있음.`

 `if(millis()-timeVal>=1000){`

   a++; 

   `timeVal=millis();`

   `if(a%2==0){`

    b++;

   `}`

  `}`


  `if(a==16){`

    a=0;

  `}`

  `if(b==16){`

    b=0;

  `}`

  `lcdPrint(a,b,t,h); //매개변수로 각자 움직일 초, 온도, 습도를 받음.`

`}`

`//메소드로 한번에 관리.`

`void lcdPrint(int a, int b, float t, float h){`


  `//온도`

  `lcd.setCursor(a,0);`

  `lcd.print(" ");`

  `lcd.setCursor(1+a,0);`

  `lcd.print("Temp: ");`

  `lcd.setCursor(6+a,0);`

  `lcd.print(t);`

  `//습도`

  `lcd.setCursor(b,1);`

  `lcd.print(" ");`

  `lcd.setCursor(1+b,1);`

  `lcd.print("Hum: ");`

  `lcd.setCursor(5+b,1);`

  `lcd.print(h);`

  `lcd.setCursor(10+b,1);`

  `lcd.print("%");`
  
`}`

# 오류 해결 과정

## DHT11센서 오류

DHT11을 사용해서 값을 측정할 때 아래처럼 오류가 난다.
![int오류](https://user-images.githubusercontent.com/103937366/229038824-0a4921ce-d67c-4c3f-92f9-4a1afabd1851.png)
![float오류](https://user-images.githubusercontent.com/103937366/229038842-08d2800b-8117-424d-9f86-dd077fcc65d1.png)

이것을 해결하는 방법은 `dht.begin();`을 setup(){}에 추가한다.

![실행화면](https://user-images.githubusercontent.com/103937366/229039149-76b29be6-ec5d-4fdf-b73b-5dd8bee51420.png)

그럼 위의 화면처럼 정상작동한다.

## LCD 핀 문제 해결

![i2c핀](https://user-images.githubusercontent.com/103937366/229047210-f4d5e4b0-f5e9-4004-b326-849d0575baa8.png)

다른 센서나 LED처럼 핀번호를 지정해주어 작동을 시키는 줄 알았는데 I2C를 위한 핀이 2개 존재한다. 이걸 조심해야한다.
