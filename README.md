# A31 Debloater

ADB script to disable bloatware and unnecessary system apps on Samsung Galaxy A31

## Features:
- Disables Google bloatware
- Disables Samsung bloatware  
- Improves performance and battery life
- Non-destructive (apps can be re-enabled)
- Safe system app management via ADB
- Disables 120+ unnecessary packages

## Prerequisites
- Android Debug Bridge (ADB) installed
- USB debugging enabled on your device
- Samsung Galaxy A31 (compatible with other Samsung devices too)

## Installation

### Install ADB on Ubuntu/Debian:
```bash
sudo apt update
sudo apt install adb
```

## Usage
1. Connect your Samsung Galaxy A31 via USB
2. Enable USB debugging in Developer options
3. Check your device connection:
```bash
adb devices
```
3. Run the script:
```bash
# Make script executable
chmod +x a31.sh

# Run the script
./a31.sh

# Or directly:
bash a31.sh
```
## Warning
- Backup your data before proceeding
- Some disabled apps might affect system functionality
- Read the script to understand what will be disabled
- Use at your own risk!

# Revert Changes
To re-enable any package:
```bash
$ adb shell pm enable package.name
```

## Package List
The script disables 120+ packages including:

### Google Apps:
- YouTube, Chrome, Gmail, Maps
- Google Play Services, Google Search
- Google AR Core, Google Assistant

### Samsung Apps:
- Bixby and related services
- Galaxy Store, Samsung Pass
- Samsung Cloud, Smart Switch
- Samsung Themes, Game Launcher

### Microsoft & Facebook:
- OneDrive, App Manager
- Facebook, Facebook Services

## Other Bloatware:
- Netflix, Microsoft apps
- Various carrier and OEM apps

## Contributing
Feel free to fork and modify for other Samsung devices!

## License
MIT License - see LICENSE file for details

## Troubleshooting
### Device not detected:
Ensure USB debugging is enabled

Check USB cable connection

Allow USB debugging prompt on device

### ADB command not found:
Reinstall ADB tools

Add ADB to your system PATH

### Package disable failed:
Some system packages cannot be disabled

This is normal for protected system apps
