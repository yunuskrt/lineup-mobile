# Lineup Mobile

A real-time football trivia app for iOS and Android built with React Native, Expo and TypeScript, for fans who can still name a starting XI.

![React Native](https://img.shields.io/badge/React_Native-0.88-61dafb)
![Expo](https://img.shields.io/badge/Expo_SDK-58-000020)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6)
[![Web demo](https://img.shields.io/badge/web_demo-live-brightgreen)](https://play-lineup.vercel.app)

## Overview

Lineup shows a real historical match, and players name one team's starting XI against a 15-second clock, solo or in a live 1v1 duel. This app was built to let phone and browser players compete in the same duels, under the same server-run rules. It is the **React Native** and **TypeScript** client: it uses a **REST API** and **WebSocket** events from a separate [NestJS backend](https://github.com/yunuskrt/lineup-backend), which makes every game decision.

## Demo

The app is not in the stores yet. The [web version](https://play-lineup.vercel.app) plays the same game on the same backend, with no sign-up needed.

| Solo turn | Live duel | Run summary |
| --- | --- | --- |
| ![Solo turn: four players named on the pitch, with the clock at 8 seconds and two lives left](context/docs/screenshots/solo-turn.png) | ![Live duel on the opponent's turn: your finds in blue, theirs in orange](context/docs/screenshots/duel.png) | ![Run summary: 6 of 11 named, with accuracy and best streak](context/docs/screenshots/summary.png) |

The screenshots use made-up players and clubs.

## Features

- **Runs live 1v1 duels** over **WebSocket (Socket.IO)**, through matchmaking or a private room with a 6-character code.
- **Recovers from dropped connections**: rejoins a duel in progress and shows the time left before a forfeit.
- **Integrates a REST API** for accounts, solo games, match search and profiles, and validates each response with **Zod** schemas.
- **Manages server state** with **TanStack Query** (caching, retries, pagination, offline handling) and live duel state with a tested **React** reducer.
- **Handles authentication** with bearer tokens in the device's secure storage, and guest accounts that upgrade without losing history.
- **Supports accessibility (a11y)** with screen reader labels, scalable text and reduced motion.
- **Uses native features**: haptics, synthesized sound, the share sheet and deep links that open a room invite.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Mobile | React Native 0.88, Expo SDK 58, Expo Router, React 19, TypeScript |
| Styling / UI | NativeWind (Tailwind CSS), Reanimated, Gesture Handler, React Native SVG, Lucide |
| Data / Real-time | TanStack Query, Socket.IO client, Zod |
| Device | Expo SecureStore, Expo Haptics, React Native Audio API |
| Testing | Vitest |
| Code quality | ESLint, Prettier |

## Architecture

```mermaid
flowchart LR
  UI[Screens and components] --> Hooks[Hooks and TanStack Query]
  Hooks --> Client[Typed API client]
  Client -->|REST + bearer token| API[NestJS backend]
  Client <-->|Socket.IO| API
  Web[Web client] <--> API
```

- **No game logic on the phone:** the server owns the clock, the lives, the turns and the answers.
- **Checked at the boundary:** every response and socket event is parsed before a screen sees it.
- **Versioned protocol:** the socket handshake sends a version number, so the server can ask an outdated app to update.

## Getting Started

**Prerequisites:** Node.js 22 (22.13 or later), npm, and Xcode (iOS) or Android Studio (Android) with a simulator or emulator. The app uses native modules, so it does not run in Expo Go.

```bash
git clone https://github.com/yunuskrt/lineup-mobile.git
cd lineup-mobile
npm ci
cp .env.example .env.local
npm run ios        # or: npm run android
```

The first run compiles the native app, so it takes longer than later ones. After that, `npm start` is enough to open the installed build.

This uses the hosted backend, which sleeps when idle: the first request can take up to a minute. To run your own, follow the [lineup-backend](https://github.com/yunuskrt/lineup-backend) setup and use `http://localhost:8080` on the iOS Simulator or `http://10.0.2.2:8080` on the Android emulator.

| Variable | Purpose |
| --- | --- |
| `EXPO_PUBLIC_API_URL` | Address of the backend, with no path or trailing slash (required) |
| `EXPO_PUBLIC_WEB_URL` | Address of the web app, added to shared room invites (optional) |

## Project Structure

```text
src/
  app/          Screens and navigation (Expo Router)
  components/   UI, grouped by feature
  hooks/        Data fetching and game state
  lib/          API clients, reducers and utilities
  styles/       Design tokens, motion and sound settings
  types/        Shared TypeScript types
```

## Testing

```bash
npm test             # unit tests (Vitest)
npm run typecheck    # TypeScript
npm run lint         # ESLint
npm run build        # bundles iOS and Android
```

More than 1,300 **unit tests** cover the API and socket clients, reducers, validation and utilities. They run without a network or a device.

## Roadmap

- Complete a VoiceOver and TalkBack pass on every screen.
- Add end-to-end tests, including a duel between a phone and a browser.
- Add error monitoring, then release on the App Store and Google Play.

## License and Author

© Yunus Kerestecioglu. All rights reserved: you may read the code, but not reuse it.

[GitHub](https://github.com/yunuskrt) · [Website](https://yunuskerestecioglu.com) · Web client: [lineup-web](https://github.com/yunuskrt/lineup-web)
