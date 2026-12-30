# Android Studio build, testing and GitHub delivery

## Actual baseline and requirements
Android Studio with SDK 35 / Build Tools 35.0.0, JDK 17, compatible Gradle 8.9 and Android Gradle Plugin 8.7.3, network for Maven dependencies. min SDK 26 (Android 8). Original versionCode 12, versionName 11.0.0, namespace/applicationId com.cybertitanium.myra. For publishing today, check current Android/Play requirements and revalidate upgraded dependencies. No Gradle wrapper was in the V11 source; install Gradle 8.9 or let Android Studio/CI supply it. For reproducible public repo, generate and commit the actual Gradle wrapper from trusted Gradle and verify its distribution checksum.

Reference root: assets/reference-android/
```bash
cd assets/reference-android
# Set ANDROID_HOME / ANDROID_SDK_ROOT to your real SDK path.
# Review SDK terms and accept required licenses in your environment.
bash tools/ensure-android-sdk.sh
bash tools/verify-core.sh
gradle --no-daemon testDebugUnitTest assembleDebug --stacktrace
```
Expected output if successful: app/build/outputs/apk/debug/app-debug.apk. This skill ZIP intentionally has NO built APK. Don't claim a file exists until verified. For Android Studio, open this nested project folder (not root skill repo), Sync Gradle, Build > Build APK(s). For GitHub, the source project has .github/workflows/android.yml. That workflow operates only if the *Android project contents* are at repository root or configured working directories explicitly. It sets Java 17 and Gradle 8.9, checks real SDK packages, ensures the offline wake model, tests and uploads only successful build output. Review current action versions and security pinning before public use. 
- Avoid obsolete sdkmanager "tools": it was removed. The old log "Warning: Failed to find package 'tools'" meant setup failed before compile, not evidence of Java bug. Use official cmdline-tools and `sdkmanager --install "platforms;android-35" "build-tools;35.0.0"`. The provided ensure script checks actual jars and binaries. Accept required SDK terms yourself.
- Vosk model bundled; if absent reference CI downloads upstream. A new robust pipeline should verify the pinned SHA256 and clearly fail or document runtime download if network fails. Model data has its own Apache 2.0 license and ~40 MB compressed size; native libs increase APK size. 
- Do not put key/email/password/token/signing JKS in any source upload. Reference uses Android debug key only at build time, not bundled. Sign production separately by owner using secured key; update same package only with same signing certificate and higher versionCode. Never casually uninstall without backup of important settings.
- Inspect APK only when built: aapt2 dump badging, apksigner verify --verbose --print-certs, zipalign -c -P 16 4 app-debug.apk (if available; alignment requirements vary). Test installation and uninstall with test device, not user's only copy.

## Verification history / status
V11 original saved reports in docs/:
- V11_CORE_TESTS.txt: 171 host-side checks passed.
- V11_JUNIT_TESTS.txt: 40 JUnit tests passed.
- V11_VERIFICATION_HISTORY.txt: Java compile, AAPT2, D8, native ABIs, zipalign, signing verified at prior delivery.
- V11_APK_BADGING.txt and V11_APK_VERIFICATION.txt are historical reports. Not evidence of a new build now. 
- No live Android device, emulator or valid user Gemini key was available for those checks. Full voice, wake, permissions, messaging/video/tap across installed apps, Play review and remote API execution require device/API tests.

## Real QA gate
| Phase | Evidence needed |
|---|---|
| Source | parse manifest/XML, inspect code for secret leaks, project root complete, core parser unit checks |
| Build | clean Gradle SDK resource + dex compile and tests, artifact timestamp/signature |
| UI | real screenshot on phone-sized view, no clipped input; rotate; font scaling; menu controls actually toggle; no persistent overlay |
| Native audio | API account can receive actual PCM, audio plays on speaker/headphones, Bengali speech understandable; interruption and mute work |
| Wake | permission granted/denied; wake from foreground and another app while FGS active; screen-off OEM behavior; stop tears down microphone |
| Accessibility | actual test scroll/search/tap/video launch; app names/aliases; exact query and foreground target |
| Chat | use dummy/test recipient/channel and explicitly approved message; verify draft and recipient/header; no duplicate; record real status |
| Background | controlled text API task network constraints, cancellation/fail/retry, saved result + notification; no hidden UI claims |
| Privacy | deny/revoke all capabilities, key hidden, no secrets in logs/source/ZIP, no secure window capture |
| Release | validate package/signing/update, proper third-party notices, app privacy/policy review with owner |

Document exact commands, versions, device model/API, results, reproducible failure logs (redacted), unresolved failures, and next steps. Never replace QA with “100% works all apps.”

Official references: https://developer.android.com/tools/sdkmanager · https://developer.android.com/studio/build · https://developer.android.com/develop/background-work/services/fgs/service-types · https://ai.google.dev/gemini-api/docs/live-api · https://ai.google.dev/gemini-api/docs/models · https://ai.google.dev/gemini-api/docs/pricing.
