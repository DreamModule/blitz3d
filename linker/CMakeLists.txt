#
# linker - links object code into exe
#

add_library(linker STATIC
    linker.cpp
    image_util.cpp
)

target_include_directories(linker PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(linker PUBLIC config stdutil)
