#
# bbruntime_dll - DLL wrapper for runtime
#

add_library(bbruntime_dll SHARED
    bbruntime_dll.cpp
    dpi.manifest
)

target_link_libraries(bbruntime_dll PRIVATE
    bbruntime
    gxruntime
    stdutil
)

#link the 3d engine if building it
if(BLITZ3D_BUILD_3D)
    target_link_libraries(bbruntime_dll PRIVATE blitz3d)
endif()
