1. Start with weight balance. Center of gravity should be as close as possible to point of thrust. Simple procedure looks like this:
1. For pitch and roll axis find a line that crosses the frame between two point lying in the middle between motors opposing this line.
2. Try to lift the quadcopter using two fingers catching centerplate where line crosses it.
3. If frame tilts forward, move some weight (usually battery) back, if frame tilts left, move some weight right, and so on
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