Note: name proposal are currently being defined. 
For the plugin libraries names (defined here: https://github.com/EnricoMingo/gazebo_yarp_plugins/blob/master/CMakeLists.txt ):
 *  yarp_gazebo        -> gazebo_yarp_controlboard
 *  fakebotFTsensor -> gazebo_yarp_forcetorque
 *  fakebotIMUplugin -> gazebo_yarp_imu

For the gazebo plugins class names:
 * coman_yarp_gazebo_plugin  -> GazeboYarpControlBoardPlugin
 * FakebotForceTorquePlugin    -> GazeboYarpForceTorquePlugin
 * fakebotIMUplugin                      -> GazeboYarpIMUPlugin

For the yarp devices class names:
 * coman -> GazeboYarpControlBoardDeviceDriver
 * fakebotFTsensor -> GazeboYarpForceTorqueDeviceDriver
 * (the gazebo yarp imu plugin does not create a proper yarp device driver, but if it will the name could be GazeboYarpIMUDeviceDriver).