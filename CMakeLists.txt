cmake_minimum_required(VERSION 3.16)
project(linc_kotlin_wrapper)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(kotlin SHARED IMPORTED)
set_target_properties(kotlin PROPERTIES
    IMPORTED_LOCATION "${KOTLIN_LIB_PATH}"
)

add_library(kotlin_wrapper SHARED
    src/main/cpp/kotlin_wrapper.cpp
)

target_link_libraries(kotlin_wrapper PRIVATE kotlin)

set_target_properties(kotlin_wrapper PROPERTIES
    OUTPUT_NAME "kotlin_wrapper"
)
