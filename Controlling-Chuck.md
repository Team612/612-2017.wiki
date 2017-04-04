## Controls

### Driver (port 0)

- Tank Drive: "Joe Mode" (hard default) 

- ~Halo Drive: "Ben Mode"~

- Cancel auto align: move either stick

- Shift up: left bumper

- Shift down: right bumper

- Toggle LEDs: x

- Toggle LED color: y

- Toggle Hopper Flap: a

### Gunner (port 1)

- Auto align left: x

- Auto align right: b

- Cancel auto align: y

- Toggle active gear mechanism: right bumper

- Intake: right trigger

- Reverse intake: right trigger + left bumper

- Shoot: a

- Rev shooter: a + left stick (y)

- Climb: right stick (y)

## Even Smarter Dashboard

Even Smarter Dashboard is a key UI component for controlling and debugging Chuck

### From driver station

- After the driver station is connected, run the "Modified Driver Station" script on the desktop

### Manual start up

- Connect to chuck

- Windows: `py -3 -m pynetworktables2js`; `npm start`

- Unix: `python3 -m pynetworktables2js`; `npm start`

- Robot simulator is located in the test folder `test\robotsim.py`

### Panel Descriptions

*Header Content*

- Light/Dark Theme

- Robot status (connected or disconnected)

- Drive mode

*Home*

- Toggle Debug mode (will enable a systems check when teleop is initialized)

- ~Enable Controller Dampening - set drive multiplier to 1/2~

- Camera output from Jetson and/or roboRIO

*Network*

- Brief all networktables active on robot connection

- Use to check if autonomous mode has actually been selected

*Autonomous*

- Alliance color - All drive modes are recorded from the red alliance perspective. Blue inverts the autonomous playback

- Autonomous mode - Choose the autonomous mode, or none


*Live charts*

- Graphs all numerical and boolean values on SmartDashboard

- Set tick rate (1 - 750)

*Diagnostics*

- Battery level

- Check websocket connections

- ~Brownout detection~