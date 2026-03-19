# Overview

This project implements an **Embedded Linux Camera Streamer** on a Raspberry Pi 4B using a custom Yocto image. A USB/CSI camera captures frames on the RPi, encodes them as JPEG, and streams them over a TLS-encrypted TCP connection to a remote viewer.

The goal is to demonstrate embedded Linux development skills: custom Yocto layer, kernel module integration, network programming, and secure communication — all running on resource-constrained hardware.

## Block Diagram

```
┌──────────────────────────────────────────────────────────┐
│                  Raspberry Pi 4B                         │
│                                                          │
│  ┌──────────┐    ┌─────────────┐    ┌─────────────────┐  │
│  │  Camera  │───>│ Camera      │───>│   Ring Queue    │  │
│  │ (USB)    │    │ Thread      │    │   (SPSC)        │  │
│  └──────────┘    │(OpenCV/V4L2)│    └────────┬────────┘  │
│                  └─────────────┘             │           │
│                                              v           │
│                                    ┌─────────────────┐   │
│                                    │  Network Thread │   │
│                                    │  (TLS Client)   │   │
│                                    └────────┬────────┘   │
└─────────────────────────────────────────────┼────────────┘
                                              │ TLS/TCP
                                              v
                                   ┌────────────────────┐
                                   │   Remote Server    │
                                   │   (Linux PC)       │
                                   │   TLS Server +     │
                                   │   Frame Display    │
                                   └────────────────────┘
```

## Target Build System

**Yocto Project — Kirkstone release**

A custom `meta-aesd` layer is used to add the camera streamer application and all dependencies into a `core-image-aesd` image. 

## Hardware Platform

**Raspberry Pi 4B**

- Machine config: `raspberrypi4-64` (64-bit ARMv8 / Cortex-A72)
- Camera: USB webcam (UVC)

## Open Source Projects Used

| Project | Purpose |
|---|---|
| [OpenCV](https://opencv.org/) | Camera capture and JPEG encoding |
| [OpenSSL](https://www.openssl.org/) | TLS encryption for frame streaming |
| [wpa_supplicant](https://w1.fi/wpa_supplicant/) | WiFi connectivity |
| [V4L2](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html) | Linux Video4Linux2 camera interface |

## Previously Discussed Content

The following content from AESD lectures and assignments is reused or extended:

- **Assignment 6 (Yocto)**: Custom `meta-aesd` layer, `core-image-aesd` image recipe, `build.sh` script — extended for RPi4B target instead of QEMU.
- **aesdsocket**: Network socket patterns (producer-consumer, POSIX threads) reused in the camera streamer's ring queue and network thread design.
- **Shared libraries / Makefile**: Cross-compilation patterns from earlier assignments.

## New Content

### Content discussed in class but not in previous assignments:
- WiFi configuration on an embedded target (`wpa_supplicant`, regulatory domain)
- Bringing up a real hardware BSP (RPi4B) with Yocto vs. QEMU emulation
- V4L2 / OpenCV camera capture pipeline

### Content not yet discussed in class:
- **TLS-encrypted frame streaming** using OpenSSL on embedded Linux
- **Custom binary protocol** (`FRAM` header: magic, version, sequence number, timestamp, pixel format, width, height) for efficient camera frame transport
- **Single-producer single-consumer (SPSC) ring queue** with backpressure for real-time frame pipeline
- **Automatic reconnection** with exponential backoff for resilient network streaming
- **Yocto recipe** for cross-compiling a C++17 OpenCV application for ARM64

## Shared Material

- `meta-aesd` layer structure and `build.sh` are derived from AESD Assignment 6 (this semester).
- No content borrowed from previous semesters or other students.

## Source Code Organization

**Yocto Repository:** `https://github.com/cu-ecen-aeld/assignment-6-HaVanDuc2002`

**Camera Streamer Application:** `https://github.com/cu-ecen-aeld/final-project-HaVanDuc2002`
(contains `meta-aesd` layer recipe for the camera streamer + application source under `camera_streamer/`)

## Schedule Page

See [Schedule](Schedule).
