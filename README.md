
# ROS2 Behavior Tree for Turtlesim

This repository demonstrates a Behavior Tree (BT) in ROS 2 using a simulated turtle (`turtlesim`). The tree controls the turtle based on its battery level: the turtle visits two goals when the battery is charged, or moves to a charging station and recharges when the battery is low.



# 🎥 Demo
![alt text](turtlesim_bt/image/turtlesim_bt.gif)

# Overview

This example integrates a Behavior Tree with a ROS 2 node (`turtle_bt`) to simulate decision-making behavior based on battery status. The turtle executes tasks by:

- **Checking battery level** and branching behavior accordingly.

- **Navigating to specified goals** with configurable target coordinates and linear/angular speeds.

- **Providing visual cues** via dynamic **pen** and **background color changes** to indicate operational state.

- **Displaying status messages** to the console for easier debugging and state tracking.

This behavior is orchestrated using a Behavior Tree (defined in `config/turtle_tree.xml`), which is modular, readable, and easy to extend. The tree uses BehaviorTree.CPP v4 XML format and a `Fallback` to select the high-battery or low-battery path.


# Behavior Tree Architecture


The Behavior Tree is defined in XML and consists of two major paths:

### 1. High Battery Path
Executed when the battery level is **at least 50%**:
- Say: "Battery is good!"
- Navigate to the **first goal**
  - Set the pen color to **green**
  - Set the background to **pink-purple**
- Say arrival message
- Navigate to the **second goal**
  - Set the pen color to **purple**
  - Set the background to **light blue**
- Say arrival message
- Drain the battery by 20 percentage points

### 2. Low Battery Path
Executed when the battery is **below 50%**:
- Move to the charging station
  - Set the pen color to **gold**
  - Set the background to **dark slate gray**
- Report arrival at the charging station
- Increase the battery level by 30 percentage points, capped at 100%
- Say: "Battery charged!"

Each group of visual and navigation actions runs in a `Parallel` node with `success_count="3"` and `failure_count="1"`. The low-battery behavior is defined as the `LowBattery` subtree and is selected by the root fallback when the high-battery sequence fails.


---

# Setup

1. **Install ROS 2**: This package is configured for ROS 2 Jazzy. Install ROS 2 and source its environment before building.

2. **Clone the Repository**:
   Clone this repository into the `src` directory of a ROS 2 workspace and build the package.
   ```bash
   cd ~/your_ros2_ws/src
   git clone https://github.com/sheriffathey/Turtlesim_BT/tree/btick.git
   cd ..
   colcon build
   ```

3. **Source the Setup**:
   After building the package, source the workspace.
   ```bash
   source install/setup.bash
   ```

# Launch Instructions

Run the demo with the following command:
```bash
ros2 launch turtlesim_bt launch_turtlesim_bt.launch.py
```

You should see the turtle moving, changing pen and background colors, and reacting to battery state changes dynamically. The executable loads `config/turtle_tree.xml` from the installed package share directory.



