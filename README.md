<div align="center">

<img src="assets/logo.png" alt="Fam-Assist logo" width="140"/>

# Fam-Assist

**A voice-first family task assistant that understands Malay and English.**
Say _"Noah beli roti rabu, Maryam basuh kasut khamis"_ — Fam-Assist creates two tasks in two family folders and rings an alarm at the right time.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.11-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![NLP](<https://img.shields.io/badge/NLP-rule--based%20(BM%20%2B%20EN)-E8543D>)

</div>

---

## Table of contents

- [Why Fam-Assist](#why-fam-assist)
- [Features](#features)
- [How the voice pipeline works](#how-the-voice-pipeline-works)
- [Speaking guide](#speaking-guide)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Firestore data model & security](#firestore-data-model--security)
- [Building a release APK](#building-a-release-apk)
- [Testing the alarm](#testing-the-alarm)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Why Fam-Assist

Family chores are spoken, not typed: _"Mama hantar Naura ke sekolah isnin pukul 7"_. Fam-Assist lets one person speak for the whole household, sorts every task into a **folder per family member**, and makes sure nobody forgets with an **alarm-grade reminder** that works offline.

## Features

### Voice & language understanding

- 🎙️ **Tap-to-talk** recording that keeps listening through pauses (auto-restarts Android's recogniser).
- 🗣️ **Malay + English**, including code-switching, spoken numbers (_pukul lapan_), and common speech-to-text mistakes (_ahay → ahad_).
- 🧩 **Several tasks in one recording** (up to 10) — split by commas, repeated dates, new verbs, or _"X dan Y"_.
- 👤 **Sound-alike name matching** — _Eva_ still finds the folder **Iwa**; _Laura_ finds **Naura**.
- 🗂️ **New names create folders automatically** — a guest with zero folders can say _"Maryam booking hotel jumaat"_ and the folder _Maryam_ is created on save.
- ✅ **Confirm screen** (fix folder, untick tasks) **or Hands-free mode** that saves immediately with a 10-second **UNDO**.
- 🌐 Voice language: _Auto / Bahasa Melayu / English_.

### Reminders

- ⏰ **Alarm at the exact task time** (alarm volume, insistent sound, vibration, 60 s) plus a **24-hour heads-up**.
- 🔕 **Done / Dismiss buttons on the notification** — works with the app closed; actions are queued offline and synced later.
- 🔁 Survives phone reboot; re-armed on every launch for pending future tasks.

### Task management

- 📁 Folder per family member with emoji icons, real-time sync.
- 🚦 Task states: **Completed (green) · Overdue (red) · Due ≤ 24 h (yellow) · Upcoming (white)**.
- ⌨️ **Type-a-task** sheet (Task · Folder · When) for when you can't speak — same folder reuse and alarms as voice.
- 🔍 Search, status filters, date ranges (Today / This week / This month / Custom), multi-select delete.

### Accounts & security

- 👤 Username + password login, **Google Sign-In**, and **Guest mode** (no sign-up).
- 🔄 Guest → account **without losing tasks** (linking) or into an existing account (carry-over).
- 🛡️ Client-side **lockout** after 3 failed logins, password-reset with cooldown, change password, delete account (full data wipe).
- 🔐 Per-user **Firestore Security Rules** (`user_id == request.auth.uid`).

## How the voice pipeline works

```mermaid
flowchart LR
    A[🎙️ Mic tap] --> B[Android Speech-to-Text<br/>+ alternate hearings]
    B --> C[Best-transcript<br/>selection]
    C --> D[Normalise &<br/>repair ASR errors]
    D --> E[Split into<br/>task clauses]
    E --> F[Intent · Folder ·<br/>Date/Time extraction]
    F --> G[Validate +<br/>confidence]
    G --> H[Confirm / hands-free]
    H --> I[(Firestore:<br/>folder + task)]
    I --> J[⏰ Local alarm<br/>+ 24h reminder]
```

It is **classical, rule-based NLP** (regex, dictionaries, stemming, edit-distance and phonetic matching) — no cloud LLM, so parsing is instant, free and private. Only speech-to-text is done by the phone's Google recogniser.

➡️ Full walk-through with code and line numbers: **[docs/NLP_PIPELINE.md](docs/NLP_PIPELINE.md)**

## Speaking guide

| You say                                          | Fam-Assist creates                                   |
| ------------------------------------------------ | ---------------------------------------------------- |
| `Noah beli roti rabu`                            | Noah → _Beli roti_ → coming Wednesday **09:00**      |
| `Mama hantar Naura ke sekolah isnin pukul 7`     | Mama → _Hantar naura ke sekolah_ → Monday 07:00      |
| `Ali basuh baju, sental tandas harini`           | **2 tasks** for Ali, both today (the date is shared) |
| `Noah beli roti rabu, Maryam basuh kasut khamis` | 2 tasks, 2 folders, 2 dates                          |
| `Maryam basuh baju dan sental tandas rabu`       | 2 tasks for Maryam (split at the second verb)        |
| `Mama beli roti dan susu esok`                   | **1 task** (a shopping list isn't split)             |

**Pattern:** _Name → Task → Date → (Time)_.
Defaults: no time → **09:00**; _hari ini / esok_ with no time → **17:00**; _malam ini_ → **20:00**; _pukul 5_ (no am/pm) → **5 PM**, _pukul 8_ → **8 AM**. Past dates are rejected.

## Architecture

```mermaid
flowchart TB
    subgraph App[Flutter app]
        UI[Screens<br/>Dashboard · Folders · Tasks · Auth · Profile]
        SVC[Services<br/>Auth · Folder · Task · Account · GuestCarryOver]
        NLP[NLP<br/>VoiceTaskParser · VoiceFolderGuesser · NlpPipeline]
        NOTIF[NotificationScheduler<br/>flutter_local_notifications]
        UI --> SVC
        UI --> NLP
        SVC --> NOTIF
    end
    STT[Android Speech Recogniser] --> UI
    SVC <--> FA[(Firebase Auth)]
    SVC <--> FS[(Cloud Firestore)]
    NLP --> FS
    NOTIF --> OS[Android AlarmManager]
    OS -->|Done / Dismiss| NOTIF
```

## Tech stack

| Layer         | Technology                                                                              |
| ------------- | --------------------------------------------------------------------------------------- |
| UI            | Flutter (Material 3)                                                                    |
| Auth          | Firebase Authentication — email/password (via username lookup), Google, Anonymous       |
| Database      | Cloud Firestore (real-time streams)                                                     |
| Speech        | `speech_to_text` (on-device Google recogniser)                                          |
| NLP           | Custom Dart pipeline (Malay + English)                                                  |
| Alarms        | `flutter_local_notifications`, `timezone`                                               |
| Local storage | `shared_preferences` (lockout counters, offline action queue, guest stash, preferences) |
| Dates         | `intl`                                                                                  |
| CI            | GitHub Actions → release APK                                                            |

## Project structure

```
fam_assist/
├── lib/
│   ├── main.dart                         # bootstrap, splash, routing
│   ├── firebase_options.dart             # generated by FlutterFire CLI
│   ├── screens/
│   │   ├── login_screen.dart  register_screen.dart  forgot_password_screen.dart
│   │   ├── create_folder_screen.dart  dashboard_screen.dart
│   │   ├── folder_task_list_screen.dart  all_tasks_screen.dart  edit_task_screen.dart
│   │   └── edit_profile_screen.dart
│   ├── services/
│   │   ├── auth_service.dart  account_service.dart  guest_carry_over.dart
│   │   ├── folder_service.dart  task_service.dart
│   │   ├── voice_input_service.dart  nlp_pipeline.dart
│   │   ├── voice_task_parser.dart  voice_folder_guesser.dart
│   │   └── notification_scheduler.dart
│   ├── utils/task_state.dart
│   └── widgets/task_card.dart  add_task_sheet.dart
├── android/                              # manifest permissions + receivers for alarms
├── assets/                               # bg.png, logo.png, emoji1-7.png
├── docs/                                 # FEATURES.md, NLP_PIPELINE.md
├── firestore.rules
└── .github/workflows/                    # APK build
```

## Getting started

### Prerequisites

- Flutter SDK (Dart `^3.11.4`), Android Studio / SDK, JDK 17
- A Firebase project
- An Android phone (speech recognition and alarms need a real device; emulators are unreliable)

### 1. Clone & install

```bash
git clone https://github.com/<your-username>/fam-assist.git
cd fam-assist
flutter pub get
```

### 2. Connect Firebase

```bash
dart pub global activate flutterfire_cli
flutterfire configure          # generates lib/firebase_options.dart + google-services.json
```

In the **Firebase Console**:

1. **Authentication → Sign-in method:** enable **Email/Password**, **Google** and **Anonymous** (guest mode needs it).
2. **Google Sign-In on Android:** add your debug/release **SHA-1 and SHA-256** fingerprints to the Android app.
3. **Firestore Database:** create it, then deploy `firestore.rules` and the indexes below.

### 3. Firestore indexes

The app uses three queries that need composite indexes (Firestore also prints a one-click link in the debug console the first time each runs). Save as `firestore.indexes.json` and run `firebase deploy --only firestore:indexes`:

```json
{
  "indexes": [
    {
      "collectionGroup": "folders",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "user_id", "order": "ASCENDING" },
        { "fieldPath": "create_at", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "tasks",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "user_id", "order": "ASCENDING" },
        { "fieldPath": "create_at", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "tasks",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "user_id", "order": "ASCENDING" },
        { "fieldPath": "folder_id", "order": "ASCENDING" },
        { "fieldPath": "task_datetime", "order": "ASCENDING" }
      ]
    }
  ],
  "fieldOverrides": []
}
```

### 4. Run

```bash
flutter run
```

On first launch allow **Microphone**, **Notifications**, and (Android 12+) **Alarms & reminders** so alarms ring at the exact minute. Install _"Speech Recognition & Synthesis by Google"_ and the **Malay** voice pack for best accuracy.

## Firestore data model & security

| Collection            | Purpose                                                                |
| --------------------- | ---------------------------------------------------------------------- |
| `users/{uid}`         | profile (username, email, provider)                                    |
| `usernames/{key}`     | username → email lookup for login (public `get`, no `list`)            |
| `folders/{id}`        | family-member folders                                                  |
| `tasks/{id}`          | tasks with `status`: `pending · completed · overdue`                   |
| `voice_inputs/{id}`   | raw transcript of each recording                                       |
| `nlp_processing/{id}` | one parsed result per detected task (intent, folder, date, confidence) |
| `notifications/{id}`  | audit record of scheduled reminders                                    |

All collections except `usernames` are restricted to the owner (`user_id == request.auth.uid`).

**Security notes**

- Firebase API keys in `firebase_options.dart` are _identifiers_, not secrets, but you should still: restrict the keys in Google Cloud Console, enable **Firebase App Check**, and keep the security rules strict.
- The login lockout is client-side (it deters casual guessing); Firebase Auth's own throttling and App Check are the real server-side protection.
- `usernames/{key}` exposes the email for a known username (needed for username login). If that trade-off is not acceptable, move the lookup to a Cloud Function.

## Building a release APK

```bash
flutter build apk --release
# → build/app/outputs/flutter-apk/app-release.apk
```

The included GitHub Actions workflow does this on every push to `main` and uploads the APK as an artifact.

> ⚠️ **Before publishing to the Play Store:** replace the debug signing config in `android/app/build.gradle.kts`, and unify the application id (`com.example.fam_assist` on Android vs. `com.aiwa.famassist` on iOS).

## Testing the alarm

1. Open the Dashboard → **profile menu → "Test alarm"**.
2. A task due in 30 seconds is created; lock the phone.
3. The alarm rings with **✔ Done** and **Dismiss** buttons.

If it rings late, enable **Settings → Apps → Fam-Assist → Alarms & reminders**, and exclude the app from aggressive battery optimisation (some vendors kill background alarms).

## Known limitations

- Speech is converted **live on the device**; no audio file is stored (`audio_path` is always `null`).
- Android-focused; iOS options exist in `firebase_options.dart`, but alarm behaviour was designed around Android.
- Understanding is **rule-based**: very free-form sentences, rare verbs or unusual date phrasings may need a rule added (new verbs go into one list: `IntentDetector._taskActionWords`).
- A task spoken on the _same weekday it is said_ with no time creates a reminder for the next full hour rather than next week (see [docs/NLP_PIPELINE.md §8](docs/NLP_PIPELINE.md#8-observations-from-reading-the-code-worth-knowing)).
- Maximum **10 tasks per recording**.

## Documentation

| Document                                     | Contents                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------- |
| [docs/FEATURES.md](docs/FEATURES.md)         | Every feature mapped to file + line numbers                                  |
| [docs/NLP_PIPELINE.md](docs/NLP_PIPELINE.md) | Mic-to-alarm pipeline, NLP techniques, task-splitting rules, worked examples |

## Roadmap

- [ ] Unit tests for `VoiceTaskParser` (table-driven BM/EN sentences)
- [ ] Shared family accounts (several users, one folder set)
- [ ] Recurring tasks ("setiap hari Isnin")
- [ ] iOS alarm behaviour
- [ ] Optional cloud-NLP fallback for sentences the rules cannot parse
- [ ] Firebase App Check + Cloud Function for username lookup

## Contributing

1. Fork → create a branch (`feat/your-feature`)
2. Run `flutter analyze` and `flutter test`
3. Open a pull request describing the change

To teach the parser a new action word, add it to `_taskActionWords` in `voice_task_parser.dart` (verbs only — nouns such as _baju_ or _kereta_ would cause wrong splits).

## License

Add a `LICENSE` file of your choice (e.g. MIT) before publishing.

---

<div align="center">Built with Flutter & Firebase · Made for busy families 🏠</div>
