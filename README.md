# car
/*
  Smart Campus Delivery Vehicle
  Motor + Ultrasonic Test Code

  Arduino UNO / Elegoo UNO R3
  L298N motor driver
  HC-SR04 ultrasonic sensor

  Connections:
  D5  -> ENA
  D8  -> IN1
  D9  -> IN2
  D10 -> IN3
  D11 -> IN4
  D6  -> ENB

  D12 -> TRIG
  D13 -> ECHO

  Arduino 5V  -> Ultrasonic VCC
  Arduino GND -> Ultrasonic GND
  Arduino GND -> L298N GND

  Battery + -> L298N 12V/VCC
  Battery - -> L298N GND
*/

const int ENA = 5;
const int IN1 = 8;
const int IN2 = 9;

const int ENB = 6;
const int IN3 = 10;
const int IN4 = 11;

const int trigPin = 12;
const int echoPin = 13;

int motorSpeed = 180;
int stopDistance = 20;  // cm

void setup() {
  Serial.begin(9600);

  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  pinMode(ENB, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  stopMotors();

  Serial.println("Vehicle test started");
}

void loop() {
  float distance = getDistance();

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  if (distance > 0 && distance < stopDistance) {
    stopMotors();
    delay(500);

    moveBackward();
    delay(700);

    stopMotors();
    delay(300);

    turnRight();
    delay(700);

    stopMotors();
    delay(300);
  } else {
    moveForward();
  }

  delay(100);
}

float getDistance() {
  long duration;
  float distance;

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);

  if (duration == 0) {
    return -1;
  }

  distance = duration * 0.034 / 2;
  return distance;
}

void moveForward() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void moveBackward() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void turnLeft() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void turnRight() {
  analogWrite(ENA, motorSpeed);
  analogWrite(ENB, motorSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void stopMotors() {
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
