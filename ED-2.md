## Task 2.1:Problem definition

Design a pick and place gesture controlled robotic arm which should pick and dispense objects.The bot should be agile(fast and quick responsive),stable(not topple) and should be able to work continuously for 3 hours. The robot should be operable on flat surfaces and cost should not exceed Rs.5000.Construction and testing should be completed with in 3 months.The bot should hold the objects firmly and can lift the object with the dimensions of the range (3 * 3 * 3)cu.cm to (5 * 5 * 5)cu.cm.It can move in different directions as indicated by gestures. It should be able to pick and place 1 object/min.

## Task 2.2:List the inputs,outputs of the system and represent black box model.

|Inputs|outputs|
|------|-------|
|1)Electricity|1)Movement and vibration of parts|
|2)Gesture|2)Pick and Place|

![](https://github.com/m-division-2018-2019/Team-14/blob/master/Capture.PNG)

## Task 2.3 List the functions of system.
## Functions :
1) The Bot pick and place the 1 object/min.
2) The Bot should move in different directions.
3) The Bot should be in sync with the user by responding to his actions.

## Glass Box Representation
1).The Bot pick and place the 1 object/min.
  1.  accepting the gestures of the hand 
1.    pick the object from a place 
1.    the locomotives of the robot should be quick by stepper motor and gear drive
1.    place the object in other place

2) The Bot should move in different directions.
  1.  moving our hand to right the bot should move right.
1.    moving our hand to left the bot should move left.
1.    moving our hand to forward the bot should move forward.
1.    moving our hand to backward the bot should move backward.
1.    by rolling our hand the bot should should rotate. 
  
3) The Bot should be in sync with the user by responding to his actions.
 1.  the sensor used in the robot used quickly accepts the data(gestures)
1.   react to the movements in the order of milliseconds.


## Task 2.4: Complete the morphological chart by exploring the other alternative means of achieving the functions.

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|--------|------|------|------|------|
|1)|Gesture|Hand|Mobile|Fingers|Voice|
|2)|Pick and Place|Gesture|Robotic Arms|Actuators||
|3)|Communication|IR Sensor|Bluetooth|Voice Recognition|Transmitter|
|4)|Movement|Actuators|Gestures|Conveyor Belt|Rollers|