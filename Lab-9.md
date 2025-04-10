# Lab 9 - Take Control: The PID Feedback Controller
***
### By: Will Faulkner and Lauren Lanham
### April 9, 2025
***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; This lab focuses on implementing a control system using Arduino to maintain a robot at a specified distance from an object by utilizing a proportional-integral-derivative (PID) controller. The system uses an ultrasonic distance module as the sensor and car motors as the actuators, with the PID algorithm to minimize the error between the desired distance (setpoint) and the actual measurement. Students will install the PID_v2 library in Arduino IDE, modify the robot's code to include PID functionalities, and test the controller's effectiveness in achieving accurate distance control. The exercise also requires tuning the PID parameters (Kp, Ki, Kd) and writing functions to adjust the robot’s movement based on sensor measurements and the PID output, ensuring the robot maintains a manually set distance from an object. The lab incorporates real-world engineering principles and challenges in creating an effective PID-controlled system. 

## Materials
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor Driver
* Battery pack with 4 AA batteries

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; The RC car used in this lab is the same car that we have been using. Please refer to lab eight manual if you disassembled the RC car.   

## Testing Equipment
* A Computer running Arduino IDE, and Chrome Browser
* Test object like a box or wall 

## Testing Procedures
&nbsp;&nbsp;&nbsp;&nbsp; Once you have assembled your RC car, open Arduino IDE on your computer. Then open the library manager and search for “PID_V2.” Install the newest library. Next, open your code from Lab 8. You need to modify this code to implement PID control. Figure 1 shows the code we added. Start by including the PID library that we installed **(#include <PID_V2.h>)**. Then, you must define your measurement, setpoint, output, Kp, Ki, and Kd variables as type double. Before the setup function in your code, create the PID instances **(PID myPID (&measurement, &output, &setpoint, Kp, Ki, kD, DIRECT)**. Within the setup, initialize the PID **(myPID.SetTunings(Kp, Ki, Kd); myPID.SetMode(AUTOMATIC))**. During the loop function, run the PID after getting the distance from the ultrasonic sensor **(myPID.Compute())**. Lastly, write the measurement, output, and setpoint values to the serial port. Verify that the code works and solve any errors that you might get. Figure 2 shows the code we wrote to complete this step. This completes part 1 of this lab. The next part of the lab is to have your robot keep a specific distance from an object. Start by writing a function that tells the robot to move forward or backward based on the distance. You are going to need to use a map function to change the assigned value from 0 and 255 to –255 and 255 **(map(variable, minValue, maxValue, newminValue, newmaxValue))**. Figure 3 shows the code we added to allow the PID to control our motors. To fine-tune the system, you can modify the values of Kp, Ki, and Kd in order to get a proper reaction to an object. More about this can be found in the discussion. 

<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab9/blob/main/L9EE.png"  
alt=" Initial Arduino IDE changes to make PID work">  
<figcaption> <h6> Figure 1. An image of the initial code that was added to initialize the PID into our system. </figcaption>  
</figure>  
</p>  

<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab9/blob/main/L9P1E.png"  
alt=" Code changes for Lab 9 Part 1">  
<figcaption> <h6> Figure 2. The code that was added to our Arduino IDE code for us to verify our PID was working properly in part 1 of this lab. </figcaption>  
</figure>  
</p>  

<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab9/blob/main/L9P2E.png"  
alt=" Code changes for Lab 9 Part 2">  
<figcaption> <h6> Figure 3. The code that was added in part 2 of this lab that allowed the PID to control the D.C. motors on our RC car. </figcaption>  
</figure>  
</p>  

## Test Results 
&nbsp;&nbsp;&nbsp;&nbsp; After creating the first code for this lab, we evaluated the outputs in our serial port. We made sure that as we moved the measurement value changed and the output value also changed. After a few attempts at adjusting values and fixing errors in our codes, we were successful in this part. More about why we wanted to make sure these values changed can be found in the discussion section. After verifying our ultrasonic sensor and PID were both working with our code, we wanted to use the output value to drive our motors forward or backward to maintain a distance from an object. While running this code there we several challenges we had to deal with like the adjustment of Kp, Ki, or Kd to fine-tune our RC. More about these variables and how we fine-tuned our RC can be found in the discussion. 

## Discussions
### Part 1 – PID Use 
&nbsp;&nbsp;&nbsp;&nbsp;As mentioned in the test results, while working with Part One of this lab we closely monitored our serial port to ensure that our measurement value and output value changed as we moved the RC car and to understand how a PID works. A PID works by calculating the difference between a setpoint and a measured value. This difference is referred to as error. After calculating our error, the error is fed into the three blocks of a PID: an amplifier, an integrator, and a differentiator. The error is multiplied by each of these values, where the values are then summed together. This output is then fed to an actuator that does a function where after a measurement is taken again (Jarro, Lab 9 – Take Control: The PID Feedback Controller). See Figure 4 for the block diagram. Specifically, in part 1 we wanted to make sure that when we moved the car, the measurement value changed, and the output value also changed. Once we had everything set correctly, we moved on to part 2 of the lab, where we used the output variable to drive our D.C. motors.  

### Part 2 – Keep Your Distance 
&nbsp;&nbsp;&nbsp;&nbsp;Using our code from the first part of the lab, we wanted to take our output values to drive our RC car forward or backward to get our car to the setpoint. A PID completes a continuous loop where measurements are constantly taken, compared to a setpoint to determine an error that is manipulated using Kp, Ki, and Kd then summed together and output to an actuator to adjust the measurement value to get the error to 0. This is referred to as a feedback loop. Kp is the proportional error term, Ki is the integral error term, and Kd is the derivative error term.  This was simple to code, but not easy to tune. What do we mean by tuning? We noticed that initially, if we set Kp, Ki, and Kd all to 1, then the RC car reacted rather slowly to an obstacle. This is not what we want. We want to be able to react in a quick and controlled manner to an obstacle to avoid collisions with the obstacle. Cranking up our Kp, Ki, and Kd values also wasn’t a very smart solution as this caused our RC to overreact, which is also not something you want, especially in real life. Say for example you were driving down I-64 to Louisville from Lexington, and you started to go up a hill which caused your car to slow down. As you're driving, you have cruise control set to 70 mph. A slow reaction to the decrease in speed would result in your car losing lots of momentum traveling up the hill. It also might result in some angry drivers if you’re driving too slowly! If your reaction is set too quickly, we have a power surge and will probably shift down a few gears to get back up to 70 mph. However, because this was done quickly you will overshoot the intended speed and will be going way over the speed limit and risk getting pulled over for speeding. Even worse you might blow up your engine! In this lab, we worked to fine-tune our Kp, Ki, and Kd values to have the perfect smooth reaction to an object, just like how your car reacts when you are driving with cruise control! 

<figure>  
<p align="left">  
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab9/blob/main/Lab%209.png"  
alt=" Block Diagram of PID">  
<figcaption> <h6> Figure 4. The block diagram of a PID works in a feedback loop. Provided from the lab manual for Lab 9- Take Control: The PID Feedback Controller. </figcaption>  
</figure>  
</p>  

## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, this lab provided hands-on experience in implementing and tuning a proportional-integral-derivative (PID) control system using an Arduino microcontroller, ultrasonic sensor, and motorized car. By integrating the PID_v2 library and coding the control logic, students explored the practical application of control theory in achieving precise distance regulation. The process of parameter tuning (Kp, Ki, Kd) and testing the robot’s responsiveness to environmental changes highlighted the challenges and importance of system optimization in engineering. This exercise not only deepened our understanding of PID controllers but also showcased their versatility and relevance across industries, equipping students with valuable skills for future technological endeavors. 
