# Final Project Video — Embedded Linux Camera Streamer

## Overview

This page provides an overview of Ha Van Duc's AESD Final Project: **Embedded Linux Camera Streamer on Raspberry Pi 4B**.

## Video

See https://drive.google.com/file/d/1AwdrYFJiemFnneYjKLECK6fQQ8sF6vH8/view?usp=sharing

The video demonstrates:

* Boot of the custom Yocto `core-image-aesd` image on Raspberry Pi 4B
* WiFi connection using `wpa_supplicant` (Vietnam region)
* Camera capture pipeline running via OpenCV / V4L2
* TLS-encrypted frame streaming from RPi4B to a remote server
* Live frame display on the receiving server

## Challenges

The most difficult challenges when implementing this project were:

* Cross-compiling OpenCV and OpenSSL for ARM64 (`cortexa72`) in Yocto — managing `DEPENDS`, `RDEPENDS`, and native vs. target sysroots
* Configuring the RPi4B BSP layer (`meta-raspberrypi`) in Yocto kirkstone to correctly support the CSI/USB camera with V4L2 kernel modules
* Ensuring the SPSC ring queue correctly handles backpressure when the network thread is slower than the camera capture rate without dropping frames silently

## Lessons Learned

The most important topics learned from this project were:

* How to write a Yocto recipe (`do_compile`, `do_install`, `FILESEXTRAPATHS`) to cross-compile a modern C++17 application with external library dependencies
* The complete Yocto layer stack required to bring up real hardware: BSP → distro → image → application layers
* Designing a binary network protocol (`FRAM` framing) that is robust to partial reads over TCP with TLS
* Real-time embedded constraints: balancing frame capture rate, queue depth, and network bandwidth on a constrained embedded system
