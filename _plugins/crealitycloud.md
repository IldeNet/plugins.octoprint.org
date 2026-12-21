---
layout: plugin

id: crealitycloud
title: Creality Cloud (with WebRTC Video)
description: Connects OctoPrint to Creality Cloud with backported WebRTC live camera video support (compatible with OctoPrint 2.x and Python 3.11).
authors:
    - IldeNet
license: AGPL-3.0

# Fecha actual (o fecha del release)
date: 2026-12-21

homepage: https://github.com/IldeNet/OctoPrint-Crealitycloud
source: https://github.com/IldeNet/OctoPrint-Crealitycloud
archive: https://github.com/IldeNet/OctoPrint-Crealitycloud/archive/refs/tags/v1.1.0.zip

tags:
- creality
- creality-cloud
- webrtc
- video
- camera
- cloud
- raspberry-pi

compatibility:
  octoprint:
  - 1.7.0

  os:
  - linux
  - windows
  - freebsd

  python: ">=3.7,<4"
---

# Creality Cloud Plugin (with WebRTC Live Video)

This is an updated version of the official Creality Cloud plugin for OctoPrint that restores **live camera video (WebRTC)** in the Creality Cloud mobile app.

## Features

- **WebRTC Live Streaming**: Backports live camera video streaming from the With-Video variant onto the modern 1.0.9+ codebase, fully compatible with OctoPrint 2.x and Python 3.11.
- **Embedded RTSP Server**: Bundles `rtsp-simple-server` and an optimized `ffmpeg` pipeline to serve the OctoPi webcam stream over TCP with low latency and 180° rotation correction.
- **Cloud Control**: Full support for printing, temperature monitoring, and control via the Creality Cloud app.
- **Robust Fallback**: Cloud printing and control keep working even if optional video dependencies (`av`, `aiortc`) are not installed.

## Requirements & Installation

Please check the [GitHub README](https://github.com/IldeNet/OctoPrint-Crealitycloud#readme) for detailed installation instructions, including the optional Debian packages (`python3-av`, `python3-aiortc`) recommended for Raspberry Pi.
