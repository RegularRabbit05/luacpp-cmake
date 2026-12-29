cmake_minimum_required(VERSION 3.14)
project(LuaCpp VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_CURRENT_SOURCE_DIR)
  set(LUACPP_IS_TOP_LEVEL ON)
else()
  set(LUACPP_IS_TOP_LEVEL OFF)
endif()

option(LUACPP_BUILD_EXAMPLES "Build LuaCpp examples" ${LUACPP_IS_TOP_LEVEL})
option(LUACPP_BUILD_TESTS "Build LuaCpp unit tests" ${LUACPP_IS_TOP_LEVEL})
option(BUILD_DOC "Build documentation" OFF)
option(LUACPP_BUILD_MODULES "Build C++ modules" OFF)

set(SOURCE_FILES
	Lua.hpp
	LuaCpp.hpp
	LuaVersion.cpp LuaVersion.hpp
	Engine/LuaState.cpp Engine/LuaState.hpp
	Engine/LuaType.cpp Engine/LuaType.hpp
	Engine/LuaTNil.cpp Engine/LuaTNil.hpp
	Engine/LuaTString.cpp Engine/LuaTString.hpp
	Engine/LuaTNumber.cpp Engine/LuaTNumber.hpp
	Engine/LuaTBoolean.cpp Engine/LuaTBoolean.hpp
	Engine/LuaTTable.cpp Engine/LuaTTable.hpp
	Engine/LuaTUserData.cpp Engine/LuaTUserData.hpp
	Engine/StatePool.cpp Engine/StatePool.hpp
	Engine/PoolConfig.hpp
	Engine/PoolManager.cpp Engine/PoolManager.hpp
	Engine/PooledState.hpp
	Registry/LuaRegistry.cpp Registry/LuaRegistry.hpp
	Registry/LuaCodeSnippet.cpp Registry/LuaCodeSnippet.hpp
	Registry/LuaCompiler.cpp Registry/LuaCompiler.hpp
	Registry/LuaCFunction.cpp Registry/LuaCFunction.hpp
	Registry/LuaLibrary.cpp Registry/LuaLibrary.hpp
	LuaContext.cpp LuaContext.hpp
	LuaMetaObject.cpp LuaMetaObject.hpp
)

include(GNUInstallDirs)
find_package(Lua REQUIRED)
find_package(Threads REQUIRED)

add_library(luacpp SHARED ${SOURCE_FILES})
add_library(luacpp_static STATIC ${SOURCE_FILES})
set_target_properties(luacpp_static PROPERTIES OUTPUT_NAME luacpp)

add_library(LuaCpp::shared ALIAS luacpp)
add_library(LuaCpp::static ALIAS luacpp_static)

foreach(tgt IN ITEMS luacpp luacpp_static)
  target_include_directories(${tgt}
    PUBLIC
      $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
      $<BUILD_INTERFACE:${LUA_INCLUDE_DIR}>
      $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}>
  )
  target_link_libraries(${tgt} PUBLIC ${LUA_LIBRARIES})
endforeach()

##########
# Examples
##########
if(LUACPP_BUILD_EXAMPLES)
  add_executable(example_helloworld Example/example_helloworld.cpp)
  target_link_libraries(example_helloworld PRIVATE LuaCpp::shared)

  add_executable(example_LuaLibrary Example/example_LuaLibrary.cpp)
  target_link_libraries(example_LuaLibrary PRIVATE LuaCpp::shared)

  add_executable(example_LuaMetaObject Example/example_LuaMetaObject.cpp)
  target_link_libraries(example_LuaMetaObject PRIVATE LuaCpp::shared)

  add_executable(example_AddCMetaMethod Example/example_AddCMetaMethod.cpp)
  target_link_libraries(example_AddCMetaMethod PRIVATE LuaCpp::shared)

  add_executable(example_StatePool Example/example_StatePool.cpp)
  target_link_libraries(example_StatePool PRIVATE LuaCpp::shared)

  add_executable(example_StatePoolAdvanced Example/example_StatePoolAdvanced.cpp)
  target_link_libraries(example_StatePoolAdvanced PRIVATE LuaCpp::shared Threads::Threads)

  add_custom_command(TARGET example_helloworld POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
      ${CMAKE_CURRENT_SOURCE_DIR}/Example/hello.lua
      ${CMAKE_CURRENT_BINARY_DIR}/hello.lua
    COMMENT "${CMAKE_CURRENT_BINARY_DIR}/hello.lua copied to build"
  )
endif()

########
# Install
########
include(CMakePackageConfigHelpers)

set(CMAKE_CONFIG_DEST "${CMAKE_INSTALL_LIBDIR}/${PROJECT_NAME}/cmake")
set(LuaCpp_INCLUDE_DIR "${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}")
set(LuaCpp_INSTALL_LIBDIR "${CMAKE_INSTALL_LIBDIR}")

set(LUACPP_INSTALL_TARGETS luacpp luacpp_static)

install(TARGETS luacpp luacpp_static
  EXPORT LuaCppTargets
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

install(FILES LuaCpp.hpp Lua.hpp LuaContext.hpp LuaMetaObject.hpp LuaVersion.hpp
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}"
)

install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/Registry ${CMAKE_CURRENT_SOURCE_DIR}/Engine
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}"
  FILES_MATCHING PATTERN "*.hpp"
)

configure_package_config_file(
  LuaCppConfig.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/LuaCppConfig.cmake
  INSTALL_DESTINATION "${CMAKE_CONFIG_DEST}"
  PATH_VARS
    LuaCpp_INCLUDE_DIR
    LuaCpp_INSTALL_LIBDIR
)

write_basic_package_version_file(
  ${CMAKE_CURRENT_BINARY_DIR}/LuaCppConfigVersion.cmake
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY SameMajorVersion
  ARCH_INDEPENDENT
)

install(EXPORT LuaCppTargets
  FILE LuaCppTargets.cmake
  NAMESPACE LuaCpp::
  DESTINATION ${CMAKE_CONFIG_DEST}
)

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/LuaCppConfigVersion.cmake
  ${CMAKE_CURRENT_BINARY_DIR}/LuaCppConfig.cmake
  DESTINATION ${CMAKE_CONFIG_DEST}
)

########
# Testing
########
if(LUACPP_BUILD_TESTS)
  enable_testing()

  if(TARGET GTest::gtest_main OR TARGET gtest_main)
    message(STATUS "LuaCpp: Using parent project's Google Test")
    include(GoogleTest)

    function(add_luacpp_test test_name source_file)
      add_executable(${test_name} ${source_file})
      if(TARGET GTest::gtest_main)
        target_link_libraries(${test_name} PRIVATE LuaCpp::static GTest::gtest_main Threads::Threads)
      else()
        target_link_libraries(${test_name} PRIVATE LuaCpp::static gtest_main Threads::Threads)
      endif()
      gtest_discover_tests(${test_name})
    endfunction()

    add_luacpp_test(testLuaContext UnitTest/TestLuaContext.cpp)
    add_luacpp_test(testLuaTypes UnitTest/TestLuaTypes.cpp)
    add_luacpp_test(testLuaCompiler UnitTest/TestLuaCompiler.cpp)
    add_luacpp_test(testLuaMetaObject UnitTest/TestLuaMetaObject.cpp)
    add_luacpp_test(testLuaContextNewState UnitTest/TestLuaContextNewState.cpp)
    add_luacpp_test(testLuaContextErrors UnitTest/TestLuaContextErrors.cpp)
    add_luacpp_test(testLuaLibrary UnitTest/TestLuaLibrary.cpp)
    add_luacpp_test(testStatePool UnitTest/TestStatePool.cpp)
    add_luacpp_test(testPoolManager UnitTest/TestPoolManager.cpp)
    add_luacpp_test(testLuaContextPooling UnitTest/TestLuaContextPooling.cpp)
  else()
    set(GOOGLETEST_INSTALL "${CMAKE_CURRENT_BINARY_DIR}/googletest-install")
    set(GOOGLETEST_INCLUDE "${GOOGLETEST_INSTALL}/include")
    include(ExternalProject)
    ExternalProject_Add(googletest
      GIT_REPOSITORY    https://github.com/google/googletest.git
      GIT_TAG           v1.14.0
      SOURCE_DIR        "${CMAKE_CURRENT_BINARY_DIR}/googletest-src"
      BINARY_DIR        "${CMAKE_CURRENT_BINARY_DIR}/googletest-build"
      CMAKE_ARGS        -DCMAKE_INSTALL_PREFIX=${GOOGLETEST_INSTALL} -DBUILD_GMOCK=OFF -DINSTALL_GTEST=ON
      TEST_COMMAND      ""
    )
    include(GoogleTest)

    set(LUACPP_TESTS
      "testLuaContext:UnitTest/TestLuaContext.cpp"
      "testLuaTypes:UnitTest/TestLuaTypes.cpp"
      "testLuaCompiler:UnitTest/TestLuaCompiler.cpp"
      "testLuaMetaObject:UnitTest/TestLuaMetaObject.cpp"
      "testLuaContextNewState:UnitTest/TestLuaContextNewState.cpp"
      "testLuaContextErrors:UnitTest/TestLuaContextErrors.cpp"
      "testLuaLibrary:UnitTest/TestLuaLibrary.cpp"
      "testStatePool:UnitTest/TestStatePool.cpp"
      "testPoolManager:UnitTest/TestPoolManager.cpp"
      "testLuaContextPooling:UnitTest/TestLuaContextPooling.cpp"
    )
    foreach(entry IN LISTS LUACPP_TESTS)
      string(REPLACE ":" ";" parts "${entry}")
      list(GET parts 0 test_name)
      list(GET parts 1 source_file)
      add_executable(${test_name} ${source_file})
      add_dependencies(${test_name} googletest)
      target_include_directories(${test_name} PRIVATE ${GOOGLETEST_INCLUDE})
      target_link_libraries(${test_name} PRIVATE
        LuaCpp::static
        ${GOOGLETEST_INSTALL}/lib/libgtest_main.a
        ${GOOGLETEST_INSTALL}/lib/libgtest.a
        Threads::Threads
      )
      gtest_discover_tests(${test_name})
    endforeach()
  endif()

  find_program(valgrind valgrind)
  if(valgrind)
    add_custom_target(test_memory
      COMMAND ${valgrind} -v --run-cxx-freeres=yes --run-libc-freeres=yes ${CMAKE_CTEST_COMMAND} --output-on-failure
      WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
    )
  endif()
endif()

########
# Coverage
########
if(CMAKE_BUILD_TYPE STREQUAL "Coverage" AND LUACPP_IS_TOP_LEVEL)
  if(NOT CMAKE_COMPILER_IS_GNUCXX AND NOT CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    message(WARNING "Coverage not yet implemented for compiler '${CMAKE_CXX_COMPILER_ID}'")
  else()
    target_compile_options(luacpp PRIVATE -fprofile-arcs -ftest-coverage)
    target_compile_options(luacpp_static PRIVATE -fprofile-arcs -ftest-coverage)
    target_link_options(luacpp PRIVATE -fprofile-arcs -ftest-coverage)
    target_link_options(luacpp_static PRIVATE -fprofile-arcs -ftest-coverage)

    find_program(gcovr gcovr)
    if(gcovr)
      add_custom_target(coverage-cli
        COMMAND ${CMAKE_CTEST_COMMAND} --output-on-failure
        COMMAND ${gcovr} --root ${CMAKE_CURRENT_SOURCE_DIR}
          --exclude ${CMAKE_CURRENT_SOURCE_DIR}/3rdparty
          --exclude ${CMAKE_CURRENT_SOURCE_DIR}/Example
          --exclude ${CMAKE_CURRENT_BINARY_DIR}
          --object-directory ${CMAKE_CURRENT_BINARY_DIR}
        WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
      )
    endif()
  endif()
endif()

##########
# Documents
##########
if(BUILD_DOC)
  find_package(Doxygen)
  if(DOXYGEN_FOUND)
    set(DOXYGEN_IN ${CMAKE_CURRENT_SOURCE_DIR}/docs/Doxyfile.in)
    set(DOXYGEN_OUT ${CMAKE_CURRENT_BINARY_DIR}/Doxyfile)
    if(EXISTS ${DOXYGEN_IN})
      configure_file(${DOXYGEN_IN} ${DOXYGEN_OUT} @ONLY)
      add_custom_target(doc_doxygen
        COMMAND ${DOXYGEN_EXECUTABLE} ${DOXYGEN_OUT}
        WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
        COMMENT "Generating API documentation with Doxygen"
        VERBATIM
      )
    endif()
  endif()
endif()

##########
# Modules
##########
if(LUACPP_BUILD_MODULES)
  add_library(luacpp_module)
  target_sources(luacpp_module
    PUBLIC
      FILE_SET CXX_MODULES FILES
        LuaCpp.cppm
  )
  target_compile_features(luacpp_module PUBLIC cxx_std_20)
  target_include_directories(luacpp_module PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}>
  )
  target_link_libraries(luacpp_module PUBLIC ${LUA_LIBRARIES})
  add_library(LuaCpp::module ALIAS luacpp_module)

  install(TARGETS luacpp_module
    EXPORT LuaCppTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    FILE_SET CXX_MODULES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/${PROJECT_NAME}
  )
endif()
