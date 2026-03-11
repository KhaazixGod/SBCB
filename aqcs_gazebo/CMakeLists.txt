cmake_minimum_required(VERSION 3.8)

project(aqcs_gazebo)

find_package(ament_cmake REQUIRED)
find_package(aqcs_description REQUIRED)

# ── BẢO VỆ CHỐNG TRÙNG LẶP JSONCPP ──────────────────────────────────────────
# Báo cho CMake biết JsonCpp đã tồn tại để ignition-gazebo6 không tạo lại nữa
if(TARGET JsonCpp::JsonCpp)
  set(jsoncpp_FOUND TRUE)
  set(JSONCPP_FOUND TRUE)
endif()

# ── CHỈ TÌM IGNITION FORTRESS ────────────────────────────────────────────
find_package(ignition-gazebo6 REQUIRED)
find_package(ignition-plugin1 REQUIRED COMPONENTS register)
find_package(ignition-transport11 REQUIRED)
find_package(ignition-msgs8 REQUIRED)

# ── InfiniteConveyorPlugin ───────────────────────────────────────────────
add_library(InfiniteConveyorPlugin SHARED
  src/InfiniteConveyorPlugin.cc
)

# QUAN TRỌNG: Ép export symbol cho ROS 2 Humble
set_target_properties(InfiniteConveyorPlugin PROPERTIES
  CXX_VISIBILITY_PRESET default
  VISIBILITY_INLINES_HIDDEN OFF
)

target_include_directories(InfiniteConveyorPlugin PRIVATE include)

target_link_libraries(InfiniteConveyorPlugin PRIVATE
  ignition-gazebo6::ignition-gazebo6
  ignition-plugin1::register
  ignition-transport11::ignition-transport11
  ignition-msgs8::ignition-msgs8
)

# ── Install ──────────────────────────────────────────────────────────────
install(
  TARGETS InfiniteConveyorPlugin
  LIBRARY DESTINATION lib/${PROJECT_NAME}
)

install(
  DIRECTORY worlds/
  DESTINATION share/${PROJECT_NAME}/worlds
)

# ── Hooks ────────────────────────────────────────────────────────────────
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/${PROJECT_NAME}.dsv.in")
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/${PROJECT_NAME}.sh.in")

ament_package()