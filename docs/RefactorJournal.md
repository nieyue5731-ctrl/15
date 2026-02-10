# Refactor Journal

## Phase 0: Baseline Analysis

### Original State
- **File**: `index (92).html` - 24,674 lines, single monolithic HTML file
- **Structure**: All CSS (6-7 `<style>` blocks), HTML body, and JS (30+ `<script>` blocks) inlined
- **Issues Identified**: See `RiskRegister.md` for full list

### Dependency Graph Summary
The original file loads code in this order:
1. CSS styles (lines 17-2098) - 4 `:root` blocks, 6+ style sections
2. TU_Defensive IIFE (lines 2101-2518) - Error handling, TypeGuards, SafeMath
3. Utility helpers (lines 2526-2681) - safeGet, clamp, lerp, RingBuffer, ParticlePool, PERF_MONITOR
4. HTML body elements (lines 2685-3134) - Canvas, HUD, overlays, mobile controls
5. Core namespace (lines 3135-3808) - Utils, DOM, Pools, EventUtils, PerfMonitor, TextureCache
6. Boot/Loading (lines 3836-4135) - Loading particles, UI initialization
7. GameSettings (lines 4140-4309) - Settings persistence
8. Toast + FullscreenManager (lines 4314-4406)
9. AudioManager (lines 4409-4529)
10. SaveSystem (lines 4532-4840) - LocalStorage/IDB save/load
11. UX wiring (lines 4845-5313) - UI button event binding
12. Constants (lines 5318-6434) - CONFIG, BLOCK enum, BLOCK_DATA, lookup tables
13. WorldGenerator (lines 6439-8665) - Terrain, caves, biomes, structures
14. ParticleSystem (lines 8670-8784)
15. DroppedItem/Manager (lines 8789-9179)
16. AmbientParticles (lines 9184-9342)
17. Player (lines 9347-9803)
18. TouchController (lines 9808-9992)
19. Renderer (lines 9997-11074) - Sky, world, parallax mountains, glow
20. CraftingSystem (lines 11079-11255)
21. QualityManager (lines 11258-12139)
22. Minimap (lines 12142-12349)
23. InventoryUI (lines 12352-13133)
24. InputManager (lines 13138-13413)
25. UIManager (lines 13418-13506)
26. Game class (lines 13511-16565) - Core loop, init, save/load, interaction
27. Patch layers (lines 16568-24119) - Weather, biomes, structures, worker, postFX, water physics
28. Bootstrap (lines 24443-24473) - `new Game()` + `game.init()`
29. Final patches (lines 24475-24601) - Runtime optimization, _spreadLight
30. Health check (lines 24604-24669)

### Patch Chain Final Versions
| Method | Last Override Location | Notes |
|--------|----------------------|-------|
| `Renderer.renderWorld` | Worker client patch (~22647) | Falls back to original if no worker bitmap |
| `Renderer._getSkyBucket` | Parallax mountains patch (~10158) | Derived from time directly |
| `Game._spreadLight` | Final SpreadLight patch (~24510) | BFS with Uint32Array visited |
| `TouchController.getInput` | Class definition (no override) | Zero-alloc in class |
| `Game.loop` | Class definition (no adaptive substep wrapper) | Substeps handled internally |
| `WorldGenerator.generate` | Worker client patch (~22619) | Delegates to worker, fallback to main |
| `Game._writeTileFast` | Worker sync patch (~22676) | Notifies worker of tile changes |
| `SaveSystem.applyToWorld` | Worker sync patch (~22688) | Syncs diff map to worker |

## Phase 1-2: CSS Extraction & Consolidation

### Changes Made
- Extracted all CSS from 6+ `<style>` blocks into 12 modular CSS files
- Consolidated 4 `:root` blocks into single `css/variables.css`
- Organized by concern: reset, hud, minimap, loading, mobile, crafting, overlays, inventory, effects, responsive, performance
- Removed `!important` where possible via proper specificity (frost-theme rules merged into component files)
- Changed shimmer animation from `left` to `transform: translateX()` for GPU compositing

### Files Created
```
css/variables.css    - All CSS custom properties (consolidated from 4 :root blocks)
css/reset.css        - Reset and base styles
css/hud.css          - HUD elements (stats, hotbar, mining bar, toast, buttons)
css/minimap.css      - Minimap styles
css/loading.css      - Loading screen
css/mobile.css       - Mobile controls (joystick, action buttons, crosshair)
css/crafting.css     - Crafting UI
css/overlays.css     - UX overlays (pause, settings, help)
css/inventory.css    - Inventory UI
css/effects.css      - Ambient particles, weather effects
css/responsive.css   - Responsive breakpoints + is-mobile fallback
css/performance.css  - Low-power mode, reduced-motion, containment
```

## Phase 3-8: JS Modularization

### Changes Made
- Extracted 30+ inline `<script>` blocks into 28 modular JS files
- Preserved exact script loading order in new `index.html`
- Maintained all window.* global exports for backward compatibility
- Kept all patch chains intact (patches-merged.js)

### Files Created
```
js/core/defensive.js       - TU_Defensive IIFE (error handling, TypeGuards, SafeMath)
js/core/utils-compat.js    - safeGet, clamp, lerp, RingBuffer
js/core/namespace.js        - Utils, DOM, Pools, EventUtils, PerfMonitor, TextureCache
js/core/aliases.js          - TU naming aliases
js/core/constants.js        - CONFIG, BLOCK enum, BLOCK_DATA, lookup tables
js/performance/particle-pool.js   - ParticlePool
js/performance/perf-monitor-bridge.js - PERF_MONITOR bridge
js/boot/loading-particles.js - Loading screen particles
js/boot/loading.js          - Loading UI initialization
js/boot/boot.js             - Bootstrap (new Game + init)
js/boot/runtime-patch.js    - Runtime optimization patches
js/boot/health-check.js     - 30s health check timer
js/systems/settings.js      - GameSettings
js/systems/fullscreen.js    - FullscreenManager
js/systems/audio.js         - AudioManager
js/systems/save.js          - SaveSystem
js/systems/quality.js       - QualityManager
js/systems/patches-merged.js - All monkey patches (weather, biomes, structures, worker, postFX)
js/systems/tile-logic-engine.js - TileLogicEngine + water physics
js/engine/game.js           - Game class (core loop, init, interaction)
js/engine/renderer.js       - Renderer + parallax mountains
js/engine/world-generator.js - WorldGenerator + NoiseGenerator
js/engine/lighting.js       - Final _spreadLight patch
js/entities/particle-system.js - ParticleSystem
js/entities/dropped-items.js - DroppedItem + DroppedItemManager
js/entities/ambient-particles.js - AmbientParticles
js/entities/player.js       - Player class
js/input/touch-controller.js - TouchController
js/input/input-manager.js   - InputManager
js/ui/toast.js              - Toast
js/ui/crafting-ui.js        - CraftingSystem
js/ui/minimap.js            - Minimap
js/ui/inventory-ui.js       - InventoryUI
js/ui/ui-manager.js         - UIManager
js/ui/ui-helpers.js         - UI helper functions
js/ui/ux-overlays.js        - wireUXUI, applyInfoHintText
```

## Phase 9: HTML Validity & Accessibility

### Changes Made
- Fixed script placement: all `<script>` tags are now either in `<head>` or at end of `<body>`
- No scripts between `</head>` and `<body>`
- Added `role="progressbar"` and `aria-*` attributes to loading screen
- Added `aria-live="polite"` to toast container
- Maintained all existing `aria-label`, `aria-hidden`, and `role` attributes
- Added proper `<meta>` tags
