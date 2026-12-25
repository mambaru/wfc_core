cmake_minimum_required(VERSION 3.10)

project(wfc_core VERSION "0.9.14")

include(cmake/ci.cmake)

env_option(WITH_PROMETHEUS "Build with prometheus module" ON)

add_definitions(-DWITH_PROMETHEUS=${WITH_PROMETHEUS})

if ( WITH_PROMETHEUS )
  message(STATUS "Build with prometheus module WITH_PROMETHEUS=ON")
endif()

wci_submodule(NAME wfc SUPERMODULE RECURSIVE)

if ( WITH_PROMETHEUS )
  include(${CMAKE_CURRENT_SOURCE_DIR}/cmake/prometheus_deps.cmake)
  wfc_prometheus_ensure_deps()

  find_package(prometheus-cpp QUIET)

  if(NOT prometheus-cpp_FOUND)
    # pull only; civetweb — единственный submodule (без googletest / SUPERMODULE)
    wfc_prometheus_build_and_import()
  endif()
endif()


enable_stat()

add_subdirectory(package)

if ( BUILD_TESTING )
  enable_testing()
  add_subdirectory(tests)
endif()

include(cmake/install.cmake)
