cmake_minimum_required(VERSION 3.10)

set(CMAKE_CXX_STANDARD 20)

project(ReStreamer)

option(CAMERA_STREAMER "Build as camera streamer app" OFF)
option(V4L2_RESTREAMER "Build as app to restream video from V4L2 device" OFF)
option(ONVIF_SUPPORT "ONVIF support" ON)
option(ADDRESS_SANITIZER "Enable address sanitazer" ON)
option(SSDP_SUPPORT "SSDP support" ON)

if(DEFINED ENV{SNAPCRAFT_PROJECT_NAME})
    add_definitions(-DSNAPCRAFT_BUILD=1)
    set(SNAPCRAFT_BUILD YES)

    if("$ENV{CRAFT_ARCH_BUILD_FOR}" STREQUAL "arm64")
        set(ADDRESS_SANITIZER OFF CACHE BOOL "arm64 has some compatibility issues with libasan" FORCE)
    endif()
endif()

if(ADDRESS_SANITIZER)
    add_compile_options("$<$<CONFIG:RelWithDebInfo>:-fno-omit-frame-pointer;-fsanitize=address>")
    add_compile_options("$<$<CONFIG:Debug>:-fno-omit-frame-pointer;-fsanitize=address>")
    add_link_options("$<$<CONFIG:RelWithDebInfo>:-fsanitize=address>")
    add_link_options("$<$<CONFIG:Debug>:-fsanitize=address>")
endif()

if(CAMERA_STREAMER)
    add_definitions(-DBUILD_AS_CAMERA_STREAMER=1)
    set(ONVIF_SUPPORT OFF CACHE BOOL "ONVIF not used by camera streamer" FORCE)
elseif(V4L2_RESTREAMER)
    add_definitions(-DBUILD_AS_V4L2_RESTREAMER=1)
    set(ONVIF_SUPPORT OFF CACHE BOOL "ONVIF not used by V4L2 restreamer" FORCE)
else()
    set(SSDP_SUPPORT OFF CACHE BOOL "Regular build doesn't use SSDP" FORCE)
endif()

if(ONVIF_SUPPORT)
    add_definitions(-DONVIF_SUPPORT=1)
endif()

if(SSDP_SUPPORT)
    add_definitions(-DSSDP_SUPPORT=1)
endif()

add_subdirectory(WebRTSP)
add_subdirectory(www)
if(SSDP_SUPPORT)
    add_subdirectory(SSDP)
endif()

find_package(Threads REQUIRED)
find_package(PkgConfig REQUIRED)

pkg_search_module(LIBCONFIG REQUIRED libconfig)
pkg_search_module(LIBNICE REQUIRED nice)

set(SOURCES
    README.md
    BUILD.md
    enableTLS.sh
    Log.h
    Log.cpp
    Config.h
    main.cpp
    ReStreamer.h
    ReStreamer.cpp
    AgentClientSession.h
    AgentClientSession.cpp
)

if(CAMERA_STREAMER)
    set(VARIANT_SOURCES
        BasicServerSession.h
        BasicServerSession.cpp
        camera-streamer.conf.sample
    )
elseif(V4L2_RESTREAMER)
    set(VARIANT_SOURCES
        BasicServerSession.h
        BasicServerSession.cpp
        v4l2-restreamer.conf.sample
    )
else()
    set(VARIANT_SOURCES
        stun.h
        stun.cpp
        SnapCoturnHelpers.h
        SnapCoturnHelpers.cpp
        FileMonitor.h
        FileMonitor.cpp
        ServerSession.h
        ServerSession.cpp
        AgentServerSession.h
        AgentServerSession.cpp
        restreamer.conf.sample
    )
endif()

file(GLOB_RECURSE SNAP RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
    snap/*
)

add_executable(${PROJECT_NAME} ${SOURCES} ${VARIANT_SOURCES} ${SNAP})
target_include_directories(${PROJECT_NAME} PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/WebRTSP
    ${LIBCONFIG_INCLUDE_DIRS}
    ${SPDLOG_INCLUDE_DIRS}
    ${LIBNICE_INCLUDE_DIRS}
)
target_compile_options(${PROJECT_NAME} PUBLIC
    ${SPDLOG_CFLAGS_OTHER}
)
target_link_libraries(${PROJECT_NAME}
    ${LIBCONFIG_LIBRARIES}
    ${SPDLOG_LDFLAGS}
    ${LIBNICE_LDFLAGS}
    Http
    RtspParser
    Signalling
    RtStreaming
)
if(CAMERA_STREAMER)
    set_target_properties(${PROJECT_NAME} PROPERTIES OUTPUT_NAME "CameraStreamer")
elseif(V4L2_RESTREAMER)
    set_target_properties(${PROJECT_NAME} PROPERTIES OUTPUT_NAME "V4L2ReStreamer")
endif()

if(SSDP_SUPPORT)
    target_link_libraries(${PROJECT_NAME} SSDP)
endif()

if(SNAPCRAFT_BUILD)
    install(TARGETS ${PROJECT_NAME} DESTINATION bin)
    if(CAMERA_STREAMER)
        install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/camera-streamer.conf.sample DESTINATION etc)
    elseif(V4L2_RESTREAMER)
        install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/v4l2-restreamer.conf.sample DESTINATION etc)
        install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/default.edid DESTINATION share)
    else()
        install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/restreamer.conf.sample DESTINATION etc)
    endif()
endif()
