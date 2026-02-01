#
# blitz - the compiler executable
#
# BlitzCC - compiles .bb to .exe
#

add_executable(blitzcc
    main.cpp
    libs.cpp
)

target_link_libraries(blitzcc PRIVATE compiler stdutil)
