cmake_minimum_required(VERSION 3.21)
project(kaizian-calc LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

find_package(Qt6 REQUIRED COMPONENTS Core Gui Qml Quick QuickControls2 DBus Test)

# Everything but main.cpp, shared by the app and the tests, so each source
# compiles once and a new file in src/ needs no line here.
file(GLOB kaizian_calc_sources CONFIGURE_DEPENDS src/*.cpp src/*.h)
list(REMOVE_ITEM kaizian_calc_sources ${CMAKE_SOURCE_DIR}/src/main.cpp)
add_library(kaizian_calc_core STATIC ${kaizian_calc_sources})
target_include_directories(kaizian_calc_core PUBLIC src)
target_link_libraries(kaizian_calc_core PUBLIC
  Qt6::Core Qt6::Gui Qt6::Qml Qt6::Quick Qt6::QuickControls2 Qt6::DBus)
target_compile_options(kaizian_calc_core PUBLIC -Wall -Wextra)

add_executable(kaizian-calc src/main.cpp src/resources.qrc)
target_link_libraries(kaizian-calc PRIVATE kaizian_calc_core)

enable_testing()
add_executable(kaizian_calc_tests tests/kaizian_calc_tests.cpp)
target_link_libraries(kaizian_calc_tests PRIVATE kaizian_calc_core Qt6::Test)
add_test(NAME kaizian_calc_tests COMMAND kaizian_calc_tests)
set_tests_properties(kaizian_calc_tests PROPERTIES ENVIRONMENT QT_QPA_PLATFORM=offscreen)
