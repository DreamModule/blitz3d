#
# Blitz3D CMake build
#
# modernized build system for the 2020s
# original MSVC6 project by Mark Sibly
#

cmake_minimum_required(VERSION 3.20)
project(Blitz3D VERSION 1.108 LANGUAGES CXX)

#d'oh! we need C++17 now
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

#output dirs - keep it simple
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

#windows only for now
if(NOT WIN32)
    message(FATAL_ERROR "Blitz3D is Windows-only... for now!")
endif()

#build options
option(BLITZ3D_BUILD_3D "Build with 3D support" ON)
option(BLITZ3D_BUILD_IDE "Build the IDE (needs MFC)" OFF)
option(BLITZ3D_BUILD_DEBUGGER "Build the debugger (needs MFC)" OFF)
option(BLITZ3D_USE_VULKAN "Use Vulkan instead of DirectX (WIP)" OFF)

#shut up about deprecated stuff
if(MSVC)
    add_compile_definitions(_CRT_SECURE_NO_WARNINGS)
    add_compile_definitions(_CRT_NONSTDC_NO_DEPRECATE)
    #warning 4786 - identifier truncated (old STL issue)
    add_compile_options(/wd4786)
endif()

#PRO build define (was in original)
add_compile_definitions(PRO)

#
# external deps - gonna need these!
#

#fmod - audio
set(FMOD_DIR "${CMAKE_SOURCE_DIR}/fmodapi375win" CACHE PATH "FMOD SDK directory")
if(EXISTS "${FMOD_DIR}/api/inc/fmod.h")
    message(STATUS "Found FMOD at ${FMOD_DIR}")
else()
    message(WARNING "FMOD not found at ${FMOD_DIR} - audio won't work!")
endif()

#freeimage - textures
set(FREEIMAGE_DIR "${CMAKE_SOURCE_DIR}/freeimage241" CACHE PATH "FreeImage directory")
if(EXISTS "${FREEIMAGE_DIR}/FreeImage.h")
    message(STATUS "Found FreeImage at ${FREEIMAGE_DIR}")
else()
    message(WARNING "FreeImage not found at ${FREEIMAGE_DIR} - image loading limited!")
endif()

#directx - the old stuff
#we'll need to find this or use the Windows SDK version
find_path(DIRECTX_INCLUDE_DIR
    NAMES ddraw.h d3d.h dinput.h
    PATHS
        "C:/Program Files (x86)/Microsoft DirectX SDK (June 2010)/Include"
        "$ENV{DXSDK_DIR}/Include"
)

if(DIRECTX_INCLUDE_DIR)
    message(STATUS "Found DirectX at ${DIRECTX_INCLUDE_DIR}")
    include_directories(${DIRECTX_INCLUDE_DIR})
else()
    message(STATUS "Using Windows SDK DirectX headers")
endif()

#
# static libs - foundation stuff
#

add_subdirectory(config)
add_subdirectory(stdutil)

#
# compiler bits
#

add_subdirectory(compiler)
add_subdirectory(linker)
add_subdirectory(linker_dll)

#
# runtime libs
#

add_subdirectory(gxruntime)
add_subdirectory(bbruntime)
add_subdirectory(bbruntime_dll)

#
# 3d engine - the good stuff!
#

if(BLITZ3D_BUILD_3D)
    add_subdirectory(blitz3d)
endif()

#
# tools
#

add_subdirectory(blitz)

#IDE and debugger need MFC - pain in the ass
if(BLITZ3D_BUILD_IDE)
    add_subdirectory(blitzide)
endif()

if(BLITZ3D_BUILD_DEBUGGER)
    add_subdirectory(debugger)
endif()

#the launcher
add_subdirectory(bblaunch)

#
# install rules
#

install(DIRECTORY _release/ DESTINATION .)

message(STATUS "")
message(STATUS "=== Blitz3D Build Configuration ===")
message(STATUS "3D Engine:  ${BLITZ3D_BUILD_3D}")
message(STATUS "IDE:        ${BLITZ3D_BUILD_IDE}")
message(STATUS "Debugger:   ${BLITZ3D_BUILD_DEBUGGER}")
message(STATUS "Vulkan:     ${BLITZ3D_USE_VULKAN}")
message(STATUS "===================================")
