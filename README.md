# ROS 2 Line Follower Robot

**Author** — Gaurav Mahajan ([GauravMhjn](https://github.com/GauravMhjn))

A ROS 2 Humble simulation of a line-following robot. Five virtual reflectance sensors estimate the line position, and a PD controller publishes velocity commands. RViz displays the track and robot.

## Architecture

```text
simulator -- /line_sensors --> controller
simulator <-- /cmd_vel ------ controller
simulator -- /odom
simulator -- /visualization --> RViz
```

| Node | Role |
| --- | --- |
| `line_simulator` | Integrates motion and publishes sensor readings, odometry and markers |
| `line_controller` | Estimates line offset and publishes velocity commands |

The controller slows on larger offsets and stops when the line is lost or sensor messages time out.

## Requirements

Ubuntu 22.04, ROS 2 Humble, Python 3, colcon and RViz 2. Install ROS 2 Humble desktop first using the [official guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html).

## Clone and build

```bash
mkdir -p ~/ros2_ws
cd ~/ros2_ws
git clone https://github.com/GauravMhjn/robotics_project_GauravMhjn.git
cd robotics_project_GauravMhjn
source /opt/ros/humble/setup.bash
sudo apt update
sudo apt install python3-colcon-common-extensions python3-rosdep python3-pytest
# Run sudo rosdep init once if rosdep is not initialized.
rosdep update
rosdep install --from-paths src --ignore-src -r -y --rosdistro humble
colcon build --symlink-install
source install/setup.bash
```

## Run

In the first terminal, from the repository directory

```bash
ros2 launch line_follower demo.launch.py
```

In a second terminal, from the same directory

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch line_follower view.launch.py
```

The blue arrow follows the dark track. Pan the RViz camera along the track as the robot moves. Stop each launch with Ctrl+C.

## Explore ROS 2

```bash
ros2 node list
ros2 topic list
ros2 topic echo /line_sensors
ros2 topic echo /cmd_vel
ros2 topic hz /odom
ros2 param set /line_controller speed 0.25
```

Run commands in a sourced terminal. Use Ctrl+C to stop streaming output. Tune `kp`, `kd`, `speed` and `max_turn` in the controller configuration.

## Tests

```bash
colcon test --packages-select line_follower
colcon test-result --verbose
```

## Project structure

```text
src/line_follower/
  line_follower/
    model.py        # Track, sensor and motion model
    simulator.py    # Simulation node
    controller.py   # PD control node
  launch/           # Demo and RViz launch files
  config/           # Controller parameters and RViz view
  test/             # Unit tests
  package.xml
  setup.py
```

## Interview topics

- How do publishers and subscribers connect the two nodes?
- How does the weighted sensor estimate feed the PD controller?
- What happens when sensor messages stop?
- How would you integrate real sensors and motor drivers?

## Scope

This is a kinematic simulation with ideal sensors and a sinusoidal track. It does not include hardware drivers, wheel slip, autonomous line reacquisition or a TF broadcaster. Runtime verification on Humble is pending.

## License

MIT. See [LICENSE](LICENSE).
