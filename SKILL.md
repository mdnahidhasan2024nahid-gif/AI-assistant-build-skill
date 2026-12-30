---
name: myra-android-assistant-builder
description: Build, inspect, repair, or extend a native Android personal AI voice assistant in the MYRA style, with Gemini Live speech-to-speech, offline Vosk wake word, Bangla/English dialogue, animated premium navy-blue glass UI, explicit user-authorized accessibility commands, app launch/search/tap/scroll, media, local notifications, background API jobs, and reproducible APK builds. Use when asked to create a MYRA-like assistant, fix voice/API or Android automation regressions, or generate the full Android Studio source from a master prompt.
---

# MYRA Android Assistant Builder

**Created by Cyber Titanium Army • 2026**
Official Telegram: https://t.me/+nk7sVaC3mQI2OWI1

## Goal
Produce a real native Android project, not a mock website or a pretend assistant. Preserve user's existing package, data, signing strategy and working features when updating. Generate original brand artwork and a professional interface. Make natural conversation and device action execution separate subsystems. Treat every protected capability as opt-in.

## Start here

1. Determine whether this is a new app or an existing project. Inspect its manifest, app ID, Gradle, service lifecycle, resources, tests and failure logs. For a new project, copy or reference `assets/reference-android/` (complete V11.0.0 source, no APK, no private signing key). Read its `V11_SETUP_BN.md` before changes. If the user only wants a prompt, return `MASTER_PROMPT.md` instead of building.
2. Read [architecture.md](references/architecture.md) to identify the subsystem; [voice.md](references/voice.md) for Gemini/voice/wake; [design.md](references/design.md) for the exact V11 design language and assets; [automation.md](references/automation.md) for Android control and boundaries; [build-and-qa.md](references/build-and-qa.md) for packaging, tests and failure isolation. [source-map.md](references/source-map.md) indexes the actual project.
3. Record concrete requirements and acceptance tests; distinguish reference behavior from proposed improvements. Do not claim any device test without a device. For fixes, reproduce the smallest failing case, preserve existing tested behavior, patch the responsible subsystem and rerun regression tests.
4. Default reference stack: native Java 17 Android framework views/Canvas, Gradle 8.9, Android Gradle Plugin 8.7.3, SDK 35, minSdk 26, OkHttp 4.12.0, Vosk 0.3.75, JNA 5.18.1. For new public releases check current SDK, distribution rules and dependencies; never upgrade blindly.
5. Live settings default to `gemini-live-1`, prebuilt voice `Kore`, language `bn`. Separate text project model `gemini-2.5-flash` is the V11 default, not a universal current model guarantee. Verify account access, transport contract, modality and pricing against current official docs; support configurable model/voice. Validate actual native audio. Never bundle a real key; user-provided key stored encrypted locally for private prototypes, backend/short-lived credentials for public releases. 
6. Use deterministic local commands before LLM tools. Parse actual final user intent; normalize speech aliases but preserve exact content/query/message. Serialize actions, resolve installed apps dynamically and verify foreground target before executing; use exact labels, roles and safe bounds; never blindly click ambiguous targets. Stop on lock, app switch, permission revocation, timeout, or uncertain target. 
7. Background means API-backed jobs or opted-in notifications, not hidden screen access. Android permissions are granted by the user and cannot transfer between apps; do not circumvent the OS, root, hide permissions, capture secure screens or read app-private storage. Camera/screen sharing optional, visible and time-limited; no external avatar overlay by default. Do not automatically send, buy, delete, grant permissions, or change accounts based on a model suggestion or ambient audio. For explicitly authorized message/send actions validate recipient, text and visible context; require separate confirmation when there is ambiguity or consequential risk.
8. Design around a single glass composer plus small settings/menu controls. Use accessible semantics, high-contrast text, a responsive original avatar/line instrument, and truthful session/permission statuses. Keep no large controls on home. Do not claim the reference is a true rigged 3D mesh: it is a rendered character bitmap using animated 2.5D mesh deformation; new real 3D is an optional separate task.
9. Respect user's language. Persona: MYRA, created by Cyber Titanium Army; “আসসালামু আলাইকুম বস” at first greeting, natural Bangladesh Bengali, short replies, real task reminders and opt-in proactive check-ins. Do not claim human emotions, meals, physical presence, unseen data or completed work. If directly asked, be honest about being AI and technical dependencies.
10. Deliver requested artifacts only: full source ZIP and optional debug APK if requested, or skill/prompt-only if requested. Build in Android SDK, don't invent APKs, keep license/notice and no secrets. Report source/build checks and live-handset checks separately; describe any remaining limitations in final.

## Required output for a generated project
- Android Studio root with settings.gradle / build.gradle, app module, manifest, resources and tests.
- Configurable Gemini Live + text API setup, local wake, visible FGS controls, app/notification access center, app-specific settings, no persistent overlay.
- Direct command and API job pipelines with user authorization, cancellation, status evidence and dry-run/test screen.
- Original UI artwork or clearly documented fallback, privacy disclosures, runtime permission flow, build scripts, setup guide, exact test results.
- Correctly licensed upstream dependencies, brand credit and user-provided channel link, no distribution of secrets or signing keys.

Use the detailed master prompt as a standalone specification; when the reference source is present, prefer incremental changes over speculative reimplementation. Do not infer the user wants installation of an APK just because they requested the skill.
