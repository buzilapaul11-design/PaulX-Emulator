# PaulX Emulator

PaulX is a Windows launcher and control panel for Android Virtual Devices managed by Android Studio. It uses the official Android SDK emulator and Google Play system image; it is not HONOR firmware or a BlueStacks clone.

## Requirements

- Android Studio with Android Emulator, Platform-Tools, and a Google Play system image installed.
- Hardware virtualization enabled in BIOS/UEFI and the required Windows virtualization features or Android Emulator Hypervisor Driver for normal performance.
- Restart Windows after enabling Windows virtualization features.

## Features

- Lists and launches AVDs through the installed Android SDK.
- Keeps an existing HONOR Pad X9 AVD and its data when the create flow is used; offers an Android Studio path for other profiles.
- Maximizes the desktop window and provides a reversible larger-Android-UI control that changes display density without changing resolution.
- Offers a confirmed fresh-setup action that wipes the selected AVD's user data and starts Android's native first-time setup wizard.
- Supports Google sign-in through Android's own setup/account screens, automatic-sync on/off controls, and a fresh-setup choice for optional Google apps.
- Includes a local audio/video player in PaulX and the Android emulator. It uses the built-in browser decoder, streams host-selected files without copying them to the AVD, and adds no third-party player dependencies.
- Shows an advisory when a 4K video is detected; playback depends on the host GPU and codec, and does not change the AVD display resolution.
- Opens the Android system browser for web pages and PDFs without installing a second browser; ad and safe-browsing behavior depends on that browser's built-in protections.
- Adds a light GameHub for installed Android games, plus per-launch CPU-core and GPU/OpenGL mode choices.
- Offers optional Vulkan feature enablement when supported by the host GPU; an AVD does not emulate a physical NPU.
- Includes an opt-in experimental software CPU mode for hosts without VT-x. Android Emulator documents this TCG mode as unsupported; it can be extremely slow or fail to boot, and uses SwiftShader graphics.
- Provides shortcuts to official AI websites and YouTube; these use the system browser and do not inject automation into those services.
- Provides Home, Back, Recents, Settings, Play Store, language, Wi-Fi, account, accessibility, display, privacy, theme, device information, rotation, volume, and APK install controls using ADB.
- Displays an unofficial HONOR-inspired PaulX boot splash while Android boots, then opens the Android home screen after startup. The Google Play image does not include HONOR/MagicOS firmware.
- Includes InternetPro as a separate Windows Chromium/Electron browser with tabs, workspaces, bookmarks, private tabs, PDF viewing, downloads, themes, and a basic built-in ad/tracker filter.
- InternetPro's PaulAIx tutor offers general Q&A, homework explanations, step-by-step math help, and test practice through a user-configured OpenAI-compatible endpoint. Only the submitted prompt is sent; webpage content is not read automatically.
- InternetPro's local password vault is encrypted with Windows secure storage; cloud sync is not configured. The AI API key is also stored with Windows secure storage.
- InternetPro can load user-selected unpacked extensions with a permission warning. Chromium extension compatibility is partial; the built-in filter is not a guarantee against every ad or tracker.

## Development

```powershell
npm install
npm run electron:dev
```

Run InternetPro during development:

```powershell
npm run internetpro
```

Build the Windows installer with:

```powershell
npm run dist
```

Build the separate InternetPro installer with:

```powershell
npm run internetpro:dist
```
