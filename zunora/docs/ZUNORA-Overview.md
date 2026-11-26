# ZUNORA — Product & Technical Overview

## 1. Product Overview

**ZUNORA** is a modern music streaming application for Android, built with Kotlin and Jetpack Compose.

The project aims to deliver a complete music experience by combining music discovery, personalized libraries, playlist management, and audio playback with a modern interface.

Beyond streaming, ZUNORA explores features such as offline listening, collaborative playlists, lyrics, and contextual music experiences.

## 2. Core Features

- **Home & Music Discovery:** Browse music and discover content through dedicated discovery experiences.
- **Personal Library:** Organize and access saved music and playlists.
- **Playlist Management:** Create and manage personal playlists.
- **Collaborative Playlists:** Support collaborative playlist experiences.
- **Audio Player:** Dedicated full-screen player and persistent mini-player.
- **Lyrics:** Integrated lyrics presentation during music playback.
- **Artist Pages:** Explore artist-related content.
- **Offline Experience:** Local music availability and basic offline functionality.
- **Bluetooth Integration:** Support for Bluetooth-related device interactions.
- **Story Studio:** A dedicated space for creating music-related visual stories.

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Jetpack Compose | Declarative UI development |
| Android Architecture Components | Lifecycle-aware application structure |
| ExoPlayer / Media3 | Audio playback and media management |
| Room | Local database and persistence |
| Supabase | Backend services and remote data |
| Kotlin Coroutines | Asynchronous operations |

## 4. Architecture

ZUNORA follows a modular application structure designed to separate interface responsibilities, business logic, and data management.

The main architectural areas include:

- **Presentation:** Screens, UI components, and ViewModels built with Jetpack Compose.
- **Domain:** Application logic and use cases.
- **Data:** Repository implementations and data sources.
- **Core:** Shared infrastructure, including media playback and network-related components.

This separation helps keep application responsibilities organized and supports future maintenance and development.

## 5. Backend & Local Persistence

### Supabase

Supabase provides the remote backend infrastructure used by ZUNORA.

It supports application features involving authentication and remotely stored application data.

### Room Database

Room provides local persistence on Android.

It supports the application's local data layer and contributes to offline functionality by making selected information available without relying entirely on a network connection.

## 6. Audio Playback & Offline Experience

Audio playback is powered by ExoPlayer through Android Media3.

The playback system is designed to support the application's full player and mini-player experiences.

ZUNORA also includes offline-oriented functionality, combining local persistence and media download capabilities to provide a more resilient experience when network connectivity is unavailable.

## 7. Development Status

**ZUNORA is an ongoing independent development project.**

The application is actively evolving, with continued work on its architecture, user experience, playback infrastructure, and feature set.

This repository serves as a public presentation of the project. The application source code is maintained separately and is not included here.

## 8. Project Goals

The long-term goals of ZUNORA include:

- Refining the overall music listening experience.
- Improving offline capabilities and local data management.
- Expanding music discovery and personalization.
- Strengthening application architecture and reliability.
- Continuing to develop a cohesive and polished Android experience.

---

*ZUNORA — A modern music experience, designed for Android.*
