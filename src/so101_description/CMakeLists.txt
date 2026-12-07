cmake_minimum_required(VERSION 3.8)
project(so101_description)

# Find dependencies
find_package(ament_cmake REQUIRED)

# Install robot description resources
install(
  DIRECTORY
    urdf
    launch
    rviz
  DESTINATION share/${PROJECT_NAME}
)

# Register the package with ROS 2
ament_package()

