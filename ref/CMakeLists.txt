if(NOT DILITHIUM_ENABLE_REF)
  return()
endif()

set(DILITHIUM_MODES 2 3 5)
set(REF_CORE_SOURCES
  sign.c
  packing.c
  polyvec.c
  poly.c
  ntt.c
  reduce.c
  rounding.c
)

set(REF_WARNING_FLAGS
  -Wall -Wextra -Wpedantic -Wmissing-prototypes -Wredundant-decls
  -Wshadow -Wvla -Wpointer-arith
)
set(REF_OPT_FLAGS -O3 -fomit-frame-pointer)

set(REF_LIB_TYPE STATIC)
if(DILITHIUM_BUILD_SHARED)
  set(REF_LIB_TYPE SHARED)
endif()

function(ref_apply_target_settings target)
  target_include_directories(${target} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
  target_compile_options(${target} PRIVATE ${REF_WARNING_FLAGS} ${REF_OPT_FLAGS})
endfunction()

add_library(pqcrystals_fips202_ref ${REF_LIB_TYPE} fips202.c)
ref_apply_target_settings(pqcrystals_fips202_ref)
set_target_properties(pqcrystals_fips202_ref PROPERTIES OUTPUT_NAME pqcrystals_fips202_ref)

enable_language(C)

foreach(mode ${DILITHIUM_MODES})
  add_library(pqcrystals_dilithium${mode}_ref ${REF_LIB_TYPE}
    ${REF_CORE_SOURCES}
    symmetric-shake.c
  )
  target_compile_definitions(pqcrystals_dilithium${mode}_ref PRIVATE DILITHIUM_MODE=${mode})
  ref_apply_target_settings(pqcrystals_dilithium${mode}_ref)
  set_target_properties(pqcrystals_dilithium${mode}_ref PROPERTIES
    OUTPUT_NAME pqcrystals_dilithium${mode}_ref)
endforeach()

if(DILITHIUM_ENABLE_TESTS AND BUILD_TESTING)
  set(REF_TEST_OUTPUT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/test)

  function(add_ref_mode_test name mode)
    set(extra_sources ${ARGN})
    add_executable(ref_${name}${mode}
      test/${name}.c
      ${extra_sources}
    )
    target_link_libraries(ref_${name}${mode} PRIVATE
      pqcrystals_dilithium${mode}_ref
      pqcrystals_fips202_ref
    )
    target_compile_definitions(ref_${name}${mode} PRIVATE DILITHIUM_MODE=${mode})
    target_include_directories(ref_${name}${mode} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test
    )
    target_compile_options(ref_${name}${mode} PRIVATE ${REF_WARNING_FLAGS} ${REF_OPT_FLAGS})
    set_target_properties(ref_${name}${mode} PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY ${REF_TEST_OUTPUT_DIR}
      OUTPUT_NAME ${name}${mode}
    )
    add_test(NAME ref_${name}${mode}
      COMMAND $<TARGET_FILE:ref_${name}${mode}>)
  endfunction()

  foreach(mode ${DILITHIUM_MODES})
    add_ref_mode_test(test_dilithium ${mode} randombytes.c)
    add_ref_mode_test(test_vectors ${mode})
  endforeach()

  function(add_ref_speed_test mode)
    add_executable(ref_test_speed${mode}
      test/test_speed.c
      test/speed_print.c
      test/cpucycles.c
      randombytes.c
    )
    target_link_libraries(ref_test_speed${mode} PRIVATE
      pqcrystals_dilithium${mode}_ref
      pqcrystals_fips202_ref
    )
    target_compile_definitions(ref_test_speed${mode} PRIVATE DILITHIUM_MODE=${mode})
    target_include_directories(ref_test_speed${mode} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test
    )
    target_compile_options(ref_test_speed${mode} PRIVATE ${REF_WARNING_FLAGS} ${REF_OPT_FLAGS})
    set_target_properties(ref_test_speed${mode} PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY ${REF_TEST_OUTPUT_DIR}
      OUTPUT_NAME test_speed${mode}
    )
    add_test(NAME ref_test_speed${mode}
      COMMAND $<TARGET_FILE:ref_test_speed${mode}>)
  endfunction()

  foreach(mode ${DILITHIUM_MODES})
    add_ref_speed_test(${mode})
  endforeach()

  add_executable(ref_test_mul
    test/test_mul.c
    randombytes.c
  )
  target_link_libraries(ref_test_mul PRIVATE
    pqcrystals_dilithium2_ref
    pqcrystals_fips202_ref)
  target_include_directories(ref_test_mul PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/test
  )
  target_compile_options(ref_test_mul PRIVATE ${REF_WARNING_FLAGS} ${REF_OPT_FLAGS})
  set_target_properties(ref_test_mul PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY ${REF_TEST_OUTPUT_DIR}
    OUTPUT_NAME test_mul
  )
  add_test(NAME ref_test_mul COMMAND $<TARGET_FILE:ref_test_mul>)
endif()

find_package(OpenSSL)
if(OpenSSL_FOUND)
  foreach(mode ${DILITHIUM_MODES})
    add_executable(ref_PQCgenKAT_sign${mode}
      nistkat/PQCgenKAT_sign.c
      nistkat/rng.c
    )
    target_link_libraries(ref_PQCgenKAT_sign${mode} PRIVATE
      pqcrystals_dilithium${mode}_ref
      pqcrystals_fips202_ref
      OpenSSL::Crypto
    )
    target_compile_definitions(ref_PQCgenKAT_sign${mode} PRIVATE DILITHIUM_MODE=${mode})
    target_include_directories(ref_PQCgenKAT_sign${mode} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/nistkat
    )
    target_compile_options(ref_PQCgenKAT_sign${mode} PRIVATE
      -Wno-unused-result
      ${REF_OPT_FLAGS}
    )
    set_target_properties(ref_PQCgenKAT_sign${mode} PROPERTIES
      RUNTIME_OUTPUT_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/nistkat
      OUTPUT_NAME PQCgenKAT_sign${mode}
    )
  endforeach()
else()
  message(STATUS "OpenSSL not found. Skipping reference NIST KAT generators.")
endif()
