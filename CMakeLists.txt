cmake_minimum_required(VERSION 3.30)

project(
    translation-methods-lab-1
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(lab_1
    "src/main.cpp"
)

target_include_directories(lab_1
    PRIVATE "include"
)
