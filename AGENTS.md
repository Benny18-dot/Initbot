# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project overview
- Android app module: `:app`
- Stack: Kotlin, Jetpack Compose, AndroidX, Material 3, OkHttp + Gson
- Build system: Gradle Kotlin DSL (`build.gradle.kts`, `app/build.gradle.kts`)
- Compile/target SDK: 35, min SDK: 26

## Common commands
Run from repository root (`Gemini-master/Gemini-master`).

### Windows (PowerShell)
- Build debug APK: `.\gradlew.bat :app:assembleDebug`
- Install debug APK on connected device/emulator: `.\gradlew.bat :app:installDebug`
- Run unit tests: `.\gradlew.bat :app:testDebugUnitTest`
- Run a single unit test class: `.\gradlew.bat :app:testDebugUnitTest --tests "com.example.chatbot.ExampleUnitTest"`
- Run a single unit test method: `.\gradlew.bat :app:testDebugUnitTest --tests "com.example.chatbot.ExampleUnitTest.addition_isCorrect"`
- Run Android instrumentation tests (device/emulator required): `.\gradlew.bat :app:connectedDebugAndroidTest`
- Run a single instrumentation test method: `.\gradlew.bat :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.chatbot.ExampleInstrumentedTest#useAppContext`
- Lint debug variant: `.\gradlew.bat :app:lintDebug`

### macOS/Linux
- Build debug APK: `./gradlew :app:assembleDebug`
- Install debug APK on connected device/emulator: `./gradlew :app:installDebug`
- Run unit tests: `./gradlew :app:testDebugUnitTest`
- Run a single unit test class: `./gradlew :app:testDebugUnitTest --tests "com.example.chatbot.ExampleUnitTest"`
- Run a single unit test method: `./gradlew :app:testDebugUnitTest --tests "com.example.chatbot.ExampleUnitTest.addition_isCorrect"`
- Run Android instrumentation tests (device/emulator required): `./gradlew :app:connectedDebugAndroidTest`
- Run a single instrumentation test method: `./gradlew :app:connectedDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=com.example.chatbot.ExampleInstrumentedTest#useAppContext`
- Lint debug variant: `./gradlew :app:lintDebug`

## Architecture map
### Entry points and top-level flow
- `app/src/main/java/com/example/chatbot/MainActivity.kt`
  - Creates `ChatViewModel` and `AuthManager`.
  - Controls onboarding/auth gating (onboarding -> PIN setup/login -> chat UI).
  - Initializes notification channels and requests notification permission.
- `app/src/main/java/com/example/chatbot/ChatPage.kt`
  - Main Compose surface: header, message list, input, settings panel, search, export/import dialogs, stats/about screens.
  - Delegates all state-changing behavior to `ChatViewModel`.

### State and orchestration
- `app/src/main/java/com/example/chatbot/ChatViewModel.kt` is the central coordinator.
  - Holds UI state (`messageList`, loading flags, settings/theme/TTS/streaming/model/reminders/security toggles).
  - Sends requests to Groq Chat Completions API via OkHttp.
  - Supports both standard and streaming response paths; streaming parses SSE `data:` lines incrementally.
  - Persists chat/settings through `ChatStorage`.
  - Handles side effects: TTS playback, export/import triggers, background response notifications, reminder scheduling.

### Data and persistence boundaries
- `app/src/main/java/com/example/chatbot/MessageModel.kt`
  - Conversation domain model; includes chat metadata (timestamps, pin/reaction/edited/error/typing flags).
- `app/src/main/java/com/example/chatbot/ChatStorage.kt`
  - SharedPreferences-backed persistence for messages and user settings (theme, model, streaming/TTS, onboarding, reminders, auto-lock).
  - Uses Gson JSON serialization for message history.
- `app/src/main/java/com/example/chatbot/AuthManager.kt`
  - Separate SharedPreferences namespace for PIN hash and biometric preference.
  - Provides PIN hashing/verification and biometric prompt integration.

### Integrations and platform services
- `app/src/main/java/com/example/chatbot/Constants.kt`
  - API constants and model catalog used by settings/model selection.
- `app/src/main/java/com/example/chatbot/NetworkUtils.kt`
  - Connectivity checks + Flow-based network state observation used for offline banner and request gating.
- `app/src/main/java/com/example/chatbot/NotificationHelper.kt`
  - Notification channel setup + response/reminder notifications.
- `app/src/main/java/com/example/chatbot/ReminderReceiver.kt`
  - Alarm receiver and scheduler for daily reminder notifications.
- `app/src/main/java/com/example/chatbot/ChatExporter.kt`
  - Export/import boundary for TXT/PDF/JSON conversation files (MediaStore on Android Q+, direct Downloads file on older versions).

### UI supporting modules
- `app/src/main/java/com/example/chatbot/MarkdownText.kt`: custom markdown renderer for model messages (headings, lists, inline styles, fenced code blocks).
- `app/src/main/java/com/example/chatbot/OnboardingScreen.kt`: pager-driven onboarding flow.
- `app/src/main/java/com/example/chatbot/ChatStatsScreen.kt` and `AboutScreen.kt`: auxiliary screens routed from `ChatPage`.

### Test layout
- Local unit tests: `app/src/test/java/com/example/chatbot`
- Instrumentation tests: `app/src/androidTest/java/com/example/chatbot`

## Repository-specific notes
- API auth is currently read from `Constants.apiKey` in `app/src/main/java/com/example/chatbot/Constants.kt` (not from `BuildConfig` or local properties).
- `ChatViewModel` intentionally prevents persistence when `incognitoMode` is on (`saveMessages()` is gated), so changes in that mode are runtime-only.
