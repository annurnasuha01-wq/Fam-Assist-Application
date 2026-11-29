Fam-Assist — Feature Inventory (Frontend + Backend)

Every feature is mapped to the file and line numbers of the code that implements it. Paths are inferred from your imports: lib/screens/, lib/services/, lib/utils/, lib/widgets/.

widgets/task_card.dart and main.dart were pasted in chat without line numbers, so they are referenced by name only. Line numbers for add_task_sheet.dart are from the version after the "Notes (optional)" field was removed.

1. Frontend (screens & widgets)
   1.1 Start-up & navigation (main.dart)
   Feature Where Notes
   Instant splash while Firebase boots \_Bootstrap / \_splash first frame is drawn before Firebase.initializeApp
   Always start at Login (kAlwaysStartAtLogin = true) main.dart top session is kept, so guest tasks aren't orphaned
   Auto-route: Dashboard vs. first-folder onboarding \_decideHome used only when the flag is false
   Notifications init in the background \_start unawaited(NotificationScheduler.init())
   Retry button if start-up fails \_Bootstrap.build
   1.2 Authentication screens
   Feature File : lines
   Login with username + password login_screen : 125-157
   3-strikes lockout countdown (60 s) shown on screen login_screen : 44-98, 626-678
   Google Sign-In button login_screen : 159-185
   "Use without login" (guest) login_screen : 189-207
   Clear a guest's alarms when switching account login_screen : 100-109
   After login → Dashboard or onboarding (hasFolder) login_screen : 113-123
   Link to Forgot password login_screen : ~393
   Register (username, email, password) with confirm dialog register_screen : 144-189
   Password-strength meter (weak / medium / strong) register_screen : 41-73
   Username-taken pre-check + guest → account upgrade register_screen : 191-219
   Forgot password: username or email, generic success text forgot_password_screen : 51-67, 156-190
   60-second resend cooldown forgot_password_screen : 16, 33-49
   1.3 Dashboard (dashboard_screen.dart, 2 435 lines)
   Feature Lines
   Voice recording tap-to-start / tap-to-stop 377-384, 436-537
   Auto-restart of the recogniser (never "misses" speech) 233-287
   Locale picker (auto / Malay / English, Indonesian fallback) 185-224, 388-434, 1267-1300
   Live transcript bubble + sound-level animation + "too quiet" warning 304-321, 1639-1705, 1743-1786
   Best-transcript selection from alternates 355-375, 541-559
   Parse error dialog 635-666
   Multi-task confirm dialog (untick, pick/enter folder) 668-885
   Hands-free save + UNDO 58-77, 312-319, 610-625, 1019-1066
   Save tasks (find-or-create folder → create task → alarm) 887-966
   Typed task entry (opens AddTaskSheet) 969-973
   Test-alarm button (creates a task due in 30 s) 1241-1265
   Profile menu: edit profile, voice language, hands-free, test alarm, logout 1091-1240
   Logout (cancels alarms) / confirm dialogs 1310-1361
   Guest banner + "log in to another account" (stashes guest data) 1363-1409, 1832-1874
   Stats row (totals / overdue) from live stream 1876-1953
   Folder carousel/grid, add-folder tile, long-press options 2051-2193, 1455-1530
   Delete folder (deletes its tasks first) 1532-1572 (calls at 1557-1558)
   Open folder's task list 1574-1637
   Bilingual Voice Guide panel (EN/BM) 2195-2377
   Latest-5 tasks list 2379-2435
   Real-time folder stream 90-105
   30-second UI tick + ~2-minute background sync 112-127
   Import guest data after login 129-142
   1.3b Add Task sheet — typed task (widgets/add_task_sheet.dart)

Fields: Task, Folder, When (no Notes field). Does not use the NLP pipeline.

Feature Lines
Bottom sheet opened with AddTaskSheet.show(...); returns a success message to the Dashboard 27-37
Folder dropdown of existing folders + "+ New folder" (typed name); auto-selects "new folder" when the user has no folders 45, 65-67, 310-348
Default time = next full hour 70-73
Quick date chips Today / Tomorrow + date picker (no past dates) + time picker 89-123, 233-259
Validation: title required, folder required, date/time must be in the future 125-146
Save: FolderService.findOrCreateFolder (reuses "maryam" if "Maryam" exists) → TaskService.createTask (alarm scheduled inside) 152-170
Success message "Task saved to … Alarm set." / "Task saved in new folder …" 179-184
1.4 Folders
Feature File : lines
Create folder (name + 1 of 7 emoji icons), validation create_folder_screen : 55-151
Two modes: onboarding (Cancel = logout) vs. add-from-Dashboard (Cancel = pop) create_folder_screen : 23-30, 153-170
Folder task list with filters All / Pending / Due / Overdue / Done folder_task_list_screen : 37, 68-84, 279-322
Overdue section pinned on top (red), others grouped by date folder_task_list_screen : 86-111
Header counters ("n tasks • m not complete • k overdue") folder_task_list_screen : 216-277
Auto re-evaluation of Due/Overdue every 30 s folder_task_list_screen : 49-52
1.5 Tasks
Feature File : lines
All Tasks screen with search, status pills, quick date ranges (Today / Week / Month / Custom) all_tasks_screen : 32-34, 83-135, 410-570
Filter + sort and group by date all_tasks_screen : 138-215
Multi-select delete (long-press, select all, confirm) all_tasks_screen : 217-355, 740-783
Edit task: title, date, time pickers edit_task_screen : 76-141
History tasks become read-only, "done" applies instantly edit_task_screen : 49, 144-157
Delete task with confirm edit_task_screen : 159-190
Status banner on the edit screen edit_task_screen : 200+
TaskCard widget (colour by state, badge, "Overdue by 2 days") widgets/task_card.dart
Central task-state logic (green / red / yellow / white) task_state : 11-88
1.6 Account
Feature File : lines
Edit profile: view username/email edit_profile_screen : 58-83, 450-496
Change password (re-auth, strength meter, confirm tick) edit_profile_screen : 85-155, 156-190, 498-620
Delete account (password or Google re-auth) edit_profile_screen : 192-323, 621+ 2. Backend / services
2.1 AuthService (auth_service.dart)
Feature Lines
Brute-force limiter: 3 failures → 60 s lockout, stored in SharedPreferences 62-67, 86-104, 342-370
Input sanitising (trim + max length) 76-80
Username → email lookup via usernames/{key} 285-321
Unknown username treated like wrong password (no user enumeration through the message) 315-321
Register (new account) / link guest → account (same uid) 180-257
Rollback if the username was grabbed in the meantime 233-255
Username availability check 265+
Guest mode with Firebase Anonymous Auth 109-135
Provider helpers (hasPasswordProvider, hasGoogleProvider) 375-381
Google Sign-In + profile creation 398-493
Password reset (username or email, always "success") 517-573
Logout (Google + Firebase) 575-580
2.2 FolderService (folder_service.dart)
Feature Lines
tidyName ("siti aminah" → "Siti Aminah", max 30) 41-47
nameKey (case/space-insensitive identity) 50-51
createFolder → folders/{id} 55-90
findOrCreateFolder (single source of truth for "does this folder exist?") 94-149
streamUserFolders (real-time) 152-163
userHasFolders (onboarding decision) 168-184
updateFolder, deleteFolder 187-220
2.3 TaskService (task_service.dart)
Feature Lines
createTask + schedule alarms (best-effort) 19-66
Streams: recent 5 / all / by folder 69-107
markOverdueTasks (pending + past due → overdue, batched) 110-132
toggleTaskStatus (completed ↔ pending, cancels/re-arms alarm) 135-172
updateTask (re-schedule alarm; never arms a completed task) 175-218
deleteTask / deleteTasks (chunks of 400) / deleteTasksByFolder 221-293
2.4 NotificationScheduler (notification_scheduler.dart)
Feature Lines
Two channels: loud alarm + 24 h heads-up 160-161, 195-221
Permissions (Android 13 notifications, Android 12 exact alarms, iOS) 223-243, 549-565
Stable FNV-1a ids (even = alarm, odd = heads-up) 251-264
Alarm look & sound (insistent, 60 s, vibration, alarm stream) 285-317
Done / Dismiss buttons without opening the app 23-85, 270-283
Offline-safe queue of button presses 116-134, 514-545
Exact vs inexact scheduling fallback 338-351
scheduleReminder + notifications/ audit documents 405-446
cancelReminder, cancelAll (on logout), rescheduleReminder 449-477
syncAll — re-arm every pending future task on this device 483-510
scheduleTestAlarm 571-608
2.5 Voice & NLP services
Feature File : lines
Save raw transcript → voice_inputs voice_input_service : 21-46
Status updates (transcribed → task_created / invalid / partial_failure) voice_input_service : 48-58
One nlp_processing document per task clause nlp_pipeline : 18-61
Guess new folder names (guest with 0 folders) voice_folder_guesser : 105-174
Full rule-based parser (Malay + English) voice_task_parser : 1-1981 → see NLP_PIPELINE.md
2.6 Guest carry-over (guest_carry_over.dart)
Feature Lines
stash() — copy guest folders + tasks to SharedPreferences before logout (returns -1 on failure → logout is blocked) 30-120
Merge with an earlier un-imported stash (no data loss) 82-111
importIfAny() — re-create folders/tasks under the new uid, skip duplicates, keep stash on partial failure 122-200
2.7 AccountService (account_service.dart)
Feature Lines
Change password (re-auth first; blocked for Google-only accounts) 35-83
Delete account: re-auth → cancel alarms → wipe 5 collections → free username → delete profile → delete Auth user (with 1 retry) 86-204
Batched deletion of owned documents (400 per batch) 206-222
Friendly error mapping 225-246
2.8 Firestore data model & security rules
Collection Fields (as written by the code) Rule
users/{uid} username, email, provider, create_at owner read/create/update/delete
usernames/{key} uid, email public get, no list, create only for own uid + email, owner delete
folders/{id} user_id, folder_name, folder_icon, create_at, updated_at owner-only (user_id == auth.uid)
tasks/{id} user_id, folder_id, folder_name, voice_id, title, description, task_datetime, status, create_at, updated_at, completed_at, alarm_dismissed_at owner-only
voice_inputs/{id} user_id, audio_path, transcribed_text, processing_status, create_at owner-only
nlp_processing/{id} user_id, voice_id, intent, detected_folder, extracted_task, heard_text, original_date, normalized_data, confident_score, validation_status, processed_at owner-only
notifications/{id} task_id, user_id, type, notification_time, sent_time, notify_status, created_at owner-only
2.9 Android / build
Item Detail
Permissions RECORD_AUDIO, INTERNET, POST_NOTIFICATIONS, SCHEDULE_EXACT_ALARM, RECEIVE_BOOT_COMPLETED, VIBRATE, USE_FULL_SCREEN_INTENT
Receivers ScheduledNotificationReceiver, ScheduledNotificationBootReceiver (alarms survive reboot), ActionBroadcastReceiver (Done/Dismiss)
queries RecognitionService so speech_to_text can find the recogniser
Gradle minSdk 24, Java 17, core-library desugaring, R8 shrink on
CI GitHub Actions builds app-release.apk on push to main 3. Feature checklist (one-glance)
[x] Voice → task in Malay & English (multiple tasks per recording, max 10)
[x] Sound-alike name matching (Iwa ≈ Eva)
[x] Auto-create folder from a spoken new name
[x] Confirm screen or hands-free save with UNDO
[x] Exact-time alarm + 24 h reminder, works offline, survives reboot
[x] Alarm buttons Done / Dismiss without opening the app
[x] Folders per family member, real-time sync
[x] Task states: Completed / Overdue / Due / Upcoming
[x] Search, filter, date ranges, multi-delete
[x] Username login, Google login, guest mode, guest → account migration
[x] Lockout, password reset with cooldown, change/delete account
[x] Per-user Firestore security rules
