cmake_minimum_required(VERSION 3.16)
project(q2repro_game CXX)

# Only the Quake II rerelease's game library (subprojects/rerelease-game: the KEX game API 2023 with its client game,
# as subprojects/rerelease-game/meson.build builds it), for engines that run the rerelease's game code (FTEQW on
# Android). The engine itself is built with meson.
#
# fmt and jsoncpp: the parent project's targets when it has them (fmt::fmt, jsoncpp), else installed packages.
set(RR_DIR "${CMAKE_CURRENT_SOURCE_DIR}/subprojects/rerelease-game/rerelease")

file(GLOB_RECURSE RR_SOURCES CONFIGURE_DEPENDS "${RR_DIR}/*.cpp")

if(NOT TARGET fmt::fmt)
    find_package(fmt REQUIRED)
endif()
if(NOT TARGET jsoncpp)
    find_package(jsoncpp REQUIRED)
    add_library(jsoncpp ALIAS JsonCpp::JsonCpp)
endif()

add_library(q2repro SHARED ${RR_SOURCES})
target_compile_features(q2repro PRIVATE cxx_std_17)
set_target_properties(q2repro PROPERTIES CXX_EXTENSIONS OFF CXX_VISIBILITY_PRESET hidden VISIBILITY_INLINES_HIDDEN ON)
target_include_directories(q2repro PRIVATE "${RR_DIR}")
target_compile_definitions(q2repro PRIVATE KEX_Q2_GAME KEX_Q2GAME_EXPORTS KEX_Q2GAME_DYNAMIC NO_FMT_SOURCE)
target_compile_options(q2repro PRIVATE -Wno-unknown-warning-option -Wno-class-memaccess -Wno-narrowing -Wno-sign-compare
    -Wno-nontrivial-memcall)
target_link_libraries(q2repro PRIVATE fmt::fmt jsoncpp)
