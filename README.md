# VogelCam - ESP32-CAM Bird House Camera

An ESPHome-based application for ESP32-CAM that provides MJPEG video streaming with night vision, web control, and remote management.

## Project Overview

VogelCam is a bird house monitoring camera powered by ESPHome configuration. It delivers continuous video streaming from an ESP32-CAM board with integrated IR LED control and web-based servo for adjusting settings in real-time.

## Features

- **MJPEG Video Streaming**: Real-time video over HTTP at 640x480 resolution, 12 FPS max, JPEG quality 12
- **Night Vision**: IR LED control on GPIO4 with automatic activation for low-light monitoring
- **Web Interface**: Web server on port 80 for API access and configuration management
- **OTA Updates**: Over-the-air firmware updates via ESPHome with password protection
- **PSRAM Support**: Quad-mode PSRAM @ 40MHz for stable frame buffering and performance
- **Camera Streaming**: Dedicated web stream server on port 8080 for robust video delivery
- **System Monitoring**: WiFi signal strength and uptime sensors for diagnostics
- **Local Control**: ioBroker and ESPHome API integration for automation and remote control
- **Low-Light Optimization**: Advanced sensor tuning with auto gain ceiling (32x), AEC2 mode, and saturation adjustment

## Firmware Installation

### Flash Command

To build and upload the firmware to your ESP32-CAM board:

```bash
esphome run vogelcam.yaml
```

Or if using PlatformIO directly:

```bash
pio run -e esp32cam -t upload
```

## Configuration

Key settings in `vogelcam.yaml`:

- **Network**: WiFi SSID and password for connectivity with fast connect enabled
- **Resolution**: 640x480 at 12 FPS maximum
- **Streaming**: Primary web server on port 80, camera stream on port 8080
- **Night Vision**: Brightness +1, Contrast +1, Saturation -2, IR LED always-on
- **External Clock**: 20MHz for reliable sensor operation
- **Debug Level**: DEBUG logging for diagnostics

## Hardware Pins

| Component | GPIO |
|-----------|------|
| External Clock | GPIO 0 |
| Camera Data | GPIO 5, 18, 19, 21, 36, 39, 34, 35 |
| VSYNC | GPIO 25 |
| HREF | GPIO 23 |
| Pixel Clock | GPIO 22 |
| Power Down | GPIO 32 |
| I2C SDA | GPIO 26 |
| I2C SCL | GPIO 27 |
| IR LED | GPIO 4 |

## Access Points

- **Web Server**: http://`<device_ip>`:80
- **API Endpoint**: http://`<device_ip>`:80/api
- **Camera Stream**: http://`<device_ip>`:8080

---

**Platform**: ESPHome | **Board**: ESP32-CAM | **Build System**: PlatformIO
