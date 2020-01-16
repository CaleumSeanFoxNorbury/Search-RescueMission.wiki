Within this wiki it will reflect how the projects deliverable will send and receive readings to and from the Zumo robot. This will include how the Zumo will receive data from the GUI and how the Zumo will send back readings from its sensors.

## GUI To Zumo (Sending Data)

GUI to Zumo readings will be done by sending the a char through and the Arduino software will recognise this char as a byte integer, this can be used to trigger commands and actions for the Zumo to perform. 

## Zumo To GUI (Receiving Data)

Zumo to GUI readings come at a more higher difficulty and will be tricky to implement, firstly, the serial port reading will read whats been sent at a certain time so if the zumo sends something to the GUI the GUI will either need to trigger that its received data or match the timing perfectly. Do to do, the implementation of serial event trigger was not successful and could not get this method working on the program so a new thread loop was created that would contently run in the background and would read line any existing serial port data when given and displays within a rich text box. This method holds a constent trigger for when serial port data is send from the Zumo to the GUI.

**Update(15/01/2020)**: Due to the change of operation with the C# code. The application had trouble contently looking for data within a loop(due to the program would get stuck in that loop and not perform any other tasks), due to this error the application developed a thread that would loop within the background of the application and wouldn't disturb the functionality of the program. 

Method:

On windows form load
```
new Thread(() =>
  {
     Thread.CurrentThread.IsBackground = true;
     UpdateReadings();
   }).Start();
```

Within UpdateReadings
```
serialPort1.Open();
while (checkBox1.Checked == true)
{
   string reading = checkForIncomingString();
   if (reading == "" || reading == null)
   {
      richTextBox1.Invoke(new Action(() => { richTextBox1.Text = "Waiting for reading..."; }));
    }
    else
    {
       richTextBox1.Invoke(new Action(() => { richTextBox1.Text = reading; }));
       Thread.Sleep(3000); //same as arduino file
    }            
}
```

Wihtin check for incomingString 
```
incomingString = serialPort1.ReadExisting();
if(incomingString == "" || incomingString == null)
  {
     return "";
  }
  else
  {
      return incomingString;
  }
```

To trigger this, it is all done as the content update check box is clicked.

Inside the check boc
```
//check box for constent loop | always update course readings sector.
serialPort1.Open();
incomingString = serialPort1.ReadExisting();
if (incomingString == "" || incomingString == null)
   {
       richTextBox1.Text = "No Data Recieved!";
   }
   else
   {
        richTextBox1.Text = incomingString;
   }
serialPort1.Close();
```