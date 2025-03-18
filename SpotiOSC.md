# SpotiOSC Module Documentation

Welcome to the detailed documentation for the **SpotiOSC** module. This guide explains everything you need to know—from setup and configuration to usage and troubleshooting. SpotiOSC integrates Spotify control into your OSC environment and now includes an advanced **Inter-Device Communication (IDC) System** for avatar-to-avatar data exchange within VRChat.

---

## Table of Contents

1. [What is SpotiOSC?](#what-is-spotiosc)
2. [Features](#features)
   - [OSC Playback Control](#osc-playback-control)
   - [Jam Session Management](#jam-session-management)
   - [Spotify API Integration](#spotify-api-integration)
   - [Token Management & Security](#token-management--security)
   - [Player Event Subscription](#player-event-subscription)
   - [Inter-Device Communication (IDC) System](#inter-device-communication-idc-system)
3. [Installation](#installation)
4. [Configuration](#configuration)
   - [Default Configuration](#default-configuration)
   - [Advanced Configuration](#advanced-configuration)
5. [Usage](#usage)
   - [Parameters and Commands](#parameters-and-commands)
   - [Example Commands](#example-commands)
6. [Security Considerations](#security-considerations)
7. [Troubleshooting](#troubleshooting)
8. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)

---

## What is SpotiOSC?

SpotiOSC is a module designed to enable control of Spotify playback via OSC (Open Sound Control). It integrates with Spotify’s Web API to perform actions such as play, pause, skip, adjust volume, and more. In addition, SpotiOSC now incorporates an **Inter-Device Communication (IDC) System** that facilitates direct communication between avatars in VRChat using visual encoding/decoding techniques.

---

## Features

### OSC Playback Control
- **Play/Pause:** Toggle Spotify playback.
- **NextTrack/PreviousTrack:** Skip forward or backward through tracks.
- **ShuffleEnabled:** Enable or disable shuffle mode.
- **RepeatMode:** Set the desired repeat mode.
- **Volume:** Adjust the playback volume (0–100).
- **PlaybackPosition:** Set or update the playback position (in milliseconds).
- **CurrentTrackName & CurrentTrackArtist:** Retrieve and display details of the currently playing track.
- **AvailableDevices:** List available playback devices for Spotify.

### Jam Session Management
- **WantJam:** Signal your intention to join a jam session.
- **InAJam:** Indicates whether you are currently in a jam session.
- **IsJamOwner:** Shows if you are the owner of the current jam session.
- **Session Handling:** Uses encoding/decoding utilities to manage session IDs and join tokens for a collaborative experience.

### Spotify API Integration
- **Data Retrieval:** Fetch top artists, playlists, current track details, and available devices through HTTP requests.
- **Playback Commands:** Execute commands for starting playback, skipping tracks, pausing, and adjusting volume and repeat mode.

### Token Management & Security
- **Secure Token Handling:** Uses secure strings to manage access and client tokens.
- **Automatic Validation:** Validates and refreshes tokens as needed.
- **Authentication:** Provides a custom SignIn interface for user authentication.
- **Privacy Guarantee:**  
  **Security Note:** Your username and password are never saved. All sensitive credentials are used solely for token generation and validation, ensuring your data remains secure.

### Player Event Subscription
- **Real-Time Updates:** Subscribes to player events to update playback status and track details.
- **Event Deduplication:** Implements deduplication mechanisms to prevent processing duplicate events.

### Inter-Device Communication (IDC) System
- **Overview:**  
  The IDC system is a new feature released alongside SpotiOSC. It enables direct communication between avatars in VRChat, allowing data (such as session IDs or messages) to be sent and received via visual signals encoded into OSC parameters.
- **Components:**  
  - **StringEncoder:** Encodes text data (e.g., session IDs) into a series of OSC signals using a custom bitwise protocol with timed delays.
  - **StringDecoder:** Captures screen data to decode visual signals back into text. It supports debugging through saved images and detailed logging.
- **Usage:**  
  SpotiOSC leverages the IDC system for secure and efficient session handling and avatar-to-avatar communication, enhancing collaborative interactions in VRChat.

---

## Installation

### Step-by-Step Guide

1. **Download the Module:**
   - Open your VRCOSC application and navigate to the **Downloads** tab.
   - Locate the `Yeusepe's Module Repo`.
   - Download the **SpotiOSC** module from the repository.

2. **Enable the Module:**
   - Go to the **Modules** tab within VRCOSC.
   - Find **SpotiOSC** in the list and enable it.

3. **Verify Native Libraries:**
   - The module relies on native libraries (e.g., `libusb-1.0.dll` and `cvextern.dll`). Ensure these are accessible in your system or module directory.

---

## Configuration

### Default Configuration
- **Out-of-the-Box Operation:**  
  SpotiOSC is designed to work without manual intervention. Once enabled, it automatically fetches and validates tokens, subscribes to player events, and initializes the necessary OSC parameters.
- **Auto-Detection:**  
  The module auto-detects the VRChat window for screen capture and manages session data with minimal user input.

### Advanced Configuration (Optional)
- **Authentication Settings:**
  - Open the **Account Settings** panel in VRCOSC.
  - Use the custom **SignIn** button to log in with your Spotify account. This step generates the necessary tokens.
- **Token Management:**
  - If tokens are missing or invalid, SpotiOSC will attempt to refresh them automatically.
  - You can review token logs and validation messages in the debug console.
- **Custom Parameter Adjustments:**
  - Advanced users can modify OSC parameters for specific use cases such as adjusting playback position or volume granularity.

---

## Usage

### Parameters and Commands

SpotiOSC provides several OSC parameters to control various aspects of Spotify playback and session management. Below is a comprehensive list:

| **Parameter**                | **Description**                                                         | **Mode**       |
|------------------------------|-------------------------------------------------------------------------|----------------|
| `SpotiOSC/Enabled`           | Enable or disable the SpotiOSC module.                                 | Read/Write     |
| `SpotiOSC/WantJam`           | Signal interest in joining a jam session.                              | Read/Write     |
| `SpotiOSC/InAJam`            | Indicates whether you are currently in a jam session.                  | Write          |
| `SpotiOSC/IsJamOwner`        | Indicates if you are the owner of the jam session.                     | Write          |
| `SpotiOSC/Error`             | Triggers an error event if any issues occur.                           | Write          |
| `SpotiOSC/Touching`          | Indicates when two compatible devices come into contact (for IDC).     | Read/Write     |
| `SpotiOSC/Play`              | Triggers playback of the current track.                                | Read/Write     |
| `SpotiOSC/Pause`             | Pauses playback.                                                       | Read/Write     |
| `SpotiOSC/NextTrack`         | Skips to the next track.                                               | Read           |
| `SpotiOSC/PreviousTrack`     | Skips to the previous track.                                           | Read           |
| `SpotiOSC/ShuffleEnabled`    | Toggles shuffle mode.                                                  | Read/Write     |
| `SpotiOSC/RepeatMode`        | Sets the repeat mode.                                                  | Write          |
| `SpotiOSC/Volume`            | Adjusts the playback volume (0–100).                                   | Read/Write     |
| `SpotiOSC/PlaybackPosition`  | Sets the playback position in milliseconds.                            | Read/Write     |
| `SpotiOSC/CurrentTrackName`  | Displays the name of the current track.                                | Read           |
| `SpotiOSC/CurrentTrackArtist`| Displays the artist of the current track.                              | Read           |
| `SpotiOSC/AvailableDevices`  | Lists available playback devices.                                      | Read           |

### Example Commands

- **To Start Playback:**  
  Send a `true` command to `SpotiOSC/Play`.
  
- **To Pause Playback:**  
  Send a `true` command to `SpotiOSC/Pause`.

- **To Skip to the Next Track:**  
  Trigger the `SpotiOSC/NextTrack` parameter with a `true` command.

- **To Adjust Volume:**  
  Send a numerical value (0–100) to the `SpotiOSC/Volume` parameter.

- **To Signal Jam Participation:**  
  - Set `SpotiOSC/WantJam` to `true` to indicate your interest in joining a jam.
  - The module will handle session requests and update `SpotiOSC/InAJam` accordingly.

---

## Security Considerations

- **Token Handling:**  
  SpotiOSC uses secure strings to manage and store access tokens and client tokens. These tokens are validated and refreshed automatically as needed.
- **Privacy Assurance:**  
  Your sensitive information—such as your username and password—is never saved. They are only used transiently for token generation and are immediately cleared from memory.
- **Data Transmission:**  
  All communications with the Spotify API are conducted over secure HTTP connections.
- **Logging:**  
  Debug and error logs do not include sensitive credential information, ensuring your privacy is maintained.

---

## Troubleshooting

### Common Issues

1. **Module Not Responding:**
   - Ensure that the module is enabled in VRCOSC.
   - Check the debug logs for error messages related to token validation or player event subscription.

2. **OSC Commands Not Working:**
   - Confirm that your OSC setup is correctly configured.
   - Verify that the correct parameters are being used.
   - Restart both VRCOSC and Spotify if necessary.

3. **Authentication Problems:**
   - Ensure you have entered your credentials correctly using the SignIn interface.
   - Check the logs for token refresh errors and consult the troubleshooting section if needed.
   - If you get stuck in the login process, it may be due to a Chrome-related issue. Open Task Manager, look for any process named "chrome test", and force-stop it. Then retry the SignIn process.

4. **Inter-Device Communication (IDC) Issues:**
   - Ensure that both devices (avatars) are within the correct range and have compatible setups.
   - Use the debug logs provided by the IDC system (StringEncoder/StringDecoder) to diagnose issues with encoding or decoding.

---

## Frequently Asked Questions (FAQ)

### Do I need to configure anything manually?
For most users, SpotiOSC works out of the box. Advanced configuration is available if you encounter issues with token validation or if you wish to adjust specific OSC parameters.

### What credentials are required?
You only need to sign in with your Spotify account via the provided SignIn interface. No usernames or passwords are stored, as they are solely used for token generation.

### How do I know if the IDC system is working?
The IDC system logs detailed messages during encoding and decoding. Check the debug logs and saved images (if enabled) to confirm that data is being transmitted and received correctly.

### Where can I get additional help?
If you encounter issues or have suggestions, please join our community on [Discord](https://discord.gg/aGSjk3Vsb2)!

---