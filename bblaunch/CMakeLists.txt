#
# bblaunch - the main launcher
#
# ties everything together
#

add_executable(bblaunch WIN32
    bblaunch.cpp
    resource.rc
)

target_link_libraries(bblaunch PRIVATE
    compiler
    linker
    stdutil
    config
)
