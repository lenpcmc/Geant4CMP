cmake_minimum_required(VERSION 3.16)
project(basic)

find_package(Geant4 REQUIRED)

include(${Geant4_USE_FILE})

add_executable(basic basic.cpp)

target_link_libraries(basic PRIVATE ${Geant4_LIBRARIES})

