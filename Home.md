https://randomnerdtutorials.com/guide-for-ws2812b-addressable-rgb-led-strip-with-arduino/

https://www.tweaking4all.com/hardware/arduino/adruino-led-strip-effects/

https://www.hackster.io/Tittiamo/clock-set-date-time-0d46a4

https://www.hackster.io/Tittiamo/clock-set-date-time-0d46a4


Connect one side of the button to Gnd and the other side to an Arduino pin. Configure that pin as a digital input with pullup enabled:
pinMode(pinNumber, INPUT);
digitalWrite(pinNumber, HIGH);

//in loop cu pinul 8 conectat la buton
if (digitalRead(8) == LOW) {
        //The button is pressed!
 }