# SpotiOSC Module Documentation

This documentation covers the **SpotiOSC** module. The guide explains setup, configuration, usage, and troubleshooting. SpotiOSC integrates Spotify control into your OSC environment and includes features like **Spotify Jam Sessions**, **Audio Features Analysis**, and an **Inter-Device Communication (IDC) System** for avatar-to-avatar data exchange within VRChat.

---

## Table of Contents

1. [What is SpotiOSC?](#what-is-spotiosc)
2. [Features](#features)
   - [OSC Playback Control](#osc-playback-control)
   - [Spotify Jam Sessions](#spotify-jam-sessions)
   - [Audio Features Analysis](#audio-features-analysis)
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
   - [Chatbox Integration](#chatbox-integration)
6. [User Interface](#user-interface)
7. [Security Considerations](#security-considerations)
8. [Troubleshooting](#troubleshooting)
9. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)

---

## What is SpotiOSC?

SpotiOSC is a module designed to enable control of Spotify playback via OSC (Open Sound Control). It integrates with Spotify's Web API to perform actions such as play, pause, skip, adjust volume, and more. SpotiOSC includes features like **Spotify Jam Sessions** for collaborative listening, **Audio Features Analysis** for track information, and an **Inter-Device Communication (IDC) System** that facilitates direct communication between avatars in VRChat using visual encoding/decoding techniques.

---

## Features

### OSC Playback Control
- **Play/Pause:** Toggle Spotify playback with wildcard URI support.
- **NextTrack/PreviousTrack:** Skip forward or backward through tracks.
- **ShuffleEnabled:** Enable or disable shuffle mode.
- **SmartShuffle:** Enable or disable smart shuffle mode.
- **RepeatMode:** Set the desired repeat mode (Off, Track, Context).
- **Volume:** Adjust the playback volume (0–100).
- **PlaybackPosition:** Set or update the playback position (in milliseconds).
- **CurrentTrackName & CurrentTrackArtist:** Retrieve and display details of the currently playing track.
- **AvailableDevices:** List available playback devices for Spotify.

### Spotify Jam Sessions
- **Jam Creation:** Create collaborative listening sessions with other Spotify users.
- **Jam Joining:** Join existing jam sessions using shareable URLs or IDC communication.
- **Session Management:** Control over jam session settings including member limits and permissions.
- **Updates:** Updates of jam participant information and session status.
- **Visual Integration:** Jam status displayed in the runtime UI with participant avatars.

### Audio Features Analysis
- **Track Analysis:** Access audio features including danceability, energy, valence, and more.
- **Processing:** Audio features are fetched when enabled.
- **Musical Information:** Key, mode, tempo, time signature, and other technical audio properties.
- **Mood Indicators:** Valence and energy levels for mood-based interactions.
- **Acoustic Properties:** Instrumentalness, acousticness, speechiness, and liveness analysis.

### Spotify API Integration
- **Data Retrieval:** Fetch top artists, playlists, current track details, and available devices through HTTP requests.
- **Playback Commands:** Execute commands for starting playback, skipping tracks, pausing, and adjusting volume and repeat mode.
- **Session Management:** Integration with Spotify's Jam Session API for collaborative features.
- **Authentication:** Token management with refresh capabilities.

### Token Management & Security
- **Token Handling:** Uses secure strings to manage access and client tokens.
- **Validation:** Validates and refreshes tokens as needed.
- **Authentication:** Provides a SignIn interface for user authentication with PKCE OAuth2 flow.
- **Privacy:**  
  **Security Note:** Your username and password are never saved. All sensitive credentials are used solely for token generation and validation, ensuring your data remains secure.

### Player Event Subscription
- **Updates:** Subscribes to player events to update playback status and track details.
- **Event Deduplication:** Deduplication mechanisms to prevent processing duplicate events.
- **State Management:** State tracking for playback, device, and session information.

### Inter-Device Communication (IDC) System
- **Overview:**  
  The IDC system enables direct communication between avatars in VRChat, allowing data (such as jam session URLs) to be sent and received via visual signals encoded into OSC parameters.
- **Components:**  
  - **StringEncoder:** Encodes text data (e.g., jam session URLs) into a series of OSC signals using a bitwise protocol with timed delays.
  - **StringDecoder:** Captures screen data to decode visual signals back into text. It supports debugging through saved images and logging.
- **Usage:**  
  SpotiOSC leverages the IDC system for jam session sharing and avatar-to-avatar communication, enhancing collaborative interactions in VRChat.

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
- **Operation:**  
  SpotiOSC is designed to work without manual intervention. Once enabled, it fetches and validates tokens, subscribes to player events, and initializes the necessary OSC parameters.
- **Auto-Detection:**  
  The module detects the VRChat window for screen capture and manages session data with minimal user input.

### Advanced Configuration (Optional)
- **Authentication Settings:**
  - Open the **Account Settings** panel in VRCOSC.
  - Use the custom **SignIn** button to log in with your Spotify account. This step generates the necessary tokens using a browser-based authentication flow.
- **Token Management:**
  - If tokens are missing or invalid, SpotiOSC will attempt to refresh them.
  - You can review token logs and validation messages in the debug console.
- **Audio Features:**
  - Enable `SpotiOSC/GetTrackFeatures` to fetch audio analysis for tracks.
- **Custom Parameter Adjustments:**
  - Users can modify OSC parameters for specific use cases such as adjusting playback position or volume granularity.

---

## Usage

### Parameters and Commands

SpotiOSC provides comprehensive OSC parameters to control various aspects of Spotify playback, jam sessions, and audio analysis:

| **Parameter Name**                    | **Type** | **Mode**     | **Description**                                                                         |
|---------------------------------------|----------|--------------|-----------------------------------------------------------------------------------------|
| `SpotiOSC/Enabled`                    | bool     | Write        | Indicates if the module is enabled (`true`/`false`).                                    |
| `SpotiOSC/WantJam`                    | bool     | Read/Write   | Indicates your desire to join (`true`) or leave (`false`) a jam session.                |
| `SpotiOSC/InAJam`                     | bool     | Write        | Indicates whether the user is currently participating in a jam session (`true`/`false`).|
| `SpotiOSC/IsJamOwner`                 | bool     | Write        | Indicates if the current user is the host (owner) of the jam session (`true`/`false`).  |
| `SpotiOSC/Error`                      | bool     | Write        | Indicates an error state when triggered (`true`).                                       |
| `SpotiOSC/Touching`                   | bool     | Read/Write   | Set `true` when two devices come into contact, used for IDC (Inter-Device Communication).|
| `SpotiOSC/Play/*`                     | bool     | Read/Write   | Set to true to resume playback, or append /<spotify:uri> to play that URI.             |
| `SpotiOSC/Pause`                      | bool     | Read/Write   | Pauses Spotify playback when set to `true`.                                             |
| `SpotiOSC/NextTrack`                  | bool     | Read/Write   | Skips to the next track when set to `true`.                                             |
| `SpotiOSC/PreviousTrack`              | bool     | Read/Write   | Skips to the previous track when set to `true`.                                         |
| `SpotiOSC/ShuffleEnabled`             | bool     | Read/Write   | Toggles shuffle mode (`true`=shuffle on, `false`=off).                                  |
| `SpotiOSC/SmartShuffle`               | bool     | Read/Write   | Enables smart shuffle mode (`true`/`false`).                                            |
| `SpotiOSC/RepeatMode`                 | int      | Read/Write   | Sets repeat mode (`0`=Off, `1`=Repeat Track, `2`=Repeat Context).                       |
| `SpotiOSC/Timestamp`                  | int      | Read/Write   | Current playback timestamp in milliseconds since UNIX epoch modulo integer range.       |
| `SpotiOSC/PlaybackPosition`           | int      | Read/Write   | Current playback position within the track, in milliseconds.                            |
| `SpotiOSC/IsPlaying`                  | bool     | Write        | Playback active state (`true`=playing, `false`=paused/stopped).                         |
| `SpotiOSC/DeviceIsActive`             | bool     | Read/Write   | Indicates whether the playback device is currently active (`true`/`false`).             |
| `SpotiOSC/DeviceIsPrivate`            | bool     | Read/Write   | Indicates if device is in a private session (`true`=private).                           |
| `SpotiOSC/DeviceIsRestricted`         | bool     | Read/Write   | Indicates if playback on the device is restricted (`true`=restricted).                  |
| `SpotiOSC/DeviceSupportsVolume`       | bool     | Read/Write   | Whether the playback device supports volume control (`true`=supported).                 |
| `SpotiOSC/Volume`                     | int      | Read/Write   | Playback device volume percentage (`0-100`).                                            |
| `SpotiOSC/ContextType`                | int      | Write        | Context type (`0`=playlist, `-1`=other).                                                |
| `SpotiOSC/DiscNumber`                 | int      | Write        | Disc number of the currently playing track.                                             |
| `SpotiOSC/TrackDurationMs`            | int      | Write        | Duration of the current track in milliseconds.                                          |
| `SpotiOSC/IsExplicit`                 | bool     | Write        | Indicates if the current track has explicit content (`true`/`false`).                   |
| `SpotiOSC/IsLocal`                    | bool     | Write        | Indicates if the current track is local (`true`) or streamed (`false`).                 |
| `SpotiOSC/SongPopularity`             | int      | Write        | Popularity rating of the song (`0-100`), where `100` is most popular.                   |
| `SpotiOSC/TrackNumber`                | int      | Write        | Track number on the album.                                                              |
| `SpotiOSC/AlbumTotalTracks`           | int      | Write        | Total number of tracks in the current album.                                            |
| `SpotiOSC/AlbumType`                  | int      | Write        | Type of album (`0`=Single, `1`=Album, `2`=Other).                                       |
| `SpotiOSC/DisallowPausing`            | bool     | Write        | Indicates if pausing playback is disallowed (`true`=cannot pause).                      |
| `SpotiOSC/DisallowResuming`           | bool     | Write        | Indicates if resuming playback is disallowed (`true`=cannot resume).                    |
| `SpotiOSC/DisallowSkippingPrev`       | bool     | Write        | Indicates if skipping to previous track is disallowed (`true`).                         |
| `SpotiOSC/JamParticipantCount`        | int      | Write        | Current number of participants in a jam session.                                        |
| `SpotiOSC/SessionMaxMemberCount`      | int      | Write        | Maximum allowed members in a jam session.                                               |
| `SpotiOSC/SessionIsOwner`             | bool     | Write        | Indicates if the user is the jam session owner (`true`).                                |
| `SpotiOSC/SessionIsListening`         | bool     | Write        | Indicates if the user is currently listening in the jam session (`true`).               |
| `SpotiOSC/SessionIsControlling`       | bool     | Write        | Indicates if the user has playback control in the jam session (`true`).                 |
| `SpotiOSC/QueueOnlyMode`              | bool     | Write        | Indicates if the jam session is queue-only (`true`).                                    |
| `SpotiOSC/HostIsGroup`                | bool     | Write        | Indicates if the host device for the session is a group device (`true`).                |
| `SpotiOSC/TrackChangedEvent`          | bool     | Write        | Triggers when a track change event occurs.                                              |
| `SpotiOSC/PlayUri/*`                  | bool     | Read/Write   | Launches Spotify URI locally through system URI handler. Supports all Spotify URI types.|
| `SpotiOSC/GetTrackFeatures`           | bool     | Read/Write   | Enable to fetch audio features for the current track.                                   |
| `SpotiOSC/Danceability`               | float    | Write        | How suitable a track is for dancing (0.0-1.0).                                          |
| `SpotiOSC/Energy`                     | float    | Write        | Perceptual measure of intensity and activity (0.0-1.0).                                 |
| `SpotiOSC/Key`                        | int      | Write        | Key the track is in (Pitch Class Notation, 0-11).                                       |
| `SpotiOSC/Loudness`                   | float    | Write        | Overall loudness in decibels (-60 to 0 dB).                                             |
| `SpotiOSC/Mode`                       | int      | Write        | Major (1) or minor (0) mode.                                                            |
| `SpotiOSC/Speechiness`                | float    | Write        | Presence of spoken words (0.0-1.0).                                                     |
| `SpotiOSC/Acousticness`               | float    | Write        | Confidence measure of acoustic recording (0.0-1.0).                                     |
| `SpotiOSC/Instrumentalness`           | float    | Write        | Predicts whether track contains vocals (0.0-1.0).                                       |
| `SpotiOSC/Liveness`                   | float    | Write        | Detects presence of audience in recording (0.0-1.0).                                    |
| `SpotiOSC/Valence`                    | float    | Write        | Musical positiveness (mood indicator) (0.0-1.0).                                        |
| `SpotiOSC/Tempo`                      | float    | Write        | Overall estimated tempo in BPM.                                                         |
| `SpotiOSC/TimeSignature`              | int      | Write        | Estimated time signature (3-7).                                                         |

### Wildcard Playback

SpotiOSC supports **wildcard URI playback** using the `SpotiOSC/Play/*` parameter. This allows flexible playback of tracks, albums, artists, playlists, or resuming existing playback:

#### ✅ Resume Playback

Send `true` to:

```
/SpotiOSC/Play/
```

No wildcard URI provided ⇒ resumes current Spotify session.

#### ▶️ Play Specific Content

Send `true` to:

```
/SpotiOSC/Play/spotify:track:5VnDkUNnkCCPjGJpLsPihA
```

This will directly start playback of that track.

You can use any valid Spotify URI (track, album, artist, playlist, etc):

* `/SpotiOSC/Play/spotify:album:1ATL5GLyefJaxhQzSPVrLX`
* `/SpotiOSC/Play/spotify:playlist:37i9dQZF1DXcBWIGoYBM5M`
* `/SpotiOSC/Play/spotify:artist:1uNFoZAHBGtllmzznpCI3s`

### Local URI Launching

SpotiOSC also supports **local URI launching** using the `SpotiOSC/PlayUri/*` parameter. This launches Spotify URIs through the system's URI handler, supporting all Spotify URI types:

* `/SpotiOSC/PlayUri/spotify:track:5VnDkUNnkCCPjGJpLsPihA`
* `/SpotiOSC/PlayUri/spotify:playlist:37i9dQZF1DXcBWIGoYBM5M`
* `/SpotiOSC/PlayUri/spotify:search:query`

### Example Commands

- **To Start Playback:**  
  Send a `true` command to `SpotiOSC/Play`.
  
- **To Pause Playback:**  
  Send a `true` command to `SpotiOSC/Pause`.

- **To Skip to the Next Track:**  
  Trigger the `SpotiOSC/NextTrack` parameter with a `true` command.

- **To Adjust Volume:**  
  Send a numerical value (0–100) to the `SpotiOSC/Volume` parameter.

- **To Create a Jam Session:**  
  Set `SpotiOSC/WantJam` to `true` to create a new jam session.

- **To Join a Jam Session:**  
  - Set `SpotiOSC/WantJam` to `true` to indicate your interest in joining a jam.
  - Use IDC communication or shareable URLs to join existing sessions.

- **To Enable Audio Features:**  
  Set `SpotiOSC/GetTrackFeatures` to `true` to automatically fetch detailed audio analysis.

---

## Chatbox Integration

SpotiOSC provides comprehensive chatbox integration with variables, events, and states:

### Variables

| Variable Name             | Description                                      |
|--------------------------|--------------------------------------------------|
| TrackName                | Name of the currently playing track              |
| TrackArtist              | Primary artist of the track                      |
| TrackDurationMs          | Duration of the track in milliseconds            |
| DiscNumber               | Disc number of the track                         |
| IsExplicit               | Whether the track is explicit                    |
| Popularity               | Popularity of the track (0–100)                  |
| TrackNumber              | Track number on the album                        |
| TrackUri                 | Spotify URI of the track                         |
| CurrentlyPlayingType     | Type of item being played (track, ad, etc.)      |
| AlbumName                | Name of the album                                |
| AlbumArtworkUrl          | URL of the album artwork                         |
| AlbumType                | Album type (single, album, etc.)                 |
| AlbumReleaseDate         | Release date of the album                        |
| AlbumTotalTracks         | Total number of tracks on the album              |
| ShuffleState             | Whether shuffle is enabled                       |
| SmartShuffle             | Whether smart shuffle is enabled                 |
| RepeatState              | Current repeat mode                              |
| Timestamp                | Playback timestamp                               |
| ProgressMs               | Progress in milliseconds                         |
| Artists                  | Comma-separated list of all artists              |
| DeviceId                 | ID of the device playing music                   |
| DeviceName               | Name of the active device                        |
| IsActiveDevice           | Whether the device is active                     |
| VolumePercent            | Volume percentage of the active device           |
| ContextExternalUrl       | Spotify URL of the current context               |
| ContextHref              | Spotify API href of the current context          |
| ContextType              | Type of context (e.g., playlist)                 |
| ContextUri               | URI of the current context                       |
| InAJam                   | Whether the user is in a Jam                     |
| Danceability             | Danceability score (0.0-1.0)                     |
| Energy                   | Energy level (0.0-1.0)                           |
| Key                      | Musical key (0-11)                               |
| Loudness                 | Loudness in dB (-60 to 0)                        |
| Mode                     | Major (1) or minor (0) mode                      |
| Speechiness              | Speechiness score (0.0-1.0)                      |
| Acousticness             | Acousticness score (0.0-1.0)                     |
| Instrumentalness         | Instrumentalness score (0.0-1.0)                 |
| Liveness                 | Liveness score (0.0-1.0)                         |
| Valence                  | Valence (mood) score (0.0-1.0)                   |
| Tempo                    | Tempo in BPM                                     |
| TimeSignature            | Time signature (3-7)                             |

### Events

| Event Name         | Description                            |
|--------------------|----------------------------------------|
| PlayEvent          | Fired when playback starts             |
| PauseEvent         | Fired when playback is paused          |
| TrackChangedEvent  | Fired when the track changes           |
| VolumeEvent        | Fired when the volume changes          |
| RepeatEvent        | Fired when repeat mode is changed      |
| ShuffleEvent       | Fired when shuffle is toggled          |
| JamEvent           | Fired when Jam status is updated       |

### States

| State Name                    | Description                                   |
|------------------------------|-----------------------------------------------|
| Playing_Jam_Explicit_Shuffle | In a Jam, playing explicit track with shuffle |
| Playing_Jam_Explicit_NoShuffle | In a Jam, explicit track, no shuffle         |
| Playing_Jam_Clean_Shuffle    | In a Jam, clean track with shuffle            |
| Playing_Jam_Clean_NoShuffle  | In a Jam, clean track, no shuffle             |
| Paused_Jam                   | In a Jam, music is paused                     |
| Playing_Explicit_Shuffle     | Not in a Jam, explicit track with shuffle     |
| Playing_Explicit_NoShuffle   | Not in a Jam, explicit track, no shuffle      |
| Playing_Clean_Shuffle        | Not in a Jam, clean track with shuffle        |
| Playing_Clean_NoShuffle      | Not in a Jam, clean track, no shuffle         |
| Paused_Normal                | Not in a Jam, music is paused                 |

---

## User Interface

### Runtime View (NowPlayingRuntimeView)
- **Modern Design:** Features a sleek interface with rounded corners and dynamic color adaptation.
- **Album Artwork:** Displays the current track's album artwork with proper scaling and clipping.
- **Track Information:** Shows track name, artist, and other metadata with custom Spotify fonts.
- **Jam Integration:** Visual jam session indicator with participant avatars and session owner information.
- **Color Adaptation:** Background color automatically adapts to the dominant color of the album artwork.
- **Responsive Layout:** Optimized for various screen sizes and orientations.

### Settings Window (SignInWindow)
- **Secure Authentication:** Browser-based sign-in process using Spotify's official OAuth2 flow.
- **Token Management:** Automatic token refresh and validation with secure storage.
- **Error Handling:** Comprehensive error reporting and troubleshooting guidance.
- **Privacy Protection:** No credentials are stored locally; all authentication is handled securely.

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
- **Cookie Management:**  
  Authentication cookies are encrypted and stored securely using Windows Data Protection API.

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

4. **Jam Session Issues:**
   - Ensure that both devices (avatars) are within the correct range and have compatible setups.
   - Check that you have an active Spotify device available for jam sessions.
   - Verify that your Spotify account has the necessary permissions for collaborative features.

5. **Audio Features Not Loading:**
   - Ensure `SpotiOSC/GetTrackFeatures` is set to `true`.
   - Check that you have an active internet connection.
   - Verify that the current track is available for audio analysis (some tracks may not have features data).

6. **Inter-Device Communication (IDC) Issues:**
   - Ensure that both devices (avatars) are within the correct range and have compatible setups.
   - Use the debug logs provided by the IDC system (StringEncoder/StringDecoder) to diagnose issues with encoding or decoding.

---

## Frequently Asked Questions (FAQ)

### Do I need to configure anything manually?
For most users, SpotiOSC works out of the box. Advanced configuration is available if you encounter issues with token validation or if you wish to adjust specific OSC parameters.

### What credentials are required?
You only need to sign in with your Spotify account via the provided SignIn interface. No usernames or passwords are stored, as they are solely used for token generation.

### How do I create a jam session?
Set `SpotiOSC/WantJam` to `true` to create a new jam session. The module will handle session creation and provide you with a shareable URL.

### How do I join someone else's jam session?
You can join jam sessions through:
1. Shareable URLs provided by the jam creator
2. IDC communication when devices are in contact
3. Manual session ID input (advanced users)

### How do I enable audio features analysis?
Set `SpotiOSC/GetTrackFeatures` to `true`. The module will fetch audio analysis for tracks as they play.

### What audio features are available?
SpotiOSC provides audio features including danceability, energy, valence, key, tempo, time signature, and technical and emotional properties.

#### Detailed Audio Features Definitions

**Mood Indicators:**
- **Valence** (0.0 to 1.0): Measures musical positiveness conveyed by a track
  - High valence (0.7-1.0): Positive emotions (happiness, joy, cheerfulness)
  - Medium valence (0.3-0.7): Neutral emotions (contentment, relaxation)
  - Low valence (0.0-0.3): Negative emotions (sadness, anger, melancholy)

- **Energy** (0.0 to 1.0): Perceptual measure of intensity and activity
  - High energy (0.7-1.0): Intense, fast, loud, exciting
  - Medium energy (0.3-0.7): Moderate intensity, balanced
  - Low energy (0.0-0.3): Calm, subdued, peaceful

**Musical Characteristics:**
- **Danceability** (0.0 to 1.0): How suitable a track is for dancing based on tempo, rhythm stability, beat strength, and regularity
- **Acousticness** (0.0 to 1.0): Confidence measure of whether the track is acoustic
- **Instrumentalness** (0.0 to 1.0): Predicts whether a track contains vocals (values above 0.5 suggest instrumental)
- **Liveness** (0.0 to 1.0): Detects presence of an audience in the recording
- **Speechiness** (0.0 to 1.0): Measures presence of spoken words in a track

**Technical Properties:**
- **Tempo**: Overall estimated tempo in beats per minute (BPM)
- **Key**: The key the track is in (integer mapping to standard Pitch Class notation)
- **Mode**: Modality of a track (major or minor)
- **Time Signature**: Estimated overall time signature
- **Loudness**: Overall loudness of a track in decibels (dB)

**Mood Combinations:**
- **Happy/Upbeat**: High valence + High energy
- **Sad/Melancholic**: Low valence + Low energy
- **Angry/Aggressive**: Low valence + High energy
- **Peaceful/Calm**: High valence + Low energy

#### Using Audio Features for Mood Detection

**Primary Mood Indicators:**
- **Valence** is the most direct mood indicator - it measures the emotional positivity of a track
- **Energy** indicates intensity and activity level, affecting the emotional impact

**Secondary Mood Influencers:**
- **Acousticness**: High values suggest intimate, organic, authentic, or nostalgic moods
- **Danceability**: High values indicate party mood, celebration, or social energy
- **Tempo**: Fast tempo (140+ BPM) suggests energetic/exciting moods, while slow tempo (<80 BPM) indicates relaxed/contemplative moods
- **Mode**: Major keys generally convey more positive emotions, minor keys more somber/emotional tones

**Practical Applications:**
- Use valence and energy values to create mood-based playlists or triggers
- Combine with tempo and acousticness for more nuanced mood detection
- Monitor speechiness to filter out talk shows or podcasts from music analysis
- Use liveness to distinguish between studio recordings and live performances

### How do I know if the IDC system is working?
The IDC system logs messages during encoding and decoding. Check the debug logs and saved images (if enabled) to confirm that data is being transmitted and received correctly.

### Can I use this with any Spotify account?
Yes, SpotiOSC works with any Spotify Premium or Free account. Some features like collaborative playlists may require Premium accounts.

### Where can I get additional help?
If you encounter issues or have suggestions, please join our community on [Discord](https://discord.gg/aGSjk3Vsb2)!

---

*This documentation covers SpotiOSC version compatible with VRCOSC. For the most up-to-date information and support, visit our community Discord server.*
