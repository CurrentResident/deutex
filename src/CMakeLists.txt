find_package(PNG REQUIRED)

configure_file(config.h.in config.h)

add_executable(deutex
    color.c
    color.h
    compose.c
    deutex.c
    deutex.h
    endianio.c
    endianio.h
    endianm.c
    endianm.h
    extract.c
    extract.h
    ident.c
    ident.h
    listdir.c
    lists.c
    lists.h
    lzw.c
    merge.c
    merge.h
    mkwad.c
    mkwad.h
    png_tools.c
    png_tools.h
    picture.c
    picture.h
    sound.c
    sound.h
    sscript.c
    sscript.h
    text.c
    text.h
    texture.c
    texture.h
    tools.c
    tools.h
    usedidx.c
    usedidx.h
    wadio.c
    wadio.h
    )
target_include_directories(deutex PRIVATE ${CMAKE_CURRENT_BINARY_DIR})  # For config.h

target_link_libraries(deutex PNG::PNG)
