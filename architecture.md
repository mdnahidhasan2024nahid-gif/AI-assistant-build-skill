# Native implementation architecture & reference truth

This reference is sourced from the delivered MYRA V11.0.0 Android source ZIP (versionCode 12). Original archive SHA-256: cc282d4b5d4a2f5fc4516882d92bb9040aaa852049ae9f500eefe250817e14d1. The provided source directory retains the app code, graphics, bundled model, tests, build scripts and historical notes. It adds redistribution documentation; it is not a new APK release.

## Pipeline
```text
User -> MainActivity (typed command) -> deterministic parser [no key required]
User -> WakeEngine (local Vosk) -> WakeClip -> MyraService -> LiveClient
LiveClient -> final input transcript -> TranscriptBuffer -> DirectCommand / ExplicitActions
LiveClient tool proposal -> MyraService validates against user transcript
Validated command -> ControlLane -> CommandRunner -> PhoneActions or TouchService
TouchService -> active window -> label/text/scroll/tap/media actions -> native result
ForegroundTasks -> bounded user-specified visible app workflow -> status
ProjectJobs -> JobScheduler -> ProjectWorker -> Gemini text REST -> local result + notification
MediaAccess/NoticeHub -> opted-in local notification summary
LiveClient output PCM -> AudioTrack + PlaybackMeter -> AvatarStage/AvatarRig
```

## Components and rationale
- MainActivity owns UI, settings entry, typed input, microphone start from a visible activity, optional camera and projection consent, and state refresh (~180ms). SettingsActivity persists API fields, wake model install, preferences, permission entries and audio probe. Native UI keeps dependency footprint low. AppAccessActivity local opt-in and BackgroundCenter jobs.
- MyraService is the only main voice lifecycle owner. It starts an FGS with user-visible notification, owns wake and Live client alternation, handles transcript finality, conversation timeout (15 min), interrupts and camera/screen release, and invokes local command handling. Offline wake is separate from cloud audio.
- Prefs owns SharedPreferences; AES-GCM encrypted key via Android Keystore alias myra_private_v1, random per-encryption IV, Base64 iv:ciphertext. No app backup as manifest allowBackup=false. Preferences include user notes and task state; key must never be stored plaintext, copied to Git, or logged. For a public service, server-managed credentials are preferable to a shared application key.
- LiveClient opens a WebSocket to Gemini, sends setup first, waits for setupComplete, reads/writes PCM chunks, processes real input/output transcriptions, tool calls and interruption. Direct action validation must never be bypassed by model output.
- CommandRunner routes phone and TouchService actions off the UI thread via ControlLane. App catalog dynamically queries launcher activities and caches labels; use installed user aliases and conservative similarity. AppAccessPolicy filters app automation/alerts. 
- TouchService is AccessibilityService. It has no hidden full-app access; can inspect supported interactable windows and dispatch permitted gestures. TargetNames and TouchTargets guard label matching, resource IDs, visible bounds and protected actions. DirectCommand and QueryText contain natural-language rules. Keep Gemini and touch logic separate; test typed command first so API/network failure doesn't imply broken automation.
- ProjectJobs stores up to 20 local records, schedules network-required JobScheduler API jobs, bounds output, writes explicit "Generated text/code only; not compiled or tested by MYRA" evidence. ForegroundTasks handles explicit UI sequence/message/post. No unlimited background agent. 
- WakeModel first opens bundled archive, otherwise downloads upstream, checks free space, path traversal, file count and size, extracts to a stage, checks key model files then promotes. 
- MediaAccess connects NotificationListenerService for platform media sessions and local notice summaries. NoticeHub applies opt-in and filters sensitive-looking information. No full Gmail inbox or other app internal storage.
- AssistantService, AssistantSessionService, AssistantRecognitionService provide Android's default-assistant integration. It does not automatically confer all application permissions.
- PhoneActions/SmsSender handle user-directed call/dial/SMS; BusyMode/MyraCallScreening provides user-selected call screening on API 29+ with call silencing and callback/SMS-draft notification, not AI speech injected into SIM call.
- CameraVision captures permitted visible camera frames; ScreenShare uses MediaProjection consent and bounded duration. Disable when no Live session. 
- Test screen exercises scroll/search/video tap/launch; add a named-tap fixture if evolving version, use actual callback evidence. Tests cover parser matching, feed tracking, wake clip, avatar, API errors and launch checks, not third-party live UI.

## Permission matrix
| Capability | API/role | Grant/limit |
| --- | --- | --- |
| Mic & foreground wake | RECORD_AUDIO, FGS microphone | runtime consent and visible start; restrictions on background startup |
| Screen UI | BIND_ACCESSIBILITY_SERVICE | user chooses in system Accessibility, local app-control toggle; interactable windows only |
| Installed apps | launcher intent query | only visible/launchable packages and current Android visibility rules |
| Media/notifications | BIND_NOTIFICATION_LISTENER_SERVICE | system grant, per-app local opt-in, no inbox access |
| Default assistant | BIND_VOICE_INTERACTION and assistant role | user selects default |
| Calls/contacts/SMS | separate runtime permissions | unique user-stated target; dialer fallback, distribution policy review |
| Call screening | CallScreeningService / ROLE_CALL_SCREENING | Android 10+, choose system role; silence not speak into call |
| Camera | CAMERA | in-app explicit runtime permission and visible session |
| Screen stream | MediaProjection & mediaProjection FGS | system consent per platform, no secure content; 5-minute cap |
| Project jobs | INTERNET, network constraint, notification | own API credential, availability/quota, OS scheduler |
| Notification alert | POST_NOTIFICATIONS on API 33+ | OS runtime consent; clear real results |
| Boot | RECEIVE_BOOT_COMPLETED | optional re-arm; modern Android restrictions, user notification when needed |

No system-app privileges, root or bypass are required or supported. See official Android developer docs for OS changes: https://developer.android.com/develop/background-work/services/fgs/service-types and https://developer.android.com/guide/topics/ui/accessibility/service.
