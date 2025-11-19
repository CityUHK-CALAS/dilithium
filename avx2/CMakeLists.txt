if(NOT DILITHIUM_ENABLE_AVX2)
  return()
endif()

if(NOT DEFINED DILITHIUM_SYSTEM_PROCESSOR_LC)
  string(TOLOWER "${CMAKE_SYSTEM_PROCESSOR}" DILITHIUM_SYSTEM_PROCESSOR_LC)
endif()

set(_dilithium_host_supports_avx2 OFF)
if(DILITHIUM_SYSTEM_PROCESSOR_LC MATCHES "x86" OR DILITHIUM_SYSTEM_PROCESSOR_LC MATCHES "amd64")
  set(_dilithium_host_supports_avx2 ON)
endif()

if(NOT _dilithium_host_supports_avx2)
  message(STATUS "Skipping AVX2 build because the host architecture does not support x86 instructions.")
  return()
endif()

set(DILITHIUM_MODES 2 3 5)
set(AVX2_CORE_SOURCES
  sign.c
  packing.c
  polyvec.c
  poly.c
  ntt.S
  invntt.S
  pointwise.S
  shuffle.S
  consts.c
  rejsample.c
  rounding.c
)

set(AVX2_WARNING_FLAGS
  -Wall -Wextra -Wpedantic -Wmissing-prototypes -Wredundant-decls
  -Wshadow -Wpointer-arith
)
set(AVX2_OPT_FLAGS -mavx2 -mpopcnt -march=native -mtune=native -O3)

set(AVX2_LIB_TYPE STATIC)
if(DILITHIUM_BUILD_SHARED)
  set(AVX2_LIB_TYPE SHARED)
endif()

function(avx2_apply_target_settings target)
  target_include_directories(${target} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
  target_compile_options(${target} PRIVATE ${AVX2_WARNING_FLAGS} ${AVX2_OPT_FLAGS})
endfunction()

add_library(pqcrystals_fips202_avx2 ${AVX2_LIB_TYPE} fips202.c)
avx2_apply_target_settings(pqcrystals_fips202_avx2)
set_target_properties(pqcrystals_fips202_avx2 PROPERTIES OUTPUT_NAME pqcrystals_fips202_avx2)

add_library(pqcrystals_fips202x4_avx2 ${AVX2_LIB_TYPE} fips202x4.c f1600x4.S)
avx2_apply_target_settings(pqcrystals_fips202x4_avx2)
set_target_properties(pqcrystals_fips202x4_avx2 PROPERTIES OUTPUT_NAME pqcrystals_fips202x4_avx2)

foreach(mode ${DILITHIUM_MODES})
  add_library(pqcrystals_dilithium${mode}_avx2 ${AVX2_LIB_TYPE}
    ${AVX2_CORE_SOURCES}
    symmetric-shake.c
  )
  target_compile_definitions(pqcrystals_dilithium${mode}_avx2 PRIVATE DILITHIUM_MODE=${mode})
  avx2_apply_target_settings(pqcrystals_dilithium${mode}_avx2)
  target_link_libraries(pqcrystals_dilithium${mode}_avx2 PRIVATE
    pqcrystals_fips202_avx2
    pqcrystals_fips202x4_avx2)
  set_target_properties(pqcrystals_dilithium${mode}_avx2 PROPERTIES
    OUTPUT_NAME pqcrystals_dilithium${mode}_avx2)
endforeach()

if(DILITHIUM_ENABLE_TESTS AND BUILD_TESTING)
  set(AVX2_TEST_OUTPUT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/test)

  function(add_avx2_mode_test name mode)
    set(extra_sources ${ARGN})
    add_executable(avx2_${name}${mode}
      test/${name}.c
      ${extra_sources}
    )
    target_link_libraries(avx2_${name}${mode} PRIVATE
      pqcrystals_dilithium${mode}_avx2
      pqcrystals_fips202_avx2
      pqcrystals_fips202x4_avx2
    )
    target_compile_definitions(avx2_${name}${mode} PRIVATE DILITHIUM_MODE=${mode})
    target_include_directories(avx2_${name}${mode} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test
    )
    target_compile_options(avx2_${name}${mode} PRIVATE ${AVX2_WARNING_FLAGS} ${AVX2_OPT_FLAGS})
    set_target_properties(avx2_${name}${mode} PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY ${AVX2_TEST_OUTPUT_DIR}
      OUTPUT_NAME ${name}${mode}
    )
    add_test(NAME avx2_${name}${mode}
      COMMAND $<TARGET_FILE:avx2_${name}${mode}>)
  endfunction()

  foreach(mode ${DILITHIUM_MODES})
    add_avx2_mode_test(test_dilithium ${mode} randombytes.c)
    add_avx2_mode_test(test_vectors ${mode})
  endforeach()

  function(add_avx2_speed_test mode)
    add_executable(avx2_test_speed${mode}
      test/test_speed.c
      test/speed_print.c
      test/cpucycles.c
      randombytes.c
    )
    target_link_libraries(avx2_test_speed${mode} PRIVATE
      pqcrystals_dilithium${mode}_avx2
      pqcrystals_fips202_avx2
      pqcrystals_fips202x4_avx2
    )
    target_compile_definitions(avx2_test_speed${mode} PRIVATE DILITHIUM_MODE=${mode})
    target_include_directories(avx2_test_speed${mode} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test
    )
    target_compile_options(avx2_test_speed${mode} PRIVATE ${AVX2_WARNING_FLAGS} ${AVX2_OPT_FLAGS})
    set_target_properties(avx2_test_speed${mode} PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY ${AVX2_TEST_OUTPUT_DIR}
      OUTPUT_NAME test_speed${mode}
    )
    add_test(NAME avx2_test_speed${mode}
      COMMAND $<TARGET_FILE:avx2_test_speed${mode}>)
  endfunction()

  foreach(mode ${DILITHIUM_MODES})
    add_avx2_speed_test(${mode})
  endforeach()

  add_executable(avx2_test_mul
    test/test_mul.c
    randombytes.c
  )
  target_link_libraries(avx2_test_mul PRIVATE
    pqcrystals_dilithium2_avx2
    pqcrystals_fips202_avx2
    pqcrystals_fips202x4_avx2
  )
  target_include_directories(avx2_test_mul PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/test
  )
  target_compile_options(avx2_test_mul PRIVATE ${AVX2_WARNING_FLAGS} ${AVX2_OPT_FLAGS})
  set_target_properties(avx2_test_mul PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${AVX2_TEST_OUTPUT_DIR}
    OUTPUT_NAME test_mul
  )
  add_test(NAME avx2_test_mul COMMAND $<TARGET_FILE:avx2_test_mul>)
endif()

