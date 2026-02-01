#
# debugger - the debug UI
#
# also needs MFC...
#

include(CheckIncludeFileCXX)
check_include_file_cxx("afxwin.h" HAVE_MFC)

if(NOT HAVE_MFC)
    message(WARNING "MFC not found - skipping debugger build")
    return()
endif()

add_executable(debugger WIN32
    mainframe.cpp
    debuggerapp.cpp
    debugtree.cpp
    prefs.cpp
    sourcefile.cpp
    stdafx.cpp
    debugger.rc
)

target_link_libraries(debugger PRIVATE config)

set_target_properties(debugger PROPERTIES
    MFC_FLAG 2
)
