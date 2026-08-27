cmake_minimum_required(VERSION 3.21)

file(READ "${CMAKE_CURRENT_SOURCE_DIR}/asio/include/asio/version.hpp" asio_version_header)
string(REGEX MATCH "#define ASIO_VERSION ([0-9]+)" _ "${asio_version_header}")
set(asio_version_number "${CMAKE_MATCH_1}")
math(EXPR asio_version_major "${asio_version_number} / 100000")
math(EXPR asio_version_minor "${asio_version_number} / 100 % 1000")
math(EXPR asio_version_patch "${asio_version_number} % 100")

project(asio
    VERSION ${asio_version_major}.${asio_version_minor}.${asio_version_patch}
    DESCRIPTION "Asio C++ library for network and low-level I/O programming"
    HOMEPAGE_URL "https://think-async.com/Asio/"
    LANGUAGES CXX)

option(ASIO_INSTALL "Generate the install target for asio" ${PROJECT_IS_TOP_LEVEL})

include(GNUInstallDirs)
find_package(Threads REQUIRED)

add_library(asio INTERFACE)
add_library(asio::asio ALIAS asio)

target_include_directories(asio INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/asio/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")
target_compile_features(asio INTERFACE cxx_std_11)
target_link_libraries(asio INTERFACE Threads::Threads)

if(WIN32)
    target_link_libraries(asio INTERFACE ws2_32 mswsock)
endif()

if(NOT ASIO_INSTALL)
    return()
endif()

include(CMakePackageConfigHelpers)

install(DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/asio/include/"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
    FILES_MATCHING PATTERN "*.hpp" PATTERN "*.ipp")

install(TARGETS asio EXPORT asio-targets)

install(EXPORT asio-targets
    FILE asio-targets.cmake
    NAMESPACE asio::
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/asio")

configure_package_config_file(cmake/asio-config.cmake.in asio-config.cmake
    INSTALL_DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/asio")

write_basic_package_version_file(asio-config-version.cmake
    COMPATIBILITY SameMinorVersion)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/asio-config.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/asio-config-version.cmake"
    DESTINATION "${CMAKE_INSTALL_LIBDIR}/cmake/asio")
