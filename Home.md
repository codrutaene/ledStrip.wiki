https://randomnerdtutorials.com/guide-for-ws2812b-addressable-rgb-led-strip-with-arduino/

https://www.tweaking4all.com/hardware/arduino/adruino-led-strip-effects/

https://www.hackster.io/Tittiamo/clock-set-date-time-0d46a4

https://www.hackster.io/Tittiamo/clock-set-date-time-0d46a4


Connect one side of the button to Gnd and the other side to an Arduino pin. Configure that pin as a digital input with pullup enabled:
void setup() {
    pinMode(8, INPUT_PULLUP);
}

//in loop cu pinul 8 conectat la buton
void loop() {
    if (digitalRead(8) == LOW) {
        //The button is pressed!
 }

    delay(100);
}

https://richardallen.me/2015/03/02/arduino-uno-push-buttons.html


power up neopixels
https://www.eerkmans.nl/powering-lots-of-leds-from-arduino/


https://www.hackster.io/Tittiamo/clock-set-date-time-0d46a4
https://www.hackster.io/Tittiamo/italian-word-clock-0d2670
https://create.arduino.cc/editor/Tittiamo/5e477421-6bc2-4240-982d-1a2d8b848527/preview
https://www.instructables.com/id/Javelins-Word-Clock/