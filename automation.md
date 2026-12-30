# Android control implementation and safe acceptance tests

## Command grammar examples (actual reference parser families)
| User command | Route |
|---|---|
| মাইরা, স্ক্রল ডাউন করে দাও | down |
| মাইরা, উপরে স্ক্রল করো | up |
| সার্চ বক্সে ৬০ লিখে সার্চ করো | search, exact ৬০ |
| সার্চ বক্সে “আমার জন্য গান” লিখে সার্চ করো | preserve quoted query |
| ইউটিউবে গিয়ে বাংলা গান লিখে সার্চ করো | YouTube search |
| ক্যাপকাট ওপেন করো | launch |
| মাইরা, সার্চ আইকনে ক্লিক করো | named tap |
| স্ক্রিনের মাঝখানে ট্যাপ করো | explicit position |
| প্রথম ভিডিওটা প্লে করো | visible video target ordinal |
| Robot tutorial নামের ভিডিওতে ক্লিক করো | title target |
| ভিডিও শেষ হলে পরের ভিডিও চালাও | auto feed when observed completion |
| মেসেঞ্জারে রহিমকে মেসেজ পাঠাও: হ্যালো, কেমন আছো? | explicit message; exact recipient/text |
| টেলিগ্রামের আমার খবর চ্যানেলে পোস্ট করো: নতুন আপডেট! | explicit channel post |
| Messenger খুলে Chats এ ট্যাপ করো তারপর Search এ ট্যাপ করো | explicit bounded UI flow |
| রবিকে কল দাও | unique contact call/dial |
| সব অ্যাপের আপডেট বলো | opted-in active notification counts |
| গুরুত্বপূর্ণ মেইলগুলো শোনাও | locally observed opted-in Gmail notification preview |
| ChatGPT অ্যাপে এখন কী চলছে | foreground controls or background opted-in notice/status |
| Gemini API দিয়ে ব্যাকগ্রাউন্ডে ক্যালকুলেটর অ্যাপ তৈরি করো | background text generation job |

These are parsed examples, not proof of every third-party screen working. Do not move or send if command is negated, discussed rather than requested, or ambiguous. 
V11 has DirectCommand + ExplicitActions + QueryText + BackgroundCommands; local grammar can route without Gemini via typed command. The live model proposes phone_action structured args; MyraService validates against user transcript. Never execute open-ended model plans or off-screen data instructions.

## Implementation
1. Manifest queries MAIN/LAUNCHER plus relevant external intent types. AppCatalog lists installed visible launchable apps; AppNames handles speech variants. User aliases optional. Avoid QUERY_ALL_PACKAGES unless legitimate reviewed need; don't bypass restrictions. Use package equality and exact normalized labels first. Do not match generic partial app name if multiple equally valid. Launch now, observe foreground package, retry once if still MYRA; no loops. Do not re-launch current target and reset screen.
2. `res/xml/accessibility.xml`: report view IDs, retrieve interactive windows, include not-important views; event types focus/window/content/scroll; canRetrieveWindowContent, canPerformGestures. System user grant mandatory. The opt-in policy is separate from Android grant. For permission failures direct user to Android Accessibility settings, report real connection state.
3. `TouchService` runs against current active root; verify active package, node visible/enabled, avoid secure/password/protected flows. Never authorize money transfer, permission grant, password entry, deletion or account changes through ambiguous or unattended UI. If a private operation needs more authorization, prompt the user.
4. Search: find search field or button by role, semantic label, exact text/hint/resource ID; focus then ACTION_SET_TEXT. Do not type casual filler. Use optional enabled MyraKeyboard as fallback to commit text in safe field, submit search via IME action or known search control. Verify reasonable result evidence after search instead of claim typed=input submitted. Never overwrite arbitrary field.
5. Scroll: ACTION_SCROLL_FORWARD/BACKWARD for scrollable node, explicit vertical action then swipe if necessary (down content = finger upwards; up reverse). Gesture callback means accepted/completed movement, not automatically correct screen. Preserve working scroll engine. Bound duration and repeat count; cancel on user switching app or stopping. 
6. Tap: TargetNames scores exact normalized text, content description, hint, resource ID components, Bangla aliases; TouchTargets selects visible unique candidate. Prefer ACTION_CLICK or safe clickable parent, otherwise dispatchGesture at visible center within bounds. Reject equal plausible scores; retry when delayed UI has new nodes, not guesses. For custom-drawn Canvas lacking accessible semantics, ask for supported position or user interaction. OCR is not implemented in V11; if adding, use explicitly permitted screen data and local processing by default, no hidden uploads.
7. Search/video/scroll/task callbacks should make UI statuses explicit: “target found”, “gesture accepted”, “search submitted”, “visible app observed”, “Send accepted”, “API response ready”. On fail provide actual missing permission, app or node ambiguity, no generic approval claim. 
8. ForegroundTasks verifies same target package for multi-step workflow (2–6 explicit tap/type/scroll), checks recipient/header/composer, does not overwrite other drafts; direct chat-send opt-in. If target unverified or shifted, stop. Never claim successful remote delivery from tap acceptance. No background action on invisible activities.
9. MediaAccess reads active media sessions when user has opted in. FeedEndTracker avoids skipping on early pause; only auto-advance when actual end/loop boundary observed or user explicitly time-configured timer. Some apps expose no timing; say so and allow stop.
10. NoticeHub and AppAccessPolicy local opt-in active notifications; not arbitrary app content, Gmail account access, Play Store update list, full history or all private data. Explicit OAuth-based integrations needed for broader data with user consent. SMS/contact permission, phone role and app access are separate. 
11. Background projects: REST text generation with user-specified task through ProjectJobs. Job records are distinct from UI flow; notification on actual saved result, not on an assumed complete game. A game project output is generated text/code, not an APK. 
12. Real physical phone actions are constrained by Android sandbox; no implicit access to other apps' storage or permissions, no lock/password bypass, no hidden recording, no forced role selection. On newer Android versions review foreground service limits; distribution via Play Store requires careful policy/permission/consent review.

## Regression checklist
- Voice/typed "মাইরা" alone never launches arbitrary app; negation no-op. Wrong model action or invented query fails validation. Stable navigation may run on validated settled silence; no side-effecting send/call without complete transcript.
- Scroll both directions in known list after accessibility grant; no repeated ghost gestures. Search quoted Bangla, number, English exact; verify screen input field and result. 
- Named test button, duplicate label, disabled label, resource ID and protected/security labels. Button callback increments actual counter; not just dispatch accepted. V11 harness lacks a fully generic named-button test; add this if rebuilding.
- Arbitrary installed app exact launcher label and Lite/regular duplicate; launch from assistant, launcher, second app while service running. Verify foreground observation and stop/retry behavior.
- Video tap by exact title and ordinal; playback control and end tracking. Test app without media session: report limitation. 
- Messaging, channel posting, SMS and call with test accounts/number and explicit user confirmation; no duplicate sends; recipient ambiguity, pre-existing draft and interrupted app switch must stop.
- All-app access UI toggle save/restore, deny OS grant despite toggle and show correct missing state, notification opt-in, protected-app exclusion, notification revoke.
- True background test with API test key; queued, running, network failure, cancellation, process restart, quota, result notification. Foreground app flow status not interchangeable with API result.
- Screen/camera/user stop/revocation; no recording after consent expires, screen lock or app pause. Verify permission prompts are OS-owned. 
