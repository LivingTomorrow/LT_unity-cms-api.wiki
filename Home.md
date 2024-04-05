# Living Tomorrow CMS API Documentation

Welcome to the documentation for the Living Tomorrow CMS API Unity Package! This documentation serves as a comprehensive guide for developers who wish to integrate the Living Tomorrow API into their Unity projects. Whether you're building a game, an interactive experience, or any other type of application, this package provides the required scripts to easily integrate your project with the Living Tomorrow API.

## Features

- **Real-time Updates:** Send and receive real time data to and from the Living Tomorrow API.
- **Remote app launching:** Allows hosts at Living Tomorrow to launch specific applications on multiple devices without having to manually start them on each device.
- **Content customization:** Tailor the application to specific target audiences by downloading custom configurations.
- **Stand Alone Mode:** Test your application without having to connect to the Living Tomorrow API.

## Compatibility

This package works with the following build targets:
- iOS
- Android
- Windows

## Installation

### Prerequisites
- This package depends on com.endel.nativewebsocket. Install this package before you proceed with the installation. For installation instructions: https://github.com/endel/NativeWebSocket

### Instructions for Unity Package Manager

1. Open Unity
2. Window > Package Manager
3. Click the plus icon.
4. Click "Add package from git URL...".
5. Enter the url: `https://github.com/LivingTomorrow/LT_unity-cms-api.git` and press enter.

## Usage

To learn how to use this package, we recommend that you follow our [tutorial](https://github.com/LivingTomorrow/LT_unity-cms-api/wiki/Tutorial-1:-Getting-Started).

## Potential features for future versions
- Integration with CMS to allow custom media. This feature was cut from the initial version of the package, but is present in existing applications at Living Tomorrow.
- Custom 'Asset Bundles' in configuration. This feature was cut from the initial version because it would make integrations too complicated. This feature exist on existing applications at Living Tomorrow.
- A sample project.
