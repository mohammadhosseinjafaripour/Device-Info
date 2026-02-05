# Device Info

## What is this project?
Device Info is an Android app that shows detailed hardware, software, and system
information for your phone. It organizes data into clear sections and provides
a quick overview of device capabilities.

## Features
- Device summary (brand, model, hardware, board, IDs)
- OS details (version, API level, build info)
- Sensors list and sensor details
- CPU and RAM information
- Battery status, health, and temperature
- Network and Wi-Fi information
- SIM and carrier info
- Camera details (front and rear)
- Storage usage (internal and external)
- Bluetooth status and device info
- Display metrics (resolution, density, size)
- Device feature checks (GPS, NFC, USB host, etc.)
- Installed apps list (user apps and system apps)
- About, share, and rate options

## Tech stack
- Android (Java and Kotlin)
- Android support libraries
- ButterKnife, Lottie, and other UI helpers

## Permissions
The app requests permissions to read device and network information and to show
camera and Bluetooth details:
- INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE
- CAMERA
- READ_PHONE_STATE
- BLUETOOTH

## Build and run
Open the project in Android Studio and run the `app` module.

## Project structure
- App module: `app`
- Main entry activity: `master.activity.SplashActivity`
- Navigation and screens: `master.activity.MainActivity` and fragments
