# **Welcome to the ECE484_Pinball_Machine moving obstacles wiki!**

### In this wiki page, you will find all information about how to build moving obstacles for a pinball machine.
### The Goal of this project is to build rotational, linear, stationary obstacles on for a pinball machine.
### This report contains the following elements:
> ### 1. Introduction of Servo Motor
> ### 2. Components
> ### 3. The Design 
> ### 4. Code
> ### 5. Demo Videos
> ### 6. Future Improvement
> ### 7. Reflection
> ### 8. Referrence


***
## 1. Introduction of Servo Motor
Using an Arduino to control a servo motor is a popular project for beginners and hobbyists due to its simplicity and wide range of applications. A servo motor is an actuator that allows for precise control of angular position, making it ideal for projects requiring accurate movements. To get started, connect the servo motor's signal wire to one of the Arduino's PWM-capable digital pins, typically pin 9. The power and ground wires should be connected to the Arduino's 5V and GND pins, respectively. The Arduino IDE includes a built-in Servo library, which simplifies the process of writing code to control the servo's position. By using commands such as myservo.write(angle);, you can set the servo to a specific angle. This setup is useful for a variety of projects, including robotic arms, remote-controlled vehicles, and automated systems. With just a few components and basic programming knowledge, you can create precise and interactive devices.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/b1a2ec30-778b-4e01-af28-06885459b43e)

Of course, it is possible to make the servo motor run just using C language instead of using Arduino IDE. However, to properly run the program on the Arduino, AVR toolchain are needed to be intalled first. For this project, Arduino code file and C language source code are all provided.




***
## 2. Components

* Arduino Uno * 1
* breadboard
* 10k ohm resistor * 4
* button * 4
* SG90 Servo motor * 2
* hook-up wires
* 9V battery * 1
* rubber bands * 2
* gear and racks * 1 pair
* double-sided adhesive tape/ glue
* small hook * 6



***
## 3. The Design
Strength of my design:
1. It is a seperate and independent system from other systems. Easy for maintainance.
2. The control logic is simple and efficient.
3. Power saving, 1 9V battery can be used for a long time.
4. Materials and components are easy to get. low cost.

Weakness of the design:
1. Relatively unstable physical connection. some parts may get loose for long use
2. There are some grooves on the board. They may stuck the ball.

> ### Arduino Connection
![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/935f0ce4-cbd8-41e9-a41d-325532c64d8f)

> ### Circuit Diagram
![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/c5df436e-f727-4db8-b331-5ebbcee3d459)

> ### Mechanical structure
The most important mechanial structure for this porject is gear and rack set. It is a very efficient way to convert rotational motion to linear motion.
For our machine, we will attach a gear to a servo motor's shaft. There is a rectangular plate on the rack and it is holding an obstacle. When the servo motor spins, the gear will rotate and the rack will move back and forth.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/abe452dc-010c-424b-8f35-fe49248c8892)

**The hook-rubber-bands structure:**
To make sure the gear can bit the rack fully. I used 2 hooks and 2 rubber bands to pull the servo motor down. This structure is optional if the better connection structure been used.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/7b5e671e-98a9-408e-ae1b-9e2576728bf5)


***
## 4. Code
The logic of the controlling is not complicated. Since there are 2 servo motors, it is necessary to create 2 servo objects using function `Myservo.attach(ServoPin)` of Servo library. The rotation obstacles can rotate from 0 degree to 180 degrees. The linear motion obstacle can move any distance from the center position. It depends on the size of the gear. The larger the gear, the longger the distance because the circumference of the gear is larger.

### The setup

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/958297da-764c-4056-ac55-95485d2f4e2b)


### rotation controlling

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/6cabb170-e2e5-4b92-940b-0c3d93d73c14)

There are 3 other same logic if-statements. So, 4 buttons control 2 servo motors to spin in both directions. 
If button is pressed, and the pose of the servo motor is between 0 - 180 degree. The angle will increase 2 degrees(can be modified).
If the button is out of the range, it will stay at 0 degree or 180 degree.
 

***
## 5. Demo Videos
Up-side of the board: [video1](https://www.youtube.com/shorts/B_pMbELaD6g?feature=share)

Down-side of the board: [video2](https://www.youtube.com/watch?v=gnFavA0sfAg)


***
## 6. Future improvement
* The linking of the servo motors to the pinball machine board can be improved. The servo motors are attached under the board by double-sided adhesive tapes. 
* The linear moving obstacle can be upgraded. The motion is not very smooth. So, if the suspension structure can be can upgrade to slide rail, the friction would be smaller and the linear motion would be smoother.
* 3-D printing would be a good choice to build a box to protect and fix the whole system.
* jump wires are annoying. So, instead of have wires to connect the controller and the board, we can use Bluetooth module to establish connection.


***
## 7. Reflection
By doing this small project. It would be nice to know how to use 3-D printer. If I know how to use it, I will have a better design to wrap everything up.
So I will definitely add that to my skill set. I also learned that there are so many things need to be consider carefully even the project is relatively small. But the most important is to start the project as long as you are inspired. The hook-and-rubber-band design is my favorite and I did not come up with it at the beginning of the project. While I was trying to make the linear motion obstacles move, I found that I cannot make the gear and rack to bite fully. It trapped me for a long time. Then I came up with using rubber bands to pull the motor as close as possible to the rack. 

 
***
## 8. Reference
[Arduino buttons](https://docs.arduino.cc/built-in-examples/digital/Button/)

[Arduino Servo Motor](https://docs.arduino.cc/learn/electronics/servo-motors/)

[Arduino Servo](https://www.arduino.cc/reference/en/libraries/servo/)

[gear and rack set](https://cogmatic.com/rack-and-pinion-gear-sets/)