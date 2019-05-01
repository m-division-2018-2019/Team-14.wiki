## SUBSYSTEM- PICK AND PLACE

## FABRICATION PLAN:
We have used acrylic sheet for making different links for making pick and place unit.We have used a dc motor to have a rotatable robotic arm.Two servo motors are used for bending of links and a hook for picking and placing.

## INTERACTION ASPECT DETAILS:
There is interaction between the picking and placing unit and control unit by using Bluetooth.

![](https://github.com/m-division-2018-2019/Team-14/blob/master/robotic%20arm.jpg?raw=true)

## PROGRAM
#include<Servo.h>
Servo s1;
Servo s2;
int pos1=0,pos3=0;
void setup() {
  Serial.begin(9600);
  s1.attach(12);
  s2.attach(13);
  s1.write(pos1);
  s1.write(pos3);
}

void loop() {

  char data;

  data=Serial.read();

  
   if(data=='6')
    {
        pos1=pos1+20;
        s1.write(pos1);
        Serial.println(pos1);
    }
    else if(data=='7')
    {
        pos1=pos1-20;
        s1.write(pos1);
        Serial.println(pos1);
    }
     else if(data=='8')
    {
        pos3=pos3+20;
        s2.write(pos3);
        Serial.println(pos3);
    }
     else if(data=='9')
    {
        pos3=pos3-20;
        s2.write(pos3);
        Serial.println(pos3);
    }
    
}

