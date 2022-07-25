CMAKE_MINIMUM_REQUIRED(VERSION 3.2)
project(caps)
set(VERSION 2.0.0)

option(BUILD_TEST "build test programs" OFF)

set(CMAKE_CXX_STANDARD 11)

add_library(caps SHARED src/caps.cpp src/member.h include/caps.h)
target_include_directories(caps INTERFACE
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include/caps>
)
target_include_directories(caps PRIVATE include)
set_target_properties(caps PROPERTIES
  PUBLIC_HEADER include/caps.h
)

install(TARGETS caps
  EXPORT caps-config
  LIBRARY DESTINATION lib
  PUBLIC_HEADER DESTINATION include/caps
)
install(EXPORT caps-config
  DESTINATION lib/cmake/caps
  NAMESPACE rokid::
)

if (BUILD_TEST)
find_package(GTest REQUIRED)
file(GLOB caps_test_SOURCES
  tests/*.cpp
)
set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(Threads REQUIRED)
add_executable(caps-tests ${caps_test_SOURCES})
target_include_directories(caps-tests PRIVATE src)
target_link_libraries(caps-tests
  caps
  Threads::Threads
  GTest::gtest
)
endif(BUILD_TEST)
