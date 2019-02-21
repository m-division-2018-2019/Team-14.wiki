# GLASS BOX

![](https://github.com/m-division-2018-2019/Team-14/blob/master/muttu.PNG)




# Subsystem
1. Control unit
1. Motional unit
1. Picking unit
1. Placing unit


# Interaction table
## Subsystem 1
|Interaction|subsystem 2|subsystem 3|subsystem 4|
|-----------|-----------|-----------|-----------|
|energy|0|0|0|
|data|1|0|0|
|material|0|0|0|
|spatial|0|0|0|

Explanation: gesture in the form of signal data is transferred. 

## Subsystem 2
|Interaction|subsystem 1|subsystem 3|subsystem 4|
|-----------|-----------|-----------|-----------|
|energy|0|1|1|
|data|0|1|1|
|material|0|0|0|
|spatial|0|1|1|

Explanation: Electricity is transferred from subsystem 2 to subsystem 3 and subsystem 4. The received gesture data is converted into movements and sent to next subsystem. 

## Subsystem 3
|Interaction|subsystem 1|subsystem 2|subsystem 4|
|-----------|-----------|-----------|-----------|
|energy|0|0|0|
|data|0|1|0|
|material|0|0|0|
|spatial|0|0|0|

Explanation: The data received must be in sync with movement made by the robot. 

## Subsystem 3
|Interaction|subsystem 1|subsystem 2|subsystem 4|
|-----------|-----------|-----------|-----------|
|energy|0|0|0|
|data|0|0|1|
|material|0|0|0|
|spatial|0|0|0|

Explanation: The data received must be in sync with movement made by the robot. 
