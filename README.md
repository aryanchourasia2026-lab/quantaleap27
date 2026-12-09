# VANGUARD 3D
### Tactical Stress-Buster Edition

**Vanguard 3D** is a browser-based, third-person / first-person 3D arena experience built with Three.js. The project combines a procedural outdoor environment, operator selection, weapon switching, wave-based encounters, environmental interaction, and a configurable rendering pipeline in a single HTML application.

> **Project build:** `p2c1.html`  
> **Runtime:** Modern desktop browser with WebGL support  
> **Architecture:** Single-page application; HTML, CSS, and JavaScript are packaged in one file

---

## Project Overview

Vanguard 3D is designed as a self-contained game prototype that can be launched directly from a browser without a local build system. Its focus is on responsive movement, readable environmental spaces, adjustable camera perspectives, and performance settings that can be changed while playing.

### Core Features

- **3D world:** Rolling meadow terrain, roads and paths, enterable houses, watchtowers, forest areas, and open fields.
- **Environment themes:** Sunny Meadow, Golden Sunset, Blossom Dusk, and Haunted Night.
- **Operator selection:** Four selectable operator profiles with different gameplay attributes.
- **Camera modes:** Smooth third-person and first-person views.
- **Equipment system:** Four selectable in-game weapon types, ammunition tracking, reload flow, aiming overlays, and contextual reticles.
- **Wave encounters:** Enemy waves, score tracking, a kill feed, and match telemetry.
- **World interaction:** House doors, extendable watchtower ladders, breakable props, pickups, and environmental cover.
- **Movement systems:** Walking, sprinting, crouching, jumping, ladder climbing, collision handling, and terrain-following movement.
- **Visual feedback:** Hit markers, directional hit indicators, projectile-trail effects, sparks, footprints, and a minimap.
- **Audio:** Synthesized browser audio for game events, movement, interactions, and ambient atmosphere.
- **Performance options:** Performance, Balanced, and Ultra graphics presets.
- **Player feedback:** In-game feedback form with local browser storage and CSV export.
- **Match telemetry:** Match summary and downloadable CSV statistics.

---

## Getting Started

### Requirements

- A modern desktop browser such as Google Chrome, Microsoft Edge, or Firefox.
- WebGL support enabled in the browser.
- An internet connection when launching the game, because the page loads external libraries, styles, and fonts from CDNs.
- Keyboard and mouse for the current control scheme.



No Node.js installation, package manager, bundler, or compilation step is required for this single-file build.

---

## Controls Reference

All gameplay, camera, environment, and menu controls are consolidated below.

| Category | Action | Input | Behaviour / Notes |
|---|---|---|---|
| Movement | Move forward / backward | `W` / `S` or `↑` / `↓` | Move relative to the current camera-facing direction. Near a watchtower ladder, `W` and `S` are also used to climb. |
| Movement | Strafe left / right | `A` / `D` or `←` / `→` | Move laterally. |
| Movement | Jump / dismount ladder | `Space` | Jumps while grounded; exits an active ladder climb. |
| Movement | Crouch | `C` | Toggles crouch stance. Sprinting forward can automatically return the operator to standing when permitted by stamina state. |
| Movement | Sprint (hold) | `Left Shift` or `Right Shift` | Hold while moving forward. Sprint is unavailable while aiming, crouched, or exhausted. |
| Movement | Sprint (toggle) | `Z` or the **Sprint** HUD button | Toggles sprint intent; forward movement is still required. Stamina drains during sprint and recovers when not sprinting. |
| Camera | Look / rotate view | Mouse movement | Click the game view to request pointer lock. Drag-look is used as a fallback when pointer lock is unavailable. |
| Camera | First-person / third-person | `V` | Toggles between `1P` and `3P` camera modes. Third-person is the default. |
| Equipment | Select equipment slot 1–4 | `1` / `2` / `3` / `4` | Selects the corresponding in-game equipment slot. |
| Equipment | Cycle equipment | Mouse wheel | Scroll down for the next slot; scroll up for the previous slot. |
| Equipment | Fire | Left mouse button | Fires the currently selected in-game weapon. Hold for automatic-fire weapons; tap for single-fire weapons. |
| Equipment | Aim / optic | Hold right mouse button | Enters the aiming state. Dedicated optic overlays are available for the assault-rifle and sniper slots. |
| Equipment | Reload | `R` | Starts the reload sequence when reserve ammunition is available. |
| Interaction | Interact with nearby object | `E` | Opens/closes a nearby house door or extends/stows a nearby watchtower ladder, depending on proximity. |
| Environment | Cycle sky / lighting theme | `B` | Cycles Sunny Meadow, Golden Sunset, Blossom Dusk, and Haunted Night. |
| Environment | Toggle torch | `F` | Turns the camera-associated torch on or off; most useful in Haunted Night. |
| Gameplay Options | Toggle aim assist | `T` or the **Aim Assist** HUD/menu button | Enables or disables the in-game aim-assist feature. |
| Gameplay Options | Toggle Zen Stress-Buster mode | `N` or the **Mode** HUD/menu button | Toggles the relaxed, invulnerability-oriented mode. |
| Graphics | Cycle graphics preset | `G` or the **GFX** HUD/menu button | Cycles Performance, Balanced, and Ultra presets. |
| Match | Pause / open pause menu | `Esc` | Pauses an active match and opens the menu overlay. |
| Match | Start / resume | **DEPLOY INTO ARENA** / **RESUME MATCH** button | Starts or resumes the current match. |
| Match | Restart | **Restart Match** button | Resets player state, ammunition, match telemetry, and the first wave. |
| Menu | Select operator | Operator cards in the start menu | Selects one of the four available operator profiles before or between matches. |
| Menu | Change camera, environment, graphics, mode, or aim assist | Corresponding menu buttons | Provides the same settings available through the keyboard shortcuts and HUD buttons. |
| Menu | Export match statistics | **Download Match CSV** button | Downloads the current match summary as a CSV file. |
| Feedback | Open / close feedback panel | **Player Feedback & Admin** / **Close** buttons | Opens or closes the player feedback interface. |
| Feedback | Submit feedback | Feedback form controls | Saves a rating, category, optional callsign, and message in this browser's local storage. |
| Feedback | Admin review / export | **Admin Only View**, unlock, and **Export Feedback CSV** controls | Displays locally stored feedback after the client-side password check; exports feedback entries as CSV. |

---

## Gameplay Systems

### Movement and Traversal

The player controller supports directional movement, strafing, sprint stamina, crouching, jumping, terrain height sampling, collision resolution, and watchtower ladder traversal. The default camera is third-person, with first-person available through the camera toggle.

### Environment and Level Design

The world is assembled procedurally at runtime. The current build includes:

- 11 enterable houses.
- 4 watchtowers with ladder access.
- A rolling terrain surface with flattened placement areas around important structures.
- Instanced grass and wheat vegetation.
- A multi-species forest.
- Roads, fields, perimeter boundaries, breakable props, and environmental cover.

### Encounters and Feedback

The encounter loop advances through waves. The HUD tracks the current wave, active hostiles, kills, score, health, armor, stamina, ammunition, and frame rate. Visual feedback includes reticles, an aiming overlay, a hit marker, directional incoming-hit feedback, projectile trails, and impact sparks.

### Environment Themes

The available themes are **Sunny Meadow**, **Golden Sunset**, **Blossom Dusk**, and **Haunted Night**. Haunted Night applies low-light scene settings, atmospheric fog, a vignette, star visibility, ambient horror audio cues, and the torch toggle.

---

## Technical Implementation

- **Rendering:** Three.js `r128` using `WebGLRenderer` with antialiasing and a high-performance power preference.
- **Styling:** Tailwind CSS loaded from its CDN, with custom CSS for the HUD and overlays.
- **Typography:** Inter and JetBrains Mono web fonts.
- **Procedural assets:** Canvas-generated and cached textures for terrain, brick, wood, concrete, and props.
- **Vegetation:** Instanced mesh rendering for grass and wheat, plus grouped tree meshes.
- **Terrain:** A procedural height function, subdivided ground geometry, and flattened pads for structures.
- **Collision:** Axis-aligned and rotated box helpers, walkable surfaces, and terrain-aware movement.
- **Camera:** Third-person spring smoothing, first-person camera placement, pointer-lock mouse look, and aiming FOV changes.
- **Audio:** Web Audio API synthesis; no separate audio asset folder is required.
- **Persistence:** `localStorage` is used for player feedback entries in the current browser profile.
- **Exports:** Browser-generated CSV downloads for match telemetry and feedback records.

### Graphics Presets

The graphics selector cycles through three presets:

- **Performance:** Lower render pixel ratio, disabled real-time shadows, and smaller transient-effect limits.
- **Balanced:** Mid-range pixel ratio and shadow quality.
- **Ultra:** Higher pixel ratio, higher shadow-map resolution, and larger transient-effect limits.

The current source initializes with the **Balanced** preset. Actual frame rate depends on browser, GPU, display resolution, and scene load.

---

## Project Structure

The game is packaged as a single HTML file. Its main internal sections are organized as follows:

- **HTML / HUD:** Game canvas host, minimap, status panels, prompts, menus, feedback modal, and overlays.
- **`SoundEngine`:** Web Audio API sound generation for game events and ambience.
- **`TextureFactory`:** Cached procedural texture creation.
- **Configuration:** Graphics presets, operator definitions, equipment definitions, and sky themes.
- **`FeedbackVault`:** Local feedback storage, admin view, and feedback CSV export.
- **`VanguardGame`:** Scene initialization, world building, player and enemy updates, collision, camera, UI bindings, match flow, and telemetry export.

---

## Data, Privacy, and Deployment Notes

- Player feedback is stored in the browser's `localStorage` under the key `vanguard3d_player_feedback_v1`. It is not sent to a server by this build.
- Match telemetry is downloaded locally as a CSV file when requested.
- The current admin check is implemented in client-side JavaScript and the password value is present in the HTML source. **This is not secure authentication.** Anyone with access to the file or browser developer tools can inspect or bypass a client-side check.
- Before any public deployment, remove sensitive data from the client, replace the client-side admin gate with server-side authentication and authorization, and store feedback on a properly secured backend if centralized review is required.
- The page loads Three.js, Tailwind CSS, and Google Fonts from external CDNs. A network connection is therefore required unless those dependencies are separately self-hosted.

---

## Troubleshooting

**The 3D scene does not appear**  
Confirm that WebGL is enabled and that the browser can load the Three.js CDN script. Check the browser console for blocked scripts or WebGL initialization errors.

**The mouse does not control the camera**  
Click inside the game canvas to request pointer lock. If pointer lock is unavailable, use the drag-look fallback supported by the page.

**There is no audio**  
Start the match or interact with the game first. Browsers commonly require a user gesture before allowing Web Audio playback. Also check the browser tab's mute state and system volume.

**Performance is low**  
Switch to the Performance preset with `G` or the GFX HUD/menu button. Close other GPU-intensive browser tabs and reduce the browser window size if needed.

**Feedback is missing on another device or browser**  
Feedback entries are stored locally in the current browser profile. They are not synchronized across devices or browsers.

---

## Development Notes

This is a single-file prototype intended to be easy to run, inspect, and iterate on. For a larger production project, consider separating configuration, world generation, player input, movement, combat simulation, UI, persistence, and audio into modules; adding automated regression tests; and moving authentication and shared data persistence to a backend.

When making changes, preserve the current control bindings in the **Controls Reference** section and verify keyboard, mouse, camera, ladder, audio, and graphics-preset behaviour in the target browser.

---

## Credits and Dependencies

- **Three.js r128** — 3D rendering engine, loaded from cdnjs.
- **Tailwind CSS** — utility-first styling, loaded from its CDN.
- **Inter / JetBrains Mono** — typography, loaded from Google Fonts.

The game source and gameplay implementation are contained in `p2c1.html`.
