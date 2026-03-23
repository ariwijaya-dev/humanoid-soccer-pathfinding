<div align='center'>

# Path Planning and Navigation Strategies for Humanoid Robot Soccer
## Using A* Algorithm and Bezier Curves

![](assets/soccer_1.png?raw=true)

**A Thesis Project for Humanoid Robot Soccer Simulation**

---

</div>

## Overview

This project implements a comprehensive path planning and navigation system for humanoid robot soccer using the **Webots** simulation environment. The system combines **A* algorithm** for optimal pathfinding with **Bezier curves** for smooth trajectory generation, enabling a RobotisOp2 humanoid robot to navigate dynamically around obstacles to reach a target ball position.

### Research Objectives

- Implement A* pathfinding algorithm with multiple heuristic functions for optimal route planning
- Generate smooth robot trajectories using Bezier curve interpolation
- Develop real-time obstacle avoidance system for dynamic soccer environments
- Create monitoring system for path visualization and performance analysis

## Features

### Path Planning Algorithms
- **A* Algorithm** with 4 heuristic functions:
  - Manhattan Distance
  - Chebyshev Distance
  - Octile Distance
  - Euclidean Distance
- **Bezier Curve Smoothing** for natural robot motion
- Collision detection with dynamic obstacle avoidance
- Path modification with curvature control

### Robot Control System
- Real-time GPS and compass-based localization
- Adaptive gait control for humanoid walking
- Fall detection and auto-recovery
- Manual and autonomous navigation modes
- WebSocket communication for real-time monitoring

### Monitoring & Visualization
- Qt6-based GUI for real-time visualization
- Live robot position tracking
- A* path visualization with visited nodes
- Bezier curve path display
- Obstacle mapping and robot area visualization

## Project Structure

```
robot-simulation-webots/
├── data/
│   ├── parameter.json       # Algorithm parameters (heuristic, radius, etc.)
│   └── position.json        # Robot, ball, and enemy positions
├── webots_ws/
│   ├── controllers/
│   │   ├── robot_controller/    # Main robot with A* navigation
│   │   │   └── main.cpp
│   │   └── enemy_controller/    # Enemy robots (obstacles)
│   │       └── main.cpp
│   ├── include/
│   │   └── controller.hpp       # Robot control interface
│   ├── library/
│   │   └── controller.cpp       # Robot motion implementation
│   ├── config/
│   │   └── walking.ini          # Walking gait parameters
│   └── worlds/
│       └── soccer.wbt           # Webots simulation world
├── monitoring/
│   ├── include/
│   │   ├── main_window.hpp      # GUI main window
│   │   ├── panel.hpp             # Control panel
│   │   ├── render_area.hpp       # Visualization canvas
│   │   ├── path_generator.hpp    # Path planning algorithms
│   │   └── utils.hpp             # Data structures (Vec, GlobalData)
│   ├── library/
│   │   ├── path_generator.cpp    # A* and Bezier implementation
│   │   └── utils.cpp             # Utility functions
│   ├── src/
│   │   ├── main.cpp              # Monitoring application entry
│   │   ├── main_window.cpp       # GUI implementation
│   │   ├── panel.cpp
│   │   └── render_area.cpp
│   └── Makefile
├── assets/
│   └── soccer_1.png
└── README.md
```

## Requirements

### System Requirements
- **OS**: Linux (Ubuntu recommended) or Windows with WSL
- **C++ Compiler**: GCC/G++ with C++14 support or higher

### Software Dependencies
- **Webots 2023b** - Robot simulation environment
- **Qt6** - GUI framework
- **nlohmann/json** - JSON parsing library
- **websocketpp** - WebSocket server library
- **Boost.Asio** - Networking (required by websocketpp)

### Installation

1. **Install Webots 2023b**
   ```bash
   # Download from: https://cyberbotics.com/
   # Or install via package manager
   sudo apt install webots
   ```

2. **Set Environment Variable**
   ```bash
   export WEBOTS_HOME=/usr/local/webots
   # Add to ~/.bashrc for persistence
   echo 'export WEBOTS_HOME=/usr/local/webots' >> ~/.bashrc
   ```

3. **Install Dependencies**
   ```bash
   # Ubuntu/Debian
   sudo apt update
   sudo apt install qt6-base-dev libqt6widgets6
   sudo apt install nlohmann-json3-dev
   sudo apt install libwebsocketpp-dev
   sudo apt install libboost-all-dev
   ```

4. **Build Monitoring Application**
   ```bash
   cd monitoring
   make
   ```

5. **Build Robot Controllers**
   ```bash
   cd webots_ws/controllers/robot_controller
   make

   cd ../enemy_controller
   make
   ```

## Configuration

### Algorithm Parameters ([data/parameter.json](data/parameter.json))
```json
{
  "bezier_curvature": 5,        // Path smoothness factor
  "heuristic_type": 1,          // 1=Manhattan, 2=Chebyshev, 3=Octile, 4=Euclidean
  "node_distance": 30.0,        // A* grid resolution
  "path_number": 0,             // Scenario index
  "robot_radius": 40.0,         // Collision radius
  "screen_height": 600,         // Field dimensions
  "screen_width": 900
}
```

### Position Setup ([data/position.json](data/position.json))
Configure robot, ball, and enemy positions for different scenarios.

## Usage

### 1. Start Webots Simulation
```bash
cd webots_ws/worlds
webots soccer.wbt
```

### 2. Launch Monitoring Application
```bash
cd monitoring
./monitoring
```

### 3. Run Robot Navigation
- In the monitoring GUI, click **Start** to begin path planning
- The robot will:
  1. Generate A* path to ball (avoiding enemies)
  2. Apply Bezier curve smoothing
  3. Navigate to target autonomously
- Use **Update** to regenerate path with new obstacle positions
- Click **Stop** to halt navigation

### Manual Control
In Webots, use keyboard for manual robot control:
- `SPACE` - Toggle walking
- `↑` - Move forward
- `↓` - Move backward
- `←` - Turn left
- `→` - Turn right

## Algorithm Details

### A* Pathfinding
The A* algorithm searches for optimal path using:
```
f(n) = g(n) + h(n)
```
- `g(n)`: Cost from start to node
- `h(n)`: Heuristic estimate to goal
- Supports configurable heuristic functions

### Bezier Curve Smoothing
Converts discrete A* path into smooth trajectory:
- Uses De Casteljau's algorithm for curve interpolation
- Control points derived from A* path nodes
- Curvature parameter controls smoothness level

## WebSocket Communication

Robot controllers communicate with monitoring system via WebSocket:

- **robot_controller**: Port 9000
- **enemy_controller**: Ports 9001-9005

Message types:
- `position` - Robot coordinates and direction
- `astar_path` - Generated A* path points
- `bezier_path` - Smoothed trajectory
- `finished` - Target reached notification

## Thesis Context

This simulation serves as the experimental platform for research on:

1. **Comparative Analysis** - Performance comparison of different heuristic functions in A* algorithm
2. **Trajectory Optimization** - Impact of Bezier curve parameters on navigation efficiency
3. **Dynamic Obstacle Avoidance** - Real-time path replanning in changing environments
4. **Humanoid Motion Planning** - Walking gait optimization for smooth trajectory following

## Performance Metrics

The system tracks:
- Path length (A* vs Bezier)
- Computation time
- Number of visited nodes
- Navigation accuracy
- Obstacle collision rate

## Troubleshooting

**Webots cannot find controllers:**
- Ensure `WEBOTS_HOME` is set correctly
- Check controller paths in world file

**WebSocket connection fails:**
- Verify ports 9000-9005 are available
- Check firewall settings

**Robot falls during navigation:**
- Adjust walking parameters in `walking.ini`
- Reduce robot speed in curvature parameter

## License

This is a thesis project. Please contact the author for usage permissions.

## Author

Thesis Project - Path Planning and Navigation Strategies for Humanoid Robot Soccer using A* Algorithm and Bezier Curves

---

**Note**: This project requires Webots 2023b for robot simulation. All path planning algorithms are implemented from scratch for research purposes.