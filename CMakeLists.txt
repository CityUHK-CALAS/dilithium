cmake_minimum_required(VERSION 3.16)

project(Dilithium LANGUAGES C ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

string(TOLOWER "${CMAKE_SYSTEM_PROCESSOR}" DILITHIUM_SYSTEM_PROCESSOR_LC)
set(DILITHIUM_HOST_IS_X86 OFF)
if(DILITHIUM_SYSTEM_PROCESSOR_LC MATCHES "x86" OR DILITHIUM_SYSTEM_PROCESSOR_LC MATCHES "amd64")
  set(DILITHIUM_HOST_IS_X86 ON)
endif()

option(DILITHIUM_BUILD_SHARED "Build shared instead of static libraries" OFF)
option(DILITHIUM_ENABLE_REF "Build the reference implementation" ON)
option(DILITHIUM_ENABLE_AVX2 "Build the AVX2 implementation" ${DILITHIUM_HOST_IS_X86})
option(DILITHIUM_ENABLE_TESTS "Build the test executables" ON)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(CTest)

if(DILITHIUM_ENABLE_REF)
  add_subdirectory(ref)
endif()

if(DILITHIUM_ENABLE_AVX2)
  add_subdirectory(avx2)
endif()
