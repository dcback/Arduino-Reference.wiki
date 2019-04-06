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
* 문법
  * Serial.parseInt();
* 반환값
  * Long타입 숫자 반환(입력 받은 값이 숫자일 경우)하며 숫자 값이 아닐 경우 0을 반환
* 설명<br>
Serial.parseInt()함수는 Serial.read()함수와 기능과 유사하며 Serial.read()함수는 보내준 데이터 값을 그대로 읽어오지만 parseInt()함수는 보낸 값을 long 형태의 숫자값으로 변환 저장한다. Arduino에서만 작동하며 STM32/ESP8266은 Error는 없으나 작동하지 않는다.
***
**3. Serial.parseFloat()**
* 문법
  * Serial.parseFloat();
* 반환값
  * Float형 숫자 반환(입력 값이 숫자일 경우)하며 숫자 값이 아닐 경우 0을 반환
* 설명<br>
parseInt()는 정수형태의 숫자만 처리했다면, parseFloat()는 소숫점까지 처리 할 수 있는 함수이다. parseInt()는 정수형태의 값으로 변환하고, parseFloat()는 소수형태 값으로 변환한다. 
***
**4. Serial.readBytes()**
* 문법
  * Serial.readBytes(buffer, length);
* 변수
  * buffer : 입력받은 데이터를 저장할 buffer
  * length : 입력받을 문자의 길이
* 반환
  * 읽어온 데이터의 길이 byte값
* 설명<br>
Serial.readBytes() 함수는 지정한 숫자나 문자를 buffer에 저장해주는 함수이다. 지정한 숫자만큼 데이터가 입력되지 않으면 입력받은 갯수만큼만 저장하고, 지정한 숫자 이상으로 데이터가 들어 올 경우 지정된 숫자만큼 buffer에 저장하고, 그 이후에 들어온 값을 따로 buffer에 저장한다. 함수의 반환값은 버퍼에 저장한 문자의 갯수를 byte형태로 반환한다.
***
**5. Serial.readBytesUntil()**
* 문법
  * Serial.readBytesUntil(char, buffer, length);
* 변수
  * char : 종료 문자열
  * buffer : 입력받은 데이터를 저장할 buffer
  * length : 입력받을 문자의 길이
* 반환
  * 읽어온 데이터의 길이 byte값
* 설명<br>
Serial.readBytesUntil() Serial.readBytes() 함수와 같이 지정한 숫자나 문자를 buffer에 저장해주는 함수이다. 다른 점은 맨 처음 변수에 지장한 특정 문자(Cchar)가 들어올때까지 데이터를 읽어 온다.(혹은 지정한 숫자만큼 데이터가 입력이 되거나)
기본은 readBytes()함수와 같으며 지정한 숫자보다 적게 들어 올 경우 입력받은 갯수 만큼만 저장되고, 초과 될 경우 나눠서 저장된다. 반환값은 버퍼에 저장한 문자의 갯수를 byte형태로 반환한다.
***
**6. Serial.end()**
* 사용방법
  * Serial.end();
* 설명<br>
Serial.end는 Serial통신을 사용하지 않도록 하는 함수. Serial.begin()이 Serial 통신을 사용하기 위해 사용되는 것이면, Serial.end()는 Serial에 사용되는 핀(디지털 0, 1번핀)을 일반 디지털 핀으로 사용하게 하는 함수이다.
***