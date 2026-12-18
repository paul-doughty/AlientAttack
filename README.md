# Alien Attack (CLion/CMake)

This project now builds with CMake and can be opened directly in CLion from this folder.

## Dependencies

Install development packages for:

- SDL2
- SDL2_image
- SDL2_mixer
- zlib

## Build in CLion

1. Open `Alien Attack` in CLion.
2. Let CLion load `CMakeLists.txt`.
3. Build and run the `alien_attack` target.

The build copies `src/assets` to the executable output directory so runtime asset paths continue to work.
