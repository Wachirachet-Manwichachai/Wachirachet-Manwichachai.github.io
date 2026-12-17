# Progress 1
### Step 1 CAD + Material
The first step involve in indentifiying material crucial for the 3D scanner project. For scaanning part we need ir sensor to measure accurately, but also need the ability to trace the object which the stepper motor come in play. Lastly in order to use stepper motor we need to use stepper driver for limiting and controlling the power as motor can’t handle the direct power.

Material: 1 Sharp 2Y0A21, 2 Stepper motor 17HE15-1504S, 2 Stepper driver, 1 CNC Shield v3, 1 Arduino motherboard, Wires
### Step 2 Hardware Setup
As we gathered all the materials this is the step by step procedure:

1. Put the shield on top of Arduino motherboard
2. Set the limit of stepper driver by using multimeter measuring power(potentiameter on the driver) and ground (on the GND)
3. Connecting the IR sensor to CNC Shield. Pin 1 is OUT/Signal connecting to coolen(right side), pin 2 is GND connecting to GND(right side), and lastly pin 3 is VCC/Vin connect to 5v right accross GND
4. Our prepared Stepper motors connecting to 4 pins on the right side of the motor driver, the configuration of the wire you can follow to the youtube link down below.
Tip: Connecting EN(enable) with GND (On the left side) so it force the stepper motor drivers to stay permanently enabled without needing software control.
https://www.youtube.com/watch?v=dR4I1YjNKqA
Here the diagram of the CNC Shield for clarification:image

https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf

### Step 3 Software Setup/Coding
We chose VScode as our code editor as it can be useful for long-term usage as it able to plot in 3D with Matlab extension which far superior to Arduino. In order communicate from computor with the motherboard using VScode we need an extension and we picked PlatformIO IDE.

1. Download VScode and C++ langauge
2. Download PlatformIO IDE on VScode
3. After creating new project this will be the folder that I had created, the files that we are going to use is platformio.ini and main.ccp in src folder. platformio.ini is a ecosystem/environment embedded into systems which is essentially the setup for the microcontrollers. main.ccp is the central code just like what we are coding in Arduino IDE.
Screenshot 2026-11-12 202439

### Problems/Errors
1. Stepper motor stalling:
We had the stepper motor moving but as in the present time it hadn’t worked as we tried to figure what’s the problems, our main suspicion is an incorrect motor coil connection. Since stepper motors operate using two separate electromagnetic coil pairs, connecting the wires in the wrong sequence can prevent the motor from rotating correctly.

2. Uploading Error:
Down here is error line occur when we are uploading the code. This line indicate that the controller is failed to sinc as it tried 10 times before exit(line down below). I tried to change uploading cables and usb-c adapter couple times and we’re still figuring out what’s the problem.

Sample Example:
Error: programmer is not responding Warning: attempt 1 of 10: not in sync: resp=0x00

Error: unable to open port /dev/cu.usbmodem101 for programmer arduino Failed uploading: uploading error: exit status 1

### Our Next step
### Fixing the problem
## Troubleshooting Process for Stepper motor:
1. Checking Coil Connections: Identify the two separate coil pairs using a multimeter to determine whether the motor wires are connected in the correct configuration.
2. Inspecting Motor Wiring: Check the connections between the stepper motor and the motor driver to ensure that all four wires are properly connected.
3. Rechecking Driver Configuration: Verify the motor driver’s current limit and other configuration settings.
4. Testing Motor Movement: Test the motor independently to determine whether the problem originates from the motor, driver, or control program.
5. Reviewing the Code: Inspect the motor control program to identify possible errors in the stepping sequence, direction, or timing.
## Troubleshooting Process for Uploading error:
6. Changing USB Cables: Replaced the original uploading cable with alternative cables to determine whether the connection was causing the issue.
7. Changing USB-C Adapters: Tested several USB-C adapters to eliminate the possibility of an incompatible or faulty adapter.
8. Checking Port Recognition: Investigated whether the computer could properly recognize the Arduino through its USB connection.
9. Investigating Communication Issues: Continued examining possible problems involving the serial communication between the computer and the Arduino.
### Our future plan
Algorithm of our 3D Scanner
Our proposed scanning method uses both stepper motors to systematically collect distance measurements from different positions around the object. The main idea is to divide the scanning process into multiple horizontal rotations, with each rotation representing a different vertical scanning level.

### Step by Step procedure
1. Initial Positioning: Place the object on the rotating platform and position the IR sensor at the starting height. Establish the initial position of both stepper motors before beginning the scanning process.
2. Horizontal Scanning: Activate the Y-axis stepper motor to rotate the object slowly. The motor will move in small movement rather than continuously, allowing the IR sensor to collect distance measurements at consistent angle.
3. Distance Measurement: After each motor movement, pause briefly to allow the object and sensor readings to stabilize. The IR sensor then measures the distance between itself and the object’s surface. Record each measurement alongside its corresponding rotational angle.
4. Complete 360-Degree Rotation: Continue the measurement process until the rotating platform completes one full 360-degree revolution. This produces a horizontal collection of measurement points around the object.
5. Vertical Adjustment: Once the horizontal scan is complete, activate the second stepper motor to raise the sensor by a small movement along the vertical axis.
6. Repeat the Scanning Process: Repeat the horizontal scanning procedure at the new height. Each complete rotation generates another horizontal layer of measurement data.
7. Scanning Completion: Continue raising the sensor and repeating the scanning process until the sensor reaches the maximum scanning height or the system determines that no valid object measurements are being detected within its measurement range.
8. Data Processing: Combine the measurements collected at different heights and rotational positions. Convert the distance measurements and corresponding motor angles into three-dimensional coordinates to generate a point cloud representing the object’s shape.
# Progress 2
### Our Actual Approach to the Problems
As I tried fixing the problem and wasted the whole class figuring out the solutions. I let John Deng take over and he didn’t even need to troubleshoot any problems as he don’t have any when he’s using his device. Making the problems that I faced were automatically fixed as there’s no problem to beginwith.

### Actual Flow of Utilizing the Progress 1 Future Plan
John were able to implement the code into our device with difference approach by instead of using VScode to using traditional Arduino IDE and get it to work. Our plan were successfully implemented by doing a 360 degree scan rotation before measuring each level up by using stepper motor to control the x-axis until there nothing were able to detect. However, our team still need to move the code from Arduino to VScode because of graphing limitation, by using VScode we’ll able to use matlab extension to plot each coordinate into 3-D plane and connect those from a cloud dots into a Mesh.

### Code
```cpp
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
```
# Progress 3
### Solution
<img style="max-width: 100%; height: auto; display: block;" alt="IMG_7168" src="https://github.com/user-attachments/assets/1696c3f3-3db2-4339-8d52-5ea6cfaa3bbe"  />
<img style="max-width: 100%; height: auto; display: block;" src="https://github.com/user-attachments/assets/56e96c84-2219-480c-9ed0-a157f0419056" />

One of the main challenges we encountered was finding a way to made our C++ program to visualize data 3-dimensionally. We decided to use HTML as an platform. This approach allows our C++ program to transmit the collected scanning data to a website, where it can be processed and displayed as a three-dimensional (3D) graph. We based this solution on the techniques we previously developed in our Serial Communication Project. By applying a similar serial communication method, we were able to transfer data from our scanning system to the website. This allowed us to build upon our previous experience instead of developing an entirely new communication system from scratch.
### Website
This is our website which is very similar to what we had done in serial communication project.
<a href="website.html" class="game-button"> Test </a>
### Problem
Although we successfully established the connection between our C++ program and the website, we encountered a significant problem with the accuracy of the scanning data. The measurements displayed in the 3D graph were still considerably different from the actual shape and dimensions of the object we scanned.

This suggests that the problem may not be limited to the website's visualization process. Potential sources of error include the sensor's measurement accuracy, the positioning of the scanning mechanism, inconsistencies in the motor's rotation, and the conversion of sensor readings into 3D coordinates.

As a result, although our system is now capable of generating a 3D visualization, the model does not yet accurately represent the scanned object. Our next step will be to investigate the sources of these measurement errors and improve the accuracy of the scanning process. We will also need to ensure that the data transmitted from the C++ program is correctly interpreted by the website.
### New code
```cpp
#include <Arduino.h>
#include <math.h>
const byte SENSOR_PIN = A4; // SDA header on the shield
const byte STEP_X = 2, DIR_X = 5;
const byte STEP_Y = 3, DIR_Y = 6;
const byte STEP_Z = 4, DIR_Z = 7;
const byte ENABLE_PIN = 8;
// EDIT THESE TO MATCH YOUR MACHINE:
const long Y_STEPS_PER_REV = 600;
const int POINTS_PER_REV = 100;
const long LIFT_STEPS_PER_LAYER = 10;
const int NUM_LAYERS = 10; // Exactly ten (scan rotation + small lift) cycles
const byte X_UP = HIGH, Z_UP = HIGH, Y_FORWARD = HIGH;
const unsigned int STEP_INTERVAL_US = 10000; // Larger = slower
const float ADC_REFERENCE_VOLTS = 5.0;
bool liveReadings = true;
bool stopped = false;
bool stopRequested() {
while (Serial.available()) {
char c = Serial.read();
if (c == 'q' || c == 'Q') stopped = true;
// Other commands received during motion are discarded.
}
return stopped;
}
bool waitWithStop(unsigned long durationMs) {
unsigned long start = millis();
while (millis() - start < durationMs) {
if (stopRequested()) return false;
delay(1);
}
return true;
}
void setLiftDirection(bool upward) {
// Reverse each motor relative to its own calibrated upward direction.
digitalWrite(DIR_X, upward ? X_UP : (X_UP == HIGH ? LOW : HIGH));
digitalWrite(DIR_Z, upward ? Z_UP : (Z_UP == HIGH ? LOW : HIGH));
delayMicroseconds(10); // Allow direction signals to settle before stepping
}
bool moveSteps(bool lift, long count) {
for (long i = 0; i < count; i++) {
if (stopRequested()) return false;
if (lift) {
digitalWrite(STEP_X, HIGH);
digitalWrite(STEP_Z, HIGH);
} else digitalWrite(STEP_Y, HIGH);
delayMicroseconds(5);
digitalWrite(STEP_X, LOW);
digitalWrite(STEP_Y, LOW);
digitalWrite(STEP_Z, LOW);
delayMicroseconds(STEP_INTERVAL_US - 5);
}
return true;
}
bool printReading(int layer, float angle, long liftSteps) {
// Let mechanics settle and allow a fresh sensor measurement after moving.
if (!waitWithStop(100)) return false;
unsigned long total = 0;
for (byte i = 0; i < 5; i++) {
if (!waitWithStop(50)) return false;
total += analogRead(SENSOR_PIN);
}
float raw = total / 5.0;
float volts = raw * ADC_REFERENCE_VOLTS / 1023.0;
float cm = volts > 0.1 ? 27.86 * pow(volts, -1.15) : -1;
if (cm < 10 || cm > 80) cm = -1;
Serial.print(layer); Serial.print(',');
Serial.print(angle, 2); Serial.print(',');
Serial.print(liftSteps); Serial.print(',');
Serial.print(raw, 1); Serial.print(',');
Serial.print(volts, 3); Serial.print(',');
Serial.println(cm, 2);
return true;
}
void printHeader() {
Serial.println(F("layer,angle_deg,lift_steps,raw_adc,volts,distance_cm_est"));
}
bool scan() {
setLiftDirection(true);
printHeader();
long liftSteps = 0;
for (int layer = 0; layer < NUM_LAYERS; layer++) {
long yPosition = 0;
for (int point = 0; point < POINTS_PER_REV; point++) {
// Integer target positions keep the total exactly one revolution.
long target = (long)point * Y_STEPS_PER_REV / POINTS_PER_REV;
if (!moveSteps(false, target - yPosition)) return false;
yPosition = target;
if (!printReading(layer, 360.0 * yPosition / Y_STEPS_PER_REV,
liftSteps)) return false;
}
if (!moveSteps(false, Y_STEPS_PER_REV - yPosition)) return false;
// Every cycle is one complete scan rotation followed by one small lift.
if (!moveSteps(true, LIFT_STEPS_PER_LAYER)) return false;
liftSteps += LIFT_STEPS_PER_LAYER;
}
if (stopRequested()) return false;
Serial.println(F("# Scan complete. Returning the lift to its starting height."));
setLiftDirection(false);
bool returned = moveSteps(true, liftSteps);
setLiftDirection(true); // Restore upward jog direction, even after q
if (returned) {
Serial.println(F("# Return steps complete. Send s to scan again."));
}
return returned;
}
void setup() {
digitalWrite(ENABLE_PIN, LOW); // Keep lift supported with motor holding torque
pinMode(ENABLE_PIN, OUTPUT);
const byte motorPins[] = {STEP_X, STEP_Y, STEP_Z, DIR_X, DIR_Y, DIR_Z};
for (byte i = 0; i < 6; i++) pinMode(motorPins[i], OUTPUT);
setLiftDirection(true);
digitalWrite(DIR_Y, Y_FORWARD);
pinMode(SENSOR_PIN, INPUT); // No pull-up and no Wire/I2C library
analogReference(DEFAULT);
Serial.begin(115200);
delay(1000);
Serial.println(F("# t=live on/off, r=Y revolution, u=lift, s=scan+return, q=stop"));
Serial.println(F("# Live readings use layer=-1, angle=-1, lift_steps=-1."));
printHeader();
}
void loop() {
if (Serial.available()) {
char command = Serial.read();
if (command >= 'A' && command <= 'Z') command += 'a' - 'A';
if (command == '\r' || command == '
') return;
if (command == 'q') {
liveReadings = false;
stopped = true;
Serial.println(F("# Stopped; motors holding."));
} else if (command == 't') {
stopped = false;
liveReadings = !liveReadings;
} else if (command == 'r' || command == 'u' || command == 's') {
liveReadings = false;
stopped = false;
bool ok;
if (command == 's') ok = scan();
else ok = moveSteps(command == 'u', command == 'u' ?
LIFT_STEPS_PER_LAYER : Y_STEPS_PER_REV);
Serial.println(ok ? F("# Done; motors holding.") :
F("# Stopped; check position before restarting. No automatic return."));
}
}
if (liveReadings && !Serial.available()) {
// During live readings, retain incoming commands for loop() to process.
// printReading polls serial for stop, so use a separate single-sample path.
int raw = analogRead(SENSOR_PIN);
float volts = raw * ADC_REFERENCE_VOLTS / 1023.0;
float cm = volts > 0.1 ? 27.86 * pow(volts, -1.15) : -1;
if (cm < 10 || cm > 80) cm = -1;
Serial.print(F("-1,-1,-1,")); Serial.print(raw); Serial.print(',');
Serial.print(volts, 3); Serial.print(','); Serial.println(cm, 2);
delay(200);
}
}
```
