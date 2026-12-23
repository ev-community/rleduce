cmake_minimum_required(VERSION 3.10)

project(rezinator)

set(CMAKE_CXX_STANDARD 17)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17")

if (APPLE)
  set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64")
endif()

add_subdirectory(Graphite EXCLUDE_FROM_ALL)

add_executable(rezinator src/main.cpp)

target_link_libraries(rezinator Graphite)

target_include_directories(rezinator PUBLIC Graphite)

set_property(TARGET ${PROJECT_NAME}
  PROPERTY
    CXX_STANDARD 17
)
