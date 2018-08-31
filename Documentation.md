# DeadReckoning-library
This library uses dead reckoning on a differential drive Arduino robot with encoders to estimate the position of the robot real time.

The main limiation is that this library only uses wheel encoder data and assumes no wheel slipage. 
It is useful in scenarious where wheel slipage is unlikely such as a robot toy moving on a hard surface.

For more information on dead reckoning using encoders:
https://www.cs.cmu.edu/afs/cs.cmu.edu/academic/class/16311/www/s07/labs/NXTLabs/Lab%203.html

Example code:  
https://github.com/jaean123/DeadReckoning-library/blob/master/examples/dead-reckoning-basic/dead-reckoning-basic.ino

# DeadReckoner class
__```DeadReckoner(volatile unsigned long *leftTicks, volatile unsigned long *rightTicks, int ticksPerRev, double radius, double length)```__
* Future update: when overflow is detected for left and right encoder count, library takes corrective action automatically by taking into account the previous left and right encoder counts.
* leftTicks: Pointer to total number of encoder ticks for left wheel.
* rightTicks: Pointer to total number of encoder ticks for right wheel. 
* ticksPerRev: Number of encoder ticks per revolution of wheel.
* radius: Radius of the wheel.
* length: length from the center of the left wheel to the right wheel.

__```void computePosition()```__ - Compute the estimates of angular velocity of wheels and position of robot.  

__```double getX()```__ - Returns the x coordinate of the latest position estimate.  

__```double getY()```__ - Returns the y coordinate of the latest position estimate.  

__```double getWl()```__ - Returns the latest angular velocity of the left wheel.  

__```double getWr()```__ - Returns the latest angular velocity of the right wheel.  

__```double getTheta()```__ - Returns the latest orientation angle estimate. Theta is measured from the x-axis to the center of the robot. Theta is  taken to be zero before the robot starts moving. 

![diagram](https://raw.githubusercontent.com/jaean123/DeadReckoning-library/master/diagram.png)