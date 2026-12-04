cmake_minimum_required(VERSION 3.8)
project(turtlesim_bt)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(behaviortree_cpp REQUIRED)
find_package(turtlesim REQUIRED)
find_package(turtlesim_msgs QUIET)
if(turtlesim_msgs_FOUND)
  add_compile_definitions(USE_TURTLESIM_MSGS)
  set(TURTLESIM_IF_TARGETS ${turtlesim_msgs_TARGETS})
else()
  set(TURTLESIM_IF_TARGETS ${turtlesim_TARGETS})
endif()
find_package(ament_index_cpp REQUIRED)
find_package(btick REQUIRED)
find_package(nav2_msgs REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(turtle_bt src/turtle_bt.cpp)

target_link_libraries(turtle_bt PRIVATE
  rclcpp::rclcpp
  ${geometry_msgs_TARGETS}
  behaviortree_cpp::behaviortree_cpp
  ${TURTLESIM_IF_TARGETS}
  ament_index_cpp::ament_index_cpp
  ${nav2_msgs_TARGETS}
  btick::btick_core
  ${std_msgs_TARGETS}
)


install(TARGETS
  turtle_bt
  DESTINATION lib/${PROJECT_NAME}
)

install(DIRECTORY
  launch
  config
  DESTINATION share/${PROJECT_NAME}
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  set(ament_cmake_copyright_FOUND TRUE)
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
