#
# compiler - the blitzcc compiler
#
# tokenizer -> parser -> AST -> codegen -> x86 asm
#

add_library(compiler STATIC
    #nodes - AST stuff
    declnode.cpp
    exprnode.cpp
    node.cpp
    prognode.cpp
    stmtnode.cpp
    varnode.cpp

    #environ - symbol tables etc
    decl.cpp
    environ.cpp
    type.cpp

    #parser - turns tokens into AST
    parser.cpp
    toker.cpp

    #codegen - AST to x86
    codegen_x86/codegen_x86.cpp
    codegen_x86/tile.cpp

    #assembler - x86 asm to machine code
    assem_x86/asm_insts.cpp
    assem_x86/assem_x86.cpp
    assem_x86/operand.cpp

    std.cpp
)

target_include_directories(compiler PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(compiler PUBLIC config stdutil)

#this file is HUGE - 19k lines of x86 instructions!
set_source_files_properties(
    assem_x86/asm_insts.cpp
    PROPERTIES COMPILE_FLAGS "/bigobj"
)
