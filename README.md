# SMAPI Launcher (Googleless Fork)

A stripped-down, Google-free fork of the [SMAPI Android Launcher](https://github.com/NRTnarathip/SMAPI-Android-Launcher). 

If you are running a Huawei device, a custom ROM without Google Play Services, or just prefer to sideload, this is for you. No Play Store required. No Google framework dependencies.

## What's different here?

This fork is currently synced with upstream **v2.1.1** but introduces a few specific changes:

| Feature | Upstream v2 | This Fork |
| :--- | :--- | :--- |
| **Google Dependencies** | Play Store only | Stripped. Works with sideloaded APKs (Huawei, etc.) |
| **Game Source** | Play Store validation | Provide your own Stardew Valley APK (paid/unpaid) |
| **UI** | Material 3 (Play Store links) | Removed "Download from Store" buttons, updated instructions |
| **CI / Build** | Local build / proprietary DLLs | Fully automated via GitHub Actions using `DummyValley` stubs |
| **LibPatcher** | Hardcoded .NET version | Auto-detects installed .NET runtime version |

## Installation

1. Grab the latest `.apk` from the [Actions](https://github.com/jzrxl/SMAPILoader-Googleless/actions) tab (look for the `Built-APK` artifact, download the `-Signed.apk`).
2. Install it on your device.
3. Make sure you have the Stardew Valley APK saved somewhere on your phone.
4. Open the launcher, point it to your game APK, let it patch, and play.

## Building it yourself

Don't build it locally unless you really want to. The repository is set up to build automatically via GitHub Actions. 

If you do want to run it locally, you'll need:
- .NET 9 SDK
- Android workload installed (`dotnet workload install android`)

Run the patcher first, then publish:

`dotnet run --project LibPatcher silent patch`

`dotnet publish ./Launcher/Launcher.csproj -c Release -f net9.0-android`

## Credits

- **[NRTnarathip](https://github.com/NRTnarathip)** - Upstream v2 architecture and UI.
- **[IvanKr08](https://github.com/IvanKr08)** - Original Googleless patch logic.
- **[jzrxl](https://github.com/jzrxl)** - v2 migration, CI fixes, and Googleless maintenance.

*License: GPL-3.0 (inherited from upstream).*