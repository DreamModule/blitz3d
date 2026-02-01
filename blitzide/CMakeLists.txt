#
# blitzide - the IDE
#
# needs MFC - good luck with that!
#

#check for MFC
include(CheckIncludeFileCXX)
check_include_file_cxx("afxwin.h" HAVE_MFC)

if(NOT HAVE_MFC)
    message(WARNING "MFC not found - skipping IDE build")
    return()
endif()

add_executable(blitzide WIN32
    mainframe.cpp
    blitzide.cpp
    editor.cpp
    funclist.cpp
    libs.cpp
    prefs.cpp
    tabber.cpp
    about.cpp
    htmlhelp.cpp
    blitzide.rc
)

target_link_libraries(blitzide PRIVATE config)

#MFC settings
set_target_properties(blitzide PROPERTIES
    MFC_FLAG 2  #shared MFC
)
