cmake_minimum_required(VERSION 3.10)
project(Demo2)

# 设置C++标准
set(CMAKE_CXX_STANDARD 11)

# 源文件列表 - 添加src/路径前缀
set(SOURCE
    ${PROJECT_SOURCE_DIR}/src/main.cpp
    ${PROJECT_SOURCE_DIR}/src/math.cpp
)

# 包含目录
include_directories(${PROJECT_SOURCE_DIR}/include)

# 创建动态库
add_library(Demo2 SHARED ${SOURCE})