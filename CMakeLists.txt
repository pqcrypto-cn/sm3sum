cmake_minimum_required(VERSION 3.10)

project(sm3sum_project)

# compile standard
set(CMAKE_BUILD_TYPE Release)
set(CMAKE_C_STANDARD 11)

# Set global compile options
add_compile_options(
    -Wmissing-prototypes -Wredundant-decls -Wa,--noexecstack -fomit-frame-pointer -O3 -mtune=native -march=native
)

# Add include path
include_directories(${CMAKE_CURRENT_SOURCE_DIR})

# Check if has sm3 target
if(NOT TARGET sm3)
    # If no sm3 already, create one.
    add_library(sm3 STATIC sm3.c)
    message(STATUS "SM3 library created")
else()
    # If has sm3 lib, then reuse it.
    message(STATUS "Found SM3 library")
endif()

# Compile sm3sum_static
add_library(sm3sum_static STATIC sm3sum.c)

# Add executable
add_executable(sm3sum main.c)

# Link sm3sum executable with libs.
target_link_libraries(sm3sum PRIVATE sm3sum_static sm3)

add_dependencies(sm3sum sm3 sm3sum_static)

# Set binary output dir.
set_target_properties(sm3sum PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)
