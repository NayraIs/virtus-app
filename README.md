# Virtus

**Lock in. Watch the hours add up.**

Virtus is an iPhone app that turns study sessions into timelapses. Prop your phone up, tap record, and hours of work become a short clip, while a daily goal fills, a year of study lights up, and a friends leaderboard keeps everyone honest. Videos stay private: on the phone, plus an optional backup in your own iCloud.

<p align="center">
  <img src="screenshots/login.png" width="19%" alt="Sign-in screen" />
  <img src="screenshots/home.png" width="19%" alt="Home: daily goal and friends this week" />
  <img src="screenshots/board.png" width="19%" alt="Friends leaderboard with requests" />
  <img src="screenshots/profile.png" width="19%" alt="Profile: year of study and day grid" />
  <img src="screenshots/tour.png" width="19%" alt="Guided tour spotlighting the daily goal" />
</p>

> The source code is private. This page shows what the app does and how it's built. Code walkthroughs are available on request.

## Features

- **Timelapse recording.** One frame every 5 seconds becomes a 30 fps HEVC clip, encoded on device at a fixed bitrate (about 9 MB per study hour).
- **Camera control.** Front and back cameras, every lens the phone has (0.5×, 1×, 2×, 3× / 5×), a hold-to-slide zoom ruler, and 9:16, 3:4 or 1:1 framing cut from the full 4:3 sensor.
- **Pomodoro.** Focus and break rounds that pause the recording, with a Live Activity in the Dynamic Island counting down your break.
- **Daily goal.** The app icon's V fills as you study, on the Home screen and in a home and lock screen widget.
- **Your year.** A contribution-style wall of study days, day-by-day replays with the breaks between sessions, and a weekly 30-second reel you can share.
- **Friends leaderboard.** Mutual friend requests by code, weekly hours that reset every Monday, and block and report. Only names and hours are shared.
- **iCloud backup.** An optional switch copies every session to your own iCloud Drive, so deleting the app or changing phones loses nothing. Turn it on again after a reinstall and your year comes back.
- **First run.** Sign in with Apple or continue as a guest (everything but friends), then a guided tour that dims the app and spotlights each control in turn.
- **Privacy first.** In-app privacy policy and terms, account deletion, and a privacy manifest that declares no tracking.

## How it's built

| | |
|---|---|
| **UI** | SwiftUI, custom components throughout (tick-dial record button, zoom ruler, spotlight tour, hold-to-delete) |
| **Data** | SwiftData for sessions, App Group defaults shared with the widget, iCloud Drive (ubiquity container, NSFileCoordinator) for optional backup |
| **Video** | AVFoundation capture with a CoreImage crop and rotate step, and AVAssetWriter HEVC output |
| **System** | WidgetKit, ActivityKit (Live Activities and Dynamic Island), local notifications |
| **Social** | CloudKit public database, no server to run. A backend protocol with an on-device version for testing, both following the same friendship rules |
| **Sign-in** | Sign in with Apple through AuthenticationServices, or guest mode |

A few problems worth mentioning:

- **Recordings that survive the background.** iOS shuts down the video encoder when an app leaves the foreground, which used to lose a whole session. Each focus stretch is now written as its own finished file, and the files are joined without re-encoding when you stop.
- **What you see is what's recorded.** The preview and the encoder crop the same 4:3 sensor image the same way, so every frame shape gets the widest possible view. Switching shapes only animates a scale and a clip, so it stays smooth.
- **A tour that works across tabs.** Controls report where they are on screen to a shared registry, so one overlay can spotlight anything in any tab, with an animated even-odd cutout.
- **Friendships without a server.** In CloudKit's public database you can only write your own records, so a friendship is two one-way records ("I asked", "I declined", "I blocked"). Friends means both asked. Every record is checked against the iCloud account that wrote it, so nobody can pose as someone else.
- **Self-checks.** Debug builds run assertion checks at launch: streaks, pomodoro state, weekly ranking, clip sizes, and friend request, accept and block end to end.

## Status

In active development and heading to TestFlight. Built with Swift and SwiftUI for iOS.
