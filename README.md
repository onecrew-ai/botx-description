# ProjectX

### bot_description

- launch:
    - `rsp.launch.py`: Launchfile for launching `robot_state_publisher`
    Parameters:
        - mode
        - description_file
    - `view.launch.py`: Launches `rsp.launch.py` with `RViz2` and `joint_state_publisher` for viewing the robot

- models:
    - include:
        - `camera.xacro`
        - `caster.xacro`
        - `chassis.xacro`
        - `imu.xacro`
        - `lidar.xacro`
        - `wheel.xacro`
    - `core.xacro`: Defines a macro for physical parameters of the robot
    - `robot.urdf.xacro`: Implements the `robot_description` macro for visualization

- src:
    - `cmd_vel_parser.cpp`: Transforms commands from `/cmd_vel` topic to command velocities for each wheel

- worlds:
    - `empty_world.sdf`: Defines an empty world for testing the robot