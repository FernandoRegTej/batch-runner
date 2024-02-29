cmake_minimum_required(VERSION 3.16)
project(batch-runner LANGUAGES CXX)
add_executable(batch-runner src/main.cpp)
set_target_properties(${PROJECT_NAME} PROPERTIES CXX_STANDARD 17)
