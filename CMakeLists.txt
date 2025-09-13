cmake_minimum_required(VERSION 4.1.0)

project(Coroutines VERSION 1.0.0 LANGUAGES CXX)

add_executable(coroutines)

target_sources(
    coroutines 
    PRIVATE 
    src/main.cpp
    PUBLIC
    FILE_SET modules TYPE CXX_MODULES
    BASE_DIRS src
    FILES
    src/tasks.cppm
)

target_compile_options(coroutines PRIVATE -stdlib=libc++)
target_link_options(coroutines PRIVATE -stdlib=libc++)
target_link_libraries(coroutines PRIVATE c++ c++abi)