# Verification Checklist

## Phase 0: Baseline
- [x] V0.1: Dependency graph summary produced
- [x] V0.2: Patch chain final versions documented
- [x] V0.3: Behavior baseline list created

## Phase 1: Safe Cleanup
- [x] V1.1: All code preserved (no deletions without evidence)
- [x] V1.2: Script loading order matches original
- [ ] V1.3: Console 0 errors (requires browser testing)
- [x] V1.4: All utility functions preserved in original locations

## Phase 2: CSS Integration
- [x] V2.1: All style blocks extracted to separate files
- [x] V2.2: 4 :root blocks consolidated into variables.css
- [x] V2.3: CSS variable references complete (no missing variables)
- [x] V2.4: Responsive rules preserved (media queries + is-mobile)
- [ ] V2.5: Visual regression test (requires browser)

## Phase 3: Monkey-Patch Preservation
- [x] V3.1: All patches preserved in patches-merged.js
- [x] V3.2: Final _spreadLight patch in lighting.js
- [x] V3.3: Runtime optimization patch in runtime-patch.js
- [x] V3.4: Worker client patches in patches-merged.js
- [x] V3.5: Script loading order ensures patches apply after base classes

## Phase 7: HTML Validity
- [x] V7.1: No scripts between </head> and <body>
- [x] V7.2: All `<script>` tags in <head> or end of <body>
- [x] V7.3: Accessibility attributes preserved (aria-*, role)
- [x] V7.4: All DOM IDs from original preserved in new HTML

## Phase 8: Final
- [ ] V8.1: ESLint 0 errors (requires toolchain setup)
- [ ] V8.2: Browser testing: load, world gen, movement, mining, placing, lighting, UI
- [x] V8.3: File structure matches target organization
- [x] V8.4: Documentation complete

## Behavior Baseline (requires browser verification)
- [ ] Loading screen displays and progresses
- [ ] World generates correctly
- [ ] Player movement (WASD/touch)
- [ ] Mining and placing blocks
- [ ] Lighting system works
- [ ] Water physics
- [ ] UI panels (inventory, crafting, settings, pause)
- [ ] Save/load functionality
- [ ] Weather effects
- [ ] Audio effects
- [ ] Mobile touch controls
- [ ] Minimap
- [ ] Fullscreen toggle
- [ ] Toast notifications
- [ ] FPS display
