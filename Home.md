Welcome to the Twipe2 Wiki. This repository contains the source code for a two wheeled inverted pendulum style robot. This platform is a continuation of the [Twipe Robot](https://github.com/va3wam/TWIPe/wiki) test platform. 

## Robot Goals
- Continue with 2 wheel inverted pendulum form factor
- Better performance (more robust balancing)
- More capabilities (More environment awareness & navigation)
- Improve software design
- Develop test cases for each code module
- Make assembly kit
- Well documented assembly instructions
- More through design phase output (target weight, target torque, target ground speed, proper model)
- Have 2 sets of tools and Robot Chassis for parallel play

## Software Goals
- Maybe model in Matlab or equivalent
- More modular code architecture
- Unit tests for all modules
- Evaluate RTOS
- Real-time switchable debug messages
- All messages switchable to either local console or remote console
- Consistent remote command set
- Continue with MQTT
- Internals documentation for developers and users
- Evaluate alternate balancing approaches (PID, LQR, SMC, SSR – see https://github.com/va3wam/TWIPe/wiki/Balancing-Methods)

## Hardware Goals
- Lighter overall weight
- Known COM
- Easier to take apart and put back together
- Less chance to mess up wire harness (get them backwards etc)
- Quick change battery as backpack
- Better connectors
- Use M3 Allan-key screws for everything
- Reassess components, no need for USB cable off dev board for ESP32
- Closed loop motors to know what wheels do vs what we asked them to do
- Some ability to sense ground speed
- Collision detection
- Monitor battery level
- Monitor motor current draw?
- IMU solidly mounted and easily re-oriented 
- Buttons that are easy to access but do not get in the way when the robot is falling
- Robot can fall without taking  damage
- High traction wheels
- More test points in circuit

## Github Goals/Dev process Goals
- Automatic testing when submitting code to repo
- Use release process
- Use Wiki for device details
- Use Projects to manage tasks etc
- Troubleshooting guide
