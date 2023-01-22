# Welcome to the Projekt-DL wiki!

<br>

### Topic of the project: **Line Follower**

<br>

## Project Description:
This is Line Follower project, so this is a line-tracking robot (this robot tracks a black line). The line tracking was implemented by using the PID algorithm (which is used for regulation). In addition, this vehicle has an infrared remote control mode.
<br>
<br>
"The brain" of the entire vehicle is the **STM Nucleo-L053R8**.
The vehicle also has a second (additional) **Freescale KL05Z32** board, which is responsible for displaying the current driving mode on the display and lighting up the appropriate diodes.
<br>
<br>
Both boards communicate via pins - the STM sends a signal when an event occurs, and the KL performs appropriate actions depending on the received signal.
<br> <br> <br>

### Important Info about project:

The projects were done in 2 different IDEs:
<br>
•	Project **Line_Follower_PID** in _CubeIDE_
<br>
•	Project **Diody_proj** in _KeiluVision5_
<br>
<br>

## Milestones:

- simple block diagram

- detailed block diagram (including ports on microtontroler and periferials)

- assembling all components into one device

- programing microcontroler	 

- testing robot’s operation

- writing project’s documentation (Github wiki)


## Tasks:
* Making a (simple) flowchart 
  
* Making a block diagram (detailed)
   
* assemble all elements into one device 
  
* Programming the microcontroller   
   * Bump test of engines 
   * Voltage read on of photoresistors via ADC   
   * Implementation of the vehicle behavior algorithm   
   * Writing simple functions and header files for the robot 


## Functionality 
* Following line
* Controlling the vehicle with an infrared remote control 
* Use of the PID algorithm 
* Displaying driving mode
* Lighting LEDs diodes depending on the moving direction and the selected driving mode


## Parts: 

- NUCLEO-L053R8 – logical part (microcontroller) 

- L298N – engine controller 

- 2 x Mini engine MT78  

- Power supply 6 x 1,5V = 9V  batteries AA 

-  2 x photoresistors as a light sensors 

- wooden platform and two plastic wheels + one swivel wheel 

- small contact plate 

- Infrared receiver module 1838 - 38kHz - Iduino ST1089


**Additional parts:**
- Freescale KL05Z32 (board)
- LCD 2x16 Display + converter I2C LCM1602


<br>

### Encountered Difficulties:
In fact, the only difficulty was adjusting the speed at which the vehicle was moving and adjusting the sensitivity of the light sensors.
<br>
The vehicle is calibrated to trace a black line against a fairly light background.
