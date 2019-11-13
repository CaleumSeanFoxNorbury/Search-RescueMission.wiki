#include<Zumo32U4.h>

//setting instances 
Zumo32U4Motors motors;
L3G gyro;

void setup() {
  // put your setup code here, to run once:
  Serial1.begin(9600);
  Serial.begin(9600);
}

void loop() {
  int incomingByte = 0; 
  
  if (Serial1.available() > 0) {
    incomingByte = Serial1.read();

    // say what you got:
    Serial1.print("I received: ");
    Serial1.println(incomingByte, DEC);

    if(incomingByte == 103){
      Go();
    }
    if(incomingByte == 115){
      Stop();
    }
    if(incomingByte == 98){
      Backwards();
    }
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