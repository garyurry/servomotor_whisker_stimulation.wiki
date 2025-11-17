Here is the arduino code, currently the code allows for two servo motors to be attached, and has the following programs:
1. 10 Hz, 1 second duration
2. 8 Hz, 10s
3. 8 Hz, 60s
4. 8 Hz 10 Min
5. Emergency Stop (will stop any program) 


Make sure to correlate the right button colors and LED colors (see circuit diagram) - the code is set up so that each correlating LED will light up as the corresponding program is running - for example, the blue button (8 Hz, 60 s) once pressed, will activate that program on the servo motor, and the blue LED will light for 60 s). 


#include <Servo.h>

Servo myServo;   // First servo
Servo myServo2;  // Second servo (mirrors the first)

// Button Pins
const int yellowbuttonPin = 21;
const int bluebuttonPin   = 17;
const int greenbuttonPin  = 2;
const int whitebuttonPin  = 19;
const int redbuttonPin    = 4;

// LED Pins
const int yellowLED = 20;
const int blueLED   = 16;
const int greenLED  = 18;
const int whiteLED  = 15;
const int redLED    = 14;

const int firstservoPin  = 3;
const int secondservoPin = 10;
const int scanbox        = 5;

// Global stop flag
bool stopFlag = false;

void setup() {
  Serial.begin(9600);
  
  pinMode(yellowbuttonPin, INPUT_PULLUP);
  pinMode(bluebuttonPin,   INPUT_PULLUP); 
  pinMode(greenbuttonPin,  INPUT_PULLUP);
  pinMode(whitebuttonPin,  INPUT_PULLUP); 
  pinMode(redbuttonPin,    INPUT_PULLUP);  
  
  pinMode(yellowLED, OUTPUT); 
  pinMode(blueLED,   OUTPUT); 
  pinMode(greenLED,  OUTPUT);
  pinMode(whiteLED,  OUTPUT);
  pinMode(redLED,    OUTPUT);   
  pinMode(scanbox,   OUTPUT);

  myServo.attach(firstservoPin);
  myServo2.attach(secondservoPin);
  myServo.write(90);
  myServo2.write(90);
  digitalWrite(scanbox, LOW);
}

void loop() {
  if (digitalRead(redbuttonPin) == HIGH) {
    Serial.println("RedButtonPush - Emergency Stop");
    digitalWrite(scanbox, HIGH);
    delay(500);
    digitalWrite(scanbox, LOW);
    digitalWrite(redLED, HIGH);
    stopFlag = true;
    myServo.write(90);
    myServo2.write(90);
    return;
  }

  if (stopFlag && (
      digitalRead(yellowbuttonPin) == HIGH ||
      digitalRead(bluebuttonPin)   == HIGH ||
      digitalRead(greenbuttonPin)  == HIGH ||
      digitalRead(whitebuttonPin)  == HIGH)) {
    stopFlag = false;
    digitalWrite(redLED, LOW);
  }

  if (stopFlag) {
    return;
  }

  if (digitalRead(yellowbuttonPin) == HIGH) {
    runServo(1000, 50, 50, yellowLED, "YellowButtonPush");
  } 
  else if (digitalRead(greenbuttonPin) == HIGH) {
    runServo(10000, 62, 63, greenLED, "GreenButtonPush");
  } 
  else if (digitalRead(bluebuttonPin) == HIGH) {
    runServo(60000, 62, 63, blueLED, "BlueButtonPush");
  } 
  else if (digitalRead(whitebuttonPin) == HIGH) {
    runServo(600000, 62, 63, whiteLED, "WhiteButtonPush");
  } 
  else {
    myServo.write(90);
    myServo2.write(90);
    digitalWrite(yellowLED, LOW);
    digitalWrite(blueLED,   LOW);
    digitalWrite(greenLED,  LOW);
    digitalWrite(whiteLED,  LOW);
  }
}

void runServo(unsigned long duration, int delay1, int delay2, int ledPin, const char* label) {
  Serial.println(label);
  digitalWrite(scanbox, HIGH);
  delay(500);
  digitalWrite(scanbox, LOW);

  myServo.write(90);
  myServo2.write(90);
  unsigned long startTime = millis();

  while (millis() - startTime < duration) {
    if (digitalRead(redbuttonPin) == HIGH) {
      Serial.println("Red button pressed during run — stopping");
      digitalWrite(redLED, HIGH);
      stopFlag = true;
      break;
    }

    myServo.write(90);
    myServo2.write(90);
    delay(delay1);

    myServo.write(94);
    myServo2.write(94);
    delay(delay2);

    digitalWrite(ledPin, HIGH);
  }

  myServo.write(90);
  myServo2.write(90);
  digitalWrite(ledPin, LOW);
}