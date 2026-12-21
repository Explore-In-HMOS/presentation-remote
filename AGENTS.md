# PresentationRemote

Watch remote for a slide show running in a companion phone app. The watch finds the connected phone with Wear Engine, checks that the phone app is installed, asks whether a presentation is open, then shows "current / total" with previous, next and close buttons. Only the watch half is in this repo. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, no navigation stack |
| SDK | HarmonyOS target 5.1.1(19), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | Wear Engine (`@kit.WearEngine` `wearEngine` device and P2P clients), ArkTS (`@kit.ArkTS` `util` text encoder and decoder) |
| Permissions | None declared |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/`.

| Path | Role |
|---|---|
| `ets/util/Engine.ets` | All Wear Engine logic: device lookup, app check, message receiver, commands, message parsing; `@Observed` UI state |
| `ets/pages/Index.ets` | Shows `Splash` until `engine.initialized`, then the remote or an "open the phone app" hint |
| `ets/components/Splash.ets` | Calls `engine.init()`, shows the loading spinner or the error with a retry button |
| `ets/model/Presentation.ets` | `{ total, current }` |
| `module.json5` | `wearEngineRemoteAppNameList` metadata |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `bundleName` (empty) | `ets/util/Engine.ets` | Bundle or package name of the phone app |
| `fingerprint` (empty) | `ets/util/Engine.ets` | Signing fingerprint of the phone app |
| `wearEngineRemoteAppNameList` (empty) | `module.json5` metadata | Same phone app name |

- You need a phone app that speaks the protocol below, installed and running on the phone connected to the watch. It is not included.
- With the placeholders empty the app stays on the splash screen with an error.

## How the watch and phone talk

| Direction | Payload (UTF-8 text) | Meaning |
|---|---|---|
| Watch to phone | `hasPresentation` | Sent once after `init()`; asks for the current state |
| Watch to phone | `previous`, `next`, `close` | Button commands |
| Phone to watch | `0 {"total":10,"current":3}` | Message code, one space, JSON; code 0 is `WEM.presentation`. JSON `null` returns the watch to the hint screen |

- The watch never changes `current` itself: the counter moves only when the phone sends a new state after a command.
- `init()` runs in order: `setDevice` (first connected device), `checkApp`, `setReceiver`, `askPresentation`. Each step needs the previous one, and retry continues from the missing step.
- To add a phone message, add a value to the `WEM` enum and a branch in `parseMessage`; the enum order is the wire code.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch connected to a phone that has the companion app. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Keep the placeholders empty in commits; never commit real bundle names or fingerprints.
- Keep Wear Engine calls in `Engine.ets`; the UI only reads its state and calls `sendCommand`.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The catalog index note stays at the top of `README.md`, above the title.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
