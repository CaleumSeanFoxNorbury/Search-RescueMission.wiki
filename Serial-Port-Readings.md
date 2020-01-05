Within this wiki it will reflect how the projects deliverable will send and receive readings to and from the Zumo robot. This will include how the Zumo will receive data from the GUI and how the Zumo will send back readings from its sensors.

## GUI To Zumo (Sending Data)

GUI to Zumo readings will be done by sending the a char through and the Arduino software will recognise this char as a byte integer, this can be used to trigger commands and actions for the Zumo to perform. 

## Zumo To GUI (Receiving Data)

Zumo to GUI readings come at a more higher difficulty and will be tricky to implement, firstly, the serial port reading will read whats been sent at a certain time so if the zumo sends something to the GUI the GUI will either need to trigger that its received data or match the timing perfectly. Do to do, the implementation of serial event trigger was not successful and could not get this method working on the program so a new thread loop was created that would contently run in the background and would read line any existing serial port data when given and displays within a rich text box. This method holds a constent trigger for when serial port data is send from the Zumo to the GUI.

Method:

```
code here 
```