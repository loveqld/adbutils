# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview
adbutils is a Python library for interacting with the Android Debug Bridge (ADB) service. It provides a clean, Pythonic API for automating Android device operations such as device management, file transfer, command execution, screen capture, and more.

## Common Development Commands
- **Install dependencies**: `pip install -e .[all]`
- **Run all tests**: `python -m pytest tests/`
- **Run a single test file**: `python -m pytest tests/test_adb.py -xvs`
- **Build wheel**: `python build_wheel.py`
- **Check ADB version**: `adb version`

## Code Architecture
The project follows a modular architecture with clear separation of concerns:

### Core Components
- `_adb.py`: Main ADB client implementation, handling connection to ADB server
- `_device.py` and `_device_base.py`: Device abstraction layer, encapsulating all device operations
- `_proto.py`: Protocol definitions for data structures used across the library
- `sync.py`: File synchronization operations
- `shell.py`: Remote shell command execution
- `install.py`: APK installation functionality
- `screenshot.py`: Screen capture functionality

### Key Concepts
- **Client-Server Architecture**: The library interacts with the ADB server, which in turn communicates with connected devices.
- **Device Abstraction**: Each connected device is represented as a `Device` object with its own set of methods.
- **ADB Protocol**: Uses the ADB protocol format with 4-byte length prefix for all messages.
- **Timeout Management**: Implements proper timeout handling for all network operations.

## Notable Files
- `setup.py`: Project configuration and metadata
- `README.md`: Comprehensive documentation with usage examples
- `requirements.txt`: Project dependencies
- `tests/`: Unit tests
- `e2etests/`: End-to-end tests