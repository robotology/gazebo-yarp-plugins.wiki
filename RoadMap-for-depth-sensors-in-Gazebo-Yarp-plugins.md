This page describe the roadmap for development of depth sensors inside Gazebo Plugins, namely depthCamera. kinect like device and laser scanner.

Steps:

1. define a YARP standard for depth data  (first agreement was to use meters, data type float32 or double), see https://github.com/robotology/yarp/issues/643
2. define a YARP standard for skeleton for kinect-like devices
3. define a YARP interface using defined data types
4. implementation of abstract wrapper/client for those sensors, removing dependency from specific libraries or HW vendor we currently have
5. complete current depth Camera sensor to use the newly created wrapper to broadcast data.
6. Implementation of laser-scanner and kinect-like sensors comply with standard and using correct generic wrapper.


For each sensor a gihub issue will follow the development and relative comments:
Depth camera: https://github.com/robotology/gazebo-yarp-plugins/issues/100
Laser Scanner: https://github.com/robotology/gazebo-yarp-plugins/issues/101
Kinect-like: to be opened



