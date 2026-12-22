# RBE-3002-template
Welcome to RBE 3002! Clone this repository into the `src` folder of your ROS 2 workspace.

#### A Few Tips:
- Always build in your workspace root (i.e. `~/ros2_ws`) using `colcon build --symlink-install`
    - source it using `source install/setup.bash`
- Make your nodes executable with `chmod +x` before running them
- **Never** install anything on a TurtleBot! They are set up for you.
- `killall ruby` can be used to get rid of unwanted gazebo sim processes
- Make use of the `ros2` CLI for debugging

## Exploration followed by kidnapped-robot recovery

Build from the workspace root and source the result in each terminal:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
```

1. Start Gazebo in its own terminal and leave it running through both stages:

   ```bash
   export TURTLEBOT3_MODEL=burger
   ros2 launch rbe3002_sim small_field.launch.py
   # Or: ros2 launch rbe3002_sim big_field.launch.py
   ```

2. In another terminal, run exploration with an explicit map output prefix:

   ```bash
   ros2 launch exploration exploration_sim.launch.py
   ```

   Wait for the map save message and for the robot to go back to original position and then execute the terminal

3. Move/teleport the robot to another free location in the same Gazebo world
   without restarting the simulation. Launch recovery using the saved YAML:

   ```bash
   ros2 launch recovery recovery_sim.launch.py
   ```

Recovery uses one AMCL node and one parameter file:
`recovery/config/amcl_params.yaml`. There is no timed phase or profile switch.
AMCL adapts its particle count between 500 and 10,000. Before convergence it
matches all sampled beams; afterward it can skip outliers. Lower `alpha1`–`alpha4`
keep the motion prediction closer to the previous estimate advanced by odometry.
These values describe motion noise, rather than a direct previous-pose weight.

The manager requests global localization once at startup; use
`global_localization:=false` to initialize with RViz's **2D Pose Estimate** instead.
The `amcl_recovery.py` helper requests stationary scan updates once per ROS second.
Initial RViz goals are rejected until the pose covariance meets the thresholds
in the same YAML file and `/recovery/status` reports `READY`. Low uncertainty
alone does not prove the chosen pose is correct in a symmetric map: check the
laser/map alignment before sending the destination.

The recovery RViz **Filtered Laser** display uses `/recovery/scan_points`, a
point-cloud snapshot of `/scan_filtered` at its header timestamp. This avoids
future-transform errors with the HLDS driver, which stamps a completed sweep at
publication time. This display does not deskew the sweep; AMCL still receives
the original `/scan_filtered` messages with their timestamps and timing fields.

## Configuration Files
Here are example `.bashrc` files for reference.
### PC / Lab Computer
```bash
# ROS 2 underlay and workspace overlay
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash

# environment variables
export ROS_DOMAIN_ID=30
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp 
export CYCLONEDDS_URI=~/config.xml
export TURTLEBOT3_MODEL=burger
```

### TurtleBot3
You should **never** edit this file!
```bash
# ROS 2 underlay and workspace overlay
source /opt/ros/jazzy/setup.bash 
source ~/turtlebot3_ws/install/setup.bash 

# environment variables
export ROS_DOMAIN_ID=30 
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp 
export TURTLEBOT3_MODEL=burger
```

```
# bringup
export TURTLEBOT3_MODEL=burger
ros2 launch turtlebot3_bringup robot.launch.py
```

<!-- ## Linux Basics
- see what is a directory (folder) with `ls` 
    - use `ls -a` to see hidden files!
- move into a different directory with `cd <path>` 
    - `cd ..` takes you to the parent directory of where you are
- edit a text file with `nano <filepath>`
    - `ctrl + o` to write to the file, `ctrl + x` to exit -->


## Links and Resources
- [ROS 2 Documentation](https://docs.ros.org/en/jazzy/index.html)
    - [Python Launch Files](https://docs.ros.org/en/rolling/p/launch/doc/source/index.html)
- [Python](https://www.w3schools.com/python/)
- [ROBOTIS TurtleBot3 Guide](https://docs.robotis.com/docs/systems/turtlebot3/overview/)
- [TurtleBot3 Packages](https://github.com/ROBOTIS-GIT/turtlebot3)
- [Kylie's TurtleBot Guide](https://gist.github.com/kymadogg/d83f3da2ed5aa82027dc45c99e41bb2a)

### Lab 3 Specific
- [NumPy: Beginners Guide](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [OpenCV](https://docs.opencv.org/5.0/py_tutorials/py_imgproc/py_morphological_ops/py_morphological_ops.html)
