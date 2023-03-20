static_library()

static_library_sources(
    src/urpc.c
    src/urpc_server.c
    src/urpc_mbox.c
    src/urpc_mbox_server.c
)

static_library_include_directories(include)

static_library_link_libraries(
    xos
    drv
)
