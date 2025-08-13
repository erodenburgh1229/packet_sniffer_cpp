# Packet Sniffer
This is a C++ based project using the libpcap library to capture network packets and manually parse IP, Ethernet, and TCP/UDP headers.

## Project Structure
    - build: where the build files generated from Cmake will be stored
    - include: headers files developed for this project, does not include 3rd-party headers
    - lib: location for all libraries that are generated during the build process
    - src: location of all the source files for this project
    - third_party: location of 3rd-party developed libraries and headers 

## Build
This project utilizes the Cmake build tool.