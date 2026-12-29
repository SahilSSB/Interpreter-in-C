cmake_minimum_required(VERSION 3.15)
project(Interpreter-in-C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_executable(Interpreter-in-C
  src/main.c
  src/chunk.c
  src/memory.c
  src/debug.c
  src/value.c
  src/vm.c
  src/compiler.c
  src/scanner.c
  src/object.c
  src/table.c
)

target_include_directories(Interpreter-in-C PRIVATE include)
