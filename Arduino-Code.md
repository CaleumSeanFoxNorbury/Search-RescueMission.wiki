#include<Zumo32U4.h>
#include<Wire.h>

//setting instances 
Zumo32U4Motors motors;
L3G gyro; //gyro scope 
Zumo32U4ProximitySensors proxSensors; //proximity sensor 
Zumo32U4LineSensors lineSensor; //line sensor


//globals 
uint32_t turnAngle = 0;
int16_t turnRate;
int16_t gyroOffset;
uint16_t gyroLastUpdate = 0;

float EnertedTurnDegrees = 0;

//Line sensor array(for all stored values)
unsigned int lineSensorsValues[3];

void setup() {
  // put your setup code here, to run once:
  turnSenorSetup();
  Serial1.begin(9600);
  Serial.begin(9600);
  turnSensorReset();
  proxSensors.initThreeSensors(); //initalise the three sensors(left, right, front-leftm front-right)
  lineSensor.initThreeSensors(); //initalising the three sensors for the line movement
  lineSensor.emittersOn(); //for line sensor
  delay(500);
}

void loop() {
  int incomingByte = 0; 
  //--Line Sensor-------------------------------------------------------
  lineSensor.read(lineSensorsValues);
  //--------------------------------------------------------------------
  //--Proximity sensor---------------------------------------------------
   proxSensors.read(); //read in values

  int left_sensor = proxSensors.countsLeftWithLeftLeds();
  int center_left_sensor = proxSensors.countsFrontWithLeftLeds();
  int center_right_sensor = proxSensors.countsFrontWithRightLeds();
  int right_sensor = proxSensors.countsRightWithRightLeds();
  //---------------------------------------------------------------------
  
  if (Serial1.available() > 0) {
    incomingByte = Serial1.read();

    // say what you got:
    Serial1.print("I received: ");
    Serial1.println(incomingByte, DEC);

   if(incomingByte == 103){ //key: g
      Go();
    }
   if(incomingByte == 115){ //key: s
      Stop();
    }
   if(incomingByte == 98){ //Key: b
      Backwards();
    }
   if(incomingByte == 108){ //Key: l 
      TurnLeft();
    }
   if(incomingByte == 114){ //jkey: r
    TurnRight();
   }
   if(incomingByte == 56){ //key: 8 Functionality: 180degree turn
      UTurn();
    }
    if(incomingByte == 97){
      AngleZumo();
    }
     
   if(incomingByte = 100){ //key: d TODO
    Serial1.println("Worked");
   // TurnToDegrees(incomingByte);
   }
   
    //--Angle sensor----------------------------------
    turnSensorUpdate();
    int32_t angle = getAngle();
    Serial1.print("angle of sensor: ");
    Serial1.println(angle);
    Serial1.println(" ");
    //-------------------------------------------------
    //--Line sensor reading----------------------------
    Serial1.println("Left sensor: ");
    Serial1.println(left_sensor);
    Serial1.println("Right sensor: ");
    Serial1.println(right_sensor);
    Serial1.println("Front-Left sensor: ");
    Serial1.println(center_left_sensor);
    Serial1.println("Front-Right sensor: ");
    Serial1.println(center_left_sensor);
    //------------------------------------------------
    //--Line Sensor-----------------------------------
    Serial1.println("Line sensor reading: ");
    Serial1.println(lineSensorsValues[0]/10);
    Serial1.println(lineSensorsValues[1]/10);
    Serial1.println(lineSensorsValues[2]/10);
    //------------------------------------------------
  }
}

void Go(){
  motors.setSpeeds(100, 100);
}
void Stop(){
  motors.setSpeeds(0, 0);
}
void Backwards(){
  motors.setSpeeds(-100, -100);
}
//--------------------------------------------------------------------
void UTurn(){
   turnSensorReset();
  int angle =0;
  
  do{
    motors.setSpeeds(100, -100);
    turnSensorUpdate();
    angle = (((int32_t)turnAngle >> 16) * 360) >> 16;
  }while(angle < 180);
  Stop();
}

void TurnLeft(){
  turnSensorReset();
  int angle =0;
  
  do{
    motors.setSpeeds(-100, 100);
    turnSensorUpdate();
    angle = (((int32_t)turnAngle >> 16) * 360) >> 16;
  }while(angle < 90);
  Stop();
}

void TurnRight(){
  turnSensorReset();
  int angle =0;
  
  do{
    motors.setSpeeds(100, -100);
    turnSensorUpdate();
    angle = (((int32_t)turnAngle >> 16) * 360) >> 16;
  }while(angle < 90);
  Stop();
}

void AngleZumo(){
    turnSensorUpdate();
    int32_t angle = getAngle();
    Serial1.print("angle of sensor: ");
    Serial1.println(angle);
  /*
  turnSensorReset();
  int angle =0;
  
  do{
    motors.setSpeeds(100, -100);
    turnSensorUpdate();
    angle = (((int32_t)turnAngle >> 16) * 360) >> 16;
  }while(angle != 10);
  Stop();
  */
}
//-------------------------------------------------------------------------
void TurnToDegrees(int degrees){
  turnSensorReset();
  int angle =0;
  do{
    motors.setSpeeds(-100, 100);
    turnSensorUpdate();
    angle = (((int32_t)turnAngle >> 16) * 360) >> 16;
  }while(angle < degrees);
  Stop();
}

//turning sensor ------------------------------------------
int32_t getAngle(){
  return (((int32_t)turnAngle >> 16)* 360) >> 16;
}

void turnSenorSetup(){
  Wire.begin();
  gyro.init();

  gyro.writeReg(L3G::CTRL1, 0b11111111);
  gyro.writeReg(L3G::CTRL4, 0b00100000);
  gyro.writeReg(L3G::CTRL5, 0b00000000);

  int32_t total = 0;
  //calibrate gyro
  for (uint16_t i = 0; i < 1024; i++)
  {
    // Wait for new data to be available, then read it.
    while(!gyro.readReg(L3G::STATUS_REG) & 0x08);
    gyro.read();

    // Add the Z axis reading to the total.
    total += gyro.g.z;
  }
  gyroOffset = total / 1024;
}

void turnSensorReset(){
  gyroLastUpdate = micros();
  turnAngle = 0;
}

void turnSensorUpdate(){
  gyro.read();
  turnRate = gyro.g.z - gyroOffset;

   uint16_t m = micros();
  uint16_t dt = m - gyroLastUpdate;
  gyroLastUpdate = m;

  int32_t d = (int32_t)turnRate * dt;

  turnAngle += (int64_t)d * 14680064 / 17578125;
}