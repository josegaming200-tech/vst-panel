cmake_minimum_required(VERSION 3.28...3.30)

include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/common/bootstrap.cmake" NO_POLICY_SCOPE)

project(${_name} VERSION ${_version})

option(ENABLE_FRONTEND_API "Use obs-frontend-api for UI functionality" OFF)
option(ENABLE_QT "Use Qt functionality" OFF)

include(compilerconfig)
include(defaults)
include(helpers)

add_library(${CMAKE_PROJECT_NAME} MODULE)

find_package(libobs REQUIRED)
target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE OBS::libobs)

if(ENABLE_FRONTEND_API)
  find_package(obs-frontend-api REQUIRED)
  target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE OBS::obs-frontend-api)
endif()

if(ENABLE_QT)
  find_package(Qt6 COMPONENTS Widgets Core)
  target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE Qt6::Core Qt6::Widgets)
  target_compile_options(
    ${CMAKE_PROJECT_NAME}
    PRIVATE $<$<C_COMPILER_ID:Clang,AppleClang>:-Wno-quoted-include-in-framework-header -Wno-comma>
  )
  set_target_properties(
    ${CMAKE_PROJECT_NAME}
    PROPERTIES AUTOMOC ON AUTOUIC ON AUTORCC ON
  )
endif()

target_sources(
  ${CMAKE_PROJECT_NAME}
  PRIVATE
    src/obs-vst.cpp
    src/VSTPlugin.cpp
    src/EditorWidget.cpp
    src/headers/EditorWidget.h
    src/headers/VSTPlugin.h
    src/headers/vst-plugin-callbacks.hpp
    src/vst_header/aeffectx.h
)
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE src/vst_header)

if(WIN32)
  target_sources(${CMAKE_PROJECT_NAME} PRIVATE src/win/EditorWidget-win.cpp src/win/VSTPlugin-win.cpp)
  target_compile_definitions(${CMAKE_PROJECT_NAME} PRIVATE NOMINMAX)
elseif(APPLE)
  enable_language(OBJC OBJCXX)
  target_sources(${CMAKE_PROJECT_NAME} PRIVATE src/mac/EditorWidget-osx.mm src/mac/VSTPlugin-osx.mm)
  set_target_properties(${CMAKE_PROJECT_NAME} PROPERTIES XCODE_ATTRIBUTE_CLANG_ENABLE_OBJC_ARC YES)
  target_link_libraries(
    ${CMAKE_PROJECT_NAME}
    PRIVATE "$<LINK_LIBRARY:FRAMEWORK,Cocoa.framework>" "$<LINK_LIBRARY:FRAMEWORK,Foundation.framework>"
  )
endif()

set_target_properties_plugin(${CMAKE_PROJECT_NAME} PROPERTIES OUTPUT_NAME ${_name})
