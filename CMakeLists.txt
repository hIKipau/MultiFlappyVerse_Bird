cmake_minimum_required(VERSION 3.20)
project(flappy_sanyok LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Код написан под SFML 2.x. Homebrew: brew install sfml@2
# (формула keg-only, поэтому добавляем её префикс вручную)
list(APPEND CMAKE_PREFIX_PATH
    /opt/homebrew/opt/sfml@2   # Apple Silicon
    /usr/local/opt/sfml@2)     # Intel

find_package(SFML 2.5 COMPONENTS graphics window system audio REQUIRED)

file(GLOB SOURCES CONFIGURE_DEPENDS ${CMAKE_SOURCE_DIR}/*.cpp)
add_executable(flappy_sanyok ${SOURCES})

target_link_libraries(flappy_sanyok PRIVATE
    sfml-graphics sfml-window sfml-system sfml-audio)

# Копируем ресурсы рядом с бинарником
file(COPY ${CMAKE_SOURCE_DIR}/Resources DESTINATION ${CMAKE_BINARY_DIR})
