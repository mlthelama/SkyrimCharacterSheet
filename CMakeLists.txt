cmake_minimum_required(VERSION 3.25)

set(NAME "SkyrimCharacterSheet")
set(VERSION 1.1.5.1)

# ---- Options ----

# ---- Cache build vars ----

macro(set_from_environment VARIABLE)
	if (NOT DEFINED ${VARIABLE} AND DEFINED ENV{${VARIABLE}})
		set(${VARIABLE} $ENV{${VARIABLE}})
	endif ()
endmacro()

set(SCS_COMMONLIB_ROOT "" CACHE PATH "CommonLibSSE-NG source checkout (optional, for Skyrim 1.7.x)")

if (NOT SCS_COMMONLIB_ROOT)
	set_from_environment(VCPKG_ROOT)

	if (DEFINED VCPKG_ROOT)
		set(CMAKE_TOOLCHAIN_FILE "${VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake" CACHE STRING "")
		set(VCPKG_TARGET_TRIPLET "x64-windows-static" CACHE STRING "")
	else ()
		message(
			WARNING
			"Variable VCPKG_ROOT is not set. Continuing without vcpkg."
		)
	endif ()

	set(Boost_USE_STATIC_RUNTIME OFF CACHE BOOL "")
	set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>" CACHE STRING "")
endif ()

option(ENABLE_SKYRIM_SE "Enable support for Skyrim SE in the dynamic runtime feature." ON)
option(ENABLE_SKYRIM_AE "Enable support for Skyrim AE in the dynamic runtime feature." ON)
option(ENABLE_SKYRIM_VR "Enable support for Skyrim VR in the dynamic runtime feature." OFF)
set(BUILD_TESTS OFF)

# ---- Project ----

project(
	${NAME} 
	VERSION ${VERSION}
	LANGUAGES CXX
)

configure_file(
	${CMAKE_CURRENT_SOURCE_DIR}/cmake/Version.h.in
	${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
	@ONLY
)

configure_file(
	${CMAKE_CURRENT_SOURCE_DIR}/cmake/version.rc.in
	${CMAKE_CURRENT_BINARY_DIR}/version.rc
	@ONLY
)

# ---- Include guards ----

if(PROJECT_SOURCE_DIR STREQUAL PROJECT_BINARY_DIR)
	message(
		FATAL_ERROR
			"In-source builds not allowed. Please make a new directory (called a build directory) and run CMake from there."
	)
endif()

# ---- Globals ----

if (MSVC)
	add_compile_definitions(
		_UNICODE
	)

	if (NOT ${CMAKE_GENERATOR} STREQUAL "Ninja")
		add_compile_options(
			/MP	# Build with Multiple Processes
		)
	endif ()
endif ()

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
if (NOT SCS_COMMONLIB_ROOT)
	set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)
	set(CMAKE_INTERPROCEDURAL_OPTIMIZATION_DEBUG OFF)
endif ()

set(Boost_USE_STATIC_LIBS ON)

# ---- Dependencies ----

#find_package(CommonLibSSE CONFIG REQUIRED)
find_package(spdlog REQUIRED CONFIG)
if (SCS_COMMONLIB_ROOT)
	set(ENABLE_SKYRIM_SE ON CACHE BOOL "" FORCE)
	set(ENABLE_SKYRIM_AE ON CACHE BOOL "" FORCE)
	set(ENABLE_SKYRIM_VR OFF CACHE BOOL "" FORCE)
	set(BUILD_TESTS OFF CACHE BOOL "" FORCE)
	set(COMMONLIB_PREBUILT OFF CACHE BOOL "" FORCE)
	set(COMMONLIB_ENABLE_IPO OFF CACHE BOOL "" FORCE)
	set(CommonLibPath "${SCS_COMMONLIB_ROOT}")
else ()
	find_package(nlohmann_json CONFIG REQUIRED)
	find_package(magic_enum CONFIG REQUIRED)
	find_package(fmt CONFIG REQUIRED)
	find_package(unordered_dense CONFIG REQUIRED)
	set(CommonLibPath "extern/CommonLibSSE-NG")
endif ()

find_path(CLIB_UTIL_INCLUDE_DIRS "ClibUtil/utils.hpp")
if (SCS_COMMONLIB_ROOT)
	find_path(TOMLPLUSPLUS_INCLUDE_DIRS "toml++/toml.h")
endif ()

set(CommonLibName "CommonLibSSE")
set(GameVersion "Skyrim")

# ---- Add source files ----

include(cmake/sourcelist.cmake)

source_group(
	TREE
		${CMAKE_CURRENT_SOURCE_DIR}
	FILES
		${sources}
)


source_group(
	TREE
		${CMAKE_CURRENT_BINARY_DIR}
	FILES
		${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
)

# ---- Create DLL ----

add_library(
	${PROJECT_NAME}
	SHARED
	${sources}
	${CMAKE_CURRENT_BINARY_DIR}/include/Version.h
	${CMAKE_CURRENT_BINARY_DIR}/version.rc
	.clang-format
	.editorconfig
	config/SkyrimCharacterSheet_Champion.json
	config/SkyrimCharacterSheet_Faction.json
	config/SkyrimCharacterSheet_Input.json
	config/SkyrimCharacterSheet_Keys.json
	config/SkyrimCharacterSheet_Menu.json
	config/SkyrimCharacterSheet_Player.json
	config/SkyrimCharacterSheet_Thane.json
)

target_compile_features(
	${PROJECT_NAME}
	PRIVATE
		cxx_std_23
)

add_subdirectory(${CommonLibPath} ${CommonLibName} EXCLUDE_FROM_ALL)


target_include_directories(
	${PROJECT_NAME}
	PRIVATE
		${CMAKE_CURRENT_BINARY_DIR}/include
		${CMAKE_CURRENT_SOURCE_DIR}/src
		${CLIB_UTIL_INCLUDE_DIRS}
		${TOMLPLUSPLUS_INCLUDE_DIRS}
)

if (SCS_COMMONLIB_ROOT)
	target_compile_definitions(${PROJECT_NAME} PRIVATE UNICODE _UNICODE)
	target_link_libraries(
		${PROJECT_NAME}
		PRIVATE
			spdlog::spdlog
			CommonLibSSE::CommonLibSSE
	)
else ()
	target_link_libraries(
		${PROJECT_NAME}
		PRIVATE
			spdlog::spdlog
			CommonLibSSE::CommonLibSSE
			nlohmann_json::nlohmann_json
			magic_enum::magic_enum
			unordered_dense::unordered_dense
	)
endif ()

if (MSVC AND NOT SCS_COMMONLIB_ROOT)
	target_compile_options(
		${PROJECT_NAME}
		PRIVATE
			/sdl	# Enable Additional Security Checks
			/utf-8	# Set Source and Executable character sets to UTF-8
			/Zi	# Debug Information Format

			/permissive-	# Standards conformance

			/Zc:alignedNew	# C++17 over-aligned allocation
			/Zc:auto	# Deduce Variable Type
			/Zc:char8_t
			/Zc:__cplusplus	# Enable updated __cplusplus macro
			/Zc:externC
			/Zc:externConstexpr	# Enable extern constexpr variables
			/Zc:forScope	# Force Conformance in for Loop Scope
			/Zc:hiddenFriend
			/Zc:implicitNoexcept	# Implicit Exception Specifiers
			/Zc:lambda
			/Zc:noexceptTypes	# C++17 noexcept rules
			/Zc:preprocessor	# Enable preprocessor conformance mode
			/Zc:referenceBinding	# Enforce reference binding rules
			/Zc:rvalueCast	# Enforce type conversion rules
			/Zc:sizedDealloc	# Enable Global Sized Deallocation Functions
			/Zc:strictStrings	# Disable string literal type conversion
			/Zc:ternary	# Enforce conditional operator rules
			/Zc:threadSafeInit	# Thread-safe Local Static Initialization
			/Zc:tlsGuards
			/Zc:trigraphs	# Trigraphs Substitution
			/Zc:wchar_t	# wchar_t Is Native Type

			/external:anglebrackets
			/external:W0

			/W4	# Warning level
			/WX	# Warning level (warnings are errors)

			"$<$<CONFIG:DEBUG>:>"
			"$<$<CONFIG:RELEASE>:/Zc:inline;/JMC-;/Ob3>"
	)

	target_link_options(
		${PROJECT_NAME}
		PRIVATE
			/WX	# Treat Linker Warnings as Errors

			"$<$<CONFIG:DEBUG>:/INCREMENTAL;/OPT:NOREF;/OPT:NOICF>"
			"$<$<CONFIG:RELEASE>:/INCREMENTAL:NO;/OPT:REF;/OPT:ICF;/DEBUG:FULL>"
	)
endif ()

target_precompile_headers(
	${PROJECT_NAME}
	PRIVATE
		src/PCH.h
)
