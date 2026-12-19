<h1 align="center">React_Native_Match-Scheduler</h1>

<p align="center">
  <b>Schedule fantasy matches by day and time slot.</b><br>
  A React Native and Expo app that keeps your schedule between launches.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Complete-2E7D32?style=for-the-badge" alt="Status: complete">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License: MIT"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React%20Native-0.72-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.72">
  <img src="https://img.shields.io/badge/Expo-SDK%2049-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 49">
  <img src="https://img.shields.io/badge/Redux%20Toolkit-2-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit 2">
  <img src="https://img.shields.io/badge/redux--persist-6-593D88?style=for-the-badge" alt="redux-persist 6">
</p>

---

## What this is

A mobile app for planning fantasy match schedules.

- **Pick days** from a calendar.
- **Pick time slots** for each selected day.
- **Review the schedule** at a glance, and add or remove slots.

## How it works

- **State:** Redux Toolkit, with a single schedule slice.
- **Persistence:** redux-persist saves the schedule to AsyncStorage, so it survives
  restarts.
- **Dates:** react-native-calendars for the picker and date-fns for date handling.

## Getting started

You need Node and the [Expo Go](https://expo.dev/go) app, or an Android or iOS simulator.

```bash
npm install
npx expo start   # then scan the QR code with Expo Go, or press a / i for a simulator
```

## Repository layout

| Path | What it is |
| ---- | ---------- |
| [`src/screens/`](src/screens/) | Home and slot selection |
| [`src/components/`](src/components/) | Calendar modal, slot cards and the schedule view |
| [`src/features/`](src/features/) | The schedule slice |
| [`src/store/`](src/store/) | Store setup with redux-persist |

## Licence

[MIT](LICENSE).
