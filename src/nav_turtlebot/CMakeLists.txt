cmake_minimum_required(VERSION 3.5)
project(nav_turtlebot)

# Default to C++ 17
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclcpp_action REQUIRED)
find_package(nav2_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(tf2 REQUIRED)
find_package(irobot_create_msgs REQUIRED)

include_directories(
  include
)

# PERBAIKAN: Deklarasi executable harus DULU
add_executable(nav_turtlebot src/nav_turtlebot.cpp)

# BARU kemudian target dependencies
ament_target_dependencies(nav_turtlebot
  rclcpp
  rclcpp_action
  nav2_msgs
  nav_msgs
  geometry_msgs
  tf2
  irobot_create_msgs
)

install(
  DIRECTORY include/
  DESTINATION include/
)

install(TARGETS
  nav_turtlebot
  DESTINATION lib/${PROJECT_NAME}
)

install(
  DIRECTORY launch config maps
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
