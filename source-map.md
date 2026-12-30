# V11 source map

Every file below comes from the source snapshot. Read it before changing the corresponding subsystem. Java base: assets/reference-android/app/src/main/java/com/cybertitanium/myra/.

## Voice and lifecycle

- `MyraService.java` — 343 lines.
- `LiveClient.java` — 224 lines.
- `GeminiErrors.java` — 19 lines.
- `WakeEngine.java` — 43 lines.
- `WakeModel.java` — 68 lines.
- `WakeClip.java` — 27 lines.
- `TranscriptBuffer.java` — 23 lines.
- `PrivateSpeech.java` — 19 lines.
- `PlaybackMeter.java` — 23 lines.
- `WakeBootReceiver.java` — 23 lines.

## UI and avatar

- `MainActivity.java` — 155 lines.
- `Ui.java` — 46 lines.
- `AvatarStage.java` — 70 lines.
- `AvatarRig.java` — 41 lines.
- `SettingsActivity.java` — 195 lines.
- `AutomationTestActivity.java` — 70 lines.

## Local command execution

- `DirectCommand.java` — 240 lines.
- `QueryText.java` — 28 lines.
- `ExplicitActions.java` — 26 lines.
- `AppCatalog.java` — 56 lines.
- `AppNames.java` — 83 lines.
- `TargetNames.java` — 59 lines.
- `TouchTargets.java` — 117 lines.
- `LaunchPolicy.java` — 10 lines.
- `TouchService.java` — 832 lines.
- `AutomationState.java` — 51 lines.
- `CommandRunner.java` — 98 lines.
- `ControlLane.java` — 33 lines.
- `PhoneActions.java` — 192 lines.
- `MyraKeyboard.java` — 62 lines.

## App-access and background work

- `AppAccessActivity.java` — 42 lines.
- `AppAccessPolicy.java` — 12 lines.
- `BackgroundCenter.java` — 43 lines.
- `BackgroundCommands.java` — 23 lines.
- `ForegroundTasks.java` — 94 lines.
- `ProjectJobs.java` — 90 lines.
- `ProjectWorker.java` — 21 lines.
- `NoticeHub.java` — 49 lines.
- `Tasks.java` — 10 lines.

## Android integrations

- `AssistantService.java` — 7 lines.
- `AssistantSessionService.java` — 28 lines.
- `AssistantRecognitionService.java` — 38 lines.
- `BusyMode.java` — 28 lines.
- `MyraCallScreening.java` — 57 lines.
- `SmsSender.java` — 36 lines.
- `MediaAccess.java` — 65 lines.
- `AutoFeed.java` — 51 lines.
- `FeedEndTracker.java` — 17 lines.
- `CameraVision.java` — 44 lines.
- `ScreenShare.java` — 48 lines.

## Storage and utilities

- `Prefs.java` — 39 lines.
- `Json.java` — 6 lines.

## Project and tests

- app/build.gradle: dependencies, Java 17, package/version, SDK.
- build.gradle/settings.gradle: AGP and repository configuration.
- app/src/main/AndroidManifest.xml and res/xml: capabilities and components.
- res/values/styles.xml, drawable-nodpi and mipmap: theme and artwork.
- app/src/main/assets/wake-model.zip: unchanged upstream offline model.
- tools/verify-core.sh, tools/CoreChecks.java.txt: core host checks.
- app/src/test/java/com/cybertitanium/myra/DirectCommandTest.java and AvatarRigTest.java: JUnit.
- .github/workflows/android.yml and tools/ensure-android-sdk.sh: GitHub build.
- V11_SETUP_BN.md and docs/V11_*: previous delivery and testing reports.

Java production classes: 52. No APK or JKS in this package.
