# ros2-swift-create

Creates a ROS 2 package with a Swift node, like `ros2 pkg create` does for C++ and Python.

```bash
git clone https://github.com/CChartreux/ros2-swift-create.git
export PATH="$PATH:$PWD/ros2-swift-create"

cd ~/ros2_ws/src
ros2-swift-create my_robot --node-name driver --license MIT --dependencies sensor_msgs

cd ~/ros2_ws
colcon build --packages-select my_robot
source install/setup.bash
ros2 run my_robot driver
```

Run `ros2-swift-create --help` for all options.

## Requirements

- Creating a package: Python 3
- Building it: ROS 2, colcon and Swift 6 (tested with ROS 2 Jazzy and Swift 6.4.4 on Ubuntu 24.04)

## How it works

The Swift code calls ROS 2's C API (`rcl`) through a small bridge in `swift/Sources/CRcl`.
`CMakeLists.txt` runs `swift build`, so the package builds with `colcon` like any other.

To use another message, add its header to `CRcl/shim.h`, for example `#include <sensor_msgs/msg/imu.h>`.

A library made with `--library-name` can only be used inside its own package.

## License

Apache-2.0, see [LICENSE](LICENSE). The texts in `licenses/` are only copied into generated packages.
