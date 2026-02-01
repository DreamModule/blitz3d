#
# linker_dll - DLL wrapper for linker
#

add_library(linker_dll SHARED
    linker_dll.cpp
)

target_link_libraries(linker_dll PRIVATE linker config stdutil)
