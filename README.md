# Cryo Viper

Supersonic 3D fighter jet flight game built with Three.js and custom GLSL shaders:
- Hard-surface stealth jet with real cockpit, panel textures, vents & 12-petal articulated nozzles
- Afterburner shader with stacked Mach shock diamonds
- Displaced 168m glacier canyon walls & solid subsurface-scattered ice shelf biome
- Cyberpunk 2077-inspired megacity highway biome with moving traffic & holographic skybridges
- Mirrored neon harbor with live planar water reflections & sequential power-on
- Volumetric storm clouds — fly through and above them up to **165m altitude**
- Branching lightning, GPU blizzard particles & layered camera shake
- Auto-enabled touch controls on Android phones + full keyboard support on desktop

**Repository:** <https://github.com/kapil2618/cryo-viper>

## Download the Android APK

The native Android project is generated automatically in CI using **Capacitor 6** (no committed `android/` folder needed):

1. Open the [**Actions** tab](https://github.com/kapil2618/cryo-viper/actions) on GitHub.
2. Click the latest green **Build Android APK** run (or click **Run workflow** to trigger a fresh build).
3. Scroll to **Artifacts** and download **`cryo-viper-debug-apk`**.
4. Unzip it on your phone and install `app-debug.apk` (allow "Install from unknown sources").

## Play Locally / Update

- **Game Vibes / Desktop Browser:** Open `index.html` directly (Three.js is bundled locally in `three.min.js`, so it works fully offline).
- **Push Updates (triggers a new APK build automatically):**
  ```bash
  git add .
  git commit -m "Describe your change"
  git push origin main
  ```

## Controls
- **Desktop:** `WASD` / `Arrows` fly · `Space` fire · `Shift` / `F` afterburner · `C` camera (`Chase` / `Tail` / `Cockpit`) · `Esc` / `P` pause · `M` mute · `?` help
- **Android:** Left virtual thumbstick · `FIRE` / `BOOST` / `CAM` / `II` buttons

## CI Notes
- Uses Node.js 20, Java 17 (Temurin), and Capacitor 6 on `ubuntu-latest`.
- `cache: 'gradle'` is intentionally omitted in `actions/setup-java` because the `android/` directory and Gradle wrapper are generated dynamically by `npx cap add android`.
