# Exact design system: MYRA V11 Midnight / Electric Ice Blue

Use original MYRA visual assets only where owner has rights. This reference is not a clone of another app. Native layouts and custom drawn visuals, not a WebView or a Compose implementation. See files Ui.java, MainActivity.java, SettingsActivity.java, AvatarStage.java, AvatarRig.java and res/values/styles.xml. Source uses Android ARGB AARRGGBB; below are actual color values and design intent.

## Color tokens
| Token | Value |
| --- | --- |
| Root background | #020409 |
| Main gradient stops | #020409, #03060D, #050A14, #091833, #143F78 |
| Gradient fractions | 0, .53, .72, .90, 1 |
| Lower radial glow | #C770D1FF → #703F9AFF → #10104C95 → transparent |
| Primary text | #F3F6FE |
| Body muted | #8797B2 |
| Accent | #62C6FF |
| Main greeting | #8B9CB6 |
| Main headline | #F3F5FA |
| Session status | #80BCEB |
| Connected accent | #8BE6C1 |
| Main nav bar | #0E2544 |
| Generic Material background/system bar | #060B16 |
| Generic Material accent | #79D7FF |
| Settings gradient | #050912, #0B1628, #101D34 |
| Settings card gradient ARGB | #F3152236, #EF0E192B |
| Settings card outline | #263C57 |
| Input surface | #080E1C |
| Input outline | #243955 |
| Glass composer outer ARGB | #25538ECD, #4867B7F3, #805E9DDE |
| Glass composer inner ARGB | #275C9ED4, #604491CC, #925A9FD8 |
| Glass composer outline | #889ECDF4 |
| Settings save gradient | #B4E7FF → #6BC4FF |
| Menu row translucent ARGB | #42355073, outline #374C7096 |
| Failure text | #FFB4A5 |

Use bottom radial glow centered at 48% width, 108% height, radius 40% height, restrained. "Glass" is translucent gradient and thin border simulating glass; not actual universal blur. Avoid heavy bloom, harsh flat neon or black/white default popup. Give translucent panels sufficient dark base for contrast.

## Screen system
- Main: status bar + header icon/wordmark/settings/overflow, flexible stage, greeting, headline, session status and compact control-status indicator, optional action status and caption, optional camera preview only while active, bottom composer and credit.
- Main horizontal padding 23dp, top 12dp, bottom 14dp, plus system bars and IME insets on SDK 35. Brand logo 37dp with 9dp margin; wordmark 19sp and letter spacing .20; settings 44dp, overflow 40dp. Use sans-serif-medium / Android system sans — no custom commercial font used. Headline 28sp, greeting 14sp, status 12sp, caption 15sp. 
- Compose dock 5dp padding, 33dp outer radius/28dp inner, 53dp field and waveform/send, hint "Ask anything…". Caption hidden until nonempty. Keep screen clean and text readable under font scaling. Credits size 9sp in reference; make 11sp minimum for a new accessibility pass.
- Settings: 18dp padding, 22dp dark card radius, 16dp card padding, 13dp inter-card spacing, masked fields, 14dp input radius. Save button 53dp high and 22dp radius, blue gradient. Settings is scrollable. 
- Menu: PopupWindow/ScrollView, 300dp max width and 481dp max height, elevation 18dp, rounded dark rows 54dp with 36dp icon, muted secondary state, green signal dot only for enabled actual state. Useful entries: camera, screen, mic, phone control, wake, stop, settings. No duplicate huge action bars.
- Background access screen and app access: same tint/outline, live status, save + tested preference readback; show real Android role/grant states separately.
- Accessibility: set focus and contentDescription on custom buttons; improve min touch target to 48dp, preserve reading order, Bengali fallback font rendering, test larger font and small screen, confirm keyboard does not cover controls.

## Avatar, logo & motion
- Real asset files: app/src/main/res/drawable-nodpi/myra_avatar.png (1199×1312 model portrait), myra_launcher_art.png, launcher density icons, docs/branding/MYRA_Premium_Logo_512.png. Original design: blue midnight-haired female rendered character, cyan highlights, metallic M monogram. Reference bitmap is animated, not 3D mesh geometry in space.
- AvatarStage uses a design coordinate plane 340×290 fitted to view, fine rounded HUD frame (11,18) to (329,271), left portrait width 219; right instrument center x269 y118 radius37; 24 ticks, two moving arcs, 13 bars, real session labels (WAKE/LIVE/LINKING/SPEAKING/STANDBY). Output waveform derived from observed mic level / mouth energy. 
- AvatarRig uses 72×80 mesh cells, reference original dimensions 1199×1312. Eye blinks in 13.7-second cycle, gaze oscillation, jaw, mouth and hair deformation weights. For replacement portrait, recalibrate coordinates or use a proper licensed rig. PlaybackMeter tracks actual audio PCM mouth shape/energy, animation closes after audio, resets on interruption. No random speech loop. Bob/rotation are subtle. 33ms draw cadence while visible; avoid redrawing when hidden in new implementation.
- Keep avatar inside app only. User explicitly removed home overlay in later MYRA versions. No permission request for draw-over-other-apps.
- New design can choose a different original portrait or true licensed 3D engine (Filament/glTF etc) but requires actual mesh, blendshape/viseme and performance testing; don't misdescribe 2.5D.
