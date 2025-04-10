# Lab 9 - Take Control: The PID Feedback Controller
***
### By: Will Faulkner and Lauren Lanham
### April 9, 2025
***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; This lab focuses on implementing a control system using Arduino to maintain a robot at a specified distance from an object by utilizing a proportional-integral-derivative (PID) controller. The system uses an ultrasonic distance module as the sensor and car motors as the actuators, with the PID algorithm to minimize the error between the desired distance (setpoint) and the actual measurement. Students will install the PID_v2 library in Arduino IDE, modify the robot's code to include PID functionalities, and test the controller's effectiveness in achieving accurate distance control. The exercise also requires tuning the PID parameters (Kp, Ki, Kd) and writing functions to adjust the robot’s movement based on sensor measurements and the PID output, ensuring the robot maintains a manually set distance from a wall. The lab incorporates real-world engineering principles and challenges in creating an effective PID-controlled system. 

## Materials
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor Driver
* Battery pack with 4 AA batteries

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; 

## Testing Equipment
* A Computer running Arduino IDE, and Chrome Browser
* Test object like a box or wall 

## Testing Procedures
&nbsp;&nbsp;&nbsp;&nbsp; 

## Test Results 
&nbsp;&nbsp;&nbsp;&nbsp; After creating the first code for this lab, we evaluated the outputs in our serial port. We made sure that as we moved the measurement value changed and the output value also changed. After a few attempts at adjusting values and fixing errors in our codes, we were successful in this part. More about why we wanted to make sure these values changed can be found in the discussion section. After verifying our ultrasonic sensor and PID were both working with our code, we wanted to use the output value to drive our motors forward or backward to maintain a distance from an object. While running this code there we several challenges we had to deal with like the adjustment of Kp, Ki, or Kd to fine-tune our RC. More about these variables and how we fine-tuned our RC can be found in the discussion. 


## Discussions

## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, this lab provided hands-on experience in implementing and tuning a proportional-integral-derivative (PID) control system using an Arduino microcontroller, ultrasonic sensor, and motorized car. By integrating the PID_v2 library and coding the control logic, students explored the practical application of control theory in achieving precise distance regulation. The process of parameter tuning (Kp, Ki, Kd) and testing the robot’s responsiveness to environmental changes highlighted the challenges and importance of system optimization in engineering. This exercise not only deepened our understanding of PID controllers but also showcased their versatility and relevance across industries, equipping students with valuable skills for future technological endeavors. 
