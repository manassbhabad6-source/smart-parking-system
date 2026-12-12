
#include <Servo.h>

// Pin Configuration
const int TRIG_PIN = 9;
const int ECHO_PIN = 10;
const int SERVO_PIN = 6;

// Parking Configuration
const int PARKING_DISTANCE = 20;
const int OPEN_ANGLE = 90;
const int CLOSE_ANGLE = 0;

// Objects
Servo parkingGate;

// Variables
long duration;
float distance;

// Function to measure distance
float getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) {
    return -1;
  }

  distance = duration * 0.0343 / 2;

  return distance;
}

// Function to open gate
void openGate() {
  parkingGate.write(OPEN_ANGLE);
  Serial.println("Vehicle detected: Gate OPEN");
}

// Function to close gate
void closeGate() {
  parkingGate.write(CLOSE_ANGLE);
  Serial.println("No vehicle detected: Gate CLOSED");
}

void setup() {
  Serial.begin(9600);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  parkingGate.attach(SERVO_PIN);

  closeGate();

  Serial.println("Smart Parking System Started");
}

void loop() {

  float measuredDistance = getDistance();

  Serial.print("Distance: ");
  Serial.print(measuredDistance);
  Serial.println(" cm");

  if (measuredDistance > 0 &&
      measuredDistance <= PARKING_DISTANCE) {

    openGate();

  } else {

    closeGate();

  }

  delay(300);
}

## 🚀 Featured Project

### Smart Parking System
- Arduino Uno-based automated parking system.
- Uses an HC-SR04 ultrasonic sensor to detect vehicles.
- SG90 servo motor controls the parking barrier.
- Technologies: Arduino, Embedded C/C++, IoT.

[View Project on GitHub](https://github.com/manassbhabad6-source/smart-parking-system)


