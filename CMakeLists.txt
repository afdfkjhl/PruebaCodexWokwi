cmake_minimum_required(VERSION 3.13)

include(pico_sdk_import.cmake)

project(pico_pio_7segment C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

pico_sdk_init()

add_executable(pico_pio_7segment
  src/main.cpp
)

pico_generate_pio_header(pico_pio_7segment ${CMAKE_CURRENT_LIST_DIR}/src/segment.pio)

target_include_directories(pico_pio_7segment PRIVATE
  ${CMAKE_CURRENT_LIST_DIR}/include
)

target_link_libraries(pico_pio_7segment
  pico_stdlib
  hardware_pio
)

pico_enable_stdio_usb(pico_pio_7segment 1)
pico_enable_stdio_uart(pico_pio_7segment 0)

pico_add_extra_outputs(pico_pio_7segment)
