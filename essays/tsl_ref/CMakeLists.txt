cmake_minimum_required(VERSION 3.16)
project(tsl_ref LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_library(tsl_ref INTERFACE)
target_include_directories(tsl_ref INTERFACE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
)

enable_testing()

# Tests check behaviour with assert(); keep assertions live in every build type
# (Release adds -DNDEBUG, which would otherwise turn these tests into no-ops).
set(TSL_TESTS
    test_trit_compile
    test_policy_compile
    test_ops_tables
    test_add_sat_table
    test_serialize
    test_reduce
    test_cmp_policy
    test_toy_pipeline
    test_reduce_policy
    test_toy_masked_pipeline
)
foreach(t IN LISTS TSL_TESTS)
    add_executable(${t} tests/${t}.cpp)
    target_link_libraries(${t} PRIVATE tsl_ref)
    target_compile_options(${t} PRIVATE $<IF:$<CXX_COMPILER_ID:MSVC>,/UNDEBUG,-UNDEBUG>)
    add_test(NAME ${t} COMMAND ${t})
endforeach()

add_executable(bench_reduce bench/bench_reduce.cpp)
target_link_libraries(bench_reduce PRIVATE tsl_ref)

add_executable(bench_reduce_baseline bench/bench_reduce_baseline.cpp)
