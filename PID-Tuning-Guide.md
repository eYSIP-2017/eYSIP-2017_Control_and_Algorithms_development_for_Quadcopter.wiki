## What is a PID Controller?
A quadcopter is an unstable machine. It requires constant corrections to keep is stable in the air. This is done with the help of a PID control loop. When quadcopter does not fly like you hoped, you will hear: “Tune your PIDs“.  Nice. But what exactly is PID? PID stands for Proportional, Integral, Derivative. Wikipedia provides enough of long and boring theory. If it’s TL;DR, here is a short summary:

- PID controller measures error of current output and desired output,
- This error is processed separately by P, I and D modules,
- Then, output of each module is multiplied by it’s coefficient (Kp, Ki, Kd) and added all together as an controllers output,
- Controller can be tuned by changing Kp, Ki and Kd values,
- In a quadcopter, there is separate controller for each axis (roll, pitch, yaw) working based on rotation speed provided by gyros. This is called and “inner loop”.
- Some flight modes adds “outer loop” with separate PID controller that is translating user input into values used by “inner loop”. Outer loop is much less important than inner loop and usually there is not need to tune it,
- Flight modes like Attitude, Angle, Horizon (all with self leveling) are using both outer and inner loop,
- Flight modes like Rate, Acro and using only inner loop,
- When speaking on PID tuning, in 99% of cases we will be talking about tuning the “inner loop”,
- Inner loop tuning should be done only in Rate/Acro flight modes (no self leveling) and avoid complex outer-inner loop interactions.

Now, the only thing that is missing, is an explanation why there are 3 PID modules and what they are responsible for.

**Proportional (P)** is working on current error. This is simple: “input says that we should not rotate, but gyro tells me we are rotating left. That means, that motors on the left are not giving enough thrust and we should increase their rotation speed. To do this, I will multiply input error by Ki and I am done.”.

**Integral (I)** is working on past errors. “Gyro says we are rotating left, but I do not care very much about that. My memory says that until now we were mostly rotating right. Probably because right side is heavier, or motors are weaker. And according to my knowledge motors on the right should still have more rotation speed than those on the left.”. This is very important to remember: I is responsible for things like uneven weight distribution, wind compensation, slow drift. Not current stick input.

**Derivative (D)** is working on future error. “Gyro says we are rotating left with a speed of 10 deg per second. Last time we checked we were not rotating at all. That means, that comparing to last check, our rotation speed increased by 10 deg/s. Next time, we will be rotating 20 deg/s and we should not be rotating. That requires a big correction”. But D is very imprecise. Predicting future is not easy. That means, that D is wrong very very often and Kd should be kept low not to implement too much error and noise to the output. But because it can predict future, it is very useful in the finishing sequence on movement. It can look like this: “Gyro says we should be rotating right with a speed of 20 deg/s. Right now we are rotating  with a speed of 17 deg/s and previously with a speed of 9 deg/s. That gives us acceleration of 8 deg/s and in the next iteration we will be doing 25 deg/s. That will be too fast, we should start breaking right now, even that we did not reached our target.”. In other words: D adds smoothness. Without it movement would be robotic and shaky. But too much D would also make everything shakes because of noise.

PID tuning is all about finding optimal balance between Kp, Ki and Kd. Too much, or not enough of one of them and whole machine will be either “drunk” or too snappy and shaking like crazy. To make that harder, there is no single “good” PID tune. Slightly different weight distribution or center of weight shifted back can require a little different PIDs.

## PID Tuning
1. Start with weight balance. Center of gravity should be as close as possible to point of thrust. Simple procedure looks like this:
    1. For pitch and roll axis find a line that crosses the frame between two point lying in the middle between motors opposing this line.
    2. Try to lift the quadcopter using two fingers catching centerplate where line crosses it.
    3. If frame tilts forward, move some weight (usually battery) back, if frame tilts left, move some weight right, and so on.
    4. This does not have to perfect, but the closer you will get, the better flight performance you will have.

2. Tune roll and pitch separately. Ignore yaw for now, this can be tuned much later.

3. Tuning has to be done in Acro/Rate mode, without self leveling.

4. Start with default PID gains. In most cases they are good enough for hover. If drone is able to take off and does not wobble on its own, you are good to go. If it is sluggish, wobbles, tilts on its own, increase P gain in 20% steps until it is hovering without much trouble. Remember, we are not tuning P yet. We just want it to be flyable.

5. Throttle up and do a fast ascend for few meters. Then cut throttle to about 25% and descend fast. Observe what is happening to a drone. Three things can happen:
    1. If drone is unable to keep attitude and tilts is any directions, I gain on this axis is too low. Increase I gain and repeat experiment.
    2. If drone keeps attitude, but wobbles on descend, I gain is too high. Decrease I gain and repeat.
    3. Try to keep I gain lower than higher. That means you should concentrate on finding a spot closer to a point where the quadcopter is unable to keep attitude that to the point where wobble appears.
    4. If the quadcopter keeps attitude and does not wobbles on descend, I gain is tuned.

6. Confirm I-gain tune by doing forward-backward and left-right fast flights. If quadcopter is able to keep angles, does not slowly drift or slowly wobbles during braking, congratulations, you tuned I-gain for smooth flying!

Reference Source: 
1. [Dziku, December 2015, What is PID controller?](https://quadmeup.com/what-is-pid-controller/)
2. [Dziku, July 2016, How to tune PID I-term on a Quadcopter](https://quadmeup.com/how-to-tune-pid-i-term-on-a-quadcopter/)