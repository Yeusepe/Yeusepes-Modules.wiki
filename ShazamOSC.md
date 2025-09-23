# ShazamOSC Module Documentation

This documentation covers the **ShazamOSC** module. The guide explains setup, configuration, usage, and troubleshooting. ShazamOSC integrates Shazam's music recognition capabilities into your OSC environment, allowing you to identify songs playing on your desktop audio and interact with them through VRChat.

---

## Table of Contents

1. [What is ShazamOSC?](#what-is-shazamosc)
2. [Features](#features)
   - [Audio Recognition](#audio-recognition)
   - [Live Listening Mode](#live-listening-mode)
   - [Song History Management](#song-history-management)
   - [Real-time Audio Analysis](#real-time-audio-analysis)
   - [OSC Integration](#osc-integration)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Usage](#usage)
   - [Parameters and Commands](#parameters-and-commands)
   - [Example Commands](#example-commands)
   - [Chatbox Variables](#chatbox-variables)
6. [User Interface](#user-interface)
7. [Troubleshooting](#troubleshooting)
8. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)

---

## What is ShazamOSC?

ShazamOSC is a module designed to identify songs using Shazam's powerful audio recognition technology. It captures desktop audio, analyzes it using advanced signal processing techniques, and communicates with Shazam's API to identify the currently playing track. The module provides real-time feedback through OSC parameters and maintains a history of recognized songs for easy access.

---

## Features

### Audio Recognition
- **Desktop Audio Capture:** Uses Windows Audio Session API (WASAPI) to capture system audio.
- **Signal Processing:** Implements FFT-based frequency analysis with peak detection algorithms for Shazam's recognition patterns.
- **Recognition Attempts:** Retries recognition with different audio sample durations (2, 4, 6, 8, 10 seconds).
- **Bass Analysis:** Provides bass level monitoring through FFT analysis with visual feedback.

### Live Listening Mode
- **Automatic Scanning:** Monitors desktop audio every 25 seconds when enabled.
- **Background Processing:** Recognition runs in the background without interrupting other applications.
- **Recognition Logic:** Processes audio when there are significant changes to avoid unnecessary API calls.

### Song History Management
- **Persistent Storage:** Saves all recognized songs with full metadata including cover art, artist, and track information.
- **Deduplication:** Prevents duplicate entries for the same song.
- **External Links:** Provides direct links to Spotify and Shazam for each recognized track.
- **Visual Management:** Interface for browsing and managing your song history.

### Real-time Audio Analysis
- **Bass Level Monitoring:** Analysis of low-frequency content (up to 200Hz) with normalized output.
- **Visual Feedback:** Shazam logo that responds to bass levels with scaling effects.
- **Audio Visualization:** Circle animation that pulses with the bass content of the audio.

### OSC Integration
- **Parameters:** Set of OSC parameters for integration with VRChat and other OSC-compatible applications.
- **Event Triggers:** Triggers for recognition events, errors, and listening states.
- **Track Identification:** Unique Shazam track keys for integration with other music services.

---

## Installation

### Step-by-Step Guide

1. **Download the Module:**
   - Open your VRCOSC application and navigate to the **Downloads** tab.
   - Locate the `Yeusepe's Module Repo`.
   - Download the **ShazamOSC** module from the repository.

2. **Enable the Module:**
   - Go to the **Modules** tab within VRCOSC.
   - Find **ShazamOSC** in the list and enable it.

3. **Verify Dependencies:**
   - The module relies on NAudio libraries for audio processing. These are typically included with the module package.
   - Ensure you have proper audio drivers and that desktop audio is accessible.

---

## Configuration

### Default Configuration
- **Operation:**  
  ShazamOSC works immediately after installation with default settings.
- **Audio Processing:**  
  The module detects and uses the default audio output device for capture.
- **Recognition Settings:**  
  Uses recognition parameters for accuracy across different music genres.

### Advanced Configuration (Optional)
- **Debug Mode:**  
  When enabled, saves audio captures to your Music folder for troubleshooting purposes.
- **Recognition Timing:**  
  The module adjusts recognition duration based on audio content complexity.
- **API Settings:**  
  Uses Shazam's official API endpoints with authentication and rate limiting.

---

## Usage

### Parameters and Commands

ShazamOSC provides several OSC parameters to control various aspects of song recognition and monitoring:

| **Parameter Name**           | **Type** | **Mode**     | **Description**                                                                         |
|------------------------------|----------|--------------|-----------------------------------------------------------------------------------------|
| `ShazamOSC/Recognize`        | bool     | Read/Write   | Triggers song recognition when set to `true`. Cancels any ongoing recognition when set to `false`. |
| `ShazamOSC/Listening`        | bool     | Write        | Indicates when the module is actively listening and analyzing audio (`true`/`false`).  |
| `ShazamOSC/Recognized`       | bool     | Write        | One-shot trigger fired when a song is successfully recognized.                        |
| `ShazamOSC/Error`            | bool     | Write        | One-shot trigger fired when an error occurs during recognition.                       |
| `ShazamOSC/LiveListening`    | bool     | Read/Write   | Enables/disables automatic recognition every 25 seconds (`true`=enabled, `false`=disabled). |
| `ShazamOSC/BassLevel`        | float    | Write        | Real-time bass level from 0.0 to 10.0, updated during audio analysis.                |
| `ShazamOSC/OSCTrackID`       | int      | Write        | Shazam's unique track identifier for the recognized song (0 if no recognition).      |

### Example Commands

- **To Start Manual Recognition:**  
  Send a `true` command to `ShazamOSC/Recognize`.
  
- **To Stop Ongoing Recognition:**  
  Send a `false` command to `ShazamOSC/Recognize`.

- **To Enable Live Listening:**  
  Send a `true` command to `ShazamOSC/LiveListening`.

- **To Disable Live Listening:**  
  Send a `false` command to `ShazamOSC/LiveListening`.

- **To Monitor Bass Levels:**  
  Read the `ShazamOSC/BassLevel` parameter for real-time audio analysis.

---

## Chatbox Variables

ShazamOSC provides chatbox integration for displaying recognized song information:

### Variables

| Variable Name        | Description                                      |
|---------------------|--------------------------------------------------|
| RecognizedSong      | Formatted string of the last recognized song    |

### Usage in Chatbox

The `RecognizedSong` variable contains the title and artist of the most recently recognized track, formatted for display in VRChat's chatbox system. This updates automatically whenever a new song is identified.

---

## User Interface

### Runtime View (LastRecognized)
- **Visual Design:** Blue gradient background with rounded corners.
- **Song Information:** Displays cover art, title, and artist of the last recognized track.
- **Feedback:** Shazam logo and circle that pulse and scale based on bass levels.
- **Listening Indicator:** Visual indication when the module is analyzing audio.

### Settings Window (SavedSongsWindow)
- **Song History:** Browse all previously recognized songs in a list.
- **Song Cards:** Each song displays cover art, title, artist, and action buttons.
- **External Links:** Direct buttons to open songs in Spotify or Shazam.
- **Management:** Delete individual songs from your history.
- **Sorting:** Newest songs appear at the top of the list.

### Song Management Features
- **Spotify Integration:** Access to recognized songs in Spotify (when available).
- **Shazam Links:** Direct links to view songs in the Shazam app.
- **Deletion:** Remove songs from your history with confirmation.
- **Persistent Storage:** All songs are saved and persist between sessions.

---

## Troubleshooting

### Common Issues

1. **No Audio Recognition:**
   - Ensure your system has audio playing and that the volume is adequate.
   - Check that desktop audio is accessible (not muted or blocked by other applications).
   - Verify that the module is enabled and not in an error state.

2. **Poor Recognition Accuracy:**
   - Ensure the audio is clear and not heavily distorted.
   - Try manual recognition with different audio content.
   - Check that the audio source is not too quiet or too loud.

3. **Live Listening Not Working:**
   - Verify that `ShazamOSC/LiveListening` is set to `true`.
   - Check the debug logs for any error messages.
   - Ensure the module is not in an error state.

4. **Audio Capture Issues:**
   - Restart VRCOSC and the module if audio capture fails.
   - Check Windows audio settings and ensure proper audio drivers are installed.
   - Verify that no other applications are exclusively using the audio device.

5. **API Connection Problems:**
   - Check your internet connection.
   - Verify that Shazam's services are accessible from your location.
   - Review debug logs for specific API error messages.

### Debug Features

- **Audio Capture Logging:** When debug mode is enabled, audio captures are saved to your Music folder for analysis.
- **Detailed Logging:** Comprehensive debug information is available in the VRCOSC console.
- **Error Tracking:** Specific error messages help identify and resolve issues.

---

## Frequently Asked Questions (FAQ)

### How accurate is the song recognition?
ShazamOSC uses the same technology as the official Shazam app. The module retries with different audio sample durations to maximize recognition success.

### Can I use this with any audio source?
Yes, ShazamOSC captures desktop audio, so it can identify any audio playing through your system speakers or headphones, including music from streaming services, games, videos, or any other audio source.

### Does this work with copyrighted music?
ShazamOSC only identifies songs and provides metadata. It does not store, download, or redistribute copyrighted content. All recognition is done through Shazam's official API.

### How much does this affect system performance?
The module is designed for minimal system impact. Audio processing runs in the background, and recognition attempts are throttled to avoid excessive API usage.

### Can I disable the automatic song saving?
Currently, all recognized songs are saved to provide a complete history. This feature may be configurable in future updates.

### What audio formats are supported?
The module captures audio in real-time from your desktop audio output, so it works with any audio format that can play through your system speakers.

### How often does Live Listening check for new songs?
Live Listening mode scans for new songs every 25 seconds when enabled. This interval balances recognition accuracy with system performance.

### Where can I get additional help?
If you encounter issues or have suggestions, please join our community on [Discord](https://discord.gg/aGSjk3Vsb2)!

---

*This documentation covers ShazamOSC version compatible with VRCOSC. For the most up-to-date information and support, visit our community Discord server.*
