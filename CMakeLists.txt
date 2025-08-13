cmake_minimum_required(VERSION 3.2)

# Sets the project name and version
project(Packet_Sniffer VERSION 0.1)

# Sets the file that will be compiled
add_executable(Packet_Sniffer ${PROJECT_SOURCE_DIR}/src/main.cpp)

# Sets the C++ standard
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED true)

# Adds the include directory
target_include_directories(Packet_Sniffer PUBLIC ${PROJECT_SOURCE_DIR}/include)

target_link_libraries(Packet_Sniffer PUBLIC libpcap.a)