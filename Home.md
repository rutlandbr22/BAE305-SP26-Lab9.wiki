Welcome to the BAE305-SP26-Lab9 wiki!
# Laboratory 9 - Python: Python and AI: Surrender your Data to our future AI Helpers
* Course: BAE 305 – DC/Microelectronics
* Date Submitted: 04/13/2026

## Group Members:
* Brandon Rutland
* Tom Beresnyak


# Introduction
In this lab, Python and AI tools were used to analyze and visualize water quality data from USGS databases. The goal was to develop code capable of cleaning, filtering, and displaying meaningful insights from large datasets.

The lab was divided into three main parts:

Mapping monitoring station locations
Analyzing trends in water quality characteristics
Developing a Streamlit web application for interactive data exploration

Artificial Intelligence was used to assist in generating, debugging, and improving the code. All prompts used in this process are documented below, following the required rubric format

# Methods / Tests
## Equipment Used
* Computer


## Part 1 – Mapping Monitoring Stations

* Sensor (Ultrasonic Sensor)
> * Measures distance using sound waves

* Controller (Arduino + PID logic)
> * Processes distance and determines response

* Actuator (Motors)
> * Moves robot forward/backward

This follows a feedback control loop, where:

Measured distance → compared to desired distance
Error → used to adjust motor speed

## Code Structure and Functionality

### 1. Sensor Measurement Section

duration = pulseIn(echoPin, HIGH);

distance = (duration * .0343) / 2;

Function:
* Sends ultrasonic signal and calculates distance
* Converts time into distance using the speed of sound

### 2. Serial Input Control System

botDirection = Serial.readStringUntil(' ');

speed = Serial.readStringUntil(' ');

Function:
* Allows the user to control the robot manually
* Reads direction (F, B, L, R, X) and speed input

### 3. Wireless Communication (Bluetooth)

recvWithEndMarker();

parseData();

Function:
* Receives commands from external device (HC-05)
* parse direction and speed values
* Updates robot movement automatically

### 4. Motor Control Functions:

Right Motor

void rightMotor(int motorSpeed)

Left Motor

void leftMotor(int motorSpeed)

Function:
* Controls direction using HIGH/LOW signals
* Controls speed using PWM (analogWrite)
* Positive = forward, Negative = reverse, 0 = stop

### 5. Movement Logic:

if (botDirection == "F") { ... }

if (botDirection == "B") { ... }

Function:
* Assigns motor behavior based on the command
* Ensures correct wheel direction for movement

### 6. Collision Avoidance (Core Feature):

if (distance < 10.00)

{

  rightMotor(0);

  leftMotor(0);

}

Function:
* Stops robot when object is closer than 10 cm
* Prevents collision
* Implements real-time sensor feedback

### 7. Data Parsing Function:

void parseData()

Function:
* Splits incoming Bluetooth data
* Converts speed into an integer
* Stores direction and speed separately

# Procedure

### Part 1 – PID Use

In this section, you will make modifications to your Arduino sketch to implement a PID control
using the distance measurement from the ultrasonic sensor.

1. Open the Arduino IDE and install the PID_v2 Library.

* a. Open the Library Manager (Tools>ManageLibraries) and search for PID_V2.

* b. Install the latest library by Brett Beauregard.

2. Open your robot sketch and modify it according to the following steps:

* a. Include the library (#include <PID_v2.h>).

* b. Declare the setpoint, measurement, output, Kp, Ki, and Kd variables as type double.

Assign a value between 10 and 20 (cm) to the setpoint and a value between 1 and 5 to
the Kp. Assign a value of 0 to the rest of the variables you declared in this step.

* c. Before the setup function, create the PID instance:

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);

The measurement, output, and setpoint variables have an ampersand (&) before them
because the PID instance needs pointers (positions in memory) for the variables, instead
of values. The DIRECT parameter indicates that the process needs the output to increase
when the measurement is lower than the set point. You can also use a REVERSE
parameter, which decreases the output when the measurement is lower than the
setpoint.

* d. Within the setup function, initialize the PID as follows:

myPID.SetTunings(Kp, Ki, Kd);

myPID.SetMode(AUTOMATIC);

The other mode a PID controller can be set to is MANUAL.

* e. Within the loop function, run the PID after obtaining the distance:

myPID.Compute();

This line will compute the output of the PID according to the tuning and inputs and write
the output to its pointer.

* f. Write the setpoint, measurement, and output values to the serial port to verify the
operation.

* g. Verify your code and solve any compilation errors.

### Part 2 – Keep Your Distance

In this section, you will implement the PID controller into the robot movement such that given
an object in front, the robot will move forward or backward to maintain the desired distance.

1. Write a function to indicate the robot to move back or forward depending on the measured
distance.

* a. The PID library will return an output value from 0 to 255. Implement a function that
obtains this output and moves forward or backward with a convenient. If the object is
moving too fast or it is too close, the robot should move faster than if the object is
moving slowly and the robot is at about the right distance.

Hint: Use the map function (map(variable, minValue, maxValue,
newminValue, newmaxValue)) and assign the speed of the motors a value
between -255 to 255.

2. Tune your system by modifying Kp, Ki, and Kd, and test your system with the
instructor.

# Results & Discussion

## Results 

### Arduino Code

#include <SoftwareSerial.h>

#include <PID_v2.h>

double setpoint = 15;

double measurement = 0;

double output = 0;

double Kp = 15;

double Ki = 2;

double Kd = 1;

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);


SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;     
  
char receivedChars[numChars];  // an array to store the received data

char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot

int botSpeed = 0;           //stores the speed of the whole robot

boolean newData = false;

int motorSpeed = 0;

//the right motor will be controlled by the motor A pins on the motor driver

const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor

const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor

const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver

const int PWMB = 10;           //speed control pin on the motor driver for the left motor

const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor

const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch

                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree

                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the

                               //surface that your driving on, and fluctuations in the power to the motors.

                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)

String speed ; // the speed input 

//Code for part 1 of lab.

const int trigPin = 6; // initilizes the trig pin

const int echoPin = 7;// initilized the echo pin
 

 
void setup() { // set up portion of the code. 

mySerial.begin(9600);

  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  pinMode(trigPin, OUTPUT);

  pinMode(echoPin, INPUT);

//set the motor control pins as outputs

  pinMode(AIN1, OUTPUT);

  pinMode(AIN2, OUTPUT);

  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);

  pinMode(BIN2, OUTPUT);

  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);

  //prompt the user to enter a command

  Serial.println("Enter a direction followed by a speed (23-200 from slow to fast) followed by a space ");

  Serial.println(" L = turn left, R = turn right, B = backward, F = forward, X= stop ");

  Serial.println("Example command: B 50 ");

// INCLUDE THESE LINES AT THE BEGINNING OF THE SKETCH FILE

myPID.SetTunings(Kp, Ki, Kd);

myPID.SetMode(AUTOMATIC);

}
 
void loop() {

  
int Speed;

  digitalWrite(trigPin, LOW); // trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.

  delayMicroseconds(2); // delays the function of the circuit to let the sensor read/ function. 

  digitalWrite(trigPin, HIGH); // turn on 

  delayMicroseconds(10); // delays the function of the circuit to let the sensor read/ function.

  digitalWrite(trigPin, LOW); // turn off trig pin/ set it to a low voltage to turn off the ultrasonic signal allowing for it to reset.

  float duration, distance;

  duration = pulseIn(echoPin, HIGH); // starts the ultra sonic sound wave

  distance = (duration*.0343)/2; // speed of sound conversion

  //Serial.print("Distance: "); // distance measured in cm this line displays the distance in the serial monitor window

  //Serial.println(distance); // this prints the distance it is moving after Distance: in our serial monitor.

 delay(100);

measurement = distance;

 myPID.Compute();

    Serial.print(" setpoint: ");

  Serial.print(setpoint);

  Serial.print(" measurement: ");

  Serial.print(measurement);

  Serial.print(" output: ");

  Serial.print(output);

Speed = (map(output, 0, 255,-255, 255));

rightMotor(Speed);  
                             
leftMotor(Speed);

Serial.print(" Speed: ");

Serial.println(Speed);

  if ( true )
  {                                                     // the code always runs

    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard

    {

      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space

      speed = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space



      //print the command that was just received in the serial monitor

      Serial.print(botDirection);

      Serial.print(" ");

      Serial.println(speed);

      Speed = speed.toInt();

    }

    recvWithEndMarker();                    // Calls a function to check the software serial port

  if (newData == true)                    // Any new data from the software serial port?

  {

    strcpy(tempChars, receivedChars);    // Creates a copy of the received data

    parseData();                         // Call to a function that parses the received Data

    botDirection = botDir;               // Assigns the direction received via softweare serial port

    Speed = botSpeed;               // Assigns the speed received via softweare serial port

    newData = false;                     // Reset the new data flag

    Serial.println(botDirection);        // Print new direction and speed

    Serial.println(Speed);

  }

      if (botDirection == "F")                         //if the entered speed is high

      {

        rightMotor(-Speed);                                //drive the right wheel forward

        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }

       if (botDirection == "B")                         //if the entered speed is medium

      {

        rightMotor(Speed);                                //drive the right wheel forwar                                //drive the right wheel forward

        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }

       if (botDirection == "L")                         //if the entered direction is low

      {

        rightMotor(-Speed);                                //drive the right wheel forward

        leftMotor(Speed);                                 //drive the left wheel forward
                                     
      }

      if (botDirection == "R")

      {

        rightMotor(Speed);                                //drive the right wheel forward

        leftMotor(-Speed);                                 //drive the left wheel forward
                                     
      }

      if (botDirection == "X")

      {

        rightMotor(0);                                //drive the right wheel forward

        leftMotor(0);                                 //drive the left wheel forward
                                     
      }

    }

  else

  {
    rightMotor(0);                                  //turn the right motor off

    leftMotor(0);                                   //turn the left motor off

  }

 // if (distance < 10.00)

 // {

//    rightMotor(0);

 //   leftMotor(0);

 // }

}

/********************************************************************************/

void rightMotor(int motorSpeed)                       //function for driving the right motor

{

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)

  {

    digitalWrite(AIN1, HIGH);                         //set pin 1 to high

    digitalWrite(AIN2, LOW);                          //set pin 2 to low

  }

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)

  {

    digitalWrite(AIN1, LOW);                          //set pin 1 to low

    digitalWrite(AIN2, HIGH);                         //set pin 2 to high

  }

  else                                                //if the motor should stop

  {

    digitalWrite(AIN1, LOW);                          //set pin 1 to low

    digitalWrite(AIN2, LOW);                          //set pin 2 to low

  }

  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed

}

/********************************************************************************/

void leftMotor(int motorSpeed)                        //function for driving the left motor

{

  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)

  {

    digitalWrite(BIN1, HIGH);                         //set pin 1 to high

    digitalWrite(BIN2, LOW);                          //set pin 2 to low

  }

  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)

  {

    digitalWrite(BIN1, LOW);                          //set pin 1 to low

    digitalWrite(BIN2, HIGH);                         //set pin 2 to high

  }

  else                                                //if the motor should stop

  {

    digitalWrite(BIN1, LOW);                          //set pin 1 to low

    digitalWrite(BIN2, LOW);                          //set pin 2 to low

  }

  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed

}
void recvWithEndMarker() {

    static byte ndx = 0;

    char endMarker = '\n';

    char rc;

    while (mySerial.available() > 0 && newData == false){

      rc = mySerial.read();

      if (rc != endMarker) {

        receivedChars[ndx] = rc;

        ndx++;

        if (ndx >= numChars){

          ndx = numChars - 1;

        }

      }

      else {

        receivedChars[ndx] = '\0'; // terminate the string

        ndx = 0;

        newData = true;

      }

    }

}
/*****************************************************************************************/

void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index

    strtokIndx = strtok(tempChars," ");      // get the first part - the string

    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off

    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text

    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}

### Final Values

* Kp = 15
* Ki = 2
* Kd = 1


## Discussion

For this lab, it was broken into two sections. First, set up the PID and verify that the code outputs the PID values correctly. Once this was done, we incorporated the PID to affect the robot. This meant that the PID would now tell the robot to move forward or backwards as the error built up. From here, all that was left was to change the Kp, Ki, and Kd values for calibration. This was done until the robot responded at a desired speed without excessive overshooting. The final values for this are listed above in the results Final Values.


# Conclusion

This laboratory exercise demonstrated how feedback systems can be implemented in robotics using sensors and actuators. The ultrasonic sensor was successfully used to measure distance, and the motor driver enabled precise control of robot movement.

By integrating these components, a basic control system was developed that could detect obstacles and automatically stop the robot, preventing collisions. This represents a fundamental application of feedback control systems used in modern engineering.

The lab also introduced the concept of PID control, which can further improve system performance by enabling smoother and more adaptive responses. These principles are widely used in applications such as autonomous vehicles, robotics, and industrial automation.

## Reference

References
* SparkFun Electronics. SparkFun Inventor’s Kit Experiment Guide – Circuit 5B: Remote Control Robot.
        Available at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40

* Arduino. Arduino Language Reference.
        Available at: https://www.arduino.cc/reference/en/

* Beauregard, B. PID Library for Arduino (PID_v2).
        Available through Arduino Library Manager

* ChatGPT (OpenAI). Assistance with code development, debugging, and explanation. 2026.
Used to:
> * Assist in modifying motor control logic
> * Implement ultrasonic sensor integration
> * Develop and refine collision avoidance condition (distance < 10 cm)
> * Provide explanations of code functionality for documentation
