# MYRA — Android Assistant Builder Skill

**Cyber Titanium Army** | Copyright © 2026 | [Official Telegram](https://t.me/+nk7sVaC3mQI2OWI1)

এই GitHub-ready প্যাকেজটি APK নয়। MYRA V11-এর বাস্তব source থেকে যাচাই করে তৈরি একটি A–Z reusable AI coding skill এবং standalone master prompt। নতুন assistant বানানো, existing app repair করা, API debug এবং premium UI তৈরি—সবগুলোর জন্য ব্যবহার করুন।

## কীভাবে ব্যবহার করবেন
1. ZIP extract করে folder-এর ভেতরের ফাইলগুলো GitHub repository-তে upload করুন। Root-এ SKILL.md, MASTER_PROMPT.md, README.md, LICENSE এবং NOTICE.md রাখুন।
2. ChatGPT/Codex বা অন্য coding agent-এ পুরো repo/ZIP দিন; অথবা শুধু MASTER_PROMPT.md-এর লেখা copy করুন। পূর্ণ source inspection-এর সুবিধা পেতে পুরো package দিন।
3. বলুন: **“এই MYRA Android Assistant Builder skill-এর SKILL.md এবং MASTER_PROMPT.md অনুসরণ করে Java native Android Studio project তৈরি করো। assets/reference-android/ ভিত্তি হিসেবে নাও; আসল ফোনে পরীক্ষা না করলে তা স্পষ্ট বলো।”**
4. শুধু নিজের assistant-এর নাম/package/branding বদলান। Gemini API key নিজে Google AI Studio থেকে নিয়ে app-এর settings-এ দিন; GitHub-এ upload করবেন না।
5. সরাসরি reference project খুলতে Android Studio-তে `assets/reference-android/` folder select করুন। CI workflow ওই project-এর নিজস্ব root-এ আছে: আলাদা Android app repository বানালে ওই folder-এর contents root-এ রাখুন (hidden .github সহ)। এই skill repository নিজে APK auto-build করার জন্য নয়।

## আসল V11-এ কী ব্যবহার করা হয়েছিল
| বিষয় | বাস্তব implementation |
| --- | --- |
| UI | Native Java Android Views + Canvas, Material NoActionBar ভিত্তি, midnight navy / electric ice blue glass gradients |
| প্রধান Live voice | `gemini-live-1` (configured default), prebuilt voice `Kore`, Bangla preference `bn` |
| Real-time audio | WebSocket BidiGenerateContent, PCM 16 kHz mic input, 24 kHz audio output |
| AI text/background | `gemini-2.5-flash` historical default, REST generateContent, JobScheduler |
| Offline wake | Vosk Android 0.3.75 + English small acoustic model; Bengali accent recognition variable, online conversation needs Gemini |
| Android | Java 17, minSdk 26/Android 8+, target/compile SDK 35, AGP 8.7.3, Gradle 8.9 |
| Control | AccessibilityService + node matching + gesture dispatch, launchable app catalogue, optional IME |
| Avatar | Original rendered bitmap with animated 2.5D deformation; not a true 3D engine |
| Other | Android Keystore encrypted key, optional microphone FGS, assist role, notification access, manual camera/screen share |

Current supported models and free/paid access change: use official docs and API test. Historical V11 compile/sign verification and logic tests are included, but no handset test or live Gemini key was available at that build. Android cannot grant wholesale access to every app's private data or run touch actions on hidden windows, and normal Android apps cannot inject AI speech into SIM calls.

## Files
- SKILL.md — agent instructions and decision workflow.
- MASTER_PROMPT.md — main A–Z generation prompt (Bangla + technical English; can copy alone).
- references/ — exact technical architecture, styling, voice, device controls, build and source map.
- assets/reference-android/ — complete V11 Java project, resources, tests, original included Vosk model (~40 MB), native build config; no APK or credentials.
- LICENSE — MIT license for original work; NOTICE.md and licenses/ — upstream terms and credits.

Official docs: https://ai.google.dev/gemini-api/docs/live-api · https://ai.google.dev/gemini-api/docs/models · https://ai.google.dev/gemini-api/docs/pricing · https://alphacephei.com/vosk/models · https://developer.android.com/
