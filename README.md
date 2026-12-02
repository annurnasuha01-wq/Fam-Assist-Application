<div align="center">

<img src="assets/logo.png" alt="Fam-Assist logo" width="140"/>

# Fam-Assist

**A voice-first family task assistant that understands Malay and English.**

Say _"Noah beli roti rabu, Maryam basuh kasut khamis"_ and Fam-Assist creates two tasks in two family folders, then rings an alarm at the right time.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-%5E3.11-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![NLP](<https://img.shields.io/badge/NLP-rule--based%20(BM%20%2B%20EN)-E8543D>)

</div>

---

## Table of contents

- [About](#about)
- [Key features](#key-features)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Speaking guide](#speaking-guide)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Data model and security](#data-model-and-security)
- [Known limitations](#known-limitations)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Author](#author)

---

## About

Family chores are spoken, not typed: _"Mama hantar Naura ke sekolah isnin pukul 7"_.

Fam-Assist lets one person speak for the whole household. It sorts every task into a **folder for each family member** and makes sure nobody forgets, with an **alarm-grade reminder** that works offline.

The language understanding is built from scratch in Dart as a **rule-based NLP pipeline**. It needs no cloud AI service, so it is fast, free and private.

## Key features

**Voice and language**

- 🎙️ Tap-to-talk recording that keeps listening through pauses
- 🗣️ Malay and English in the same sentence, spoken numbers (_pukul lapan_) and common speech-recognition mistakes (_ahay → ahad_)
- 🧩 Several tasks in one recording (up to 10), split by commas, repeated dates, new verbs or _"X dan Y"_
- 👤 Sound-alike name matching: _Eva_ finds the folder **Iwa**
- 🗂️ A new spoken name creates a new folder automatically
- ✅ Confirm screen, or **Hands-free mode** that saves at once with a 10-second **Undo**

**Reminders**

- ⏰ Alarm at the exact task time, plus a **24-hour heads-up**
- 🔕 **Done / Dismiss** buttons on the notification, even when the app is closed
- 📴 Works offline and survives a phone restart

**Task management**

- 📁 One folder per family member, synced in real time
- 🚦 Task states: **Completed** (green), **Overdue** (red), **Due within 24 h** (yellow), **Upcoming** (white)
- ⌨️ Type-a-task sheet for when you cannot speak
- 🔍 Search, status filters, date ranges and multi-select delete

**Accounts and security**

- 👤 Username login, Google Sign-In and **Guest mode**
- 🔄 Guest data is kept when the guest creates or logs in to an account
- 🛡️ Login lockout, password reset, change password and full account deletion
- 🔐 Per-user Firestore Security Rules

➡️ The full feature list with code locations is in **[docs/FEATURES.md](docs/FEATURES.md)**.

## Screenshots

<table align="center">
  <tr>
    <th align="center">Login</th>
    <th align="center">Forgot password</th>
    <th align="center">Dashboard</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/login.jpeg" alt="Login screen" width="220"/></td>
    <td align="center"><img src="assets/screenshots/forgot-password.jpeg" alt="Forgot password screen" width="220"/></td>
    <td align="center"><img src="assets/screenshots/dashboard.jpeg" alt="Dashboard with family folders and latest tasks" width="220"/></td>
  </tr>
  <tr>
    <td align="center">Username login, Google Sign-In or use without login (guest mode)</td>
    <td align="center">Reset link sent by username or email</td>
    <td align="center">Family folders, task counters and latest tasks</td>
  </tr>
</table>

<table align="center">
  <tr>
    <th align="center">Folder menu</th>
    <th align="center">Profile menu</th>
    <th align="center">All tasks</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/folder-menu.jpeg" alt="Folder menu with open and delete options" width="220"/></td>
    <td align="center"><img src="assets/screenshots/profile-menu.jpeg" alt="Profile menu with voice language, hands-free save and test alarm" width="220"/></td>
    <td align="center"><img src="assets/screenshots/all-tasks.jpeg" alt="All tasks screen with search and filters" width="220"/></td>
  </tr>
  <tr>
    <td align="center">Open or delete a family folder</td>
    <td align="center">Voice language, Hands-free save and Test alarm</td>
    <td align="center">Search, date filters, status filters and multi-select</td>
  </tr>
</table>

## How it works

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

The NLP is **classical and rule-based**: regular expressions, word lists, stemming, edit-distance and phonetic matching. Only speech-to-text is done by a trained model, and that model belongs to the phone's Google recogniser.

<p align="center">
  <img src="assets/NLP_Pipeline.png" alt="Fam-Assist NLP pipeline" width="100%"/>
</p>

➡️ A step-by-step walkthrough with code is in **[docs/NLP_PIPELINE.md](docs/NLP_PIPELINE.md)**.

## Speaking guide

| You say                                          | Fam-Assist creates                                   |
| ------------------------------------------------ | ---------------------------------------------------- |
| `Noah beli roti rabu`                            | Noah → _Beli roti_ → coming Wednesday **09:00**      |
| `Mama hantar Naura ke sekolah isnin pukul 7`     | Mama → _Hantar naura ke sekolah_ → Monday 07:00      |
| `Ali basuh baju, sental tandas harini`           | **2 tasks** for Ali, both today (the date is shared) |
| `Noah beli roti rabu, Maryam basuh kasut khamis` | 2 tasks, 2 folders, 2 dates                          |
| `Maryam basuh baju dan sental tandas rabu`       | 2 tasks for Maryam (split at the second verb)        |
| `Mama beli roti dan susu esok`                   | **1 task** (a shopping list is not split)            |

**Pattern:** _Name → Task → Date → (Time)_

**Default times:**

- No time said: **09:00**
- _hari ini_ or _esok_ with no time: **17:00**
- _malam ini_: **20:00**
- _pukul 5_ with no am/pm: **5 PM**. _pukul 8_: **8 AM**

Dates in the past are rejected.

## Architecture

<p align="center">
  <img src="assets/ArchitectureDesign.png" alt="Fam-Assist architecture" width="100%"/>
</p>

## Tech stack

| Layer         | Technology                                                                       |
| ------------- | -------------------------------------------------------------------------------- |
| UI            | Flutter (Material 3)                                                             |
| Auth          | Firebase Authentication: username/email and password, Google, Anonymous (guest)  |
| Database      | Cloud Firestore (real-time streams)                                              |
| Speech        | `speech_to_text` (on-device Google recogniser)                                   |
| NLP           | Custom Dart pipeline (Malay + English)                                           |
| Alarms        | `flutter_local_notifications`, `timezone`                                        |
| Local storage | `shared_preferences` (login lockout, offline action queue, guest data, settings) |
| Dates         | `intl`                                                                           |
| CI            | GitHub Actions                                                                   |

## Project structure

```
Fam-Assist-Application/
├── lib/
│   ├── main.dart                          # start-up, splash, routing
│   ├── firebase_options.dart              # generated by FlutterFire CLI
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
├── android/                               # permissions and receivers for alarms
├── assets/                                # images and diagrams
│   └── screenshots/                       # app screenshots used in this README
├── docs/                                  # FEATURES.md, NLP_PIPELINE.md
├── firestore.rules
└── .github/workflows/                     # CI build
```

## Getting started

### Requirements

- Flutter SDK (Dart `^3.11.4`), Android SDK and JDK 17
- A Firebase project
- A physical Android phone is recommended, because speech recognition and alarms behave best on a real device

### 1. Clone and install

```bash
git clone https://github.com/annurnasuha01-wq/Fam-Assist-Application.git
cd Fam-Assist-Application
flutter pub get
```

### 2. Connect Firebase

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

Then, in the Firebase Console:

1. **Authentication → Sign-in method:** enable **Email/Password**, **Google** and **Anonymous**.
2. **Google Sign-In on Android:** add your SHA-1 and SHA-256 fingerprints to the Android app.
3. **Firestore Database:** create the database, then deploy `firestore.rules` and the indexes below.

<details>
<summary><b>Firestore indexes (firestore.indexes.json)</b></summary>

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

Deploy with `firebase deploy --only firestore:indexes`.

</details>

### 3. Run

```bash
flutter run
```

On first launch, allow **Microphone**, **Notifications** and (Android 12 and later) **Alarms & reminders**, so alarms ring at the exact minute. For the best accuracy, install _Speech Recognition & Synthesis by Google_ and the Malay voice pack.

### Try the alarm

Open the Dashboard, then **profile menu → Test alarm**. A task due in 30 seconds is created. Lock the phone and wait for the alarm, which shows **Done** and **Dismiss** buttons.

## Data model and security

| Collection            | Purpose                                                        |
| --------------------- | -------------------------------------------------------------- |
| `users/{uid}`         | Profile (username, email, sign-in provider)                    |
| `usernames/{key}`     | Username → email lookup used for username login                |
| `folders/{id}`        | Family-member folders                                          |
| `tasks/{id}`          | Tasks, with status `pending`, `completed` or `overdue`         |
| `voice_inputs/{id}`   | Raw transcript of each recording                               |
| `nlp_processing/{id}` | One parsed result per detected task (folder, date, confidence) |
| `notifications/{id}`  | Record of each scheduled reminder                              |

**Security design**

- Every collection except `usernames` can only be read and written by its owner (`user_id == request.auth.uid`).
- `usernames/{key}` allows reading one document by key but never listing, which is what username login needs.
- Failed logins are limited to 3 attempts, then a 60-second lockout. This is a client-side layer on top of Firebase Authentication's own throttling.
- Deleting an account removes the user's tasks, folders, voice records, NLP records, reminders, username and login.

## Known limitations

- Speech is converted live on the device, so no audio file is stored.
- The app is built for Android. Alarm behaviour is designed around Android.
- Understanding is rule-based. Very free-form sentences or rare verbs may not be recognised. New verbs are added to a single list, `_taskActionWords`.
- One recording can hold up to 10 tasks.
- A weekday spoken on that same weekday, with no time, sets the reminder for the next full hour.

## Documentation

| Document                                     | Contents                                                             |
| -------------------------------------------- | -------------------------------------------------------------------- |
| [docs/FEATURES.md](docs/FEATURES.md)         | Every feature, with the file and lines that implement it             |
| [docs/NLP_PIPELINE.md](docs/NLP_PIPELINE.md) | From mic tap to alarm: techniques, task-splitting rules and examples |

## Roadmap

- [ ] Unit tests for the voice parser (table of Malay and English sentences)
- [ ] Shared family accounts (several users, one set of folders)
- [ ] Recurring tasks ("setiap hari Isnin")
- [ ] iOS alarm support
- [ ] Optional cloud-NLP fallback for sentences the rules cannot parse
- [ ] Firebase App Check

## Author

Developed by **Annur Nasuha** as a Final Year Project.
GitHub: [@annurnasuha01-wq](https://github.com/annurnasuha01-wq)

© 2026 Annur Nasuha. All rights reserved. This repository is shared to show the project. Please contact the author before reusing the code.

---

<div align="center">Built with Flutter and Firebase · Made for busy families 🏠</div>
