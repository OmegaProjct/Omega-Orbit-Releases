# Changelog

## [0.10.8] - 2026-12-22

#### Added
- **Remove all pauses in the Converter (Audio)**: The Audio category in the Converter now includes a "Remove all pauses" tool. It detects silent stretches across the entire audio file and trims them using configurable threshold, minimum pause duration, and speech padding while leaving the original untouched.
- **Re-trigger and resume pause trimming in Audio settings**: Directly in Audio settings, you can now pick an existing saved recording (MP3, WAV, FLAC) to scan for long silent pauses and open the familiar before/after trim report. Pending or interrupted trim offers are persisted across restarts so you can reopen or discard them with a single click.
- **Clearer logging for silence trimming**: Start, completion, and errors during silence analysis and trimming are now recorded in the session log, making interrupted runs easy to diagnose.

## [0.10.7] - 2026-12-12

#### Added
- **Separate audio sources for screen and camera recording**: In Video settings, you can now configure and mix up to 10 independent audio sources (microphones, Windows outputs/GoXLR, and individual applications) directly inside the "Screen" tab and the "Camera" tab.
- **Audio source setup in the Setup Wizard**: The Onboarding steps for Screen Recording and Camera now also let you configure up to 10 audio sources each, and the final summary displays both counts separately.

#### Fixed
- **Removed dark rectangular overlay on the wheel's camera prompt**: Opening the camera prompt before starting a screen recording no longer places a dark rectangular backdrop across the desktop.

## [0.10.6] - 2026-12-11

#### Added
- **Save and open folders in quick-access Files**: In addition to individual files, you can now pick, save, and directly open entire folders in Windows Explorer from the Files menu. Dedicated File and Folder browse buttons are available in both Settings under "Files & Documents" and the wheel's plus menu, and pasted folder paths are detected automatically.

## [0.10.5] - 2026-11-29

#### Added
- **Interactive Setup Wizard (Onboarding)**: On fresh installs or updates, a 10-step wizard guides you through shortcuts, wheel controls, core plugins, audio and video setup (including live camera preview), quick-launch items, Radio, Converter, and updates. You can reopen it anytime under "General → Setup Wizard" or snooze it until the next launch when closing.
- **Modular plugin introductions**: Newly introduced or enabled plugins (such as Converter) now show a compact highlight card summarizing their key features after launch.
- **Configurable camera prompt before screen recording**: In the screen-recording preflight dialog, you can check "Remember choice" to skip asking every time; you can switch back to "Always ask before recording" anytime in Video settings.

## [0.10.4] - 2026-11-27

#### Added
- **Unlimited audio recordings with live encoding (MP3, FLAC & WAV)**: Audio recordings are no longer capped at 4 GB or a few hours. MP3 and the new lossless FLAC option are encoded live while recording so stopping saves immediately without long conversion waits; WAV now also supports recordings beyond 4 GB.
- **Silence trimming with a before/after report**: When a longer audio recording captures extended silence, Omega Orbit safely saves the full file first and then offers a clear report showing the uncut duration, how much silence can be removed, and the resulting length. Choose between instant trailing-silence trimming or shortening all long pauses — saved as a copy by default or replacing the original on request (toggleable in Audio settings).
- **Silent reminders for active audio recordings**: Configure a reminder interval in Audio settings (Off, every 30, 60, or 120 minutes). Windows notifications arrive completely silently so notification chimes never bleed into your recording, and clicking the notification opens Omega Orbit right away.
- **Low disk space protection during long recordings**: Displays a one-time silent warning when free disk space drops below 10 GB and automatically stops and saves the recording cleanly before the drive runs full (below 500 MB free).

#### Changed
- **MP3 as the default format for new installations**: Fresh installations default to compact, crash-safe live MP3; existing user settings remain untouched, and you can freely switch between MP3, FLAC, and WAV at any time.

#### Fixed
- **Silent warnings during active audio recordings**: System warnings shown while an audio recording is running are now displayed silently so Windows alert sounds are not accidentally recorded.

## [0.10.3] - 2026-11-25

#### Fixed
- **No misleading warning after a successful video recording**: Completing and saving a recording normally no longer displays a recovery-path warning dialog. For single recordings with source cleanup enabled, temporary source files are cleaned up silently; if saving fails or is cancelled, the recovery notice is still shown.
- **Clear message when the camera preview cannot start**: When a camera (including virtual cameras such as NVIDIA Broadcast) rejects the selected resolution or frame rate or is busy, Omega Orbit now displays a clear, concise message instead of raw internal driver log lines.

## [0.10.2] - 2026-11-19

#### Added
- **Shrink or split to target size (Audio & Video)**: The Converter workspace now includes a target-size tool for both audio and video where you enter a desired file size in megabytes. If lowering quality down to your chosen minimum cannot fit everything into a single file, Omega Orbit automatically splits it into even parts within your target size; you can also choose split-only in original quality or shrink-only into a single file.
- **Automatic file handover into Tools**: Dropping a file onto the Converter wheel and opening "Tools" now jumps straight to the matching category with that file preloaded.

#### Fixed
- **Clean application shutdown without lingering background process**: Exiting Omega Orbit (especially after automatically saving an active recording) now terminates the background process cleanly so Converter, Tools, and Radio remain available on the next launch.
- **Localized runtime errors & visible feedback for "Tools"**: Converter runtime errors now appear in plain localized language instead of raw English messages in the German UI, and failures when opening the Tools window display an explicit notice instead of failing silently.

## [0.10.1] - 2026-11-14

#### Added
- **In-wheel folders & drag-and-drop editing**: Create folders for Apps, Bookmarks, and Files directly from the wheel's plus menu. A new "Edit" button below Plus/Minus — or holding any tile or folder — toggles wiggle mode, letting you drag tiles into folders, drop onto "Back" to move out, stack tiles onto each other to name a new folder, and switch pages while dragging.
- **Customizable wheel icon & label sizes**: Dedicated icon and font size sliders with presets (70% to 180%) and a live preview under "Appearance & Wheel Size"; shrinking the wheel diameter automatically scales down oversized icons and labels to fit cleanly.
- **3-tier start-page layout & redesigned layout editor**: Assign Apps, Bookmarks, and Files to Page 1, keep them strictly on follow-up pages without creeping onto Page 1, or keep them in submenus. The circular preview editor now supports direct mouse dragging, free placement of "Close" on Page 1, locking tiles to slots, and hiding unused tiles.
- **Game launcher discovery in App Search**: Installed games from Steam, Epic Games, GOG Galaxy, Ubisoft Connect, and Windows Store/Xbox as well as game shortcuts appear directly in App Search and launch straight from the wheel.
- **Configurable always-on-top behavior**: A new "Keep wheel always on top" option under "Behavior & Controls" lets the wheel yield behind screenshots and other applications by default whenever Omega Orbit loses focus.

#### Changed
- **Larger default wheel tiles & custom Converter icon**: Wheel icons and labels are larger and easier to read by default, and the Converter uses a dedicated custom icon everywhere without the extra subtitle underneath its tile.
- **Smarter App Search ranking & paging display**: Exact program matches (such as Steam itself) rank ahead of individual games in App Search, and the center hub reliably shows page numbers across multi-page Apps, Bookmarks, and Files views.

#### Fixed
- **Authentic game & shortcut icons**: Games and desktop shortcuts show their real program icons instead of generic file icons or launcher placeholders, and previously cached generic icons repair automatically.
- **File pickers & screenshots stay visible**: Native file selection dialogs (in both the wheel and Converter) and screenshot overlays stay usable in front of the wheel without prematurely closing the wheel when triggered in release-key mode.
- **Safe folder removal & exit protection**: Deleting a folder in the wheel moves its entries safely back to the top level instead of losing them, and exiting Omega Orbit respects active conversions.

## [0.10.0] - 2026-11-13

#### Added
- **Converter plugin**: New standalone plugin for local video, audio, and image conversion directly inside the Orbit wheel — completely offline on your computer.
- **54 tools workspace**: Dedicated workspace window with tools for trimming, resizing, compressing, watermarking, merging and splitting videos, audio processing, image optimization, PDF/Office document conversion with OCR text recognition (German and English), and archives.
- **Direct archive fallback in the wheel**: Files without a direct conversion target can be packed directly in the wheel as ZIP, 7-Zip, or (when WinRAR is installed) RAR archives, paired with a clear hint below the wheel.
- **Configurable target formats**: Enable or hide offered video, audio, and image target formats individually under "Plugins → Converter".
- **Automatic GPU & platform acceleration**: H.264 video conversions automatically use available hardware encoders (NVIDIA NVENC, Intel Quick Sync, AMD AMF), and AAC audio uses Windows Media Foundation — each with automatic CPU fallback when needed.

#### Changed
- **Organized wheel layout & paging**: Standard controls sit together at the top of the converter wheel (Close, Back, Cancel, Tools) while target formats sit at the bottom and paginate cleanly according to your tile limit (`4`, `6`, or `8`).
- **Circular drop target & automatic reset**: The center drop zone fills the circular hub and automatically clears loaded files after completion, cancellation, or leaving the converter view.
- **Rainbow ring progress**: Active conversions display status and measured progress directly along the wheel's rainbow border while keeping active recordings and app updates protected.

## [0.9.1] - 2026-11-10

#### Changed
- **Satellite mode default**: The radio player and station finder now dock as satellites to the Orbit wheel with visual connection bridges by default after installation.
- **Free desktop movement**: When satellite mode is disabled, the radio player and station finder can be freely positioned anywhere across displays via their top drag handle without being rigidly pulled by the wheel.

#### Fixed
- **Missing connection bridge**: Radio player and station finder no longer open at rigid offsets without bridges; they now dock cleanly or move freely.
- **Station finder drag handle**: Station finder keeps its top drag handle active in free move mode for easy positioning.

## [0.9.0] - 2026-11-10

#### Added
- **Radio plugin**: New standalone feature plugin for internet radio directly within the Orbit wheel.
- **Station search & preview**: Search stations worldwide by name, genre, country, or popularity with instant audio preview.
- **Favorites in the wheel**: Add favorite stations to your personal station wheel and play them directly with one click.
- **Satellite player**: Compact radio player that docks smoothly to the Orbit wheel, orbits around it via drag, or detaches freely onto the desktop.
- **Timeshift buffer**: Up to 3 minutes of buffer to rewind, skip forward, or jump back to LIVE at any moment.
- **Track recognition & export**: Detects songs from stream metadata and exports complete tracks losslessly with a single click.
- **Radio recording**: Record full radio sessions and save them as original stream format, MP3, WAV, or FLAC.
- **Dedicated audio output device**: Route radio playback to a separate audio device (such as a GoXLR Music channel or dedicated headphones) without affecting system audio.
- **Mouse wheel volume control**: Hover and scroll over the volume slider to adjust volume in 10% steps (or fine 2% steps with Shift).
- **Reactive beat pulse**: Optional rainbow edge pulsing in sync with music rhythm on the player frame.
- **Detailed session logs**: Comprehensive diagnostic log viewer in Settings with colored counter badges for Info, Warnings, and Errors.

#### Changed
- **Recording safety**: Stopping and saving recordings now succeeds gracefully even if individual audio input devices fail unexpectedly.
- **Safe file replacement**: Target recording replacements use atomic staging copies to prevent file loss on full disks.
- **Log privacy redaction**: Personal user paths and sensitive credentials are automatically redacted across all diagnostic logs.

#### Fixed
- **Satellite movement lag**: Radio player and station finder satellites now track wheel movements smoothly without delay.
- **Station finder window sizing**: Station finder opens reliably in fixed bounds without accidental window resizing.
- **Play/pause button toggle**: Play/pause button updates its icon and state instantly when paused or resumed.
- **Radio player height**: The player dynamically expands when opening the track history, ensuring all bottom controls remain accessible.

## [0.8.15] - 2026-11-08

#### Added
- **Video recording**: Screen, camera and overlay recordings are now available. System audio, microphone and additional devices or apps can be recorded together.
- **Large camera preview**: Camera settings can be edited in a large preview. Switch directly between the overlay in screen recordings and a camera-only view.
- **Record with or without camera**: Before starting a screen recording from the wheel, choose whether the camera should be included. The choice also applies to Settings.
- **Compact number fields**: Camera position, size, framing and synchronization can be adjusted precisely with number fields and plus/minus buttons. Holding a button repeats the change.

#### Changed
- **Reorganized video settings**: Clear sections for screen, audio, quality, format, save location and camera. Cleaner cards, better contrast and more readable text.
- **Camera overlay**: Position, scale and trim the camera freely, and display it as a rectangle, rounded rectangle, circle or custom PNG mask.
- **Separate display sizes**: The size in the screen overlay and in the camera-only preview can be adjusted independently.
- **Camera synchronization**: Camera latency in the overlay is compensated automatically so the camera image and voice stay together.

#### Fixed
- **Audio and video start in sync**: Screen, camera and audio recordings now start together; audio no longer runs ahead.
- **Camera overlay appeared late**: The camera image in the overlay is compensated for the measured delay.
- **Camera preview stuttered**: Duplicate preview connections were removed; the preview runs more reliably.
- **Large camera view jumped**: No scrolling or resizing when switching between overlay and camera-only view.
- **Camera trim and mask**: Trimming no longer changes the mask; the camera image is cropped before the mask is applied.

## [0.8.14] - 2026-11-06

#### Added
- **Cleaner sidebar**: Settings are now grouped into "Wheel & General" and "Content". Each group can be expanded or collapsed independently, and several can stay open at once.
- **Direct jumps**: Clicking a sidebar item immediately opens the matching settings page or section.
- **Fitting window width**: The settings window automatically adjusts its width so all tabs stay visible — no manual resizing or horizontal scrolling.

#### Changed
- **Wheel layout under "Wheel & General"**: Tile arrangement now lives under "Wheel & General → Wheel Layout" instead of Plugins.
- **Plugins as a single entry**: The sidebar now only shows "Plugins". Plugin Management, Audio & Sources, and Video & Recordings are arranged as tabs inside the Plugins page.
- **Faster App Starter**: Opening the App Starter no longer freezes the application; installed apps are scanned in the background.

#### Fixed
- **Unnecessary sidebar gap**: The Plugins entry now sits directly below "Help & Logs" instead of being pushed to the bottom edge.

#### Removed
- **Wheel capacity notice**: The explanatory box in the App Starter was removed; the page now starts directly with the configured apps.

## [0.8.13] - 2026-11-06

#### Added
- **Plugin management**: Features such as audio recording can be enabled or disabled in Settings. The new “Plugins” section sits at the bottom of the sidebar, with the related feature settings directly below.
- **Custom wheel layout**: Reorder tiles and distribute them across the pages of the Orbit wheel. “Reset to default” restores the previous arrangement.

#### Changed
- **Recording as a standalone feature**: Audio recording is now organized as a plugin and can be managed independently. Video recording is prepared for a later version but disabled by default in 0.8.13.
- **Tidier settings**: The Plugins section is at the end of Settings; its feature tabs only appear while the corresponding feature is enabled.

#### Fixed
- **Empty recording tile**: When both audio and video recording are disabled, the recording tile is removed from the wheel instead of remaining as an empty entry.

## [0.8.11] - 2026-11-04

#### Added
- **Trim camera edges**: Remove the left, right, top and bottom edges separately without enlarging the remaining image.

#### Changed
- **Organized camera settings**: Camera selection is available only in the Camera tab; appearance, trimming, display and satellite options are grouped in collapsible sections.
- **Consistent recording icon**: A red dot and white REC identify recording regardless of recording mode. Built-in icons now use colors.

#### Fixed
- **Display selection**: Small rounding differences in screen dimensions no longer prevent matching the selected monitor.

## [0.8.10] - 2026-11-04

#### Added
- **Multiple audio sources for video recordings**: Select and mix up to 20 devices and apps, each with its own volume.
- **Audio format options**: Choose MP3 bitrate, sample rate and channels; WAV additionally supports 16-bit and 24-bit audio.
- **Mouse pointer capture**: Turn mouse pointer capture on or off for screen recordings.

#### Changed
- **Clearer help and update settings**: Feedback and support are now under Help and Logs. Update settings and status are arranged vertically.
- **Recording settings**: Audio and video recordings have separate save locations and relevant format settings.

#### Fixed
- **Mouse pointer during screen recordings**: Screen capture uses a different method intended to prevent cursor flicker while preserving the pointer in the recording.
- **Camera preview**: Camera access errors are displayed and the preview can be retried.
- **Folder picker**: The dialog opens at the configured recording folder.

## [0.8.8] - 2026-11-03

#### Changed
- **Organized recording settings**: Sources, Audio, Video, Formats, Save Locations and Camera now have dedicated tabs.
- **Separate recording folders**: Audio and video recordings can use separate save locations. The existing folder is initially retained for both.

#### Fixed
- **Camera preview restored**: The live preview is visible again in camera settings and is released when leaving the Camera tab.
- **Camera satellite shown only when needed**: The satellite appears only during an active or paused camera recording, or a screen recording with a camera, when satellite display is enabled.
- **Move Orbit right up to the taskbar**: The visible wheel and an active camera satellite can be moved directly to the taskbar without covering it.

## [0.8.7] - 2026-11-03

#### Changed
- **Movable Notification and Alert Windows**: Error and status dialogs can now be freely dragged across screens and multiple monitors using the mouse.
- **Safe Video Conversion & Source Retention**: When converting MKV recordings to MP4, the original file is strictly verified before deletion and safely retained if any stream discrepancies are detected.
- **Reliable Update Checksum Verification**: The built-in updater resolves and verifies installer checksums even more reliably, ensuring that corrupted or incomplete downloads are safely blocked.

#### Fixed
- **Camera Device Conflicts Between Preview and Recording**: The settings camera preview and the satellite camera blob can now run alongside video recording without "camera busy" errors.
- **Protection Against In-Recording Camera Switches**: Switching the active camera in settings is safely locked while a recording is in progress, preventing capture interruptions.
- **Audio in Video Recordings**: Audio handling when starting and stopping video recordings has been stabilized.
- **Segment Retention on Unexpected Capture Errors**: If a video recording process is interrupted unexpectedly, all intact recorded video segments are safely preserved on disk.

## [0.8.6] - 2026-11-03

#### Added
- **H.265 / HEVC Video Encoders**: Added support for modern hardware-accelerated H.265 / HEVC encoding (NVIDIA NVENC, Intel Quick Sync, AMD AMF) and CPU encoding for smaller file sizes at identical visual quality.
- **Camera Zoom and Pan Framing**: Smoothly zoom in on the camera image and adjust horizontal and vertical pan offsets in video settings to frame the shot exactly as desired.
- **Adjustable Camera Blob Size and Position**: Dedicated sliders in video settings allow fine-tuning of the camera blob size and placement angle around the wheel.

#### Changed
- **Click-Through in Transparent Window Areas**: The transparent desktop space outside the visible wheel and camera bubble now passes mouse clicks directly through to underlying windows and the desktop.
- **Clean Settings Window Docking**: The Orbit wheel now docks to the settings window with an exact 16-pixel visual gap without empty space.
- **Expanded Alert Dialogs**: Error and status alerts are now presented in an enlarged, scrollable dialog across the full screen overlay.

#### Fixed
- **Persistent Camera Display Resolved**: The camera preview at the wheel rim now only appears during active camera recordings and automatically dismisses when stopped.
- **Live Video Feed in Camera Blob**: During recordings, the camera blob displays the live camera stream instead of a static recording placeholder.
- **16:9 Camera Clipping at 3 O'Clock and 9 O'Clock**: Rectangular camera bubbles at 0° and 180° angles are no longer clipped by window borders.
- **Buffer Overflows and Recording Aborts**: Resolved audio buffer overflows and unexpected recording interruptions during simultaneous webcam and desktop capture.
- **Restoring Collapsed Wheel**: Re-opening the wheel via the global shortcut or system tray now reliably restores the wheel even when previously collapsed.

## [0.8.5] - 2026-11-03

#### Fixed
- **Build and Release Pipeline Stabilization**: Fixed an automated packaging issue so that all 0.8.4 improvements (orbital camera blob, webcam hardware exclusivity, and window focus stabilization) are reliably delivered via the built-in updater.

## [0.8.4] - 2026-11-02

#### Added
- **Orbital Camera Blob on the Orbit Wheel**: The live camera preview now docks directly onto the Orbit wheel and can be freely rotated 360° around the wheel using mouse drag-and-drop.
- **Customizable Camera Shapes (16:9 or Circle)**: The camera blob can be switched between a widescreen 16:9 rounded rectangle and a compact circular shape.
- **Wheel Collapse Mode**: Clicking "Close" collapses the main Orbit wheel while keeping only the camera preview floating on the desktop.
- **Hide Camera Blob in Screen Recordings**: When "Hide Orbit from screen recordings" is enabled, the docked camera preview is also invisible in the recorded output.

#### Fixed
- **Recording Aborts with Camera and Screen Capture**: Resolved camera device exclusivity conflicts ("Device in use") and subsequent FFmpeg terminations (SIGTERM) when starting recordings.
- **Window Shifting with Discord and Spotify**: Maximized application windows now keep their full screen size and position instead of being de-maximized and shifted 10% downwards and sideways.

## [0.8.3] - 2026-11-02

#### Added
- **Hide Orbit from Screen Recordings**: Option in video settings to make the Orbit wheel invisible during screen captures so it does not appear in recorded videos.
- **Floating Live Camera Preview**: Option to display your own webcam feed as a floating bubble directly on the desktop during recordings.
- **Camera Zoom and Crop (100% – 300%)**: Zoom slider in video settings to smoothly crop and focus the camera frame (e.g. tightly on the face).
- **Drag & Drop Camera Positioning**: The camera overlay position can now be adjusted directly via mouse drag-and-drop in the settings preview.
- **Direct MP4 Recording**: When MP4 is selected, recordings are written directly to MP4 without an intermediate MKV and without leftover duplicate files.

#### Fixed
- **Camera Buffer Overflow Under Load**: Resolved capture interruptions caused by real-time buffer overflows during combined webcam and screen recordings.
- **Audio/Video Lip Sync in Recordings**: Audio and video now remain strictly synchronized even under CPU spikes or dropped frames.
- **Spotify & Discord Window Focus**: Minimized windows now reliably stay open in the foreground when brought up from the Orbit wheel instead of immediately closing.
- **Windows Permission Prompts (UAC)**: Administrator permission prompts no longer crash screen recordings; capture pauses safely and resumes automatically.
- **Source Deletion After Remuxing**: When configured, the original MKV source file is now reliably removed after a successful and verified MP4 remux.

## [0.8.2] - 2026-11-02

#### Added
- **Bring running apps to the foreground**: Clicking an already running application on the Orbit wheel (such as Spotify or Discord) now immediately restores and focuses its existing window instead of launching a duplicate instance.

#### Changed
- **Always hide wheel on app launch**: Launching an application from the Orbit wheel now hides the wheel across all close modes, including when "Stay open" is active.

#### Fixed
- **Missing app icons in the app launcher**: Fixed missing icons for Microsoft Store apps (such as Spotify), Squirrel apps (such as Discord), Steam games, and Windows system tools.

## [0.8.1] - 2026-11-02

#### Added
- **Recording settings on the wheel**: A new tile in the recording menu opens the video and recording settings directly in the right section.
- **Expanded video options**: Added more resolutions (4K UHD, 1440p QHD, 480p SD) and frame rates (24 FPS, 120 FPS) along with clear explanations for encoders and quality presets.

#### Changed
- **Integrated alert dialogs**: Recording alerts and error messages now appear as a movable dialog directly in front of the Orbit wheel instead of hidden system message boxes.

#### Fixed
- **Screen and camera recording startup**: Fixed recording aborts when capturing across multiple displays, while the camera preview is active, or with slower-initializing cameras.
- **Automatic camera selection**: Starting a camera recording without a prior selection now automatically uses the first available camera.

## [0.8.0] - 2026-11-02

- Screen and webcam recording: Capture displays and windows directly from the Orbit wheel in sync with system audio and microphone.
- Smart camera overlay: Add a picture-in-picture webcam with circular, rounded, or custom mask shapes into your recordings.
- Hardware-accelerated video: Automatic detection and use of NVIDIA NVENC, Intel QuickSync, and AMD AMF for smooth 1080p recording at 60 FPS.
- Lossless MP4 remuxing: Safely repack robust MKV captures into MP4 immediately after recording or manually in settings.
- Visual progress ring: The rainbow border along the Orbit wheel displays real-time progress while remuxing or converting.

## [0.7.1] - 2026-11-02

- Made the shortcut for opening the Orbit wheel configurable in settings.
- Fixed the layout of release notes in the update window.

## [0.7.0] - 2026-11-02

- Smart app catalog on the wheel: Clicking the plus icon in the apps menu now opens a searchable catalog of all installed Windows programs to quickly add apps with their authentic icons.
- Reliable launch of protected Windows tools: Task Manager and system utilities now launch cleanly from the wheel without permission errors.
- Improved file display: Longer filenames wrap cleanly onto two lines, hover tooltips show the complete path, and files automatically display the authentic icon of their default application (e.g. media player for videos).
- Full usability during recordings: Apps, files, and bookmarks can now be managed on the wheel even while an audio recording is active.
- Window dragging during saving: The Orbit wheel can now be grabbed and moved by its center hub even while converting or saving a recording.
- Fixed notification and error banners being clipped at the bottom window edge.

## [0.6.1] - 2026-11-01

- Fixed the layout when quickly adding files and apps.
- Improved the jiggle animation and remove button in edit mode.

## [0.6.0] - 2026-11-01

- Dedicated sections for Bookmarks and Files: Alongside apps, you can now manage web bookmarks and files directly on the Orbit wheel and in settings, opening in your default browser or associated application.
- Quick in-wheel management: Plus and minus controls in the wheel center allow fast item creation (including one-click paste from clipboard) or removal using an iOS-style jiggle edit mode.
- Corrected app icons: Resolved authentic icons for Brave and the Windows Task Manager.

## [0.5.9] - 2026-11-01

- Enhanced download stats on the wheel: The center hub now shows real-time download speed, estimated remaining time, and transferred data volume alongside the percentage.

## [0.5.8] - 2026-11-01

- Connected Orbit wheel tiles without gaps and smoothed transitions between descriptions.
- Improved feedback submission and privacy in diagnostic logs.
- Fixed restarting an update download after cancellation.
- Improved the app launcher for scripts.

## [0.5.7] - 2026-11-01

- Stabilized wheel dragging under Windows scaling.
- Made update downloads and feedback submission more reliable.
- Improved app launch error reporting and added changelogs to the app.

## [0.5.6] - 2026-11-01

- Show download progress on the wheel after closing the update window.
- Added automatic update checks when opening the wheel and in the background.

## [0.5.5] - 2026-11-01

- Improved wheel dragging, docking and transitions between displays.
- Made the app launcher in settings easier to navigate.

## [0.5.4] - 2026-11-01

- Added original Windows application icons to the app launcher.
- Improved update notifications and interaction between the wheel and settings.

## [0.5.3] - 2026-11-01

- Added paging from the wheel center, app renaming and more display options.

## [0.5.2] - 2026-11-01

- Added and improved wheel dragging, positioning and app file selection.

## [0.5.1] - 2026-11-01

- Fixed an app launcher startup error.

## [0.5.0] - 2026-11-01

- Added the app launcher, multiple wheel pages and configurable tile counts.
- Added session logs and a feedback section.

## [0.4.2] - 2026-11-01

- Added the new Omega Orbit icon for the application and notification area.

## [0.4.1] - 2026-11-01

- Show download, conversion and saving progress on the edge of the Orbit wheel.

## [0.4.0] - 2026-11-01

- Open the new update window directly from the Orbit wheel.
- Improved the display of release notes during and after downloads.
- Improved the update section in settings.

## [0.3.0] - 2026-11-01

- Show progress while converting and saving recordings.
- Fixed an error when stopping a recording more than once.
- Check for and download updates directly from the Orbit wheel.
- Made audio settings easier to navigate and added help and a log.
- Fixed a Windows startup issue.

## [0.2.0] - 2026-11-01

- Open the Orbit wheel at the mouse pointer with a keyboard shortcut.
- Record audio from several sources at once into a single file.
- Choose WAV or MP3 in audio settings or directly from the audio wheel.
- Find saved recordings in Explorer from the audio wheel.
- Configure the recording folder, language, wheel size and Windows startup.
- Download and install updates directly in Omega Orbit.
