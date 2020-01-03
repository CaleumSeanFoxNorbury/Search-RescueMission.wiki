Within this wiki it will go throught the stages of development that the final deliverable will go through, these stages will be catorgised into the most important milestones within the project.

### Basic Introduction to zumo programming

For a hardware introduction please see the report made for this project.

**Motors**

Motors are a reqwuried asset for the zumo to move to certain destinations thats required to complete its journey. The zumo comes with 4 motors attached to a continuous track | tanks treads. The motors can be reached within any project by declared an instaces of the object like so:

` Zumo32U4Motors motors `

Onced selected the motors can be ran by using the following commands:

**Note**: the top speeds the motors are able to go is 400. A regular speed that will be sued most often within the code will be 100. 

``
Example -
(delcared instance name).setSpeeds(LeftMotorSpeed, RightMotorSpeed);

motors.setSpeeds(100, 100); //go

motors.setSpeeds(0, 0);    // stop

motos,setSpeeds(100, 0);   //zumo will turn to the right

motors.setSpeeds(0, 100);  //zumo will turn to the left
``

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

[measurements and guideance was accquired from the following source and also mentioned within the referance wikis - https://www.youtube.com/watch?v=XOp22Xx7ZnU]

### Proximity Sensor 

### Line Sensor (light reflect sensor)
