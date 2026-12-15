# Starter sketches (Arduino Uno)

Each sketch is minimal; adapt pins to the learner's wiring.

## 1. Blink
```cpp
const int LED_PIN = 13;           // built-in LED

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  digitalWrite(LED_PIN, LOW);
  delay(500);
}
```

## 2. Button with INPUT_PULLUP (button between pin 2 and GND)
```cpp
const int BTN_PIN = 2;
const int LED_PIN = 13;

void setup() {
  pinMode(BTN_PIN, INPUT_PULLUP); // pressed = LOW
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, digitalRead(BTN_PIN) == LOW);
}
```

## 3. Ultrasonic distance (HC-SR04)
```cpp
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;

void setup() {
  Serial.begin(9600);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
}

long readDistanceCm() {
  digitalWrite(TRIG_PIN, LOW);  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long us = pulseIn(ECHO_PIN, HIGH, 30000UL); // timeout 30 ms
  if (us == 0) return -1;                      // no echo
  return us * 0.034 / 2;                       // speed of sound ~343 m/s
}

void loop() {
  Serial.println(readDistanceCm());
  delay(100);
}
```

## 4. Servo sweep (servo signal on pin 6, powered externally, common GND)
```cpp
#include <Servo.h>
Servo s;

void setup() { s.attach(6); }

void loop() {
  for (int a = 0; a <= 180; a += 2) { s.write(a); delay(15); }
  for (int a = 180; a >= 0; a -= 2) { s.write(a); delay(15); }
}
```

## 5. Motor driver (L298N-style: ENA=5 PWM, IN1=7, IN2=8)
```cpp
const int ENA = 5, IN1 = 7, IN2 = 8;

void setup() {
  pinMode(ENA, OUTPUT); pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
}

void motor(int speed) {           // -255..255
  digitalWrite(IN1, speed > 0);
  digitalWrite(IN2, speed < 0);
  analogWrite(ENA, abs(speed));
}

void loop() {
  motor(200);  delay(2000);
  motor(0);    delay(500);
  motor(-200); delay(2000);
  motor(0);    delay(500);
}
```

## 6. Obstacle-avoiding car (logic skeleton)
```cpp
// Reuse readDistanceCm() and motor helpers (one per wheel).
void loop() {
  long d = readDistanceCm();
  if (d > 0 && d < 20) {
    stopMotors(); delay(200);
    backward();   delay(400);
    turnRight();  delay(500);   // tune by experiment
  } else {
    forward();
  }
}
```

## 7. Non-blocking timing with millis()
```cpp
unsigned long last = 0;
bool on = false;

void loop() {
  if (millis() - last >= 500) {
    last = millis();
    on = !on;
    digitalWrite(13, on);
  }
  // other tasks keep running here
}
```
