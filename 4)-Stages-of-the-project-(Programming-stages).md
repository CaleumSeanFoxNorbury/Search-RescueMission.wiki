Within this wiki it will go throught the stages of development that the final deliverable will go through, these stages will be catorgised into the most important milestones within the project.

### Basic Introduction to zumo programming

For a hardware introduction please see the report made for this project.

**Motors**

Motors are a reqwuried asset for the zumo to move to certain destinations thats required to complete its journey. The zumo comes with 4 motors attached to a continuous track | tanks treads. The motors can be reached within any project by declared an instaces of the object like so:

` Zumo32U4Motors motors `

Onced selected the motors can be ran by using the following commands:

**Note**: the top speeds the motors are able to go is 400. A regular speed that will be sued most often within the code will be 100. 

```
Example -
(delcared instance name).setSpeeds(LeftMotorSpeed, RightMotorSpeed);

motors.setSpeeds(100, 100); //go

motors.setSpeeds(0, 0);    // stop

motos,setSpeeds(100, 0);   //zumo will turn to the right

motors.setSpeeds(0, 100);  //zumo will turn to the left
```

**Delay's**

Delays within the code will be used to delay actions and split functionlity apart so it functions and looks more professional. With this advantage i will minimize risks and not stress the hardware of the zumo. Delays will be implemented with the following code:

`delay(1000)` | delays a second.

### Turn Sensor (gyro)

For accuate turns the gyro will be be used and will be provided along with the zumo, the gyro will measure how far the zumo has turned so we can measure the zumos accurate position. Firstly an instance of the gyro will need to be applied to the code like the following example:

`L3G gyro`

Next the gyro will need to be calibrated to pin point the angle of the zumo and update the angle to 0(the way the zumo will be facing). Calibrating the gyro should be done on the setup and the start of the zumos journey and can be updated to its starting poisition everytime it moves, the following code can be used to calibrate the gyro:

**Note**: The gyro needs to be reset at the start of the journey along wiht the setup so that no previous readings or setups are used within future uses of the gyro.


```
  // Calibrate the gyro.
  int32_t total = 0;
  for (uint16_t i = 0; i < 1024; i++)
  {
    // Wait for new data to be available, then read it.
    while(!gyro.readReg(L3G::STATUS_REG) & 0x08);
    gyro.read();
    // Add the Z axis reading to the total.
    total += gyro.g.z;
  }
  gyroOffset = total / 1024;
  Serial1.println("Done calibrating!");
```

Reset code:

```
 gyroLastUpdate = micros();
  turnAngle = 0;
```

Update sensor:

```
  // Read the measurements from the gyro.
  gyro.read();
  turnRate = gyro.g.z - gyroOffset;

  // Figure out how much time has passed since the last update (dt)
  uint16_t m = micros();
  uint16_t dt = m - gyroLastUpdate;
  gyroLastUpdate = m;

  // (angular change = angular velocity * time)
  int32_t d = (int32_t)turnRate * dt;
  // (0.07 dps/digit) * (1/1000000 s/us) * (2^29/45 unit/degree)
  // = 14680064/17578125 unit/(digit*us)
  turnAngle += (int64_t)d * 14680064 / 17578125;
```

(Measurements and guideance was accquired from the following source and also mentioned within the referance wikis - [Available Here(2019)](https://www.youtube.com/watch?v=nL34zDTPkcs))


### Line Sensor (light reflect sensor)

The line sensor is used for detecting boards, lines and colour beneath the zumo and is attached with three refelectance sensors on the bottom front of the zumo. The zumo has three sensors and the instances implements they as an array [0], [1], [2] which are instaces of the left, middle and right sensors.

**Important notice**: The relectance sensors work and measure through light and so some environements and materials for testing might be ostructed due to the lighting or refelectance. 

To use the reflectance sesnors, firstly its required to declare an instance of the sensors like the example shown below:

`Zumo32U4LineSensors lineSensors`

After declaring the sensors, the values will need to be stored somewhere due to the three readings that the zumo will gather. The code within this project will use an array due to its a simple way but a vector or other storage compnents can be used. An integer will need to be declared with the value of 3 to identify each sensors reading along with the lights threshold[will be recorded in microseconds].

```
#define QTR_THRESHOLD     1000  // microseconds
#define NUM_SENSORS 3
unsigned int lineSensorValues[NUM_SENSORS];
```

And the setup configuration within the setup function:

`lineSensors.initThreeSensors()`

Next, the sensors can be used like the following examples to detect a simple board or terain difference:

First[left] sensor detects black line on white background - `lineSensorValues[0] > QTR_THRESHOLD`

First[left] sensor detects white line - `lineSensorValues[0] < QTR_THRESHOLD`

Second[right] sensor detects black line on white background - `lineSensorValues[2] > QTR_THRESHOLD`

Third[middle] sensor detects black line on white background - `lineSensorValues[1] > QTR_THRESHOLD`

### Proximity Sensor 

The proxomity sensor will be used to detect objects around the zumo, as the main senario thats determind the zumos course is to find possible people within an certain space the prozimity sensor will be used to read in objects found around the zumo.

To explain how the the proximity sensor works, firstly its the zumo comes equipted with 3 proximity sensors(Left, middle left, middle right, right sensors), these sensors will give the zumo a reading of if the sensors has picked up an objects position and how close the object is to the Zumo.

**Example reading with explaination**

For example code for the proximity emitters please see the proximity demo wiki located within this project repository - 
[Access the proximity demo here](https://github.com/CaleumSeanFoxNorbury/Search-RescueMission/wiki/Proximity-emitter-demo)