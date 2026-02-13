cmake_minimum_required(VERSION 3.16 FATAL_ERROR)
project(YourProjectName)

# Set the Geant4 installation path
set(CMAKE_PREFIX_PATH "/home/user/geant4/geant4-v11.4.0-install" ${CMAKE_PREFIX_PATH})

# Find Geant4 package
find_package(Geant4 REQUIRED)

# Include Geant4 directories
include(${Geant4_USE_FILE})

file(GLOB sources ${PROJECT_SOURCE_DIR}/src/*.cc)

add_executable(sim sim.cc ${sources})
target_link_libraries(sim ${Geant4_LIBRARIES})

add_custom_target(Projects DEPENDS sim)