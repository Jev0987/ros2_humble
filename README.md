## 目录结构详解
### 1. 根目录文件
- `ros2.repos`: 定义了所有子仓库的版本和来源，用于vcs工具管理多仓库项目
### 2. src/ 目录 - 源代码组织
#### 2.1 ament/ - 构建系统核心
```shell
ament/
├── ament_cmake/          # ROS2的CMake构建系统
├── ament_index/          # 包索引和发现机制
├── ament_lint/           # 代码质量检查工具
├── ament_package/        # 包元数据管理
├── google_benchmark_vendor/  # 性能测试框架
├── googletest/           # 单元测试框架
└── uncrustify_vendor/    # 代码格式化工具
```

**作用**: 提供ROS2的构建、测试、代码质量检查等基础设施

#### 2.2 eProsima/ - 高性能中间件
```shell
eProsima/
├── Fast-CDR/             # 高效的数据序列化库
├── Fast-DDS/             # 高性能DDS实现
└── foonathan_memory_vendor/  # 内存管理库
```

**作用**: 提供高性能的DDS中间件实现，是ROS2通信的核心

#### 2.3 eclipse-cyclonedx/ - 轻量级DDS
```shell
eclipse-cyclonedx/
└── cyclonedx/            # 轻量级DDS实现
```

**作用**: 提供轻量级的DDS中间件实现，适合资源受限环境

#### 2.4 eclipse-iceoryx/ - 零拷贝通信
```shell
eclipse-iceoryx/
└── iceoryx/              # 零拷贝进程间通信
```

**作用**: 提供零拷贝的进程间通信机制，提高性能

#### 2.5 gazebo-release/ - 仿真环境
```shell
gazebo-release/
├── gz_cmake2_vendor/     # Gazebo CMake工具
└── gz_math6_vendor/      # Gazebo数学库
```

**作用**: 提供机器人仿真环境支持

#### 2.6 osrf/ - 开源机器人基金会工具
```shell
osrf/
├── osrf_pycommon/        # Python通用工具
└── osrf_testing_tools_cpp/  # C++测试工具
```

**作用**: 提供测试和开发工具

#### 2.7 ros/ - 传统ROS组件
```shell
ros/
├── class_loader/         # 动态类加载器
├── kdl_parser/           # KDL运动学解析器
├── pluginlib/            # 插件系统
├── resource_retriever/   # 资源检索
├── robot_state_publisher/  # 机器人状态发布器
├── ros_environment/      # ROS环境配置
├── ros_tutorials/        # ROS教程
├── urdfdom/              # URDF解析器
└── urdfdom_headers/      # URDF头文件
```

**作用**: 提供机器人建模、状态发布等核心功能

#### 2.8 ros2/ - ROS2核心系统
##### 2.8.1 核心通信层
```shell
ros2/
├── rcl/                  # ROS客户端库(C语言)
├── rclcpp/               # ROS客户端库(C++)
├── rclpy/                # ROS客户端库(Python)
├── rcl_interfaces/       # 客户端接口定义
├── rcl_logging/          # 日志系统
└── rclcpp/               # C++客户端库实现
```

**作用**: 提供ROS2的核心通信API

##### 2.8.2 中间件抽象层(RMW)

```shell
ros2/
├── rmw/                  # 中间件抽象接口
├── rmw_connextdds/       # RTI Connext DDS适配器
├── rmw_cyclonedx/        # Cyclone DDS适配器
├── rmw_dds_common/       # DDS通用组件
├── rmw_fastrtps/         # FastRTPS适配器
└── rmw_implementation/   # RMW实现
```

**作用**: 提供中间件抽象层，支持多种DDS实现

##### 2.8.3 接口定义系统(ROSIDL)
```shell
ros2/
├── rosidl/               # 接口定义语言核心
├── rosidl_dds/           # DDS类型支持
├── rosidl_defaults/      # 默认类型支持
├── rosidl_python/        # Python类型支持
├── rosidl_runtime_py/    # Python运行时
├── rosidl_typesupport/   # 类型支持框架
└── rosidl_typesupport_fastrtps/  # FastRTPS类型支持
```

**作用**: 提供消息、服务、动作的接口定义和代码生成

##### 2.8.4 工具和实用程序
```shell
ros2/
├── rcpputils/            # C++实用工具
├── rcutils/              # C实用工具
├── rpyutils/             # Python实用工具
├── realtime_support/     # 实时支持
├── ros2_tracing/         # 性能追踪
├── ros2cli/              # 命令行工具
├── ros2cli_common_extensions/  # CLI扩展
├── rosbag2/              # 数据记录和回放
├── sros2/                # 安全ROS2
└── urdf/                 # URDF支持
```

**作用**: 提供开发、调试、部署工具

##### 2.8.5 启动系统
```shell
ros2/
├── launch/               # 启动系统核心
└── launch_ros/           # ROS启动系统
```

**作用**: 提供节点启动和管理功能

##### 2.8.6 可视化和GUI
```shell
ros2/
├── rviz/                 # 3D可视化工具
└── geometry2/            # 几何库
```

**作用**: 提供机器人数据可视化

##### 2.8.7 测试和示例
```shell
ros2/
├── demos/                # 演示程序
├── examples/             # 示例代码
├── system_tests/         # 系统测试
├── test_interface_files/ # 测试接口文件
├── performance_test_fixture/  # 性能测试
└── ros_testing/          # 测试框架
```

**作用**: 提供学习、测试和验证代码

##### 2.8.8 消息和接口

```shell
ros2/
├── common_interfaces/    # 通用消息接口
├── example_interfaces/   # 示例接口
├── unique_identifier_msgs/  # 唯一标识符消息
└── message_filters/      # 消息过滤器
```

**作用**: 提供标准化的消息和服务接口

#### 2.9 ros-perception/ - 感知功能

```shell
ros-perception/
├── image_common/         # 图像处理通用组件
└── laser_geometry/       # 激光几何处理
```

**作用**: 提供计算机视觉和激光雷达数据处理

#### 2.10 ros-planning/ - 路径规划

```shell
ros-planning/
└── navigation_msgs/      # 导航消息定义
```

**作用**: 提供路径规划和导航相关功能

#### 2.11 ros-tooling/ - 开发工具

```shell
ros-tooling/
├── keyboard_handler/     # 键盘处理
└── libstatistics_collector/  # 统计收集器
```

**作用**: 提供开发和调试工具

#### 2.12 ros-visualization/ - 可视化工具
```shell
ros-visualization/
├── interactive_markers/  # 交互式标记
├── python_qt_binding/   # Python Qt绑定
├── qt_gui_core/         # Qt GUI核心
├── rqt/                 # RQT框架
├── rqt_action/          # RQT动作工具
├── rqt_bag/             # RQT数据包工具
├── rqt_console/         # RQT控制台
├── rqt_graph/           # RQT节点图
├── rqt_msg/             # RQT消息工具
├── rqt_plot/            # RQT绘图工具
├── rqt_publisher/       # RQT发布器
├── rqt_py_console/      # RQT Python控制台
├── rqt_reconfigure/     # RQT重配置
├── rqt_service_caller/  # RQT服务调用
├── rqt_shell/           # RQT Shell
├── rqt_srv/             # RQT服务工具
├── rqt_topic/           # RQT话题工具
└── tango_icons_vendor/  # 图标资源
```

**作用**: 提供丰富的图形化调试和监控工具

## 项目架构层次
```txt
应用层: ros-visualization/, ros-perception/, ros-planning/
    ↓
ROS2 API层: ros2/rcl*, ros2/launch*, ros2/ros2cli*
    ↓
中间件抽象层: ros2/rmw*
    ↓
中间件实现层: eProsima/Fast-DDS, eclipse-cyclonedx/
    ↓
构建系统层: ament/
```

## 关键特性
1. **模块化设计**: 各组件独立开发和维护
2. **多语言支持**: C++, Python, C语言API
3. **多中间件支持**: FastDDS, CycloneDDS, ConnextDDS
4. **丰富的工具链**: 从开发到部署的完整工具集
5. **实时支持**: 支持实时系统需求
6. **安全支持**: 提供SROS2安全框架

## 构建顺序
1. 首先构建ament构建系统
2. 然后构建基础库(rcutils, rcpputils等)
3. 接着构建中间件抽象层(rmw)
4. 再构建客户端库(rcl, rclcpp, rclpy)
5. 最后构建应用层组件
