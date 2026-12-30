# Clone Breakout: Overcovert — Engine Edition

A new, modular Three.js r160 WebGL2 lane runner. This is a playable foundation, not a port of the unavailable original HTML. No original assets or save schema were supplied. No external assets are required at runtime after building.

## Run

Install Node.js 20+, then `npm install`, `npm run dev`. Open the local URL shown. `npm run build` outputs `dist/`; `npm run preview` serves it. For GitHub Pages, set Vite `base` to your repository path or `./` before building (a relative base is configured). Publish the contents of `dist/` to a static host. Do not open index.html using file://. WebGL2 is required.

## Controls

Arrow keys / A,D: lanes; up/W/space: jump; down/S: slide; B: boost (5 gold); X: punch pose. On touch use buttons or swipe on the scene. One free revive per run. Gold and best distance persist locally. A crash ends the run unless revived. Menu supports JSON save export/import. Six biomes rotate every 400 m; each unlocks on entry.

## Architecture

```
index.html -> src/main.js (shell, fixed-step accumulator, renderer, HUD)
  core.js      input queue, fixed dt, simulation, swept checks, save
  world.js     20m corridor modules, instanced geometry, biome materials
  actors.js    Subject #009 articulated rig, sockets, two-link IK, crowd
  animation.js procedural clip blending and punch overlay
  traffic.js   decorative patrol drones (not collision-authoritative)
  effects.js   particle pool, ballistic debris, light shafts, contact shadow
  protocol.js exposure/fog grading and biome helper
  style.css    responsive shell
  docs/SYSTEMS_MATRIX.md
```

## Save migration

The key is `ov_v5`. This implementation uses `files`, `gold`, `bestDist`, `biomes`, `passives`, `gear`, `subject`. Unknown top-level fields are preserved on load and save, but the original field names and semantics have not been verified. Back up the original JSON before importing; localStorage is scoped to origin and protocol. Export the original save from its original origin, inspect its actual fields and map them explicitly in `load()` before importing. Do not assume this is a lossless migration of nested catalog data. Gear/passives are stored but the full original shop and customization catalog are not implemented. Imports replace matching fields; keep a backup.

## Verification

1. Start a run; test all three lanes, jump low barriers and slide under high barriers. Check gold, near misses, boost and revive.
2. Check keyboard and touch on a real Android browser. Test background/resume and blocked storage. Save, reload, export and import a backup.
3. Cross 400m boundaries to check biome changes and unlocks. Verify best distance on results.
4. Test lowFx first, then balanced/ultra. Use browser performance tools for frame time, GPU load and memory. Target 16.7ms/frame for 60fps or 33.3ms for 30fps; measure on device. FPS is exposed in the HUD element's title (desktop inspector). No performance guarantee is made.
5. Check console and WebGL context on each device. LowFx avoids post-processing render targets, but WebGL2 initialization is still required. No software 2D fallback is provided.

## Scope

See SYSTEMS_MATRIX for implemented equivalents and gaps. Real motion-capture data, true SSR/SSAO, LUT textures, full traffic avoidance, high-poly baked texture assets, complete gear customization and a full rigid-body solver are not included. Procedural animation and visual approximations are not substitutes for those production assets. No original save compatibility or on-device FPS has been certified.

## WebGL fallback
If WebGL2 initialization fails, a simplified 2D canvas renderer uses the same simulation and controls. It does not render the 3D rig or effects. Context loss after startup is not automatically recovered.

## Brief-aligned gameplay update

The menu now includes an equipment shop with purchasable passives and cosmetic toggles. Jump supports double jump (triple with passive), with short input buffers; Blackout Pulse reverses lane controls. Five protocol names rotate every 250 m for six seconds; Zero-G changes gravity and Overdrive increases speed. Other breach types currently provide event cues rather than unique hazard patterns. Gold buys a temporary boost; shield, magnet, plasma, speed and revive passives have simplified effects. The cosmetic models are basic procedural geometry. Save fields are a new compatible-key schema, not verified original-field compatibility.

Run `node tests/smoke.mjs` for simulation checks. Browser and device testing remains required. The original v5.4 HTML was not supplied in this update; the existing engine ZIP was used as the base.

## Android packaging

Install Node.js 20, JDK 17, Android Studio and Android SDK (SDK 34). From this directory:

```sh
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
# Or, with ANDROID_HOME configured:
cd android
./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`. On Windows use `gradlew.bat assembleDebug`. For GitHub, run the **Android debug APK** workflow manually; download the artifact from Actions. For subsequent web changes run `npm run build && npx cap sync android` before rebuilding. Debug APK is not a Play Store release. No CDN is needed at runtime. First npm install and Android SDK/Gradle downloads require internet.

## Asset pipeline and quality

See `public/assets/README.md` for optional GLB naming and `src/asset-rig.js` for the loader. Enable it only after adding licensed assets. The default character and animation are procedural, not actual mocap. `src/quality.js` adds contact shadows and light shafts for balanced/ultra; lowFx skips them. The 2D fallback remains available when WebGL2 initialization fails. No screen-space ray tracing or full post-processing is implemented. The included project is a foundation, not a complete production art package.

## Verification

Run `npm test` for simulation smoke tests and `npm run build` for the web bundle. On Android, check all three quality settings, touch controls, save persistence after restart, offline launch and WebView console warnings. Test each breach with both mirror orientations and maximum speed; current tests do not prove reachability or zero warnings on a device. Original v5.4 save compatibility is not verified without its source.

## Production polish update

The latest source adds a manifest-based Subject #009 GLB/GLTF + JSON animation pipeline, seven clip states (`run`, `idle`, `jump`, `dj`, `slide`, `crash`, `punch`), root-motion lock, crossfades and procedural fallback; crowd distance LOD and telegraphed traffic avoidance; balanced/ultra screen-space post-processing, PBR texture LODs, biome reflections/contact darkening and light shafts; and pooled fixed-step shard physics with angular damping, contacts, sleeping and recycling. See [`docs/PRODUCTION_POLISH.md`](docs/PRODUCTION_POLISH.md) for changed paths and the APK verification runbook.

**Asset status:** The loader and manifest are included, but the repository does not contain licensed mocap clips or a Subject #009 GLB. Add them using the exact names and skeleton/socket requirements in [`public/assets/README.md`](public/assets/README.md). Until then, the procedural character/animation remains the offline fallback; real mocap playback is not claimed.

**Quality tiers:** `lowFx` skips the post-processing composer and uses low-resolution local PBR textures. `balanced` and `ultra` lazily enable the screen-space pass, dynamic contact shadows, depth-tested/faded shafts and higher texture LOD. The screen-space reflection is a screen-sampled floor approximation, not ray-traced SSR.

Run `npm test` for the original simulation smoke test and the new production-policy checks. Run `npm run build` after `npm install` to validate the Vite bundle. Android Gradle build and physical-device FPS/WebGL warning checks must still be run using the runbook; they were not verifiable in this offline build environment.

## Visual polish pass

See [`docs/VISUAL_POLISH_QA.md`](docs/VISUAL_POLISH_QA.md) for the exact shader/material/camera changes, six biome palette tokens, tier budgets, and before/after QA checklist. The pass keeps `ov_v5`, `LW=2.2`, `L=20`, swept collisions, Capacitor `webDir: dist`, and the direct-render `lowFx` fallback intact.

Run `npm test` for simulation and production checks. Then run `npm install` and `npm run build` to create the Android web bundle. The build was not executable in the current packaging environment because dependency installation timed out and Vite was therefore unavailable; do not treat the JavaScript/test pass as an Android APK build.
