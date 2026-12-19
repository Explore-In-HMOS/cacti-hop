# Cacti Hop

Smart watch endless runner in the style of the offline dinosaur game: tap to start and to jump, hop over small, large and double cacti while the speed rises, with a score, a speed boost and flash every 100 points, drifting clouds and a session high score. Everything is drawn on one `Canvas`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`SplashPage`, `CactusRunPage`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`Canvas`, `CanvasRenderingContext2D`), Crypto Architecture Kit (random gaps and clouds), Ability Kit, Core File Kit (backup extension), Performance Analysis Kit |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; pushes `SplashPage`; back press on either page calls `terminateApp` |
| `entry/src/main/ets/pages/SplashPage.ets` | 2 s splash, then clears the stack and opens `CactusRunPage` |
| `entry/src/main/ets/pages/CactusRunPage.ets` | Game loop (`setInterval` every `FRAME_INTERVAL` = 16 ms), obstacle movement and spawning, hit test, scene rendering, tap handling |
| `entry/src/main/ets/services/GameEngine.ets` | Dino physics (jump velocity, gravity), speed, score, milestones, clouds, obstacle factory, `doRandBySync` |
| `entry/src/main/ets/components/DinoComponent.ets`, `CactusComponent.ets` | Plain classes that draw the dino and cacti on the canvas context (not ArkUI components) |
| `entry/src/main/ets/models/GameModels.ets` | `GameState`, `Obstacle`, `Cloud` types |
| `entry/src/main/ets/utils/GameConstants.ets` | Canvas size 234x236, ground, dino size, physics, speed range 2 to 14, obstacle gaps and sizes |
| `entry/src/main/ets/services/NavigationService.ets` | `@ObservedV2` singleton holding the `NavPathStack` |
| `entry/src/main/ets/utils/GlobalContext.ets` | Singleton meant to hold the ability context for `terminateSelf` |

## How the game loop works

- `onTap` starts a new run when not playing, otherwise jumps. `startLoop` resets obstacles and runs `engine.update`, `updateCactuses`, `checkHit` and `renderScene` each tick; a hit calls `engine.gameOver` and stops the interval. `aboutToDisappear` stops the loop too.
- Obstacles live in `CactusRunPage.obstacles`, not in `GameEngine.obstacles`; the engine's `spawnObstacle` returns a new array. The next gap is random between `MIN_OBSTACLE_GAP` and `MAX_OBSTACLE_GAP`.
- The hit box in `checkHit` repeats the dino size (22x26) as literals; keep it in sync with `DINO_WIDTH`/`DINO_HEIGHT`.
- `highScore` is a field of `GameEngine`; it is not persisted and resets when the page is recreated.
- `GlobalContext.saveContext` is never called, so `terminateApp` finds no context and the back gesture is swallowed without closing the app.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK 6.0.1(21)); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Tune gameplay in `GameConstants.ets`, not with literals in the page.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
