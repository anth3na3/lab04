cmake_minimum_required(VERSION 3.10)
project(Lab04Project CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(lab04 sources/main.cpp)

install(TARGETS lab04 DESTINATION bin)
