Note: name proposal are being updated based on feedback.

## Plugin libraries names
 (defined here: https://github.com/EnricoMingo/gazebo_yarp_plugins/blob/master/CMakeLists.txt ):
 *  yarp_gazebo        -> gazebo_yarp_controlboard
 *  fakebotFTsensor -> gazebo_yarp_forcetorque
 *  fakebotIMUplugin -> gazebo_yarp_imu

## Gazebo plugins class names:
### Short names (Mirko) proposal
 * coman_yarp_gazebo_plugin  -> GazeboYarpControlBoard
 * FakebotForceTorquePlugin    -> GazeboYarpForceTorque
 * fakebotIMUplugin                      -> GazeboYarpIMU

### Long names (Enrico) proposal
 * coman_yarp_gazebo_plugin  -> GazeboYarpControlBoardPlugin
 * FakebotForceTorquePlugin    -> GazeboYarpForceTorquePlugin
 * fakebotIMUplugin                      -> GazeboYarpIMUPlugin

## Yarp drivers class names:
 * coman -> GazeboYarpControlBoardDriver
 * fakebotFTsensor -> GazeboYarpForceTorqueDriver
 * (the gazebo yarp imu plugin does not create a proper yarp device driver, but if it will the name could be GazeboYarpIMUDriver).

## Yarp device factory names:
 * coman -> gazebo_controlboard
 * fakebotFTsensor -> gazebo_forcetorque
 * (not existing) -> gazebo_imu