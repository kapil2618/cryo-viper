# Cryo Viper

Supersonic 3D fighter jet flight game built with Three.js & custom GLSL shaders:
- Hard-surface stealth jet with real cockpit, panels, vents & articulated nozzles
- Afterburner shader with stacked Mach shock diamonds
- Displaced glacier walls & solid subsurface-scattered ice shelf biome
- Cyberpunk 2077-inspired megacity highway biome with moving traffic & skybridges
- Mirrored neon harbor with live planar water reflections & sequential power-on
- Volumetric storm clouds (fly through and above them up to 165m altitude!)
- Branching lightning, GPU blizzard particles & layered camera shake
- Auto-enabled touch controls on phones + full keyboard support on desktop

## Get the Android APK from GitHub

1. Create a new repository on GitHub and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Cryo Viper v2.0"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
2. Open the repository on GitHub → click the **Actions** tab → open **Build Android APK**.
3. Wait ~2–3 minutes for the green checkmark.
4. Scroll to **Artifacts** and download **`cryo-viper-debug-apk`**.
5. Unzip it on your phone and install `app-debug.apk` (allow "Install from unknown sources").

## Controls
- **Desktop**: `WASD` / `Arrows` fly · `Space` fire · `Shift`/`F` afterburner · `C` camera · `Esc`/`P` pause · `M` mute
- **Android**: Left virtual thumbstick · `FIRE` / `BOOST` / `CAM` / `II` buttons
