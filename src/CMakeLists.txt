# The Flutter tooling requires that developers have CMake 3.10 or later
# installed. You should not increase this version, as doing so will cause
# the plugin to fail to compile for some customers of the plugin.
cmake_minimum_required(VERSION 3.10)

project(open_cv_edge_detection_library VERSION 0.0.1 LANGUAGES C)

add_library(open_cv_edge_detection SHARED
  "open_cv_edge_detection.c"
)

set_target_properties(open_cv_edge_detection PROPERTIES
  PUBLIC_HEADER open_cv_edge_detection.h
  OUTPUT_NAME "open_cv_edge_detection"
)

target_compile_definitions(open_cv_edge_detection PUBLIC DART_SHARED_LIB)

if (ANDROID)
  # Support Android 15 16k page size
  target_link_options(open_cv_edge_detection PRIVATE "-Wl,-z,max-page-size=16384")
endif()
