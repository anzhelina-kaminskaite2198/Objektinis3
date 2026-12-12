cmake_minimum_required(VERSION 3.10)
project(Objektinis LANGUAGES CXX)
 
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
 
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release)
endif()
 
add_library(Studentas SHARED
    Studentas.cpp
    Studentas.h
)
target_compile_definitions(Studentas PRIVATE STUDENTAS_DLL_EXPORTS)


add_executable(studentai
    main.cpp
    TestiniaiFailai.cpp
)

target_link_libraries(studentai PRIVATE Studentas)

if(MSVC)
    target_compile_options(Studentas PRIVATE /W4)
    target_compile_options(studentai PRIVATE /W4)
else()
    target_compile_options(Studentas PRIVATE -Wall -Wextra)
    target_compile_options(studentai PRIVATE -Wall -Wextra)
endif()

set_target_properties(studentai Studentas PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/DiegimoAplankas"
)
