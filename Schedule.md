# Project Schedule — Embedded Linux Camera Streamer

## Status Icons

:x: Not started  
:heavy_plus_sign: In Progress  
:heavy_check_mark: Complete  
:red_circle: Blocked  

## Project Backlog

| Target Milestone | Status | Owner | Task |
| --- | --- | --- | --- |
| Sprint 1 | :heavy_check_mark: | Ha Van Duc | Yocto environment setup (poky kirkstone, meta-raspberrypi, meta-openembedded) |
| Sprint 1 | :heavy_check_mark: | Ha Van Duc | Configure `build.sh` for Raspberry Pi 4B (`raspberrypi4-64` machine) |
| Sprint 1 | :heavy_check_mark: | Ha Van Duc | Build and flash `core-image-aesd` to SD card |
| Sprint 2 | :heavy_plus_sign: | Ha Van Duc | Add camera streamer application recipe to `meta-aesd` (cross-compile OpenCV + OpenSSL for ARM64) |
| Sprint 2 | :x: | Ha Van Duc | Test camera frame capture on RPi4B (USB webcam) |
| Sprint 2 | :x: | Ha Van Duc | Validate TLS-encrypted frame streaming from RPi to remote PC |
| Sprint 3 | :x: | Ha Van Duc | Performance tuning (ring queue depth, JPEG quality, reconnect logic) |
| Sprint 3 | :x: | Ha Van Duc | Full system integration test: camera → RPi → TLS → server display |
| Sprint 3 | :x: | Ha Van Duc | Final project video recording and submission |

## Project Schedule Link
https://github.com/users/HaVanDuc2002/projects/3

