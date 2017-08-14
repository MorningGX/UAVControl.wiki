Welcome to the UAVControl wiki!

1. set environment variables 

`cd <Firmware_clone>`

`source Tools/setup_gazebo.bash $(pwd) $(pwd)/build_posix_sitl_lpe`

2.  

`cd <Firmware_clone>`

`no_sim=1 make posix_sitl_lpe gazebo`

3. 

roslaunch gazebo_ros empty_world.launch world_name:=$(pwd)/Tools/sitl_gazebo/worlds/iris.world
roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"

4.

rosrun mavros_offboard offboard_node 