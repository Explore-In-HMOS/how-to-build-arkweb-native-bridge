# How To Build Arkweb Native Bridge

Smart wearable (HarmonyOS watch) codelab for two-way messaging between a bundled H5 page in an ArkWeb `Web` component and native ArkTS. The single screen loads `rawfile/index.html`, a health tile. After the page loads, native code opens a message-port channel (`createWebMessagePorts` + `postMessage('__init_port__', ...)`) and pushes simulated heart rate (number) and a label with steps (string) every second; the page fetches on-demand snapshots from `wearable://sensor`, answered by a native `WebSchemeHandler`; a self-test sends string, number, JSON, ArrayBuffer and Error values to native, which replies with `ack:` messages. All sensor values come from `MockSensorService`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; H5 page in plain HTML/JS |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkWeb (`webview.WebviewController`, `WebMessagePort`, `WebMessageExt`, `WebSchemeHandler`, `customizeSchemes`), ArkTS (`util`), Basic Services Kit |
| Permissions | None |
| Tested on | Huawei Watch 5, wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/BridgeDemo.ets` | Entry page (`main_pages.json`): registers the scheme, hosts `Web`, opens the port in `onPageEnd`, 1 s push timer, typed inbound summary, `teardown()` |
| `entry/src/main/ets/services/SchemeHandlerFactory.ets` | `createWearableSchemeHandler()`: serves JSON for URLs containing `/sensor`, error response otherwise |
| `entry/src/main/ets/services/MockSensorService.ets` | Simulated heart rate, steps, label, JSON snapshot |
| `entry/src/main/ets/model/BridgeMessage.ets` | Payload kinds and message types |
| `entry/src/main/resources/rawfile/index.html` | H5 UI: receives the port, renders values, `fetch('wearable://sensor?ts=...')`, typed self-test, bridge indicator |

## How the bridge works

- `customizeSchemes([{ schemeName: 'wearable', isSupportCORS: true, isSupportFetch: true }])` must run before any `Web` component is created; it is guarded by a static flag in `aboutToAppear`.
- `setWebSchemeHandler('wearable', ...)` is set in `onControllerAttached`; `teardown()` clears it, closes the native port and stops the timer. Keep the scheme name identical in ArkTS and `index.html`.
- The page accepts the port only from a message whose data is `__init_port__`; native keeps `ports[1]`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). Debug the H5 side with `webview.WebviewController.setWebDebuggingAccess(true)` and DevTools if needed.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the sample offline: no remote URLs in `index.html`, no network permission.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
