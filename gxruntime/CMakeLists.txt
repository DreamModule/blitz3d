#
# gxruntime - graphics/input/audio runtime
#
# this is the DirectX abstraction layer
# TODO: replace with Vulkan/OpenGL!
#

add_library(gxruntime STATIC
    ddutil.cpp
    gxaudio.cpp
    gxcanvas.cpp
    gxchannel.cpp
    gxdevice.cpp
    gxdir.cpp
    gxfilesystem.cpp
    gxfont.cpp
    gxgraphics.cpp
    gxinput.cpp
    gxlight.cpp
    gxmesh.cpp
    gxmovie.cpp
    gxruntime.cpp
    gxscene.cpp
    gxsound.cpp
    gxtimer.cpp
    std.cpp
)

target_include_directories(gxruntime PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(gxruntime PUBLIC config stdutil)

#directx libs - the old DirectX 7 stuff
target_link_libraries(gxruntime PUBLIC
    ddraw
    dinput
    dxguid
    winmm
)

#fmod for audio
if(EXISTS "${FMOD_DIR}/api/inc/fmod.h")
    target_compile_definitions(gxruntime PUBLIC FMOD_AVAILABLE)
    target_include_directories(gxruntime PUBLIC "${FMOD_DIR}/api/inc")
    target_link_directories(gxruntime PUBLIC "${FMOD_DIR}/api/lib")
    target_link_libraries(gxruntime PUBLIC fmod)
endif()
