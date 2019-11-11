#include<Zumo32U4.h>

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
  if(incomingByte = '71'){
    motors.setSpeeds(100, 100);
  }
  //not working------------
  else if(incomingByte = '83'){
    motors.setSpeeds(0, 0);
  }
  else if(incomingByte = '66'){
    motors.setSpeeds(-100, -100);
  }
  //------------------------
  }
}

/*
 //STOP
  if(incomingByte = 2){
    motors.setSpeeds(0, 0);
  }
  //MOVE BACKWARDS
  if(incomingByte = 3){
    motors.setSpeeds(-100, -100);
  }
 */