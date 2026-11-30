const int stepX = 2;
const int dirX = 5;

const int stepY = 3;
const int dirY = 6;

const int enablePin = 8;

// Smaller interval = faster rotation
const unsigned long fastSpeed = 5000;
const unsigned long slowSpeed = 20000;

unsigned long lastStepX = 0;
unsigned long lastStepY = 0;

void setup() {
  pinMode(stepX, OUTPUT);
  pinMode(dirX, OUTPUT);

  pinMode(stepY, OUTPUT);
  pinMode(dirY, OUTPUT);

  pinMode(enablePin, OUTPUT);

  digitalWrite(dirX, HIGH);
  digitalWrite(dirY, HIGH);

  digitalWrite(enablePin, LOW);
}

void loop() {
  unsigned long currentTime = micros();

  // Motor 1: Fast rotation
if (currentTime - lastStepX >= fastSpeed) {
  lastStepX = currentTime;

  digitalWrite(stepX, HIGH);
  delayMicroseconds(5);
  digitalWrite(stepX, LOW);
  }

  // Motor 2: Slow rotation
if (currentTime - lastStepY >= slowSpeed) {
  lastStepY = currentTime;

  digitalWrite(stepY, HIGH);
  delayMicroseconds(5);
  digitalWrite(stepY, LOW);
  }
}
