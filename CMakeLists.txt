cmake_minimum_required(VERSION 3.14)
project(s2cpp LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# ---------------------------------------------------------------------------
# Options
# ---------------------------------------------------------------------------
option(S2_VULKAN  "Build with Vulkan backend"  OFF)
option(S2_CUDA    "Build with CUDA backend"    OFF)
option(S2_METAL   "Build with Metal backend"   OFF)
option(S2_BUILD_SHARED_LIBRARIES   "Compile S2 as a dynamic link library(dll) and a shared(.lib) library as well."   OFF)
option(S2_EMBED_GUI                "Embed gui/index.html into the binary (requires xxd)"                              ON)

# ---------------------------------------------------------------------------
# GGML (git submodule — not modified)
# ---------------------------------------------------------------------------
set(GGML_BUILD_TESTS  OFF CACHE BOOL "" FORCE)
set(GGML_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)

if(S2_VULKAN)
    set(GGML_VULKAN ON CACHE BOOL "" FORCE)
endif()
if(S2_CUDA)
    set(GGML_CUDA ON CACHE BOOL "" FORCE)
endif()
if(S2_METAL)
    set(GGML_METAL ON CACHE BOOL "" FORCE)
endif()

add_subdirectory(ggml)

# ---------------------------------------------------------------------------
# GUI embed — optional: regenerate include/index_html.hpp via xxd
# ---------------------------------------------------------------------------
if(S2_EMBED_GUI)
    find_program(XXD_EXECUTABLE xxd)
    if(NOT XXD_EXECUTABLE)
        message(WARNING "xxd not found — disabling S2_EMBED_GUI. "
                        "The server will still work (use curl, scripts, etc.). "
                        "Install xxd to enable the web GUI.")
        set(S2_EMBED_GUI OFF CACHE BOOL "" FORCE)
    endif()
endif()

if(S2_EMBED_GUI)
    set(INDEX_HTML_SRC  ${CMAKE_CURRENT_SOURCE_DIR}/gui/index.html)
    set(INDEX_HTML_HPP  ${CMAKE_CURRENT_SOURCE_DIR}/include/index_html.hpp)

    add_custom_command(
        OUTPUT  ${INDEX_HTML_HPP}
        COMMAND ${XXD_EXECUTABLE} -i gui/index.html > ${INDEX_HTML_HPP}
        DEPENDS ${INDEX_HTML_SRC}
        WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
        COMMENT "Generate include/index_html.hpp from gui/index.html"
        VERBATIM
    )
    add_custom_target(embed_gui DEPENDS ${INDEX_HTML_HPP})
else()
    add_custom_target(embed_gui)
endif()

# ---------------------------------------------------------------------------
# s2 executable
# ---------------------------------------------------------------------------
set(S2_SOURCES
    src/s2_export_api.cpp
    src/s2_audio.cpp
    src/s2_tokenizer.cpp
    src/s2_sampler.cpp
    src/s2_model.cpp
    src/s2_codec.cpp
    src/s2_prompt.cpp
    src/s2_generate.cpp
    src/s2_pipeline.cpp
    src/s2_server.cpp
    src/main.cpp
)

if(S2_BUILD_SHARED_LIBRARIES)
add_executable(s2 ${S2_SOURCES})
add_library(s2_dll SHARED ${S2_SOURCES})
add_library(s2_lib STATIC ${S2_SOURCES})
add_dependencies(s2     embed_gui)
add_dependencies(s2_dll embed_gui)
add_dependencies(s2_lib embed_gui)

target_include_directories(s2 PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/include
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/src          # for ggml-common.h etc.
)
target_include_directories(s2_dll PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/include
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/src          # for ggml-common.h etc.
)
target_include_directories(s2_lib PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/include
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/src          # for ggml-common.h etc.
)

target_link_libraries(s2 PRIVATE ggml)
target_link_libraries(s2_dll PRIVATE ggml)
target_link_libraries(s2_lib PRIVATE ggml)


target_compile_definitions(s2_dll PRIVATE S2_LIBRARY)
target_compile_definitions(s2_lib PRIVATE S2_LIBRARY)
if(S2_EMBED_GUI)
    target_compile_definitions(s2     PRIVATE S2_EMBED_GUI)
    target_compile_definitions(s2_dll PRIVATE S2_EMBED_GUI)
    target_compile_definitions(s2_lib PRIVATE S2_EMBED_GUI)
endif()
if(S2_VULKAN)
    target_compile_definitions(s2 PRIVATE GGML_USE_VULKAN)
	target_compile_definitions(s2_dll PRIVATE GGML_USE_VULKAN)
	target_compile_definitions(s2_lib PRIVATE GGML_USE_VULKAN)
endif()
if(S2_CUDA)
    target_compile_definitions(s2 PRIVATE GGML_USE_CUDA)
	target_compile_definitions(s2_dll PRIVATE GGML_USE_CUDA)
	target_compile_definitions(s2_lib PRIVATE GGML_USE_CUDA)
endif()


# Platform-specific
if(UNIX AND NOT APPLE)
    target_link_libraries(s2 PRIVATE pthread m)
	target_link_libraries(s2_dll PRIVATE pthread m)
	target_link_libraries(s2_lib PRIVATE pthread m)
endif()

# Install
install(TARGETS s2 RUNTIME DESTINATION bin)
install(TARGETS s2_dll RUNTIME DESTINATION bin)
install(TARGETS s2_lib RUNTIME DESTINATION bin)

else()
add_executable(s2 ${S2_SOURCES})
add_dependencies(s2 embed_gui)

target_include_directories(s2 PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/include
    ${CMAKE_CURRENT_SOURCE_DIR}/ggml/src          # for ggml-common.h etc.
)

target_link_libraries(s2 PRIVATE ggml)

if(S2_EMBED_GUI)
    target_compile_definitions(s2 PRIVATE S2_EMBED_GUI)
endif()

if(S2_VULKAN)
    target_compile_definitions(s2 PRIVATE GGML_USE_VULKAN)
endif()
if(S2_CUDA)
    target_compile_definitions(s2 PRIVATE GGML_USE_CUDA)
endif()
if(S2_METAL)
    target_compile_definitions(s2 PRIVATE GGML_USE_METAL)
endif()

# Platform-specific
if(UNIX AND NOT APPLE)
    target_link_libraries(s2 PRIVATE pthread m)
endif()

# Install
install(TARGETS s2 RUNTIME DESTINATION bin)

endif()









