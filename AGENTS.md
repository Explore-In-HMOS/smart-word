# Smart Word

HarmonyOS smart watch vocabulary app: five sets ("Day 1" to "Day 5") of five English words with Turkish meanings, a swipe card per word with the meaning blurred until tapped, and notifications that point back to the app. The words are fixed in the code. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder, `ArcList` and `ArcSwiper` |
| SDK | HarmonyOS 5.1.0(18) compatible, no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | Notification Kit, Ability Kit (`wantAgent`), ArkData (`preferences`), Basic Services Kit, ArkUI, Performance Analysis Kit |
| Permissions | None; notifications are enabled through the system prompt in `EntryAbility.ets` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Start screen and `Navigation` host; tap the image to open the list |
| `entry/src/main/ets/pages/HomePage.ets` | Day list; days above `enabledIndex` are disabled |
| `entry/src/main/ets/pages/WordsPage.ets` | Word cards; the last card has "No, Continue" and "Next Day" |
| `entry/src/main/ets/service/NotificationService.ets` | Plain notification and one with a `wantAgent` action button |
| `entry/src/main/ets/service/NavigationService.ets` | Singleton `NavPathStack` |
| `entry/src/main/ets/model/StorageManager.ets` | Preferences helper, one file per value |
| `entry/src/main/ets/utils/Constants.ets` | Word sets and storage keys |

## Before it runs

- `bundleName` in `NotificationService.ets` is `com.hmosdemos.smartword`, but the app is `com.hmosdemos.wearable.smartword`. Make them equal, or tapping the notification cannot open the app.

## How days work

- "Next Day" in `WordsPage` increases the stored `dayIdx`. No date is read: a day does not change by itself, and no notification is scheduled.
- `HomePage` restores `dayIdx` and sends the "words are ready" notification in `onPageShow`. It is shown inside a `NavDestination`, where ArkUI does not call that page callback; use `NavDestination.onShown` or `aboutToAppear` to make both work.
- To add words, extend `dayData` in `Constants.ets`; keep ids unique.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep word data in `utils/Constants.ets` and UI texts in `string.json`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
