cmake_minimum_required(VERSION 3.16)
project(alien_attack LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(SDL2 REQUIRED)
find_package(SDL2_image REQUIRED)
find_package(SDL2_mixer REQUIRED)
find_package(ZLIB REQUIRED)

set(ALIEN_ATTACK_SOURCES
    src/AnimatedGraphic.cpp
    src/base64.cpp
    src/BulletHandler.cpp
    src/CollisionManager.cpp
    src/Game.cpp
    src/GameObjectFactory.cpp
    src/GameOverState.cpp
    src/GameStateMachine.cpp
    src/InputHandler.cpp
    src/Level.cpp
    src/LevelParser.cpp
    src/main.cpp
    src/MainMenuState.cpp
    src/MapLoader.cpp
    src/MenuButton.cpp
    src/ObjectLayer.cpp
    src/PauseState.cpp
    src/Player.cpp
    src/PlayState.cpp
    src/ScrollingBackground.cpp
    src/ShooterObject.cpp
    src/SoundManager.cpp
    src/StateParser.cpp
    src/TextureManager.cpp
    src/TileLayer.cpp
    ../tinyxml/tinystr.cpp
    ../tinyxml/tinyxml.cpp
    ../tinyxml/tinyxmlerror.cpp
    ../tinyxml/tinyxmlparser.cpp
)

add_executable(alien_attack ${ALIEN_ATTACK_SOURCES})

target_include_directories(alien_attack PRIVATE
    src
    ../tinyxml
)

target_link_libraries(alien_attack PRIVATE
    SDL2::SDL2
    SDL2_image::SDL2_image
    SDL2_mixer::SDL2_mixer
    ZLIB::ZLIB
)

if(TARGET SDL2::SDL2main)
    target_link_libraries(alien_attack PRIVATE SDL2::SDL2main)
endif()

add_custom_command(
    TARGET alien_attack POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_SOURCE_DIR}/src/assets
            $<TARGET_FILE_DIR:alien_attack>/assets
)
