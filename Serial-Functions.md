**1. Serial.Write()**
* 문법<br>
  * Serial.write(val);
  * Serial.write(str);
  * Serial.write(buf, len);
* 변수<br>
  * val : byte형 데이터
  * str : string형 문자열
  * buf : byte형 배열
  * len : 배열의 길이
* 설명<br>
Seril.write()함수는 Sal.write()함수는 Serial.print() 함수와 마찬가지로 데이터 값을 시리얼 통신으로 송신하는 기능을 한다. write()함수와 print() 함수가 모두 A 을 전송하는데 write()함수는 write(65)를 출력해야 값이 A가 나온다. print()함수는 A값을 ASCII 코드로 데이터를 전송하지만, write()함수는 A값을 그대로 전송한다. write()함수는 기본적으로 시리얼 모니터에 표시할 때는 사용하지 않지만 모듈 간 통신을 할때 문자 외에 직접 데이터 값을 보내야 할 경우 사용한다.
***
**2. Serial.parseInt()**
* 운법
  * Serial.parseInt();
* 반환값
  * Long타입 숫자 반환(입력 받은 값이 숫자일 경우)하며 숫자 값이 아닐 경우 0을 반환
* 설명<br>
Serial.parseInt()함수는 Serial.read()함수와 기능과 유사하며 Serial.read()함수는 보내준 데이터 값을 그대로 읽어오지만 parseInt()함수는 보낸 값을 long 형태의 숫자값으로 변환 저장한다. 
***
**3. Serial.parseFloat()**
* 문법
  * Serial.parseFloat();
* 반환값
  * Float형 숫자 반환(입력 값이 숫자일 경우)하며 숫자 값이 아닐 경우 0을 반환
* 설명<br>
parseInt()는 정수형태의 숫자만 처리했다면, parseFloat()는 소숫점까지 처리 할 수 있는 함수이다. parseInt()는 정수형태의 값으로 변환하고, parseFloat()는 소수형태 값으로 변환한다. 
***



**xx. Serial.end()**
* 사용방법
  * Serial.end();
* 설명<br>
Serial.end는 Serial통신을 사용하지 않도록 하는 함수. Serial.begin()이 Serial 통신을 사용하기 위해 사용되는 것이면, Serial.end()는 Serial에 사용되는 핀(디지털 0, 1번핀)을 일반 디지털 핀으로 사용하게 하는 함수이다.
***