# SPDX-FileCopyrightText: Contributors to the Power Grid Model project <powergridmodel@lfenergy.org>
# SPDX-License-Identifier: MPL-2.0

cmake_minimum_required(VERSION 3.20)
project(pgm_bindings LANGUAGES CXX)

unset(LIBCLANG_INCLUDE_DIR CACHE)
find_path(LIBCLANG_INCLUDE_DIR NAMES clang-c/Index.h
    PATHS "${PGM_CLANG_DIR}/include" NO_DEFAULT_PATH REQUIRED)

unset(LIBCLANG_LIBRARY CACHE)
find_library(LIBCLANG_LIBRARY NAMES clang libclang
    PATHS "${PGM_CLANG_DIR}/lib" "${PGM_CLANG_DIR}/lib64" NO_DEFAULT_PATH REQUIRED)

add_executable(pgm-extract Extract.cpp)
target_compile_features(pgm-extract PRIVATE cxx_std_23)
target_include_directories(pgm-extract SYSTEM PRIVATE "${LIBCLANG_INCLUDE_DIR}")
target_link_libraries(pgm-extract PRIVATE "${LIBCLANG_LIBRARY}")
