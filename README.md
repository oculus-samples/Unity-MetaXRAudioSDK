# LICENSES

The Unity-MetaXRAudioSDK repository including all packages and SDKs, is released under the Oculus SDK License.  You may obtain a copy of the SDK License at https://developers.meta.com/horizon/licenses/oculussdk/

Helicopter audio samples are sourced from https://github.com/viktorphoenix/fieldrecordings-ccby4.  The License for the helicopter audio samples can be found in the third-party folder.

# Repository Content

An overview for using Meta's Presence Platform Audio SDK in Unity can be found [here](https://developer.oculus.com/documentation/unity/meta-xr-audio-sdk-unity-req-setup/). Each project in this repository contains a **Main** scene that can be used in playmode to run through the various audio feature experiences. It's suggested to use Oculus Link when in the Unity Editor. Instructions for using Oculus Link can be found [here](https://developer.oculus.com/documentation/unity/unity-link/).

* [**MetaXRAudioSDK**](./MetaXRAudioSDK/) - This Unity project uses the [Unity Package Manager (UPM)](https://docs.unity3d.com/Manual/Packages.html) friendly version of [Meta's Presence Platform SDKs](https://developers.facebook.com/blog/post/2023/04/25/presence-platform-overview/).

# Project Compilation

## Prerequisites
The projects in this repository can be be compiled and installed onto Developer Mode Enabled Quest devices. Instructions for enabling developer mode on your Quest device can be found [here](https://developer.oculus.com/documentation/native/android/mobile-device-setup/#enable-developer-mode).

## Building
Unity documentation for building Android applications can be found [here](https://docs.unity3d.com/Manual/android-BuildProcess.html). Instructions for building projects in this repository are provided below:

1. Open the project of interest in a Unity Editor.

1. Open the [**Build Settings**](https://docs.unity3d.com/Manual/BuildSettings.html) window via the Unity Editor toolbar (**File -> Build Settings**).

1. Select the **Android** platform in the [**Build Settings**](https://docs.unity3d.com/Manual/BuildSettings.html) window and press **Build** to compile an Android APK.

    ![image Unity Build Settings - Android](./Resources/UnityBuildSettingsAndroid.jpg)


## Running
1. Install the compiled apk to your Quest device with [adb](https://developer.android.com/tools/adb):
    ````
    adb install path/to/your/apk/MetaXRAudioSDK.apk
    ````

1. Open the application through your Quest device's App Library. The application will likely be listed under the **Unknown Sources** section.

## Meta VR AI tooling

This repo provides Meta VR AI tooling through `AGENTS.md`, `.mcp.json`, `.cursor/rules/`, and client-specific instruction files. Use the `metavr` MCP server and Meta VR skill set; install the **Meta VR extension** for VS Code/Cursor separately.

Full toolchain (including Unity skills and per-client install instructions): <https://github.com/meta-quest/agentic-tools>

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The project MCP entries in `.mcp.json`, `.cursor/mcp.json` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files. An `opencode.jsonc` containing only `instructions` does not define an MCP server entry.

For a local native override, change only an existing `metavr` entry and preserve other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
