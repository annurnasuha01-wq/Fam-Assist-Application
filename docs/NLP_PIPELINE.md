# Fam-Assist — NLP Pipeline & Task Logic (Deep Dive)

> How one tap on the microphone becomes a saved task and a ringing alarm.
> All line numbers refer to the files you uploaded (`lib/screens/dashboard_screen.dart` = **dash**, `lib/services/voice_task_parser.dart` = **parser**, etc.).
> Worked examples were **traced by reading the code**, not executed. Weekday maths uses **Friday 6 Nov 2026** as "today".

---

## 1. What kind of NLP is this?

**Short answer: classical, rule-based NLP. No machine-learning model and no LLM is used for understanding the sentence.**
Only the _speech → text_ step is done by a statistical model, and that model belongs to the phone (Google s# Fam-Assist: NLP Pipeline and Task Logic

How one tap on the microphone becomes a saved task and a ringing alarm, explained step by step with code.

## Contents

1. [What kind of NLP is this?](#1-what-kind-of-nlp-is-this)
2. [Architecture](#2-architecture-end-to-end)
3. [From mic tap to alarm (step by step)](#3-from-mic-tap-to-alarm-step-by-step)
4. [The parser, stage by stage](#4-the-parser-stage-by-stage)
5. [How tasks are created (decision rules and examples)](#5-how-tasks-are-created-decision-rules-and-examples)
6. [Data written to Firestore](#6-data-written-to-firestore-by-one-recording)
7. [Task status lifecycle](#7-task-status-lifecycle)
8. [Design notes and limitations](#8-design-notes-and-limitations)

**How to read the code references**

| Short name                                                                                                                | File                                  |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- |
| `dash`                                                                                                                    | `lib/screens/dashboard_screen.dart`   |
| `parser`                                                                                                                  | `lib/services/voice_task_parser.dart` |
| `notification_scheduler`, `task_service`, `folder_service`, `nlp_pipeline`, `voice_folder_guesser`, `voice_input_service` | `lib/services/`                       |

`dash:377` means line 377 of `dashboard_screen.dart`. Line numbers refer to the `main` branch and may shift as the code changes. All date examples assume today is **Friday 6 Nov 2026**.

---

## 1. What kind of NLP is this?

**Short answer: classical, rule-based NLP. No machine-learning model and no LLM is used for understanding the sentence.**
Only the _speech → text_ step is done by a statistical model, and that model belongs to the phone (Google speech recogniser, via the `speech_to_text` package).

| NLP technique                                                              | Where it is used                                                                     | File : lines                  |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------- |
| **Automatic Speech Recognition (ASR)** – on-device Google recogniser       | mic → text, with _alternate hearings_                                                | dash : 436-513                |
| **Text normalisation** (lower-case, spoken variants → one form)            | `harini`/`hari ni` → `hari ini`, `besok` → `esok`, `9 a.m.` → `9am`, `8.30` → `8:30` | parser : 312-353              |
| **Spelling repair of ASR errors** (alias table + edit distance ≤ 1)        | `ahay` → `ahad`, `kamis` → `khamis`                                                  | parser : 361-439              |
| **Number-word conversion**                                                 | `pukul lapan` → `pukul 8`                                                            | parser : 275-308, 346-350     |
| **Tokenisation + filler/stop-word removal**                                | removes `um, uh, lah, okay …`                                                        | parser : 257-272, 462-468     |
| **Clause / sentence segmentation** (4 different rule sets)                 | splits one recording into many tasks                                                 | parser : 73-245, 1582-1674    |
| **Intent detection** (lexicon of ~300 verbs)                               | marks "this is a task sentence"                                                      | parser : 490-758              |
| **Stemming** – Malay affix stripping + English suffix stripping            | `membeli` → `beli`, `buying` → `buy`                                                 | parser : 645-701              |
| **Fuzzy matching** (one edit allowed, incl. swapped letters)               | `blei` → `beli`                                                                      | parser : 703-747              |
| **Levenshtein edit distance** (similarity = 1 − distance ÷ longest length) | folder names (`mariam` ≈ `Maryam`), weekday repair (`ahay` → `ahad`)                 | parser : 440-460, 1029-1057   |
| **Phonetic matching** (custom Soundex-style key)                           | `eva` ≈ `Iwa`, `laura` ≈ `Naura`                                                     | parser : 974-1027             |
| **Named-entity resolution** against the user's own folder names            | finds _who_ the task is for                                                          | parser : 817-955              |
| **Temporal expression recognition** (regex TIMEX-style, Malay + English)   | `rabu`, `17 jun`, `dalam 3 hari`, `pukul 9 pagi`                                     | parser : 1182-1251, 1315-1539 |
| **Date/time normalisation** (resolve to a real `DateTime`)                 | defaults, roll-over rules                                                            | parser : 1691-1752            |
| **Slot filling + validation + heuristic confidence**                       | folder / task / date must all exist                                                  | parser : 1764-1802            |
| **Context carry-over** (inherit folder & share date)                       | `Ali basuh baju, sental tandas harini`                                               | parser : 1848-1855, 1893-1938 |
| **Candidate re-ranking**                                                   | chooses best of up to 12 transcripts                                                 | dash : 355-375, 541-559       |

---

## 2. Architecture (end-to-end)

<p align="center">
  <img src="../assets/NLP_Pipeline.png" alt="Fam-Assist NLP pipeline" width="100%"/>
</p>

### 2.1 High-level flow

```mermaid
flowchart TD
    A([User taps mic]) --> B[Dashboard._toggleRecording<br/>dash:377]
    B --> C[_startListening dash:436<br/>init STT · pick locale · 120 s max timer]
    C --> D[_beginSession dash:484<br/>speech.listen dictation + partial + autoPunctuation]
    D --> E{{Android ends a run<br/>after silence?}}
    E -- yes --> F[_scheduleRestart dash:269<br/>start a NEW session, keep old text]
    F --> D
    E -- user taps stop --> G[_stopListening dash:515<br/>wait 700 ms for final result]
    G --> H[_buildCandidates dash:355<br/>main text + alternate hearings ≤ 12]
    H --> I[_pickBestTranscript dash:541<br/>parse every candidate, keep best score]
    I --> J[VoiceFolderGuesser.parse<br/>voice_folder_guesser:147]
    J --> K[VoiceInputService.saveVoiceInput<br/>→ Firestore voice_inputs]
    K --> L[NlpPipeline.process nlp_pipeline:18<br/>parse again + save 1 nlp_processing doc per task]
    L --> M{usable task?<br/>dash:599}
    M -- no --> N[Error dialog dash:635]
    M -- yes --> O{Hands-free ON and<br/>everything understood? dash:612}
    O -- yes --> Q
    O -- no --> P[Confirm dialog dash:668<br/>user can fix folder / untick]
    P --> Q[_saveSelectedTasks dash:887]
    Q --> R[FolderService.findOrCreateFolder<br/>folder_service:94]
    R --> S[TaskService.createTask task_service:19<br/>→ Firestore tasks]
    S --> T[NotificationScheduler.scheduleReminder<br/>notification_scheduler:405]
    T --> U[(Android AlarmManager<br/>2 scheduled notifications)]
    U --> V([⏰ Alarm rings at exact time])
    V --> W{Button pressed}
    W -- Done --> X[status = completed]
    W -- Dismiss --> Y[status = overdue]
```

### 2.2 Inside the parser (`VoiceTaskParser.parseMultiple`, parser : 1811-1883)

```
 raw text  "Noah beli roti rabu, Maryam basuh kasut khamis"
    │
    ▼
 6.0  TextPreprocessor.normalize ............ lower-case, spoken variants, ASR repair   (312)
    │
    ▼
 6.0a TaskSegmenter.splitByConnectors ....... split at  ,  ;  then  kemudian  lepas tu    (81)
    │        (each chunk goes through the next 3 splitters, in this order)
    ▼
 6.0b EntityRecognizer.splitByDateBoundaries  cut after every date(+time) if ≥ 2 dates     (1660)
 6.0d VerbBoundarySplitter.split ............ new action verb after "verb + object"      (214)
 6.0c CompoundClauseSplitter.maybeSplit ..... "verb … dan verb …" (both sides need verb)  (106)
    │
    ▼
 6.0e _shareTrailingSchedule ................ chunk with no date borrows the next date    (1893)
    │       (same owner only)
    ▼
 take first 10 chunks  (maxTasksPerRecording = 10, line 1809 / 1844)
    │
    ▼   for each chunk  →  _parseSegment (1944)
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ 6.1 TextPreprocessor.run ........ strip punctuation + filler words   (462)│
 │ 6.2 IntentDetector.run .......... verb count → confidence 0.4 … 0.98 (751)│
 │ 6.3 FolderResolver.run .......... who is it for?  (spelling + sound) (876)│
 │      └─ else inherit folder of previous chunk            (1855 / 1955)    │
 │ 6.4 EntityRecognizer.run ........ date + time + clean description   (1255)│
 │ 6.6 DateNormalizer.combine ...... build the real DateTime           (1702)│
 │ 6.5 ContextValidator.run ........ folder? task? date?  → isValid  (1764)  │
 └───────────────────────────────────────────────────────────────────────────┘
    │
    ▼
 List<ParsedVoiceTask>   (folderName, taskDescription, dateTime, isValid, confidence …)
```

---

## 3. From mic tap to alarm (step by step)

### Step 1 — Tap the mic → start listening

`_buildMicArea` (dash:1639) calls `_toggleRecording` (dash:377). First tap = start, second tap = stop.

```dart
// dash:436-481  (abridged)
_speechReady = await _speech.initialize(onStatus: _onSpeechStatus, onError: _onSpeechError);
_localeId ??= await _resolveLocale();          // ms_MY / en_MY / device language
_sessions.clear();
_userWantsListening = true;
_maxTimer = Timer(const Duration(seconds: _maxRecordingSeconds), () {   // 120 s hard stop
  if (_isListening) _stopListening();
});
await _beginSession();
```

- **Locale choice** (`_resolveLocale`, dash:388-434): Profile → _Voice language_ = `auto | ms | en`. Malay falls back to Indonesian (`id_`) when no Malay voice pack is installed (dash:401-405).
- **Listen options** (dash:494-508): `ListenMode.dictation`, `partialResults: true`, `autoPunctuation: true` (the engine inserts **commas on natural pauses**, which the splitter later uses), `pauseFor: 12 s`, `listenFor: 60 s`.

### Step 2 — Keep listening even when Android stops by itself

Android's recogniser quits after a short silence. The app treats that as "not finished":

```dart
// dash:233-239
void _onSpeechStatus(String status) {
  if ((status == 'done' || status == 'notListening') &&
      _userWantsListening && !_isStopping) {
    _scheduleRestart();            // start a NEW session, keep what was heard
  }
}
// dash:276-281  — ~8 empty restarts in a row = long silence → finish
if (_consecutiveEmpty > 8) { await _stopListening(); return; }
```

Every run is a `_SpeechSession` (dash:31-34): `primary` text + up to 4 `alts` (alternative hearings). The live bubble shows `_fullTranscript()` (dash:347-350), pieces joined with `", "`. **That joiner matters:** the comma is what separates tasks spoken in different runs.

Other helpers: `_onSoundLevel` (dash:304-321) drives the mic animation, a "too quiet" warning after 5 s, and — in Hands-free mode — auto-stops after ~4 s of silence.

### Step 3 — Stop → build candidate transcripts

```dart
// dash:515-536  (abridged)
await _speech.stop();
await Future.delayed(const Duration(milliseconds: 700));   // wait for FINAL result (has alternates)
final candidates = _buildCandidates();
await _processVoiceCommand(candidates);
```

`_buildCandidates` (dash:355-375) creates the main transcript plus variants where **one session is swapped for one of the engine's alternative hearings** (max 12). This rescues names the recogniser got wrong, e.g. _"eva"_ instead of _"Iwa"_.

### Step 4 — Choose the best transcript

```dart
// dash:541-559
final score = valid * 1000 + folderOnly * 100 + conf;   // more valid tasks wins
```

Every candidate is fully parsed with `VoiceFolderGuesser.parse` and scored. Ties go to the engine's main transcript.

### Step 5 — Parse (the NLP core)

`_processVoiceCommand` (dash:567) → `VoiceFolderGuesser.parse` (voice_folder_guesser:147):

1. Parse with the **real** folders (`VoiceTaskParser.parseMultiple`).
2. For each task that is complete **except** the folder (`needsFolderOnly`, parser:57-61), **guess a new name** with `guessName` (voice*folder_guesser:121-145) – the word(s) \_in front of the first action verb* (the app's speaking style is _Name → Task → Date_).
3. Re-parse with the guessed names added; keep only guesses the parser really used (voice_folder_guesser:165-172).

The detailed stages are explained in §4.

### Step 6 — Save the raw speech and each NLP result

```dart
// dash:577-595
final voiceResult = await VoiceInputService.saveVoiceInput(transcribedText: text); // voice_inputs/{id}
final result = await NlpPipeline.process(
  voiceId: voiceId, rawText: text, knownFolderNames: outcome.knownNames);
```

`NlpPipeline.process` (nlp_pipeline:18-33) parses again and writes **one `nlp_processing` document per task clause** (nlp_pipeline:35-61): `intent`, `detected_folder`, `extracted_task`, `heard_text`, `original_date`, `normalized_data` (Timestamp), `confident_score`, `validation_status`.
`audio_path` is always `null` (voice_input_service:32) because `speech_to_text` never exposes an audio file — a documented limitation.

### Step 7 — Decide: error, hands-free save, or confirm dialog

```dart
// dash:599-633
final anyUsable = parsedList.any((p) => (p.isValid || p.needsFolderOnly) && !_isPastTime(p.dateTime));
if (!anyUsable) { ...'invalid'; _showParseErrorDialog(...); return; }

final allReady = parsedList.every((p) => p.isValid && p.folderName != null && !_isPastTime(p.dateTime));
if (_autoSave && allReady) { await _saveSelectedTasks(..., withUndo: true); return; }

_showMultiConfirmDialog(parsedList, nlpIds, voiceId, outcome.newFolderNames);
```

- A date in the past is rejected (1-minute grace, dash:563-565).
- The **confirm dialog** (dash:668-885) lets the user untick tasks, change the folder, or type a new folder name (`_askNewFolderName`, dash:977). Tasks with no date or a past date show _"Skipped — …"_ (dash:730-753).
- **Hands-free**: saves immediately and shows a 10-second **UNDO** snack bar (dash:1023-1056) → `TaskService.deleteTasks`.

### Step 8 — Save folder + task

```dart
// dash:912-927
final folderRes = await FolderService.findOrCreateFolder(folderName);   // reuse or create
final result = await TaskService.createTask(
  folderId: folderRes.folderId!, folderName: folderRes.folderName ?? folderName,
  title: p.taskDescription, taskDatetime: p.dateTime!, voiceId: voiceId);
```

`findOrCreateFolder` (folder*service:94-149) compares with `nameKey` (lower-case, spaces removed, folder_service:50) so *"Maryam"_, _"maryam "_ and _"MARYAM"\_ are one folder. It always asks Firestore fresh, so two tasks saved back-to-back for a **new** name never create the folder twice.

### Step 9 — Schedule the alarm

`TaskService.createTask` (task_service:19-66) writes `tasks/{id}` with `status: 'pending'`, then (best-effort, errors only logged) calls:

```dart
// notification_scheduler:356-400  (abridged)
final advanceTime = taskDatetime.subtract(const Duration(hours: 24));
if (advanceTime.isAfter(now)) {            // 24-hour heads-up  → ODD id
  await _plugin.zonedSchedule(_advanceId(taskId), 'Tomorrow • $folderName', taskTitle,
      tz.TZDateTime.from(advanceTime, tz.local), _advanceDetails(taskTitle),
      payload: taskId, androidScheduleMode: mode, ...);
}
if (taskDatetime.isAfter(now)) {           // exact-time ALARM → EVEN id
  await _plugin.zonedSchedule(_dueId(taskId), "⏰ $folderName — it's time!", taskTitle,
      tz.TZDateTime.from(taskDatetime, tz.local), _alarmDetails(taskTitle),
      payload: taskId, androidScheduleMode: mode, ...);
}
```

- **IDs** (notification_scheduler:251-261): `_stableHash` (FNV-1a, so it never changes between app versions). `dueId = hash*2` (even), `advanceId = dueId+1` (odd). Cancelling a task cancels both (449-453).
- **Exact vs inexact** (338-351): `exactAllowWhileIdle` if the _Alarms & reminders_ permission is granted, otherwise `inexactAllowWhileIdle` (may be a few minutes late, but still fires).
- Two bookkeeping docs are written to `notifications/` (advance_24h and due_alarm, lines 424-445), status `scheduled` or `skipped_past_due`.
- The alarms are **local**, so they fire with no internet and survive reboot (`ScheduledNotificationBootReceiver` in `AndroidManifest.xml`).

### Step 10 — The alarm rings

`_alarmDetails` (notification_scheduler:285-317):

| Setting                           | Value                                                | Effect                                                            |
| --------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| channel `fam_assist_due_alarm_v2` | `Importance.max`, `AudioAttributesUsage.alarm`       | uses the phone's **alarm volume**                                 |
| `additionalFlags: [4]`            | `FLAG_INSISTENT`                                     | sound repeats until dismissed                                     |
| `timeoutAfter: 60000`             | 60 s                                                 | stops ringing by itself                                           |
| `vibrationPattern`                | 0/900/400/900/400/900 ms                             | strong vibration                                                  |
| `fullScreenIntent: false`         | –                                                    | does not open the app over the lock-screen; shows buttons instead |
| `actions`                         | **✔ Done**, **Dismiss** (`showsUserInterface:false`) | handled without opening the app                                   |

### Step 11 — Done / Dismiss when the app is closed

```dart
// notification_scheduler:57-85  (abridged)
final isDueAlarm = (response.id ?? 0) % 2 == 0;           // even id = the real alarm
if (action == _actionDismiss && !isDueAlarm) return;      // dismissing the 24-h heads-up ≠ overdue
final newStatus = action == _actionDone ? 'completed' : 'overdue';
await _queueAction(taskId, newStatus);                    // 1) remember on phone FIRST
final saved = await _writeStatusToFirestore(taskId, newStatus);   // 2) try Firestore now
if (saved) await _unqueueAction(taskId, newStatus);
if (newStatus == 'completed') await NotificationScheduler.cancelReminder(taskId);
```

`notificationBackgroundHandler` (line 28-34) is a top-level `@pragma('vm:entry-point')` function, so Android can start a tiny background isolate. It re-initialises Firebase (89-93) and waits up to 6 s for the saved login (98). If the phone is offline the action stays in `SharedPreferences` (`pending_alarm_actions`) and `applyPendingActions` (514-545) replays it when the Dashboard opens. A late _overdue_ never overwrites _completed_ (534-536).

### Step 12 — Keeping state fresh

Dashboard timer (dash:112-117): every 30 s `setState`; every 4th tick (~2 min) `_syncAlarmsAndStatuses` (dash:123-127):
`applyPendingActions()` → `markOverdueTasks()` (task_service:110-132) → `syncAll()` (notification_scheduler:483-510, re-arms alarms for every pending future task, e.g. after reinstall or on a second phone).

---

## 4. The parser, stage by stage

Each stage is a set of rules written as `if/else`, regular expressions, word lists and scoring thresholds. The stage ids in the diagram of section 2.2 (6.0, 6.1 …) are the numbers used in the source-code comments.

### 4.1 Normalisation: `TextPreprocessor.normalize` (parser:312-353)

```dart
t = t.replaceAll(RegExp(r'\bharini\b|\bhari ni\b'), 'hari ini');
t = t.replaceAll(RegExp(r'\bbesok\b'), 'esok');
t = t.replaceAll(RegExp(r'\bjumat\b'), 'jumaat');
t = _fixMisheardWeekdays(t);                                   // ahay→ahad, kamis→khamis …
t = t.replaceAllMapped(_numberWordAfterKeyword,                // pukul lapan → pukul 8
    (m) => '${m[1]} ${_numberWords[m[2]]}');
```

`_fixMisheardWeekdays` (410-439) has three layers: (1) `a had` → `ahad`; (2) alias table (361-391); (3) _safety net_: right after `hari / next / this / coming / on`, a word **one letter away** from a Malay weekday becomes that weekday (`ahead` is whitelisted, 408).

### 4.2 Split by connectors: `TaskSegmenter` (parser:73-88)

Splits at `, ; … .` and the words `then`, `next task`, `after that`, `lepas tu`, `kemudian`, `seterusnya`, `pastu`, `selain itu` …

### 4.3 Split by repeated dates: `splitByDateBoundaries` (parser:1660-1674)

`_dateRanges` (1618-1656) finds every date expression with the 9 regexes in `_boundaryPatterns` (1584-1606), merges neighbours (`hari rabu 17 jun`) and pulls a following time into the same range (`rabu pukul 9 pagi`). **Only if ≥ 2 dates exist** it cuts the text right after each date. This lets people talk with no commas: _"Noah beli roti rabu Maryam basuh kasut jumaat"_.

### 4.4 Split at a new verb: `VerbBoundarySplitter` (parser:154-245)

```dart
for (int i = 0; i < tokens.length; i++) {
  final t = tokens[i];
  if (IntentDetector.isSplitVerb(t)) {
    if (seenVerb && objects >= 1) {            // verb + object already seen → new task starts here
      final seg = _join(tokens.sublist(start, i));
      if (seg.isNotEmpty) segments.add(seg);
      start = i;
    }
    seenVerb = true; objects = 0;
  } else if (seenVerb && _isObjectWord(t)) {
    objects++;
  }
}
```

`"ali basuh baju sental tandas harini"` → `"ali basuh baju"` + `"sental tandas harini"`.
**Protection against wrong splits:**

- `isSplitVerb` (IntentDetector, parser:786-797) is _strict_: exact word or stem only, **no fuzzy**, so a person's name is never a verb.
- `_noSplitVerbs` (773-781: `pergi, balik, ke, tulis, baca, sekolah, kerja …`) never start a new task → `"hantar anak pergi sekolah"` = **1 task**.
- A verb needs **at least one object word** since the last verb (`objects >= 1`) → `"masak makan malam"` = **1 task**.

### 4.5 Split "X dan Y": `CompoundClauseSplitter` (parser:100-139)

```dart
if (!IntentDetector.containsActionWord(partA) ||
    !IntentDetector.containsActionWord(partB)) continue;   // BOTH sides need a verb
```

When it splits, both halves **inherit the date and time phrase** of the sentence (121-130). `"beli roti dan susu"` stays **1 task** (a shopping list) because `susu` is not a verb. Recursion depth is capped at 4 (107).

### 4.6 Share the date: `_shareTrailingSchedule` (parser:1893-1938)

Runs **backwards** through the chunks. A chunk with no date takes the date of the _next_ dated chunk **as long as the folder owner is the same**; a task that has its own time does **not** borrow a time (1929-1933).

```dart
if (pendingPhrase == null || owners[i] != pendingOwner) { pendingPhrase = null; continue; }
...
result[i] = '${chunks[i]} $phrase';
```

### 4.7 Intent detection: `IntentDetector` (parser:490-798)

A token is a _task verb_ if **any** of three checks passes (`isActionWord`, 634-641):

```dart
if (_actionSet.contains(w)) return true;     // 1. exact list  (~300 BM + EN verbs)
if (_stemMalay(w) != null)  return true;     // 2. root word   membeli→beli, dibasuh→basuh
if (_stemEnglish(w) != null) return true;    //    buying→buy, paid→pay (irregular table 670-679)
return _fuzzyMatch(w);                       // 3. blei→beli  (≥4 letters, SAME first letter, ≤1 edit)
```

`_fuzzyBlock` (545-611) lists dates, numbers, relatives and common nouns that must **never** be fuzzy-matched. Confidence (751-758):
`0 verbs → 0.4`, otherwise `0.7 + (n-1)*0.1`, clamped to 0.98. The only intent is `create_task`.

### 4.8 Folder resolution: `FolderResolver` (parser:817-1058)

For every folder, slide a window of 1…(name words + 1) tokens over the sentence and score it:

```dart
final spelling = _similarity(aClean, bClean);                       // Levenshtein
final sound    = _similarity(phoneticKey(aClean), phoneticKey(bClean)) * 0.97;
return spelling > sound ? spelling : sound;                         // better of the two
```

**Thresholds** (870-874): name ≤ 3 letters → **0.95** (sound must be equal); ≤ 5 letters → **0.74**; longer → **0.72**.
**Phonetic key** (974-1027): `ph→f, sh/sy→s, th→t, ch→c …`, then `e,i,y→i` · `o,u→u` · `b,p→p` · `d,t→t` · `g,k,c,q→k` · `f,v,w→w`, silent **h dropped**, repeated sounds collapsed.
**Tie rules** (914-935): a match ≥ **0.85** is "strong"; among strong matches **the name spoken first wins** (`"mama hantar naura ke sekolah"` → _Mama_); weak matches only count if no strong one exists. Verbs, date words and digits can't be mistaken for a name (907-910) unless the window **is exactly** the folder name.

### 4.9 Date and time recognition: `EntityRecognizer.run` (parser:1255-1293)

Order matters: **date first** (`_findDate`, 1315-1455) → remove it → part-of-day after the date (`esok pagi`, 1266-1270) → **time** (`_findTime`, 1521-1539) → remove it → what is left is the **description**.

`_findDate` is a priority chain of `if (m != null) return …`:

| #   | Pattern                      | Example                                                               | Result                                                      |
| --- | ---------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1   | day + month                  | `17 jun`, `tarikh 17 haribulan jun 2027`                              | `_resolveYear` picks the next valid future year (1305-1313) |
| 2   | month + day                  | `june 17`                                                             | same                                                        |
| 3   | numeric `d/m[/y]`            | `17/6` (Malaysian day-first)                                          | same                                                        |
| 4   | offset                       | `dalam 3 hari`, `2 minggu lagi`, `in 2 weeks`                         | today + n                                                   |
| 5   | weekday                      | `rabu`, `hari rabu`, `rabu depan`, `next friday`, `rabu minggu depan` | see below                                                   |
| 6   | weekend                      | `hujung minggu`, `next weekend`                                       | coming/next Saturday                                        |
| 7   | `minggu depan` / `next week` | –                                                                     | today + 7                                                   |
| 8   | `bulan depan` / `next month` | –                                                                     | same day next month (clamped to month length, 1428-1431)    |
| 9   | `lusa` / day after tomorrow  | –                                                                     | today + 2                                                   |
| 10  | `malam ini` / tonight        | –                                                                     | today **20:00**                                             |
| 11  | `hari ini` / today           | –                                                                     | today, default time 17:00                                   |
| 12  | `esok` / tomorrow            | –                                                                     | today + 1, default time 17:00                               |

Weekday rule (1383-1406): `diff = (target - today.weekday) % 7`.
Plain weekday → `today + diff` (and `rollover:true` if `diff == 0`). `depan` / `next` → strictly next (`diff == 0 ? 7 : diff`). `minggu depan` / `this week` → computed from **Monday** of the chosen week.

**Time rules** (`_buildTime`, 1480-1519):

- explicit `am/pm`, `pagi`, `petang`, `malam`, `tengah hari` handled one by one (1489-1506);
- **no am/pm said** (`pukul 5`): `h ≥ 7` → as is (7-11 = morning, 12+ = 24 h); `h ≤ 6` → `h + 12` (afternoon) (1508-1515);
- part-of-day defaults (`_periodDefault`, 1459-1478): pagi 09:00 · tengah hari 12:00 · petang 17:00 · afternoon 15:00 · evening 18:00 · malam 20:00.

### 4.10 Date normalisation: `DateNormalizer.combine` (parser:1702-1751)

```dart
final t = time ?? hit.defaultTime ?? TimeOfDayValue(9, 0);   // nothing said → 09:00
...
if (d.isBefore(clock)) {
  if (!explicit && hit.date == today) {            // "today" with no time, and 17:00 already passed
    d = DateTime(clock.year, clock.month, clock.day, clock.hour + 1);   // → next full hour
  } else if (hit.rolloverIfPast) {
    d = DateTime(d.year, d.month, d.day + 7, t.hour, t.minute);          // same weekday → next week
  }
}
```

| User said                                 | Result                                           |
| ----------------------------------------- | ------------------------------------------------ |
| date, **no time**                         | 09:00                                            |
| `hari ini` / `esok`, no time              | **17:00** (`todayTomorrowDefault`, line 1694)    |
| `hari ini`, no time, 17:00 already passed | next full hour                                   |
| **time only** (`pukul 3 petang`)          | today, or tomorrow if already passed (1710-1731) |
| nothing                                   | `dateTime = null` → invalid                      |

### 4.11 Validation: `ContextValidator` (parser:1764-1802)

```dart
if (folderName == null)        → invalid  "Couldn't match a family folder name…"
if (taskDescription.isEmpty)   → invalid  "Couldn't detect the task description."
if (dateTime == null)          → invalid  "Couldn't detect a date…"
else valid;   confidence = (completeness + intentConfidence) / 2
```

A task that is invalid **only** because of the folder is `needsFolderOnly` (parser:57-61) → the confirm dialog lets the user pick a folder.

---

## 5. How tasks are created (decision rules and examples)

Task creation is deterministic: plain `if / else` rules, with no AI model. The same eight rules decide everything below.

| #   | Rule                                                                                     | Code             |
| --- | ---------------------------------------------------------------------------------------- | ---------------- |
| R1  | Split at commas / pause words                                                            | parser:81        |
| R2  | If **≥ 2 dates** → cut after each date                                                   | parser:1660      |
| R3  | If a **new verb** appears after _verb + object_ → new task (except `pergi, balik, ke …`) | parser:214       |
| R4  | If `X dan Y` and **both** have a verb → 2 tasks (they inherit the date)                  | parser:106       |
| R5  | Chunk **without a date** borrows the next date **if same folder owner**                  | parser:1893      |
| R6  | Chunk **without a folder** inherits the previous chunk's folder                          | parser:1848-1855 |
| R7  | **First strong name** spoken wins the folder                                             | parser:914-935   |
| R8  | Max **10** tasks per recording; the rest produce one "please record again" item          | parser:1844-1869 |

Reference date for all examples below: **Fri 6 Nov 2026**, folders `[Noah, Maryam, Ali, Mama]` unless stated.

### Case A — 1 folder, 1 task

**Say:** `Noah beli roti rabu`

| Stage       | What happens                                                |
| ----------- | ----------------------------------------------------------- |
| split       | 1 chunk (no comma, 1 date, only one verb)                   |
| 6.2 intent  | `beli` is a verb → 0.70                                     |
| 6.3 folder  | window `noah` = folder exactly → score 1.0 (strong)         |
| 6.4 date    | `rabu` → weekday 3; `diff = (3-5) % 7 = 5` → **Wed 11 Nov** |
| 6.6 time    | none said → **09:00**                                       |
| description | `beli roti` → `Beli roti`                                   |
| 6.5         | valid, confidence `(1 + 0.7)/2 = 0.85`                      |

**Result:** `Noah │ Beli roti │ Wed 11 Nov 2026 09:00` → 1 task, 2 alarms (Tue 10 Nov 09:00 heads-up, Wed 11 Nov 09:00 alarm).

### Case B — 1 folder, many tasks, **same date** (no comma, no repeated date)

**Say:** `Maryam basuh baju dan sental tandas rabu`

1. R1: no comma → 1 chunk. R2: only 1 date → no cut.
2. **R3** (`VerbBoundarySplitter`): `basuh`(verb) `baju`(object) `dan`(not verb, not object) **`sental`**(verb, `objects=1`) → cut. The trailing `dan` is stripped by `_join` (206-212) → `maryam basuh baju` + `sental tandas rabu`.
3. **R5**: the first chunk has no date; folder owner (_Maryam_, inherited) is the same → it becomes `maryam basuh baju rabu`.

**Result:** `Maryam │ Basuh baju │ Wed 11 Nov 09:00` and `Maryam │ Sental tandas │ Wed 11 Nov 09:00`.

### Case C — 1 folder, many tasks, one **shared** date at the end

**Say:** `Ali basuh baju, sental tandas harini`

- normalise: `harini` → `hari ini`; R1 splits at the comma.
- R5 (backwards): chunk 2 owns `hari ini`; chunk 1 has none and same owner (_Ali_) → `ali basuh baju hari ini`.
- R6: chunk 2 has no folder word → inherits **Ali**.
- Time: today + no time → 17:00; if it's already past 17:00 → next full hour.

### Case D — many folders, **different dates**

**Say:** `Noah beli roti rabu, Maryam basuh kasut khamis`

- R1 → 2 chunks. Folder per chunk: Noah / Maryam (strong, exact).
- R5: both have their own date → nothing shared.

**Result:** `Noah │ Beli roti │ Wed 11 Nov 09:00` · `Maryam │ Basuh kasut │ Thu 12 Nov 09:00` (`diff = (4-5)%7 = 6`).

### Case E — many folders, **same date** (comma-less)

**Say:** `Noah beli roti rabu Maryam basuh kasut rabu`
R2 finds **2 dates** → cuts after each → `noah beli roti rabu` + `maryam basuh kasut rabu`. Two tasks, two folders, same date.

### Case F — many folders, **owner changes → date NOT shared**

**Say:** `Ali basuh baju, Mama beli barang harini`
Chunk 1 owner = _Ali_, chunk 2 owner = _Mama_ → in `_shareTrailingSchedule` `owners[i] != pendingOwner`, so `pendingPhrase` is reset (1922-1925). Chunk 1 has **no date** → `isValid=false` ("Couldn't detect a date…") and the confirm dialog shows _Skipped_ for it (dash:730-753). Mama's task is saved normally.

### Case G — folder that doesn't exist yet (guest with 0 folders)

**Say:** `Maryam booking hotel jumaat`

- First parse: no folders → `folderName == null` → `needsFolderOnly` (task + date OK).
- `guessName` (voice_folder_guesser:121): tokens `maryam booking hotel jumaat` → leading non-verb words → `maryam` (`booking` is a verb via `stemEnglish`) → **"Maryam"**. Two-word names (`Siti Aminah`) are accepted **only** if a verb follows (voice_folder_guesser:136-141).
- Re-parse with `Maryam` known → folder found, `newFolderNames = ['Maryam']`.
- On save, `findOrCreateFolder('Maryam')` creates it (folder_service:94-149) with the next default icon (`defaultIcons[count % 7]`, lines 132-133).

### Case H — folder spoken only once, many tasks (R6)

**Say:** `Noah beli roti rabu, hantar buku khamis`
Second chunk has no name → inherits **Noah** (parser:1853-1855, 1955). → 2 tasks in Noah.

### Case I — things that must NOT split

| Say                                   | Result                          | Why                                                      |
| ------------------------------------- | ------------------------------- | -------------------------------------------------------- |
| `Mama beli roti dan susu esok`        | **1** task `Beli roti dan susu` | `susu` is not a verb (R4 needs a verb on both sides)     |
| `Noah hantar anak pergi sekolah rabu` | **1** task                      | `pergi` ∈ `_noSplitVerbs` (parser:773)                   |
| `Ali masak makan malam`               | **1** task                      | no object between the two verbs (R3 needs `objects ≥ 1`) |

### Case J — missing information

| Say                             | Parser result                             | App behaviour                         |
| ------------------------------- | ----------------------------------------- | ------------------------------------- |
| `beli roti esok` (no name)      | `folderName=null`, `needsFolderOnly=true` | confirm dialog: **user picks folder** |
| `Noah beli roti` (no date/time) | `dateTime=null`, invalid                  | "Skipped"                             |
| `Noah rabu` (no task)           | description empty, invalid                | "Skipped"                             |
| date in the past                | parsed, but `_isPastTime`                 | rejected (dash:563)                   |
| 12 tasks in one recording       | first 10 parsed + 1 error item            | rest must be recorded again           |

### Case K: same task twice

Each confirmed row becomes its own task, so repeating a task creates two. Duplicates are only filtered when guest data is imported into an account (`GuestCarryOver.importIfAny`, guest_carry_over:146-169), using the signature `folder|title|timestamp`.

---

## 6. Data written to Firestore by one recording

```
voice_inputs/{voiceId}        user_id, transcribed_text, processing_status, audio_path:null, create_at
nlp_processing/{nlpId}   ×N   user_id, voice_id, intent, detected_folder, extracted_task, heard_text,
                              original_date, normalized_data(Timestamp), confident_score, validation_status
folders/{folderId}      (new) user_id, folder_name, folder_icon, create_at, updated_at
tasks/{taskId}          ×N    user_id, folder_id, folder_name, voice_id, title, description,
                              task_datetime, status('pending'), create_at, updated_at, completed_at
notifications/{id}      ×2N   task_id, user_id, type(advance_24h|due_alarm), notification_time, notify_status
```

`voice_inputs.processing_status` moves `transcribed → invalid | task_created | partial_failure` (voice_input_service:48-58, dash:604, 941-944).

---

## 7. Task status lifecycle

```
            create                       alarm time passes (UI) / markOverdueTasks (DB)
 (none) ───────────────► pending ───────────────────────────────────────► overdue
                           │  ▲                                              │
          tick ☑ / Done    │  │ untick ☐ (alarm re-armed if still future)    │ Done / tick
                           ▼  │                                              ▼
                        completed ◄──────────────────────────────────────────┘
```

`TaskStateHelper.of` (task*state:26-38) decides what the **user sees** purely from \_time + done flag*: `completed` → `overdue` (due < now) → `dueSoon` (≤ 24 h) → `upcoming`. The database `status` is only synced by `markOverdueTasks` (task_service:110-132) and by the alarm's Dismiss button. Editing a task time re-schedules alarms (task_service:175-218); a completed task never re-arms.

---

## 8. Design notes and limitations

1. **Rule-based by design.** The parser needs no training data, works offline and gives the same result every time. Unusual sentences or rare verbs need a new rule or an entry in the verb list (`_taskActionWords`).
2. **Same-weekday dates.** A weekday spoken on that same weekday, with no time, sets the reminder for the next full hour (parser:1743-1749), not for next week. Giving a time (for example _jumaat pukul 3_) avoids this.
3. **Repeated parsing.** The transcript is parsed three times (candidate scoring, `VoiceFolderGuesser`, `NlpPipeline.process`). This keeps each stage independent and is fast enough for short recordings.
4. **Typed tasks skip the NLP pipeline.** The type-a-task sheet (dash:971) collects Task, Folder and When directly, then calls `FolderService.findOrCreateFolder` and `TaskService.createTask` (add_task_sheet:152-170). It gets the same folder matching and alarms, but no `voice_inputs` or `nlp_processing` records are written.
5. **No audio is stored.** `speech_to_text` converts speech live on the device and never exposes an audio file, so `audio_path` is always `null`.
6. **Limit of 10 tasks per recording.** Longer recordings should be split.peech recogniser, via the `speech_to_text` package).

| NLP technique                                                            | Where it is used                                                                     | File : lines                  |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ----------------------------- |
| **Automatic Speech Recognition (ASR)** – on-device Google recogniser     | mic → text, with _alternate hearings_                                                | dash : 436-513                |
| **Text normalisation** (lower-case, spoken variants → one form)          | `harini`/`hari ni` → `hari ini`, `besok` → `esok`, `9 a.m.` → `9am`, `8.30` → `8:30` | parser : 312-353              |
| **Spelling repair of ASR errors** (alias table + edit distance ≤ 1)      | `ahay` → `ahad`, `kamis` → `khamis`                                                  | parser : 361-439              |
| **Number-word conversion**                                               | `pukul lapan` → `pukul 8`                                                            | parser : 275-308, 346-350     |
| **Tokenisation + filler/stop-word removal**                              | removes `um, uh, lah, okay …`                                                        | parser : 257-272, 462-468     |
| **Clause / sentence segmentation** (4 different rule sets)               | splits one recording into many tasks                                                 | parser : 73-245, 1582-1674    |
| **Intent detection** (lexicon of ~300 verbs)                             | marks "this is a task sentence"                                                      | parser : 490-758              |
| **Stemming** – Malay affix stripping + English suffix stripping          | `membeli` → `beli`, `buying` → `buy`                                                 | parser : 645-701              |
| **Fuzzy string matching** (Levenshtein ≤ 1, incl. swapped letters)       | `blei` → `beli`                                                                      | parser : 703-747              |
| **Phonetic matching** (custom Soundex-style key)                         | `eva` ≈ `Iwa`, `laura` ≈ `Naura`                                                     | parser : 974-1027             |
| **Named-entity resolution** against the user's own folder names          | finds _who_ the task is for                                                          | parser : 817-955              |
| **Temporal expression recognition** (regex TIMEX-style, Malay + English) | `rabu`, `17 jun`, `dalam 3 hari`, `pukul 9 pagi`                                     | parser : 1182-1251, 1315-1539 |
| **Date/time normalisation** (resolve to a real `DateTime`)               | defaults, roll-over rules                                                            | parser : 1691-1752            |
| **Slot filling + validation + heuristic confidence**                     | folder / task / date must all exist                                                  | parser : 1764-1802            |
| **Context carry-over** (inherit folder & share date)                     | `Ali basuh baju, sental tandas harini`                                               | parser : 1848-1855, 1893-1938 |
| **Candidate re-ranking**                                                 | chooses best of up to 12 transcripts                                                 | dash : 355-375, 541-559       |

> `jiffy` is listed in `pubspec.yaml` but is **not used** by any uploaded file. Date maths is hand-written.

---

## 2. Architecture (end-to-end)

### 2.1 High-level flow

```mermaid
flowchart TD
    A([User taps mic]) --> B[Dashboard._toggleRecording<br/>dash:377]
    B --> C[_startListening dash:436<br/>init STT · pick locale · 120 s max timer]
    C --> D[_beginSession dash:484<br/>speech.listen dictation + partial + autoPunctuation]
    D --> E{{Android ends a run<br/>after silence?}}
    E -- yes --> F[_scheduleRestart dash:269<br/>start a NEW session, keep old text]
    F --> D
    E -- user taps stop --> G[_stopListening dash:515<br/>wait 700 ms for final result]
    G --> H[_buildCandidates dash:355<br/>main text + alternate hearings ≤ 12]
    H --> I[_pickBestTranscript dash:541<br/>parse every candidate, keep best score]
    I --> J[VoiceFolderGuesser.parse<br/>voice_folder_guesser:147]
    J --> K[VoiceInputService.saveVoiceInput<br/>→ Firestore voice_inputs]
    K --> L[NlpPipeline.process nlp_pipeline:18<br/>parse again + save 1 nlp_processing doc per task]
    L --> M{usable task?<br/>dash:599}
    M -- no --> N[Error dialog dash:635]
    M -- yes --> O{Hands-free ON and<br/>everything understood? dash:612}
    O -- yes --> Q
    O -- no --> P[Confirm dialog dash:668<br/>user can fix folder / untick]
    P --> Q[_saveSelectedTasks dash:887]
    Q --> R[FolderService.findOrCreateFolder<br/>folder_service:94]
    R --> S[TaskService.createTask task_service:19<br/>→ Firestore tasks]
    S --> T[NotificationScheduler.scheduleReminder<br/>notification_scheduler:405]
    T --> U[(Android AlarmManager<br/>2 scheduled notifications)]
    U --> V([⏰ Alarm rings at exact time])
    V --> W{Button pressed}
    W -- Done --> X[status = completed]
    W -- Dismiss --> Y[status = overdue]
```

### 2.2 Inside the parser (`VoiceTaskParser.parseMultiple`, parser : 1811-1883)

```
 raw text  "Noah beli roti rabu, Maryam basuh kasut khamis"
    │
    ▼
 6.0  TextPreprocessor.normalize ............ lower-case, spoken variants, ASR repair   (312)
    │
    ▼
 6.0a TaskSegmenter.splitByConnectors ....... split at  ,  ;  then  kemudian  lepas tu    (81)
    │        (each chunk goes through the next 3 splitters, in this order)
    ▼
 6.0b EntityRecognizer.splitByDateBoundaries  cut after every date(+time) if ≥ 2 dates     (1660)
 6.0d VerbBoundarySplitter.split ............ new action verb after "verb + object"      (214)
 6.0c CompoundClauseSplitter.maybeSplit ..... "verb … dan verb …" (both sides need verb)  (106)
    │
    ▼
 6.0e _shareTrailingSchedule ................ chunk with no date borrows the next date    (1893)
    │       (same owner only)
    ▼
 take first 10 chunks  (maxTasksPerRecording = 10, line 1809 / 1844)
    │
    ▼   for each chunk  →  _parseSegment (1944)
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ 6.1 TextPreprocessor.run ........ strip punctuation + filler words   (462)│
 │ 6.2 IntentDetector.run .......... verb count → confidence 0.4 … 0.98 (751)│
 │ 6.3 FolderResolver.run .......... who is it for?  (spelling + sound) (876)│
 │      └─ else inherit folder of previous chunk            (1855 / 1955)    │
 │ 6.4 EntityRecognizer.run ........ date + time + clean description   (1255)│
 │ 6.6 DateNormalizer.combine ...... build the real DateTime           (1702)│
 │ 6.5 ContextValidator.run ........ folder? task? date?  → isValid  (1764)  │
 └───────────────────────────────────────────────────────────────────────────┘
    │
    ▼
 List<ParsedVoiceTask>   (folderName, taskDescription, dateTime, isValid, confidence …)
```

---

## 3. Step by step — from mic tap to alarm (with code)

### Step 1 — Tap the mic → start listening

`_buildMicArea` (dash:1639) calls `_toggleRecording` (dash:377). First tap = start, second tap = stop.

```dart
// dash:436-481  (abridged)
_speechReady = await _speech.initialize(onStatus: _onSpeechStatus, onError: _onSpeechError);
_localeId ??= await _resolveLocale();          // ms_MY / en_MY / device language
_sessions.clear();
_userWantsListening = true;
_maxTimer = Timer(const Duration(seconds: _maxRecordingSeconds), () {   // 120 s hard stop
  if (_isListening) _stopListening();
});
await _beginSession();
```

- **Locale choice** (`_resolveLocale`, dash:388-434): Profile → _Voice language_ = `auto | ms | en`. Malay falls back to Indonesian (`id_`) when no Malay voice pack is installed (dash:401-405).
- **Listen options** (dash:494-508): `ListenMode.dictation`, `partialResults: true`, `autoPunctuation: true` (the engine inserts **commas on natural pauses**, which the splitter later uses), `pauseFor: 12 s`, `listenFor: 60 s`.

### Step 2 — Keep listening even when Android stops by itself

Android's recogniser quits after a short silence. The app treats that as "not finished":

```dart
// dash:233-239
void _onSpeechStatus(String status) {
  if ((status == 'done' || status == 'notListening') &&
      _userWantsListening && !_isStopping) {
    _scheduleRestart();            // start a NEW session, keep what was heard
  }
}
// dash:276-281  — ~8 empty restarts in a row = long silence → finish
if (_consecutiveEmpty > 8) { await _stopListening(); return; }
```

Every run is a `_SpeechSession` (dash:31-34): `primary` text + up to 4 `alts` (alternative hearings). The live bubble shows `_fullTranscript()` (dash:347-350), pieces joined with `", "`. **That joiner matters:** the comma is what separates tasks spoken in different runs.

Other helpers: `_onSoundLevel` (dash:304-321) drives the mic animation, a "too quiet" warning after 5 s, and — in Hands-free mode — auto-stops after ~4 s of silence.

### Step 3 — Stop → build candidate transcripts

```dart
// dash:515-536  (abridged)
await _speech.stop();
await Future.delayed(const Duration(milliseconds: 700));   // wait for FINAL result (has alternates)
final candidates = _buildCandidates();
await _processVoiceCommand(candidates);
```

`_buildCandidates` (dash:355-375) creates the main transcript plus variants where **one session is swapped for one of the engine's alternative hearings** (max 12). This rescues names the recogniser got wrong, e.g. _"eva"_ instead of _"Iwa"_.

### Step 4 — Choose the best transcript

```dart
// dash:541-559
final score = valid * 1000 + folderOnly * 100 + conf;   // more valid tasks wins
```

Every candidate is fully parsed with `VoiceFolderGuesser.parse` and scored. Ties go to the engine's main transcript.

### Step 5 — Parse (the NLP core)

`_processVoiceCommand` (dash:567) → `VoiceFolderGuesser.parse` (voice_folder_guesser:147):

1. Parse with the **real** folders (`VoiceTaskParser.parseMultiple`).
2. For each task that is complete **except** the folder (`needsFolderOnly`, parser:57-61), **guess a new name** with `guessName` (voice*folder_guesser:121-145) – the word(s) \_in front of the first action verb* (the app's speaking style is _Name → Task → Date_).
3. Re-parse with the guessed names added; keep only guesses the parser really used (voice_folder_guesser:165-172).

The detailed stages are explained in §4.

### Step 6 — Save the raw speech and each NLP result

```dart
// dash:577-595
final voiceResult = await VoiceInputService.saveVoiceInput(transcribedText: text); // voice_inputs/{id}
final result = await NlpPipeline.process(
  voiceId: voiceId, rawText: text, knownFolderNames: outcome.knownNames);
```

`NlpPipeline.process` (nlp_pipeline:18-33) parses again and writes **one `nlp_processing` document per task clause** (nlp_pipeline:35-61): `intent`, `detected_folder`, `extracted_task`, `heard_text`, `original_date`, `normalized_data` (Timestamp), `confident_score`, `validation_status`.
`audio_path` is always `null` (voice_input_service:32) because `speech_to_text` never exposes an audio file — a documented limitation.

### Step 7 — Decide: error, hands-free save, or confirm dialog

```dart
// dash:599-633
final anyUsable = parsedList.any((p) => (p.isValid || p.needsFolderOnly) && !_isPastTime(p.dateTime));
if (!anyUsable) { ...'invalid'; _showParseErrorDialog(...); return; }

final allReady = parsedList.every((p) => p.isValid && p.folderName != null && !_isPastTime(p.dateTime));
if (_autoSave && allReady) { await _saveSelectedTasks(..., withUndo: true); return; }

_showMultiConfirmDialog(parsedList, nlpIds, voiceId, outcome.newFolderNames);
```

- A date in the past is rejected (1-minute grace, dash:563-565).
- The **confirm dialog** (dash:668-885) lets the user untick tasks, change the folder, or type a new folder name (`_askNewFolderName`, dash:977). Tasks with no date or a past date show _"Skipped — …"_ (dash:730-753).
- **Hands-free**: saves immediately and shows a 10-second **UNDO** snack bar (dash:1023-1056) → `TaskService.deleteTasks`.

### Step 8 — Save folder + task

```dart
// dash:912-927
final folderRes = await FolderService.findOrCreateFolder(folderName);   // reuse or create
final result = await TaskService.createTask(
  folderId: folderRes.folderId!, folderName: folderRes.folderName ?? folderName,
  title: p.taskDescription, taskDatetime: p.dateTime!, voiceId: voiceId);
```

`findOrCreateFolder` (folder*service:94-149) compares with `nameKey` (lower-case, spaces removed, folder_service:50) so *"Maryam"_, _"maryam "_ and _"MARYAM"\_ are one folder. It always asks Firestore fresh, so two tasks saved back-to-back for a **new** name never create the folder twice.

### Step 9 — Schedule the alarm

`TaskService.createTask` (task_service:19-66) writes `tasks/{id}` with `status: 'pending'`, then (best-effort, errors only logged) calls:

```dart
// notification_scheduler:356-400  (abridged)
final advanceTime = taskDatetime.subtract(const Duration(hours: 24));
if (advanceTime.isAfter(now)) {            // 24-hour heads-up  → ODD id
  await _plugin.zonedSchedule(_advanceId(taskId), 'Tomorrow • $folderName', taskTitle,
      tz.TZDateTime.from(advanceTime, tz.local), _advanceDetails(taskTitle),
      payload: taskId, androidScheduleMode: mode, ...);
}
if (taskDatetime.isAfter(now)) {           // exact-time ALARM → EVEN id
  await _plugin.zonedSchedule(_dueId(taskId), "⏰ $folderName — it's time!", taskTitle,
      tz.TZDateTime.from(taskDatetime, tz.local), _alarmDetails(taskTitle),
      payload: taskId, androidScheduleMode: mode, ...);
}
```

- **IDs** (notification_scheduler:251-261): `_stableHash` (FNV-1a, so it never changes between app versions). `dueId = hash*2` (even), `advanceId = dueId+1` (odd). Cancelling a task cancels both (449-453).
- **Exact vs inexact** (338-351): `exactAllowWhileIdle` if the _Alarms & reminders_ permission is granted, otherwise `inexactAllowWhileIdle` (may be a few minutes late, but still fires).
- Two bookkeeping docs are written to `notifications/` (advance_24h and due_alarm, lines 424-445), status `scheduled` or `skipped_past_due`.
- The alarms are **local**, so they fire with no internet and survive reboot (`ScheduledNotificationBootReceiver` in `AndroidManifest.xml`).

### Step 10 — The alarm rings

`_alarmDetails` (notification_scheduler:285-317):

| Setting                           | Value                                                | Effect                                                            |
| --------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------- |
| channel `fam_assist_due_alarm_v2` | `Importance.max`, `AudioAttributesUsage.alarm`       | uses the phone's **alarm volume**                                 |
| `additionalFlags: [4]`            | `FLAG_INSISTENT`                                     | sound repeats until dismissed                                     |
| `timeoutAfter: 60000`             | 60 s                                                 | stops ringing by itself                                           |
| `vibrationPattern`                | 0/900/400/900/400/900 ms                             | strong vibration                                                  |
| `fullScreenIntent: false`         | –                                                    | does not open the app over the lock-screen; shows buttons instead |
| `actions`                         | **✔ Done**, **Dismiss** (`showsUserInterface:false`) | handled without opening the app                                   |

### Step 11 — Done / Dismiss when the app is closed

```dart
// notification_scheduler:57-85  (abridged)
final isDueAlarm = (response.id ?? 0) % 2 == 0;           // even id = the real alarm
if (action == _actionDismiss && !isDueAlarm) return;      // dismissing the 24-h heads-up ≠ overdue
final newStatus = action == _actionDone ? 'completed' : 'overdue';
await _queueAction(taskId, newStatus);                    // 1) remember on phone FIRST
final saved = await _writeStatusToFirestore(taskId, newStatus);   // 2) try Firestore now
if (saved) await _unqueueAction(taskId, newStatus);
if (newStatus == 'completed') await NotificationScheduler.cancelReminder(taskId);
```

`notificationBackgroundHandler` (line 28-34) is a top-level `@pragma('vm:entry-point')` function, so Android can start a tiny background isolate. It re-initialises Firebase (89-93) and waits up to 6 s for the saved login (98). If the phone is offline the action stays in `SharedPreferences` (`pending_alarm_actions`) and `applyPendingActions` (514-545) replays it when the Dashboard opens. A late _overdue_ never overwrites _completed_ (534-536).

### Step 12 — Keeping state fresh

Dashboard timer (dash:112-117): every 30 s `setState`; every 4th tick (~2 min) `_syncAlarmsAndStatuses` (dash:123-127):
`applyPendingActions()` → `markOverdueTasks()` (task_service:110-132) → `syncAll()` (notification_scheduler:483-510, re-arms alarms for every pending future task, e.g. after reinstall or on a second phone).

---

## 4. The parser, stage by stage

Each stage is a **rule**; the code is `if/else`, regular expressions, word lists and scoring thresholds.

### 6.0 Normalisation — `TextPreprocessor.normalize` (parser:312-353)

```dart
t = t.replaceAll(RegExp(r'\bharini\b|\bhari ni\b'), 'hari ini');
t = t.replaceAll(RegExp(r'\bbesok\b'), 'esok');
t = t.replaceAll(RegExp(r'\bjumat\b'), 'jumaat');
t = _fixMisheardWeekdays(t);                                   // ahay→ahad, kamis→khamis …
t = t.replaceAllMapped(_numberWordAfterKeyword,                // pukul lapan → pukul 8
    (m) => '${m[1]} ${_numberWords[m[2]]}');
```

`_fixMisheardWeekdays` (410-439) has three layers: (1) `a had` → `ahad`; (2) alias table (361-391); (3) _safety net_: right after `hari / next / this / coming / on`, a word **one letter away** from a Malay weekday becomes that weekday (`ahead` is whitelisted, 408).

### 6.0a Split by connectors — `TaskSegmenter` (parser:73-88)

Splits at `, ; … .` and the words `then`, `next task`, `after that`, `lepas tu`, `kemudian`, `seterusnya`, `pastu`, `selain itu` …

### 6.0b Split by repeated dates — `splitByDateBoundaries` (parser:1660-1674)

`_dateRanges` (1618-1656) finds every date expression with the 9 regexes in `_boundaryPatterns` (1584-1606), merges neighbours (`hari rabu 17 jun`) and pulls a following time into the same range (`rabu pukul 9 pagi`). **Only if ≥ 2 dates exist** it cuts the text right after each date. This lets people talk with no commas: _"Noah beli roti rabu Maryam basuh kasut jumaat"_.

### 6.0d Split at a new verb — `VerbBoundarySplitter` (parser:154-245)

```dart
for (int i = 0; i < tokens.length; i++) {
  final t = tokens[i];
  if (IntentDetector.isSplitVerb(t)) {
    if (seenVerb && objects >= 1) {            // verb + object already seen → new task starts here
      final seg = _join(tokens.sublist(start, i));
      if (seg.isNotEmpty) segments.add(seg);
      start = i;
    }
    seenVerb = true; objects = 0;
  } else if (seenVerb && _isObjectWord(t)) {
    objects++;
  }
}
```

`"ali basuh baju sental tandas harini"` → `"ali basuh baju"` + `"sental tandas harini"`.
**Protection against wrong splits:**

- `isSplitVerb` (IntentDetector, parser:786-797) is _strict_: exact word or stem only, **no fuzzy**, so a person's name is never a verb.
- `_noSplitVerbs` (773-781: `pergi, balik, ke, tulis, baca, sekolah, kerja …`) never start a new task → `"hantar anak pergi sekolah"` = **1 task**.
- A verb needs **at least one object word** since the last verb (`objects >= 1`) → `"masak makan malam"` = **1 task**.

### 6.0c Split "X dan Y" — `CompoundClauseSplitter` (parser:100-139)

```dart
if (!IntentDetector.containsActionWord(partA) ||
    !IntentDetector.containsActionWord(partB)) continue;   // BOTH sides need a verb
```

When it splits, both halves **inherit the date and time phrase** of the sentence (121-130). `"beli roti dan susu"` stays **1 task** (a shopping list) because `susu` is not a verb. Recursion depth is capped at 4 (107).

### 6.0e Share the date — `_shareTrailingSchedule` (parser:1893-1938)

Runs **backwards** through the chunks. A chunk with no date takes the date of the _next_ dated chunk **as long as the folder owner is the same**; a task that has its own time does **not** borrow a time (1929-1933).

```dart
if (pendingPhrase == null || owners[i] != pendingOwner) { pendingPhrase = null; continue; }
...
result[i] = '${chunks[i]} $phrase';
```

### 6.2 Intent detection — `IntentDetector` (parser:490-798)

A token is a _task verb_ if **any** of three checks passes (`isActionWord`, 634-641):

```dart
if (_actionSet.contains(w)) return true;     // 1. exact list  (~300 BM + EN verbs)
if (_stemMalay(w) != null)  return true;     // 2. root word   membeli→beli, dibasuh→basuh
if (_stemEnglish(w) != null) return true;    //    buying→buy, paid→pay (irregular table 670-679)
return _fuzzyMatch(w);                       // 3. blei→beli  (≥4 letters, SAME first letter, ≤1 edit)
```

`_fuzzyBlock` (545-611) lists dates, numbers, relatives and common nouns that must **never** be fuzzy-matched. Confidence (751-758):
`0 verbs → 0.4`, otherwise `0.7 + (n-1)*0.1`, clamped to 0.98. The only intent is `create_task`.

### 6.3 Folder resolution — `FolderResolver` (parser:817-1058)

For every folder, slide a window of 1…(name words + 1) tokens over the sentence and score it:

```dart
final spelling = _similarity(aClean, bClean);                       // Levenshtein
final sound    = _similarity(phoneticKey(aClean), phoneticKey(bClean)) * 0.97;
return spelling > sound ? spelling : sound;                         // better of the two
```

**Thresholds** (870-874): name ≤ 3 letters → **0.95** (sound must be equal); ≤ 5 letters → **0.74**; longer → **0.72**.
**Phonetic key** (974-1027): `ph→f, sh/sy→s, th→t, ch→c …`, then `e,i,y→i` · `o,u→u` · `b,p→p` · `d,t→t` · `g,k,c,q→k` · `f,v,w→w`, silent **h dropped**, repeated sounds collapsed.
**Tie rules** (914-935): a match ≥ **0.85** is "strong"; among strong matches **the name spoken first wins** (`"mama hantar naura ke sekolah"` → _Mama_); weak matches only count if no strong one exists. Verbs, date words and digits can't be mistaken for a name (907-910) unless the window **is exactly** the folder name.

### 6.4 Entity recognition — `EntityRecognizer.run` (parser:1255-1293)

Order matters: **date first** (`_findDate`, 1315-1455) → remove it → part-of-day after the date (`esok pagi`, 1266-1270) → **time** (`_findTime`, 1521-1539) → remove it → what is left is the **description**.

`_findDate` is a priority chain of `if (m != null) return …`:

| #   | Pattern                      | Example                                                               | Result                                                      |
| --- | ---------------------------- | --------------------------------------------------------------------- | ----------------------------------------------------------- |
| 1   | day + month                  | `17 jun`, `tarikh 17 haribulan jun 2027`                              | `_resolveYear` picks the next valid future year (1305-1313) |
| 2   | month + day                  | `june 17`                                                             | same                                                        |
| 3   | numeric `d/m[/y]`            | `17/6` (Malaysian day-first)                                          | same                                                        |
| 4   | offset                       | `dalam 3 hari`, `2 minggu lagi`, `in 2 weeks`                         | today + n                                                   |
| 5   | weekday                      | `rabu`, `hari rabu`, `rabu depan`, `next friday`, `rabu minggu depan` | see below                                                   |
| 6   | weekend                      | `hujung minggu`, `next weekend`                                       | coming/next Saturday                                        |
| 7   | `minggu depan` / `next week` | –                                                                     | today + 7                                                   |
| 8   | `bulan depan` / `next month` | –                                                                     | same day next month (clamped to month length, 1428-1431)    |
| 9   | `lusa` / day after tomorrow  | –                                                                     | today + 2                                                   |
| 10  | `malam ini` / tonight        | –                                                                     | today **20:00**                                             |
| 11  | `hari ini` / today           | –                                                                     | today, default time 17:00                                   |
| 12  | `esok` / tomorrow            | –                                                                     | today + 1, default time 17:00                               |

Weekday rule (1383-1406): `diff = (target - today.weekday) % 7`.
Plain weekday → `today + diff` (and `rollover:true` if `diff == 0`). `depan` / `next` → strictly next (`diff == 0 ? 7 : diff`). `minggu depan` / `this week` → computed from **Monday** of the chosen week.

**Time rules** (`_buildTime`, 1480-1519):

- explicit `am/pm`, `pagi`, `petang`, `malam`, `tengah hari` handled one by one (1489-1506);
- **no am/pm said** (`pukul 5`): `h ≥ 7` → as is (7-11 = morning, 12+ = 24 h); `h ≤ 6` → `h + 12` (afternoon) (1508-1515);
- part-of-day defaults (`_periodDefault`, 1459-1478): pagi 09:00 · tengah hari 12:00 · petang 17:00 · afternoon 15:00 · evening 18:00 · malam 20:00.

### 6.6 Date normalisation — `DateNormalizer.combine` (parser:1702-1751)

```dart
final t = time ?? hit.defaultTime ?? TimeOfDayValue(9, 0);   // nothing said → 09:00
...
if (d.isBefore(clock)) {
  if (!explicit && hit.date == today) {            // "today" with no time, and 17:00 already passed
    d = DateTime(clock.year, clock.month, clock.day, clock.hour + 1);   // → next full hour
  } else if (hit.rolloverIfPast) {
    d = DateTime(d.year, d.month, d.day + 7, t.hour, t.minute);          // same weekday → next week
  }
}
```

| User said                                 | Result                                           |
| ----------------------------------------- | ------------------------------------------------ |
| date, **no time**                         | 09:00                                            |
| `hari ini` / `esok`, no time              | **17:00** (`todayTomorrowDefault`, line 1694)    |
| `hari ini`, no time, 17:00 already passed | next full hour                                   |
| **time only** (`pukul 3 petang`)          | today, or tomorrow if already passed (1710-1731) |
| nothing                                   | `dateTime = null` → invalid                      |

### 6.5 Validation — `ContextValidator` (parser:1764-1802)

```dart
if (folderName == null)        → invalid  "Couldn't match a family folder name…"
if (taskDescription.isEmpty)   → invalid  "Couldn't detect the task description."
if (dateTime == null)          → invalid  "Couldn't detect a date…"
else valid;   confidence = (completeness + intentConfidence) / 2
```

A task that is invalid **only** because of the folder is `needsFolderOnly` (parser:57-61) → the confirm dialog lets the user pick a folder.

---

## 5. How tasks are created — the decision logic

**Yes, it is `if / else` rule logic**, not AI. The same eight rules decide _everything_ below.

| #   | Rule                                                                                     | Code             |
| --- | ---------------------------------------------------------------------------------------- | ---------------- |
| R1  | Split at commas / pause words                                                            | parser:81        |
| R2  | If **≥ 2 dates** → cut after each date                                                   | parser:1660      |
| R3  | If a **new verb** appears after _verb + object_ → new task (except `pergi, balik, ke …`) | parser:214       |
| R4  | If `X dan Y` and **both** have a verb → 2 tasks (they inherit the date)                  | parser:106       |
| R5  | Chunk **without a date** borrows the next date **if same folder owner**                  | parser:1893      |
| R6  | Chunk **without a folder** inherits the previous chunk's folder                          | parser:1848-1855 |
| R7  | **First strong name** spoken wins the folder                                             | parser:914-935   |
| R8  | Max **10** tasks per recording; the rest produce one "please record again" item          | parser:1844-1869 |

Reference date for all examples below: **Fri 6 Nov 2026**, folders `[Noah, Maryam, Ali, Mama]` unless stated.

### Case A — 1 folder, 1 task

**Say:** `Noah beli roti rabu`

| Stage       | What happens                                                |
| ----------- | ----------------------------------------------------------- |
| split       | 1 chunk (no comma, 1 date, only one verb)                   |
| 6.2 intent  | `beli` is a verb → 0.70                                     |
| 6.3 folder  | window `noah` = folder exactly → score 1.0 (strong)         |
| 6.4 date    | `rabu` → weekday 3; `diff = (3-5) % 7 = 5` → **Wed 11 Nov** |
| 6.6 time    | none said → **09:00**                                       |
| description | `beli roti` → `Beli roti`                                   |
| 6.5         | valid, confidence `(1 + 0.7)/2 = 0.85`                      |

**Result:** `Noah │ Beli roti │ Wed 11 Nov 2026 09:00` → 1 task, 2 alarms (Tue 10 Nov 09:00 heads-up, Wed 11 Nov 09:00 alarm).

### Case B — 1 folder, many tasks, **same date** (no comma, no repeated date)

**Say:** `Maryam basuh baju dan sental tandas rabu`

1. R1: no comma → 1 chunk. R2: only 1 date → no cut.
2. **R3** (`VerbBoundarySplitter`): `basuh`(verb) `baju`(object) `dan`(not verb, not object) **`sental`**(verb, `objects=1`) → cut. The trailing `dan` is stripped by `_join` (206-212) → `maryam basuh baju` + `sental tandas rabu`.
3. **R5**: the first chunk has no date; folder owner (_Maryam_, inherited) is the same → it becomes `maryam basuh baju rabu`.

**Result:** `Maryam │ Basuh baju │ Wed 11 Nov 09:00` and `Maryam │ Sental tandas │ Wed 11 Nov 09:00`.

### Case C — 1 folder, many tasks, one **shared** date at the end

**Say:** `Ali basuh baju, sental tandas harini`

- normalise: `harini` → `hari ini`; R1 splits at the comma.
- R5 (backwards): chunk 2 owns `hari ini`; chunk 1 has none and same owner (_Ali_) → `ali basuh baju hari ini`.
- R6: chunk 2 has no folder word → inherits **Ali**.
- Time: today + no time → 17:00; if it's already past 17:00 → next full hour.

### Case D — many folders, **different dates**

**Say:** `Noah beli roti rabu, Maryam basuh kasut khamis`

- R1 → 2 chunks. Folder per chunk: Noah / Maryam (strong, exact).
- R5: both have their own date → nothing shared.

**Result:** `Noah │ Beli roti │ Wed 11 Nov 09:00` · `Maryam │ Basuh kasut │ Thu 12 Nov 09:00` (`diff = (4-5)%7 = 6`).

### Case E — many folders, **same date** (comma-less)

**Say:** `Noah beli roti rabu Maryam basuh kasut rabu`
R2 finds **2 dates** → cuts after each → `noah beli roti rabu` + `maryam basuh kasut rabu`. Two tasks, two folders, same date.

### Case F — many folders, **owner changes → date NOT shared**

**Say:** `Ali basuh baju, Mama beli barang harini`
Chunk 1 owner = _Ali_, chunk 2 owner = _Mama_ → in `_shareTrailingSchedule` `owners[i] != pendingOwner`, so `pendingPhrase` is reset (1922-1925). Chunk 1 has **no date** → `isValid=false` ("Couldn't detect a date…") and the confirm dialog shows _Skipped_ for it (dash:730-753). Mama's task is saved normally.

### Case G — folder that doesn't exist yet (guest with 0 folders)

**Say:** `Maryam booking hotel jumaat`

- First parse: no folders → `folderName == null` → `needsFolderOnly` (task + date OK).
- `guessName` (voice_folder_guesser:121): tokens `maryam booking hotel jumaat` → leading non-verb words → `maryam` (`booking` is a verb via `stemEnglish`) → **"Maryam"**. Two-word names (`Siti Aminah`) are accepted **only** if a verb follows (voice_folder_guesser:136-141).
- Re-parse with `Maryam` known → folder found, `newFolderNames = ['Maryam']`.
- On save, `findOrCreateFolder('Maryam')` creates it (folder_service:94-149) with the next default icon (`defaultIcons[count % 7]`, lines 132-133).

### Case H — folder spoken only once, many tasks (R6)

**Say:** `Noah beli roti rabu, hantar buku khamis`
Second chunk has no name → inherits **Noah** (parser:1853-1855, 1955). → 2 tasks in Noah.

### Case I — things that must NOT split

| Say                                   | Result                          | Why                                                      |
| ------------------------------------- | ------------------------------- | -------------------------------------------------------- |
| `Mama beli roti dan susu esok`        | **1** task `Beli roti dan susu` | `susu` is not a verb (R4 needs a verb on both sides)     |
| `Noah hantar anak pergi sekolah rabu` | **1** task                      | `pergi` ∈ `_noSplitVerbs` (parser:773)                   |
| `Ali masak makan malam`               | **1** task                      | no object between the two verbs (R3 needs `objects ≥ 1`) |

### Case J — missing information

| Say                             | Parser result                             | App behaviour                         |
| ------------------------------- | ----------------------------------------- | ------------------------------------- |
| `beli roti esok` (no name)      | `folderName=null`, `needsFolderOnly=true` | confirm dialog: **user picks folder** |
| `Noah beli roti` (no date/time) | `dateTime=null`, invalid                  | "Skipped"                             |
| `Noah rabu` (no task)           | description empty, invalid                | "Skipped"                             |
| date in the past                | parsed, but `_isPastTime`                 | rejected (dash:563)                   |
| 12 tasks in one recording       | first 10 parsed + 1 error item            | rest must be recorded again           |

### Case K — same task twice / same folder twice

Not de-duplicated in voice save (each confirmed row becomes a task). Duplicate protection exists only in **`GuestCarryOver.importIfAny`** (guest_carry_over:146-169) using the signature `folder|title|timestamp`.

---

## 6. Data written to Firestore by one recording

```
voice_inputs/{voiceId}        user_id, transcribed_text, processing_status, audio_path:null, create_at
nlp_processing/{nlpId}   ×N   user_id, voice_id, intent, detected_folder, extracted_task, heard_text,
                              original_date, normalized_data(Timestamp), confident_score, validation_status
folders/{folderId}      (new) user_id, folder_name, folder_icon, create_at, updated_at
tasks/{taskId}          ×N    user_id, folder_id, folder_name, voice_id, title, description,
                              task_datetime, status('pending'), create_at, updated_at, completed_at
notifications/{id}      ×2N   task_id, user_id, type(advance_24h|due_alarm), notification_time, notify_status
```

`voice_inputs.processing_status` moves `transcribed → invalid | task_created | partial_failure` (voice_input_service:48-58, dash:604, 941-944).

---

## 7. Task status lifecycle

```
            create                       alarm time passes (UI) / markOverdueTasks (DB)
 (none) ───────────────► pending ───────────────────────────────────────► overdue
                           │  ▲                                              │
          tick ☑ / Done    │  │ untick ☐ (alarm re-armed if still future)    │ Done / tick
                           ▼  │                                              ▼
                        completed ◄──────────────────────────────────────────┘
```

`TaskStateHelper.of` (task*state:26-38) decides what the **user sees** purely from \_time + done flag*: `completed` → `overdue` (due < now) → `dueSoon` (≤ 24 h) → `upcoming`. The database `status` is only synced by `markOverdueTasks` (task_service:110-132) and by the alarm's Dismiss button. Editing a task time re-schedules alarms (task_service:175-218); a completed task never re-arms.

---

## 8. Observations from reading the code (worth knowing)

1. **Same-weekday rule is partly shadowed (parser:1743-1749).** The comment says _"weekday said on that same weekday, time passed → next week"_. But when **no time** was said and the date is today, the first branch (`!explicit && hit.date == today`) wins and gives _"next full hour today"_, not next week. Saying `jumaat` on a Friday after 09:00 therefore creates a task a few minutes from now. If you want next-week behaviour, check `hit.rolloverIfPast` **before** the `!explicit` branch.
2. **`clock.hour + 1` at 23:xx** produces `DateTime(…, 24)`, which Dart rolls to 00:00 next day — fine, but worth a unit test.
3. **The transcript is parsed three times** (candidate scoring → `VoiceFolderGuesser` → `NlpPipeline.process`). Correct, just redundant; cache the `VoiceParseOutcome` if you ever need speed.
4. **Voice-created duplicates are not blocked** (see Case K).
5. **`jiffy` is an unused dependency.**
6. `AddTaskSheet` (typed task, dash:971) lives in a file that was not uploaded, so it is not covered here.
