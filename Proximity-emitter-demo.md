The demo code included within this wiki is used for demoing the proximity emitters and seeing how they work before implementing the demo into the project code, this code is also used for testing the proximity sensors. 

**Demo code:**

```
#include<Zumo32U4.h>
#include<Wire.h>

//declaring instance of proximity sensor
Zumo32U4ProximitySensors proxSensors; 

//Globally declaring variables for the emitter values
int left_sensor = 0;
int center_left_sensor = 0;
int center_right_sensor = 0;
int right_sensor = 0;

void setup() {
  // put your setup code here, to run once:
  Serial1.begin(9600); //Serial port setup
  proxSensors.initThreeSensors(); //initalise the three sensors(left, right, front-leftm front-right)
}

void loop() {
  // put your main code here, to run repeatedly:
  PrxSensorRead();  //reading in prox values 
  ReadInProxSensors(); //storing the v
  DisplayReading(); //send stored readings through serial port
  delay(2000);
}

void PrxSensorRead(){
  proxSensors.read();
}

void ReadInProxSensors(){
  left_sensor = proxSensors.countsLeftWithLeftLeds();
  center_left_sensor = proxSensors.countsFrontWithLeftLeds();
  center_right_sensor = proxSensors.countsFrontWithRightLeds();
  right_sensor = proxSensors.countsRightWithRightLeds();
}

void DisplayReading(){ //will be send data to gui
  Serial1.println("Left sensor: ");
  Serial1.println(left_sensor);
  Serial1.println("Right sensor: ");
  Serial1.println(right_sensor);
  Serial1.println("Front-Left sensor: ");
  Serial1.println(center_left_sensor);
  Serial1.println("Front-Right sensor: ");
  Serial1.println(center_left_sensor);
  delay(500);
}
```