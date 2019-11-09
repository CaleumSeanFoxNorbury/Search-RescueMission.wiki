#include <Zumo32U4.h>

//setting instances 
Zumo32U4Motors motors;
L3G gyro;

//globals
uint32_t turnAngle = 0;

void setup() {
  // put your setup code here, to run once:
  Serial1.begin(9600);
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  
  int incomingByte = 0;
  
  if (Serial1.available() > 0) {
    incomingByte = Serial1.read();
  //-----------------------------------------MOVE COMMANDS-------------------------------------------
  //MOVE FORWARD
  if(incomingByte = 1){
    motors.setSpeeds(100, 100);
  }
  //STOP
  if(incomingByte = 2){
    motors.setSpeeds(0, 0);
  }
  //MOVE BACKWARDS
  if(incomingByte = 3){
    motors.setSpeeds(-100, -100);
  }
  //MOVE SIDEWAYS
  if(incomingByte = 4){
    motors.setSpeeds(100,0);
    delay(500);
    motors.setSpeeds(0, 0);
  }
  
  //-------------------------------------------------------------------------------------------------
  }
}

//GET ANGLE
int32_t getAngle(){
  return (((int32_t)turnAngle >>16) * 360) >> 16;
}