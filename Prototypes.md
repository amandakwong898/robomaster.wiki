## Prototypes using the RoboMaster S1 and the official app is found in the [/prototypes/](https://github.com/amandakwong898/robomaster/tree/main/prototypes) directory. Below is a brief description of the prototypes and their associated function:

### [Object distance detection](https://github.com/amandakwong898/robomaster/blob/main/prototypes/move_to_target_prototype.py)
The RoboMaster is able to detect how far away an object is in millimeters by using the focal length of its camera and the height of the target’s bounding box in millimeters. A helper function converts the height of the target’s bounding box in pixels to millimeters using the DPI resolution of the RoboMaster’s camera.

### [Movement patterns](https://github.com/amandakwong898/robomaster/blob/main/prototypes/movement_patterns_prototype.py)
The RoboMaster is able to move in four specific movement patterns (circle, X-, cross-, and square-shaped).

### [Blaster fire](https://github.com/amandakwong898/robomaster/blob/main/prototypes/detect_and_fire_prototype.py)
The RoboMaster is able to fire laser beams once a human is detected.

### [Turning left/right clap detection](https://github.com/SanjanaNakhwa/robomaster/tree/dd99bef8523c9680b95b0bc9d462f3f7ccdad48f/prototypes)
After the RoboMaster S1 detects 2 claps, it will move its gimbal to right by 90 degrees (and with chassis follow mode we can completely turn the RoboMaster to right after it detects 2 claps). Likewise, if the RoboMaster detects 3 claps, it will turn left by 90 degrees.

### [Fire when robot is detected](https://github.com/Chirag005/robomaster/blob/main/prototypes/Fire-RobotDetection.py)
The Robomaster S1's gimbal is first set to wake mode, enabling robot identification and clapping. The gimble switches to red and begins to detect another Robomaster S1 in front when the Robomaster S1 hears two claps. The Robomaster S1 fires four times if it detects another robot; else, it will emit a C-sharp sound.

