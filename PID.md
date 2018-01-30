I don't think we can use the built in PID controlling 
If you are using PID to control a single motor, I would recommend using the built-in PID. If you are going to do PID controlled drive, for example, you may need to coordinate with multiple motors, then built-in PID may not be sufficient because it only knows about one motor. For example, let's say you decided to make the robot drive forward 5 ft. You calculated 5 ft is equivalent to say 10,000 encoder counts, you program the left motor encoder target to be 10,000 count and do the same to the right. Now, both motor controllers will try to achieve 10,000 encoder counts but it could be at different speeds (due to friction, weight distribution, motor differences... etc). So at the end, you sort of achieve 5 ft, but probably in an S-curve and ended up, drifting stopping left or right of the target. With PID library code, you can distribute power between the wheels to make sure it's travelling straight and more.

From FTC forum https://ftcforum.usfirst.org/forum/ftc-technology/android-studio/5838-pid-control
So we should probably implement our own code for the PID

Websites for PID:
https://ftc-tricks.com/dc-motors/ (Probably just 1 motor which is something we don't really want but still)
