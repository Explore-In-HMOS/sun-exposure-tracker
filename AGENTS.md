# SunExposureTracker

Single-page smart wearable (HarmonyOS watch) app that reads the ambient light and ambient temperature sensors once per second, rates the sun exposure as Low, Medium, High or "AVOID SUN" from lux and temperature thresholds, and shows it on a gauge (0–60,000 lux) with a risk color. High and extreme risk trigger a 1-second vibration, at most once every 5 seconds. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, MVVM (`@Observed` view model held in `@State`) |
| SDK | compatible 5.1.0(18), no target set (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor.on` for `AMBIENT_LIGHT` and `AMBIENT_TEMPERATURE`, `vibrator`), Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Gauge, risk label, lux and temperature readouts; starts sensors in `aboutToAppear`, stops them in `aboutToDisappear` |
| `entry/src/main/ets/viewmodel/SunExposureViewModel.ets` | Sensor subscriptions, `calculateRisk` thresholds, warning vibration |
| `entry/src/main/resources/base/media/sun_alert.svg` | Icon shown at extreme risk |

## Risk rules

| Level | Condition (checked top-down) |
|---|---|
| AVOID SUN | lux > 50,000, or lux > 30,000 and temp > 35 °C |
| High | lux > 30,000, or lux > 10,000 and temp > 30 °C |
| Medium | lux > 5,000 or temp > 28 °C |
| Low | otherwise |

- `ambientTemp` starts at 45 °C, so on a device without an ambient temperature sensor the rating never falls below Medium.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync.
2. Signing: `signingConfigs` is empty; use automatic signing or a profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Sensor values need a physical watch: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Turn sensors off with `sensor.off` when the page goes away.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
