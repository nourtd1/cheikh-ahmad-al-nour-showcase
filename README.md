<div align="center">

<img src="assets/cheikh-ahmad-portrait.jpg" width="140" alt="Sheikh Ahmad Al-Nour">

# الشيخ أحمد النور · Cheikh Ahmad Al-Nour

**Mobile app for the lectures and book of Sheikh Ahmad Al-Nour Muhammad Al-Halwa.**
Stream or download the audio lessons, read and search the book, in Arabic, French and English.

[![Google Play](https://img.shields.io/badge/Google_Play-Download-34A853?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.nourtd1.cheikhahmadalnour)

**Status:** 🟢 Live on Google Play · 8,000+ users · 4.8★

</div>

## Features

- **Audio lessons:** browse, search, stream and download the courses (general lessons and the Daris series)
- **Audio player:** playback controls, fast forward and rewind, background playback
- **Book reader:** full-text search, chapter navigation, highlights and saved reading progress
- **Offline mode:** downloaded lessons and the book stay available without a connection
- **Advanced search:** by keyword, category or date
- **Favorites and downloads** in one place
- **Daily practice:** the 99 Names of Allah and a digital tasbih
- **Three languages:** Arabic (RTL), French and English, switchable in the app

## Architecture

```mermaid
flowchart LR
    A[Mobile app<br/>React Native + Expo] -->|stream| S[Supabase Storage<br/>audio-courses bucket]
    A --> D[(Supabase Postgres<br/>lesson metadata)]
    A --> L[(On-device storage<br/>downloads · favorites · progress)]
    A --> N[Push notifications]
```

## Engineering decisions

- **Content clarity over decoration:** a calm interface built for daily, repeated listening.
- **Lightweight build** so the app runs well on the low-end Android phones most listeners use.
- **Audio in Supabase Storage** with metadata in Postgres, so new lessons are published without an app update.
- **Downloads for offline listening**, because data is expensive and connections are unreliable for much of the audience.

## Tech stack

React Native · Expo · Supabase (Storage, PostgreSQL) · expo-audio · Firebase · i18n with Arabic RTL

## Maintenance

The app is maintained under a formal maintenance agreement: bug fixes, store updates and infrastructure monitoring.

## My role

Design, development, Google Play publication and ongoing maintenance.

---

> Source code is private. Contact me for a technical walkthrough: **nourdevtd@gmail.com** · [Portfolio](https://nourdevtd.chariinfo.com/)
