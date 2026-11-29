# Fam-Assist: Features

Every feature of the app, grouped by topic, with the file and lines that implement it.
Line numbers refer to the `main` branch and may shift as the code changes.

## Contents

1. [Features at a glance](#1-features-at-a-glance)
2. [Voice and NLP](#2-voice-and-nlp)
3. [Tasks and reminders](#3-tasks-and-reminders)
4. [Folders](#4-folders)
5. [Accounts and security](#5-accounts-and-security)
6. [Dashboard and navigation](#6-dashboard-and-navigation)
7. [Services layer](#7-services-layer)
8. [Data model and security rules](#8-data-model-and-security-rules)
9. [Android integration](#9-android-integration)

**Code shorthand:** files are in `lib/screens/`, `lib/services/`, `lib/utils/` and `lib/widgets/`. "Dashboard" means `dashboard_screen.dart`.

---

## 1. Features at a glance

- [x] Voice to task in **Malay and English**, with several tasks per recording (up to 10)
- [x] Sound-alike name matching (_Iwa_ ≈ _Eva_)
- [x] A spoken new name creates a new folder
- [x] Confirm screen, or hands-free save with **Undo**
- [x] Exact-time **alarm** and a 24-hour reminder, offline, kept after a restart
- [x] **Done / Dismiss** buttons on the alarm without opening the app
- [x] One folder per family member, with real-time sync
- [x] Task states: Completed, Overdue, Due, Upcoming
- [x] Type-a-task sheet
- [x] Search, filters, date ranges and multi-select delete
- [x] Username login, Google login and guest mode, with guest data kept
- [x] Login lockout, password reset, change password and delete account
- [x] Per-user Firestore security rules

---

## 2. Voice and NLP

How the pipeline works is explained in [NLP_PIPELINE.md](NLP_PIPELINE.md).

| Feature                       | What it does                                                                         | Where                                        |
| ----------------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------- |
| Tap-to-talk recording         | One button starts and stops; 120-second limit                                        | Dashboard 377-384, 436-537                   |
| Continuous listening          | Restarts the recogniser when Android ends a run, so no speech is missed              | Dashboard 233-287                            |
| Voice language                | Auto, Malay or English; falls back to Indonesian if no Malay voice pack              | Dashboard 185-224, 388-434, 1267-1300        |
| Live transcript               | Shows the words as you speak, with a sound-level animation and a "too quiet" warning | Dashboard 304-321, 1639-1705, 1743-1786      |
| Best transcript               | Parses alternative hearings and keeps the best one                                   | Dashboard 355-375, 541-559                   |
| Rule-based parser             | Finds folder, task and date in Malay and English                                     | `voice_task_parser.dart` 1-1981              |
| Several tasks per recording   | Splits at commas, repeated dates, new verbs and "X dan Y" (max 10)                   | `voice_task_parser.dart` 73-245, 1811-1883   |
| Sound-alike folder match      | Spelling and phonetic similarity against the user's folders                          | `voice_task_parser.dart` 817-1058            |
| New folder from a spoken name | Guesses the name in front of the first verb                                          | `voice_folder_guesser.dart` 105-174          |
| Raw transcript saved          | Stored in `voice_inputs`, with a processing status                                   | `voice_input_service.dart` 21-58             |
| NLP result saved              | One `nlp_processing` record per task                                                 | `nlp_pipeline.dart` 18-61                    |
| Parse error dialog            | Explains what could not be understood                                                | Dashboard 635-666                            |
| Confirm dialog                | Untick tasks, change or type a folder, past dates skipped                            | Dashboard 668-885                            |
| Hands-free mode and Undo      | Saves at once; 10-second Undo                                                        | Dashboard 58-77, 312-319, 610-625, 1019-1066 |
| Voice guide                   | Built-in guide in English and Malay                                                  | Dashboard 2195-2377                          |

---

## 3. Tasks and reminders

### Creating tasks

| Feature           | What it does                                                          | Where                                        |
| ----------------- | --------------------------------------------------------------------- | -------------------------------------------- |
| Save voice tasks  | Find or create folder → create task → schedule alarm                  | Dashboard 887-966, `task_service.dart` 19-66 |
| Type-a-task sheet | Fields: **Task**, **Folder**, **When**. Does not use the NLP pipeline | `add_task_sheet.dart` (below)                |

**Type-a-task sheet** (`widgets/add_task_sheet.dart`)

| Feature                                                                                | Where              |
| -------------------------------------------------------------------------------------- | ------------------ |
| Bottom sheet that returns a success message to the Dashboard                           | 27-37              |
| Folder dropdown with "+ New folder"; chosen automatically when the user has no folders | 45, 65-67, 310-348 |
| Default time is the next full hour                                                     | 70-73              |
| Today / Tomorrow chips, date picker (no past dates) and time picker                    | 89-123, 233-259    |
| Validation: title and folder required, time must be in the future                      | 125-146            |
| Save with `findOrCreateFolder` then `createTask` (reuses "maryam" if "Maryam" exists)  | 152-170            |
| Success messages ("Task saved to … Alarm set.")                                        | 179-184            |

### Alarms and notifications (`notification_scheduler.dart`)

| Feature                   | What it does                                                   | Where                        |
| ------------------------- | -------------------------------------------------------------- | ---------------------------- |
| Two reminders per task    | 24-hour heads-up and an exact-time alarm                       | 356-446                      |
| Alarm look and sound      | Alarm volume, repeating sound, vibration, 60-second timeout    | 285-317                      |
| Two notification channels | Loud alarm channel and a quieter heads-up channel              | 160-161, 195-221             |
| Done / Dismiss buttons    | Work without opening the app                                   | 23-85, 270-283               |
| Offline-safe actions      | Button presses are queued and synced later                     | 116-134, 514-545             |
| Exact or inexact timing   | Uses exact alarms when permitted, otherwise inexact            | 338-351                      |
| Permissions               | Notifications (Android 13), exact alarms (Android 12), iOS     | 223-243, 549-565             |
| Stable reminder IDs       | Even = alarm, odd = heads-up                                   | 251-264                      |
| Cancel and reschedule     | When a task is completed, edited or deleted                    | 449-477                      |
| Re-arm all alarms         | Restores reminders for every pending future task on this phone | 483-510                      |
| Test alarm                | Creates a task due in 30 seconds                               | 571-608, Dashboard 1241-1265 |

### Managing tasks

| Feature                | What it does                                                                 | Where                                          |
| ---------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------- |
| Task states            | Completed (green), Overdue (red), Due within 24 h (yellow), Upcoming (white) | `task_state.dart` 11-88                        |
| Task card              | Colour, badge and "Overdue by 2 days" text                                   | `widgets/task_card.dart`                       |
| Overdue marking        | Pending tasks past their time become `overdue`                               | `task_service.dart` 110-132                    |
| Complete / un-complete | Cancels or re-arms the alarm                                                 | `task_service.dart` 135-172                    |
| Edit task              | Title, date and time; alarm is rescheduled                                   | `edit_task_screen.dart` 76-141                 |
| Read-only history      | Past tasks cannot be edited; "done" applies instantly                        | `edit_task_screen.dart` 49, 144-157            |
| Delete task            | With a confirmation                                                          | `edit_task_screen.dart` 159-190                |
| All Tasks screen       | Search, status filters, Today / Week / Month / Custom ranges                 | `all_tasks_screen.dart` 32-34, 83-135, 410-570 |
| Filter, sort and group | Grouped by date                                                              | `all_tasks_screen.dart` 138-215                |
| Multi-select delete    | Long-press, select all, confirm                                              | `all_tasks_screen.dart` 217-355, 740-783       |
| Bulk delete helpers    | Deletes in batches of 400 and cancels alarms                                 | `task_service.dart` 221-293                    |

---

## 4. Folders

| Feature                | What it does                                                                | Where                                              |
| ---------------------- | --------------------------------------------------------------------------- | -------------------------------------------------- |
| Create folder          | Name plus one of 7 emoji icons, with validation                             | `create_folder_screen.dart` 55-151                 |
| Two modes              | Onboarding (Cancel logs out) or add from Dashboard (Cancel goes back)       | `create_folder_screen.dart` 23-30, 153-170         |
| Find or create         | One place that decides if a folder already exists                           | `folder_service.dart` 94-149                       |
| Name tidy-up           | "siti aminah" becomes "Siti Aminah"; "Maryam", "maryam " and "MARYAM" match | `folder_service.dart` 41-51                        |
| Real-time folder list  | Updates automatically from Firestore                                        | `folder_service.dart` 152-163                      |
| Onboarding check       | Sends a user with no folders to Create Folder                               | `folder_service.dart` 168-184                      |
| Edit and delete folder | Deleting a folder also deletes its tasks                                    | `folder_service.dart` 187-220, Dashboard 1532-1572 |
| Folder grid            | Folder cards, add-folder tile, long-press options                           | Dashboard 2051-2193, 1455-1530                     |
| Folder task list       | Filters: All, Pending, Due, Overdue, Done                                   | `folder_task_list_screen.dart` 37, 68-84, 279-322  |
| Overdue first          | Overdue tasks pinned in a red section; the rest grouped by date             | `folder_task_list_screen.dart` 86-111              |
| Header counters        | "n tasks • m not complete • k overdue"                                      | `folder_task_list_screen.dart` 216-277             |
| Live status            | Due and Overdue refresh every 30 seconds                                    | `folder_task_list_screen.dart` 49-52               |

---

## 5. Accounts and security

### Screens

| Feature                                       | Where                                        |
| --------------------------------------------- | -------------------------------------------- |
| Login with username and password              | `login_screen.dart` 125-157                  |
| Lockout countdown (3 failed tries, then 60 s) | `login_screen.dart` 44-98, 626-678           |
| Google Sign-In                                | `login_screen.dart` 159-185                  |
| Guest mode ("Use without login")              | `login_screen.dart` 189-207                  |
| Clear a guest's alarms when switching account | `login_screen.dart` 100-109                  |
| After login: Dashboard or first-folder setup  | `login_screen.dart` 113-123                  |
| Register with confirmation dialog             | `register_screen.dart` 144-189               |
| Password-strength meter                       | `register_screen.dart` 41-73                 |
| Username check and guest-to-account upgrade   | `register_screen.dart` 191-219               |
| Forgot password (username or email)           | `forgot_password_screen.dart` 51-67, 156-190 |
| 60-second resend cooldown                     | `forgot_password_screen.dart` 16, 33-49      |
| Edit profile                                  | `edit_profile_screen.dart` 58-83, 450-496    |
| Change password                               | `edit_profile_screen.dart` 85-190, 498-620   |
| Delete account                                | `edit_profile_screen.dart` 192-323, 621+     |

### Logic

| Feature                                          | What it does                                                                                    | Where                                      |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Login lockout                                    | 3 failures lock login for 60 s, stored on the phone                                             | `auth_service.dart` 62-67, 86-104, 342-370 |
| Input cleaning                                   | Trims and limits input length                                                                   | `auth_service.dart` 76-80                  |
| Username login                                   | Looks up the email from `usernames/{key}`                                                       | `auth_service.dart` 285-321                |
| Same message for unknown user and wrong password | Prevents guessing which usernames exist                                                         | `auth_service.dart` 315-321                |
| Register or upgrade a guest                      | A guest is linked to the new account and keeps the same data                                    | `auth_service.dart` 180-257                |
| Username rollback                                | Undoes registration if the username was taken in the meantime                                   | `auth_service.dart` 233-255                |
| Guest mode                                       | Firebase Anonymous Authentication                                                               | `auth_service.dart` 109-135                |
| Google Sign-In                                   | Creates a profile on first login                                                                | `auth_service.dart` 398-493                |
| Password reset                                   | Always shows "sent", so accounts cannot be discovered                                           | `auth_service.dart` 517-573                |
| Logout                                           | Signs out of Google and Firebase                                                                | `auth_service.dart` 575-580                |
| Change password                                  | Re-checks the old password first; not for Google-only accounts                                  | `account_service.dart` 35-83               |
| Delete account                                   | Re-check identity → cancel alarms → delete all data → free username → delete login              | `account_service.dart` 86-204              |
| Guest carry-over                                 | Saves a guest's folders and tasks on the phone, then imports them into the account that logs in | `guest_carry_over.dart` 30-200             |

---

## 6. Dashboard and navigation

| Feature                                                                    | Where                               |
| -------------------------------------------------------------------------- | ----------------------------------- |
| Splash screen while Firebase starts, with a Retry button                   | `main.dart` (`_Bootstrap`)          |
| Always opens on Login; the saved session is kept                           | `main.dart` (`kAlwaysStartAtLogin`) |
| Greeting and stats (today, overdue, completed)                             | Dashboard 1876-1953                 |
| Latest five tasks                                                          | Dashboard 2379-2435                 |
| Profile menu: edit profile, voice language, hands-free, test alarm, logout | Dashboard 1091-1240                 |
| Logout and confirmation dialogs                                            | Dashboard 1310-1361                 |
| Guest banner and "log in to another account"                               | Dashboard 1363-1409, 1832-1874      |
| Opens a folder's task list                                                 | Dashboard 1574-1637                 |
| Real-time folder updates                                                   | Dashboard 90-105                    |
| 30-second screen refresh and about 2-minute background sync                | Dashboard 112-127                   |
| Imports guest data after login                                             | Dashboard 129-142                   |

---

## 7. Services layer

| Service                 | Responsibility                                 | Main functions (lines)                                                               |
| ----------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------ |
| `AuthService`           | Login, register, guest, Google, lockout, reset | See section 5                                                                        |
| `AccountService`        | Change password, delete account                | `changePassword` 35-83, `deleteAccount` 86-204, batch delete 206-222                 |
| `FolderService`         | Folder rules and queries                       | `createFolder` 55-90, `findOrCreateFolder` 94-149, `streamUserFolders` 152-163       |
| `TaskService`           | Task create, update, delete, streams           | `createTask` 19-66, streams 69-107, `markOverdueTasks` 110-132, `updateTask` 175-218 |
| `NotificationScheduler` | Alarms and notification actions                | `scheduleReminder` 405-446, `syncAll` 483-510                                        |
| `VoiceInputService`     | Saves transcripts                              | `saveVoiceInput` 21-46, `updateProcessingStatus` 48-58                               |
| `NlpPipeline`           | Parses and saves NLP results                   | `process` 18-33                                                                      |
| `VoiceFolderGuesser`    | Suggests new folder names                      | `parse` 147-174                                                                      |
| `GuestCarryOver`        | Moves guest data into an account               | `stash` 30-120, `importIfAny` 122-200                                                |

---

## 8. Data model and security rules

| Collection            | Fields                                                                                                                                                   | Access rule                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `users/{uid}`         | username, email, provider, create_at                                                                                                                     | Owner only                                                               |
| `usernames/{key}`     | uid, email                                                                                                                                               | Read one by key (no listing); created only for own uid; owner can delete |
| `folders/{id}`        | user_id, folder_name, folder_icon, create_at, updated_at                                                                                                 | Owner only                                                               |
| `tasks/{id}`          | user_id, folder_id, folder_name, voice_id, title, description, task_datetime, status, create_at, updated_at, completed_at                                | Owner only                                                               |
| `voice_inputs/{id}`   | user_id, audio_path, transcribed_text, processing_status, create_at                                                                                      | Owner only                                                               |
| `nlp_processing/{id}` | user_id, voice_id, intent, detected_folder, extracted_task, heard_text, original_date, normalized_data, confident_score, validation_status, processed_at | Owner only                                                               |
| `notifications/{id}`  | task_id, user_id, type, notification_time, sent_time, notify_status, created_at                                                                          | Owner only                                                               |

"Owner only" means `request.auth.uid == user_id`.

---

## 9. Android integration

| Item                    | Detail                                                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| Permissions             | Microphone, internet, notifications, exact alarms, boot completed, vibrate                                  |
| Receivers               | Scheduled notification receiver, boot receiver (alarms survive a restart), action receiver (Done / Dismiss) |
| Speech recogniser query | Lets `speech_to_text` find the phone's recogniser                                                           |
| Build                   | Minimum SDK 24, Java 17, core-library desugaring, R8 shrinking                                              |
