# How to build split layout suite

HarmonyOS smart watch codelab for ArkUI split containers on a round screen. A home menu lists two demos that open full screen: `ColumnSplit` ("Vitals", heart rate over steps with a draggable horizontal divider) and `RowSplit` ("Compare", today's and yesterday's steps and calories side by side with a draggable vertical divider). A `SideBarContainer` in overlay mode hosts a settings drawer with 24-hour and metric-unit toggles, opened from a floating button on every page. All values are static sample data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (no route map file) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`); hvigor model 6.1.1 |
| Kits | ArkUI only (`ColumnSplit`, `RowSplit`, `SideBarContainer`, `Navigation`) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_split_layout_suite` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `SideBarContainer` root, `Navigation` home menu (`demos` list, routes `column` and `row`), `demoPage` destination with frame ring, title and back button, drawer toggle button |
| `entry/src/main/ets/view/VitalsColumnSplit.ets` | `ColumnSplit` with two 42% panels, `resizeable(true)`, divider margins |
| `entry/src/main/ets/view/CompareRowSplit.ets` | `RowSplit` with two 47% panels, `resizeable(true)` |
| `entry/src/main/ets/view/SettingsDrawer.ets` | Drawer content: two `Toggle`s bound with `@Link`, Close |
| `entry/src/main/ets/model/HealthData.ets` | `HealthStore` static values; `tiles()` is not used |
| `entry/src/main/ets/model/Theme.ets` | Colors and card radius |

## Gotchas

- Keep the sum of panel sizes and divider margins under 100% of the split container, or the divider stops being draggable (comment in `VitalsColumnSplit.ets`).
- `showSideBar` is driven by `showSettings` and synced back in `onChange`; the built-in control button is hidden.
- The two settings toggles only change state in `Index`; no view reads `use24Hour` or `metricUnits` yet.
- To add a demo, add an entry to `demos` and a branch in `demoPage` and `componentName`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a round watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Colors come from `Theme`; keep new views on it.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
