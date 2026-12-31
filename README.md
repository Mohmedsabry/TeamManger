# Team Manager

An Android app for managing teams. Create a team, add members, give them tasks and chat with them live.

The server is in a separate repository: [TeamManagerBackEnd](https://github.com/Mohmedsabry/TeamManagerBackEnd).

## Features

- Sign up, log in, and reset a password with a code sent by email
- Create teams and manage members and join requests
- Create tasks and follow your own tasks
- Live chat over WebSocket, with chat history saved on the phone
- Notifications screen

## Built with

Kotlin, Jetpack Compose, Material 3, Hilt, Coroutines and Flow, Retrofit, Ktor client (WebSocket), Room, type-safe Compose Navigation, Coil

## Structure

| Module | What it holds |
|---|---|
| `app` | Compose screens, ViewModels, navigation |
| `domain` | Models, repository interfaces, result and error types |
| `data` | API calls, WebSocket chat, Room database, repository code |

Each screen has its own state, events and ViewModel.

## Run it

1. Start the [server](https://github.com/Mohmedsabry/TeamManagerBackEnd) on your computer. It uses port 8080.
2. Open this project in Android Studio and run it on an **emulator**. The app connects to `10.0.2.2:8080`, which is your computer as seen from the emulator.

Android 7.0 (API 24) or newer.
