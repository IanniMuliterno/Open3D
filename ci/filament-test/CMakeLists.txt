cmake_minimum_required(VERSION 3.22)
project(open3d_filament_test LANGUAGES C CXX)

set(Open3D_SOURCE_DIR "${CMAKE_CURRENT_LIST_DIR}/../..")
set(Open3D_3RDPARTY_DIR "${Open3D_SOURCE_DIR}/3rdparty")
set(OPEN3D_THIRD_PARTY_DOWNLOAD_DIR "${CMAKE_BINARY_DIR}/downloads")
set(ExternalProject_CMAKE_ARGS "")
set(STATIC_WINDOWS_RUNTIME OFF)
set(FILAMENT_C_COMPILER "${CMAKE_C_COMPILER}")
set(FILAMENT_CXX_COMPILER "${CMAKE_CXX_COMPILER}")

include("${Open3D_3RDPARTY_DIR}/filament/filament_build.cmake")