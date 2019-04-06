### Structure<br>
* **Further Syntax**<br>
  * ; (semicolon)
  * {} (curly braces)
  * // (single line comment)
  * /* */ (multi-line comment)
  * #define
  * #include
* **Control Structures**<br>
  * if
  * if...else
  * for
  * switch case
  * while
  * do... while
  * break
  * continue
  * return<br>
* **Arithmetic Operators**
  * <p>+ (addition)</p>
  * <p>- (subtraction)</p>
  * <p>* (multiplication)</p>
  * / (division)
  * % (modulo)
* **Comparison Operators**
  * == (equal to)
  * != (not equal to)
  * < (less than)
  * <p>> (greater than)</p>
  * <= (less than or equal to)
  * <p>>= (greater than or equal to)</p>
* **Boolean Operators**
  * && (and)
  * || (or)
  * ! (not)
* **Bitwise Operators**
  * & (bitwise and)
  * | (bitwise or)
  * ^ (bitwise xor)
  * ~ (bitwise not)
  * << (bitshift left)
  * <p>>> (bitshift right)</p>
* **Compound Operators**
  * ++ (increment)
  * -- (decrement)
  * += (compound addition)
  * -= (compound subtraction)
  * *= (compound multiplication)
  * /= (compound division)
  * &= (compound bitwise and)
  * |= (compound bitwise or)      
***
### Variables
* **Constants**
  * HIGH | LOW
  * INPUT | OUTPUT
  * true | false
  * integer constants
  * floating point constants
* **Data Types**
  * void keyword
  * boolean
  * char
  * unsigned char
  * byte
  * int
  * unsigned int
  * long
  * unsigned long
  * float
  * double
  * string
  * array
* **Variable Scope & Qualifiers**
  * static
  * volatile
  * const
  * PROGMEM
***
### Functions
* **Digital I/O**
  * pinMode(pin, mode)
  * digitalWrite(pin, value)
  * int digitalRead(pin)
* **Analog I/O**
  * analogReference(type)
  * int analogRead(pin)
  * analogWrite(pin, value) - PWM
* **Advanced I/O**
  * shiftOut(dataPin, clockPin, bitOrder, value)
  * unsigned long pulseIn(pin, value)
* **Time**
  * unsigned long millis()
  * delay(ms)
  * delayMicroseconds(us)
* **Math**
  * min(x, y)
  * max(x, y)
  * abs(x)
  * constrain(x, a, b)
  * map(value, fromLow, fromHigh, toLow, toHigh)
  * pow(base, exponent)
  * sqrt(x)
* **Trigonometry**
  * sin(rad)
  * cos(rad)
  * tan(rad)
* **Random Numbers**
  * randomSeed(seed)
  * long random(max)
  * long random(min, max)
* **External Interrupts**
  * attachInterrupt(interrupt, function, mode)
  * detachInterrupt(interrupt)
* **Interrupts**
  * interrupts()
  * noInterrupts()
* **Serial Communication**
  * Serial.begin(speed)
  * int Serial.available()
  * int Serial.read()
  * Serial.flush()
  * Serial.print(data)
  * Serial.println(data)
* **Utilities**
  * cast (cast operator)
  * sizeof() (sizeof operator)
* **Pointer Access Operators**
  * <p>* dereference operator</p>
  * & reference operator