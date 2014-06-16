<!--
**Note: this documentation applies only to gazebo_yarp_plugins >= 0.2.0 (i.e. current development branch)**
-->
To expose sensors and actuators of your gazebo model as Yarp devices, you should before have an SDF model of your robots. 

You can read more about how to create an SDF model (for example converting an URDF model) in [Gazebo documentation](http://gazebosim.org/wiki/Tutorials#Building_a_Robot_With_SDF).

Once you have an SDF model of your robot, it is possible to use gazebo_yarp_plugins embedding appropriate tags in the SDF file.

# Controlboard
In Yarp the [controlboard devices](http://wiki.icub.org/yarpdoc/group__dev__iface__motor.html) are used both to expose joint or motor level sensors (such as encoders) and to encapsulate low-level control capabilities (such as joint-level position, velocity or torque control). 

To add a gazebo_yarp_controlboard plugin to your SDF model, just add an appropriate plugin tag as a child of the <model> tag. Let us see for example how the plugin for the torso's control board is added in the iCub SDF model:
```xml
<sdf version='1.4'>
  <model name='iCub'>
    
    ...usual sdf content...
    
    <plugin name="controlboard_torso" filename="libgazebo_yarp_controlboard.so">
        <yarpConfigurationFile>model://icub/conf/gazebo_icub_torso.ini</yarpConfigurationFile>
    </plugin> 

  </model>
</sdf>
```
The yarpConfigurationFile tag specifies a [Gazebo URI](http://gazebosim.org/wiki/Uri) that contains the information used to instantiate the device. For this example you can check the [gazebo_icub_torso.ini](https://github.com/traversaro/icub_gazebo/blob/master/icub/conf/gazebo_icub_torso.ini) file. The jointNames option specifies the names of the Gazebo model joints that are controlled by the controlboard (in this case the three joints torso_yaw, torso_roll and torso_pitch).  

## Setting Initial Configuration for a Kinematic Chain:
An optional tag of the gazebo_yarp_controlboard plugin is:
```
<initialConfiguration></initialConfiguration>
```
which can be used to set an initial configuration for a particular controlboard. 

Supposing that you want to set the initial configuration for iCub's torso, you can write something like:
```
  <plugin name="controlboard_torso" filename="libgazebo_yarp_controlboard.so">
        <yarpConfigurationFile>model://icub/conf/gazebo_icub_torso.ini</yarpConfigurationFile>
        <initialConfiguration>0.10 0.0 -0.10</initialConfiguration>
  </plugin> 
```
Notice that the initial values are specified in Radians.

<!--
# Force-Torque sensor
In Yarp the 6-Axis Force-Torque sensors are exposed using the [generic sensor interfaces for analog sensors](http://wiki.icub.org/yarpdoc/group__dev__iface__other.html). 

# Inertial Measurement Unit
In Yarp the IMU sensors are exposed using [generic sensor interfaces for analog sensors](http://wiki.icub.org/yarpdoc/group__dev__iface__other.html).

If you an existing IMU sensor in your SDF model (specified by an appropriate [sensor and imu tags](http://gazebosim.org/sdf/dev.html#imu299) you can add to it a gazebo_yarp_imu. 
For example the IMU in iCub head is added as:
-->
