cmake_minimum_required(VERSION 3.16)

idf_component_register(
    INCLUDE_DIRS "include"
)

target_link_libraries(${COMPONENT_LIB} INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/libcmp.a")
