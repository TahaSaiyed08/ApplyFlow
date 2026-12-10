# ApplyFlow

An Android app for tracking job applications from "applied" to "offer", with reminders for interviews and follow-ups. Everything stays on your phone and works offline.

## Features

- **Applications:** company, role, link, location, notes and date applied, with six stages: Applied, Phone screen, Interview, Final round, Offer received and Rejected.
- **Events and reminders:** add interviews and follow-ups to any application. Each one schedules a notification with WorkManager.
- **Follow-up nudges:** pick a follow-up window of 3, 7 or 14 days.
- **Dashboard:** status counts and what is coming up in the next 7 days.
- **Statistics:** breakdowns by status and by month.
- **CSV export:** take your data with you.
- **Themes:** system, light or dark.

## Tech

Java · Android (min SDK 24, target SDK 34) · Room (SQLite) · WorkManager · Material Components · MVVM with ViewModels and repositories

## Structure

- `data/`: Room entities, DAOs and repositories
- `ui/`: dashboard, application list and detail, add and edit, statistics and settings screens
- `notifications/`: reminder scheduling and the reminder worker
- `util/`: CSV export, stats, dates and theme helpers

## Run it

1. Open the project in Android Studio.
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or a device with Android 7.0 or later.

Unit tests for CSV export, stats and dates are in `app/src/test`:

```
./gradlew test
```
