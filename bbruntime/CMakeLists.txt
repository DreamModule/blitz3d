#
# bbruntime - BlitzBasic runtime library
#
# all the builtin functions live here
#

add_library(bbruntime STATIC
    basic.cpp
    bbaudio.cpp
    bbbank.cpp
    bbblitz3d.cpp
    bbfilesystem.cpp
    bbgraphics.cpp
    bbinput.cpp
    bbmath.cpp
    bbruntime.cpp
    bbsockets.cpp
    bbstream.cpp
    bbstring.cpp
    bbsys.cpp
    multiplay.cpp
    multiplay_setup.cpp
    userlibs.cpp
    std.cpp
)

target_include_directories(bbruntime PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(bbruntime PUBLIC config stdutil gxruntime)

#network stuff
target_link_libraries(bbruntime PUBLIC wsock32)
