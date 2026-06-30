# Birthday Website Foundation — Architecture Design Spec

**Date:** 2026-06-28  
**Status:** Approved (v2 — post-review refinements applied)  
**Scope:** Single `index.html` — architecture foundation only (no section content)

---

## 0. Experience Quality Standard

> This project should feel like a handcrafted interactive digital gift rather than a conventional website.
>
> Every transition, animation, sound, and interaction should contribute to a continuous emotional journey. Avoid abrupt changes, repetitive animations, or UI patterns that resemble standard web pages.
>
> The implementation should prioritize smoothness, delight, and emotional pacing over feature quantity. Whenever multiple implementation options exist, prefer the one that creates a more cinematic, premium, and memorable experience while maintaining excellent performance on an iPad.

---

## 1. Overview

A premium mobile-first birthday website delivered as a single `index.html` file. All CSS and JavaScript are inline. No frameworks. Optimized for iPad (768px). The file is architected as a layered system of independent modules that communicate through a central event bus.

**Target device:** iPad (768px viewport)  
**Layout:** Fullscreen sections — exactly one section visible at a time (`100vh`)  
**Sections:** 6 (dynamically detected — not hardcoded)  
**Fonts:** Poppins, Tajawal (Google Fonts)  
**External deps:** `canvas-confetti` CDN only

---

## 2. HTML Shell Structure

```
<html>
  <head>
    Google Fonts (Poppins, Tajawal)
    canvas-confetti CDN
    <style> ... </style>
  </head>
  <body>
    <div class="viewport">
      <!-- Section Layer -->
      <section class="section" data-section="0" id="section-countdown"></section>
      <section class="section" data-section="1" id="section-intro"></section>
      <section class="section" data-section="2" id="section-levelup"></section>
      <section class="section" data-section="3" id="section-gallery"></section>
      <section class="section" data-section="4" id="section-game"></section>
      <section class="section" data-section="5" id="section-finale"></section>

      <!-- Overlay Layer (above all sections) -->
      <div id="overlay-layer">
        <div id="particles-container"></div>
        <div id="balloons-container"></div>
        <div id="fireworks-container"></div>
        <div id="sparkles-container"></div>
        <div id="hearts-container"></div>
        <canvas id="confetti-canvas"></canvas>
      </div>

      <!-- Camera Effects Layer -->
      <div id="camera-layer"></div>

      <!-- UI Layer (nav dots, music toggle, etc.) -->
      <div id="ui-layer" aria-hidden="false"></div>
    </div>

    <!-- Audio (hidden) -->
    <div id="audio-layer" aria-hidden="true"></div>
  </body>
  <script> ... </script>
</html>
```

**Layer z-index stack (bottom → top):**
```
Section Layer   z: 10  — the 6 sections
Overlay Layer   z: 20  — particles, balloons, confetti, sparkles, hearts
Camera Layer    z: 30  — vignette, brightness, blur, shake overlay
UI Layer        z: 40  — nav dots, music button, dev controls
```

Section 0 (`countdown`) is active on load. All others are pre-positioned off-screen via CSS.

---

## 3. CSS Architecture

### 3.1 Design Tokens

```css
:root {
  /* Brand Colors */
  --color-coral:  #FF6B6B;
  --color-yellow: #FFD93D;
  --color-mint:   #6BCB77;
  --color-blue:   #4D96FF;
  --color-purple: #C77DFF;

  /* Semantic Aliases */
  --color-bg:      #0a0a0a;
  --color-surface: #1a1a1a;
  --color-text:    #ffffff;
  --color-muted:   rgba(255,255,255,0.6);

  /* Transition */
  --transition-speed:   600ms;
  --transition-easing:  cubic-bezier(0.77, 0, 0.175, 1);

  /* Camera Effects (runtime-mutated by CameraManager) */
  --camera-scale:      1;
  --camera-blur:       0px;
  --camera-brightness: 1;
  --camera-vignette:   0;

  /* Z-index Scale */
  --z-section:  10;
  --z-overlay:  20;
  --z-camera:   30;
  --z-ui:       40;

  /* Spacing */
  --safe-top:    env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
}
```

### 3.2 Layout

- `.viewport`: `position: relative; width: 100vw; height: 100vh; overflow: hidden;`
- `.section`: `position: absolute; top: 0; left: 0; width: 100%; height: 100%; will-change: transform;`
- `.section--above`: `transform: translateY(-100%)` — section above current
- `.section--active`: `transform: translateY(0)` — visible section
- `.section--below`: `transform: translateY(100%)` — section below current
- Transition applied via `transition: transform var(--transition-speed) var(--transition-easing)`

Camera effects applied to `.viewport` via CSS variables:
```css
.viewport {
  transform: scale(var(--camera-scale));
  filter: blur(var(--camera-blur)) brightness(var(--camera-brightness));
}
#camera-layer {
  /* vignette via radial-gradient opacity driven by --camera-vignette */
}
```

### 3.3 Performance Rules

Animate **only**: `transform`, `opacity`, `filter` (sparingly).  
Never animate: `top`, `left`, `width`, `height`, `margin`, `padding`.

---

## 4. JavaScript Module Order

Modules are defined in this exact order inside a single `<script>` block:

```
1.  CONFIG
2.  Utils
    ├── DOM
    ├── Perf
    ├── Anim
    ├── Touch
    ├── Audio
    ├── Storage
    ├── Viewport
    ├── Device
    └── Timing
3.  AssetManager
4.  EventBus
5.  AnimationManager
6.  AppState
7.  AnimationTimeline
8.  CameraManager
9.  NavigationManager
10. ExperienceDirector
11. SectionController (base interface)
12. ParticleSystem (stub)
13. AudioManager
14. Section Controllers:
    ├── Countdown
    ├── Intro
    ├── LevelUp
    ├── Gallery
    ├── MiniGame
    └── Finale
15. App.init()
```

---

## 5. CONFIG

Central configuration object — no magic numbers in implementation code.

```javascript
const CONFIG = {
  TRANSITION_SPEED:   600,      // ms — matches CSS --transition-speed
  TRANSITION_EASING:  'cubic-bezier(0.77, 0, 0.175, 1)',
  COUNTDOWN_DELAY:    1000,     // ms between countdown ticks
  HEARTS_REQUIRED:    10,       // mini-game completion threshold
  FLOATING_EMOJIS:    ['🎂','🎈','🎁','✨','🌸','💜'],
  PHOTO_ROTATION_MAX: 6,        // deg — max random tilt for gallery photos
  CAMERA: {
    ZOOM_AMOUNT:      1.03,     // max scale during cinematic zoom
    ZOOM_DURATION:    800,      // ms
    SHAKE_INTENSITY:  8,        // px — gift reveal / confetti
    SHAKE_DURATION:   400,      // ms
  },
  COLORS: {
    coral:  '#FF6B6B',
    yellow: '#FFD93D',
    mint:   '#6BCB77',
    blue:   '#4D96FF',
    purple: '#C77DFF',
  },
};
```

---

## 6. Utils

A flat namespace of pure utility functions grouped into sub-objects. No side effects at definition time. All functions are dependency-free.

### 6.1 Utils.DOM
- `$(selector, root?)` — `querySelector` shorthand
- `$$(selector, root?)` — `querySelectorAll` → Array
- `createElement(tag, attrs, children?)` — typed element factory
- `on(el, event, handler, options?)` — `addEventListener` wrapper
- `off(el, event, handler)` — `removeEventListener` wrapper
- `toggleClass(el, cls, force?)` — classList toggle

### 6.2 Utils.Perf
- `debounce(fn, ms)` → debounced fn
- `throttle(fn, ms)` → throttled fn
- `raf(fn)` → `requestAnimationFrame` wrapper returning cancel handle
- `wait(ms)` → `Promise<void>` delay

### 6.3 Utils.Anim
- `getCSSVar(name, el?)` → string value of CSS variable
- `setCSSVar(name, value, el?)` → sets CSS variable on element (default: `:root`)
- `rand(min, max)` → random float in range
- `randInt(min, max)` → random integer in range
- `clamp(val, min, max)` → clamped value
- `lerp(a, b, t)` → linear interpolation
- `ease(t)` → smoothstep easing (0→1)

### 6.4 Utils.Touch
- `detectSwipe(el, handlers)` — attaches touch listeners, calls `handlers.up/down/left/right(distance)`
- `detectTap(el, onTap, onLongPress?, threshold?)` — distinguishes tap vs long press (default 500ms)
- `getTouchPos(event)` → `{ x, y }` from TouchEvent or MouseEvent

### 6.5 Utils.Audio
- `createAudio(src, options?)` → audio controller: `{ play, pause, fadeIn, fadeOut, setVolume, loop }`
- Respects browser autoplay restrictions: queues playback until first user gesture
- `fadeIn(audio, duration)` / `fadeOut(audio, duration)` → Promise-based volume ramp

### 6.6 Utils.Storage
- `save(key, value)` → safe `localStorage.setItem` with JSON serialization; falls back to in-memory
- `load(key, fallback?)` → safe `localStorage.getItem` with JSON parse
- `remove(key)` → safe `localStorage.removeItem`
- Keys namespaced under `'bd_'` prefix

### 6.7 Utils.Viewport
- `getSize()` → `{ width, height }`
- `getOrientation()` → `'portrait' | 'landscape'`
- `onResize(handler)` → debounced resize listener, returns unsubscribe fn
- `getSafeArea()` → `{ top, bottom, left, right }` in px

### 6.8 Utils.Device
- `hasTouch()` → boolean
- `prefersReducedMotion()` → boolean (reads `prefers-reduced-motion`)
- `onVisibilityChange(handler)` → `handler({ hidden: boolean })`, returns unsubscribe fn

### 6.9 Utils.Timing
- `wait(ms)` → `Promise<void>`
- `createCountdown(totalMs, onTick, onComplete)` → `{ start, pause, resume, cancel, remaining }`
- `createInterval(fn, ms)` → `{ cancel }` — auto-cleanup interval manager

---

## 7. AssetManager

Centralizes loading of all external assets used across sections.

```javascript
AssetManager = {
  images:  Map<id, HTMLImageElement>,
  audio:   Map<id, AudioController>,
  state:   { loaded: 0, total: 0, progress: 0..1 },

  preload(assets: Array<{ id, type, src }>): Promise<void>,
  getImage(id): HTMLImageElement | null,
  getAudio(id): AudioController | null,
  onProgress(handler): unsubscribeFn,
}
```

During the foundation phase, `AssetManager.preload([])` is a no-op. Sections register their assets before `App.init()` calls preload.

---

## 8. EventBus

Standalone pub/sub. The backbone of all cross-module communication.

```javascript
EventBus = {
  on(event, handler): unsubscribeFn,
  off(event, handler): void,
  emit(event, data?): void,
  once(event, handler): void,
}
```

**Named Events:**

| Event | Emitter | Consumed By |
|---|---|---|
| `section:init` | AnimationManager | Section controllers |
| `section:enter` | AnimationManager | Section controllers |
| `section:leave` | AnimationManager | Section controllers |
| `transition:start` | NavigationManager | CameraManager, ParticleSystem |
| `transition:end` | NavigationManager | ExperienceDirector |
| `countdown:complete` | Countdown | ExperienceDirector |
| `gallery:completed` | Gallery | ExperienceDirector |
| `game:completed` | MiniGame | ExperienceDirector |
| `gift:opened` | Finale | ExperienceDirector, CameraManager |
| `confetti:trigger` | ExperienceDirector | ParticleSystem |
| `music:toggle` | AudioManager | UI layer |
| `particles:pause` | ExperienceDirector | ParticleSystem |
| `particles:resume` | ExperienceDirector | ParticleSystem |
| `camera:effect` | ExperienceDirector | CameraManager |

---

## 9. AnimationManager

Tracks global animation state and section lifecycle. Wraps EventBus with section-aware logic.

```javascript
AnimationManager = {
  state: {
    current:   0,        // active section index
    previous:  null,     // last active section index
    direction: 'down',   // 'up' | 'down'
    locked:    false,    // transition in progress
    paused:    false,    // Page Visibility API
    history:   [],       // [0, 1, 2, ...] full navigation history
    sections:  {},       // Map<index, SectionController>
    completed: Set,      // completed section indices
  },

  registerSection(index, controller): void,
  markComplete(index): void,
  isComplete(index): boolean,

  pause(): void,    // called on page hide — delegates to all active sections
  resume(): void,   // called on page show
}
```

---

## 10. AppState

Single source of truth for runtime state. Persisted keys survive page refresh.

```javascript
AppState = {
  // Persisted
  music:             true,
  completedSections: Set,
  giftOpened:        false,
  easterEggs:        [],

  // Session-only
  particles:         true,
  galleryIndex:      0,
  heartsCollected:   0,
  currentSection:    0,
  transitioning:     false,

  set(key, value): void,   // updates + persists if key is in persisted list
  get(key): any,
  reset(): void,           // clears persisted state + resets to defaults
}
```

---

## 11. AnimationTimeline

A tiny chainable sequential timeline helper. Replaces all nested `setTimeout` patterns.

```javascript
/**
 * @example
 * AnimationTimeline.create()
 *   .wait(1000)
 *   .run(() => CameraManager.zoomIn())
 *   .wait(500)
 *   .run(() => EventBus.emit('confetti:trigger'))
 *   .wait(2000)
 *   .run(() => NavigationManager.goToSection(1))
 *   .play();
 */
AnimationTimeline = {
  create(): Timeline,
}

Timeline = {
  wait(ms): Timeline,       // chainable delay
  run(fn):  Timeline,       // chainable sync or async step
  play():   Promise<void>,  // executes the sequence; resolves when complete
  cancel(): void,           // aborts mid-sequence
}
```

---

## 12. CameraManager

Controls subtle global cinematic effects applied to the entire viewport. Sections tell the camera what "mood" they need — they don't animate the page themselves.

```javascript
CameraManager = {
  /**
   * Animate the viewport scale to create a zoom-in feel.
   * Eases back to 1.0 after duration.
   */
  zoomIn(amount?, duration?): Promise<void>,
  zoomOut(amount?, duration?): Promise<void>,

  /**
   * Apply background blur (e.g., during gift reveal).
   */
  blur(amount?, duration?): Promise<void>,
  unblur(duration?): Promise<void>,

  /**
   * Adjust global brightness (golden light, fade to dark).
   */
  setBrightness(value, duration?): Promise<void>,

  /**
   * Vignette overlay opacity (0 = none, 1 = full).
   */
  setVignette(opacity, duration?): Promise<void>,

  /**
   * Screen shake — used for confetti trigger, gift reveal.
   * @param intensity pixels of shake (default CONFIG.CAMERA.SHAKE_INTENSITY)
   * @param duration  ms (default CONFIG.CAMERA.SHAKE_DURATION)
   */
  shake(intensity?, duration?): Promise<void>,

  /**
   * Composite preset — e.g., 'gift-reveal', 'countdown-finish'.
   * Sequences multiple effects via AnimationTimeline.
   */
  applyPreset(name: string): Promise<void>,

  /** Reset all camera effects instantly. */
  reset(): void,

  // Listens to EventBus 'camera:effect' for Director-driven effects
}
```

All camera effects mutate CSS variables (`--camera-scale`, `--camera-blur`, etc.) and rely on CSS transitions — no JS animation loops.

---

## 13. NavigationManager

**Responsibility: knows HOW to transition. Does not decide WHEN.**

The ExperienceDirector is the only caller of `goToSection()`. NavigationManager never triggers navigation autonomously — it only reacts to direct calls from the Director.

Swipe and keyboard gestures route through the Director as well: gesture handlers emit intent events (`input:swipe-up`, `input:swipe-down`) which the Director intercepts and acts upon (or ignores, based on scene state).

```javascript
NavigationManager = {
  sections: NodeList,   // document.querySelectorAll('.section') — dynamic
  TOTAL:    Number,     // sections.length

  /**
   * Transition to target section index.
   * Called exclusively by ExperienceDirector.
   * direction: 'up' | 'down' (optional — inferred from index delta if omitted)
   */
  goToSection(index, direction?): Promise<void>,

  /**
   * Internal transition sequence:
   * 1. Emit transition:start
   * 2. Lock AnimationManager
   * 3. Call from.transitionOut() — section-defined exit animation
   * 4. Reposition CSS classes (above/active/below)
   * 5. Call to.transitionIn() — section-defined enter animation
   * 6. On CSS transitionend → unlock
   * 7. Emit transition:end
   * 8. Push to AnimationManager.state.history
   */
  _runTransition(from, to, direction): Promise<void>,

  /**
   * Bind gesture and keyboard inputs.
   * Emits intent events — does NOT call goToSection directly.
   */
  _bindInputs(): void,
  // Utils.Touch.detectSwipe → emit 'input:swipe-up' / 'input:swipe-down'
  // keyboard ↑ ↓ → emit 'input:key-up' / 'input:key-down'
}
```

---

## 14. ExperienceDirector

**The brain. Owns the story. The only module with authority to navigate.**

Listens to EventBus events and sequences reactions using `AnimationTimeline`. Knows the complete flow from section 0 to section 5. Also provides control methods for dev/recovery use.

```javascript
ExperienceDirector = {
  /**
   * Wire all EventBus listeners.
   * Called once by App.init() after all other modules are ready.
   */
  init(): void,

  // ── Navigation Authority ──────────────────────────────────────────────
  // Only the Director calls NavigationManager.goToSection().
  // Sections and input handlers emit events; Director decides what happens.

  // ── Scene Completion ─────────────────────────────────────────────────
  // Each section reports completion via AnimationManager.markComplete().
  // Director checks completion before deciding to auto-advance or wait:
  //
  //   IF section.completed → advance automatically after delay
  //   ELSE                 → wait for user input event or section event

  // ── Input Routing ────────────────────────────────────────────────────
  // on('input:swipe-up'):
  //   if current section is complete → advance
  //   if current section handles swipe → pass through
  //   else → ignore (maybe bounce effect via CameraManager)
  //
  // on('input:swipe-down'):
  //   if history.length > 1 → go back (optional — confirm with product)

  // ── Event Sequences ──────────────────────────────────────────────────
  // on('countdown:complete'):
  //   AnimationTimeline.create()
  //     .wait(1000)
  //     .run(() => CameraManager.shake())
  //     .run(() => EventBus.emit('confetti:trigger'))
  //     .wait(2000)
  //     .run(() => NavigationManager.goToSection(1))
  //     .run(() => AudioManager.play('intro-music'))
  //     .play()
  //
  // (similar sequences for gallery:completed, game:completed, gift:opened)

  // ── Control Methods ───────────────────────────────────────────────────
  /** Restart from section 0, clearing session state. */
  restart(): void,

  /** Resume from last persisted section (useful after page refresh). */
  resume(): void,

  /** Jump to a specific section immediately (dev/testing use). */
  skipTo(index): void,

  /** Re-enter the current section from its initial state. */
  replayCurrent(): void,
}
```

---

## 15. SectionController (Base Interface)

All 6 section controllers implement this interface. Foundation phase ships stub implementations that return resolved Promises.

```javascript
/**
 * Base interface for section controllers.
 * NavigationManager calls transitionIn/Out.
 * AnimationManager calls init/enter/leave/pause/resume.
 * Sections NEVER call NavigationManager directly.
 */
const SectionBase = {
  /** Unique section index (0–5). Set by AnimationManager on register. */
  index: Number,

  /** Whether this section's primary experience is complete. */
  completed: false,

  /** Called once on first load — set up DOM, register assets. */
  init():          Promise<void>,

  /** Called after transitionIn completes — start animations, timers. */
  enter():         Promise<void>,

  /** Called before transitionOut begins — clean up timers, save state. */
  leave():         Promise<void>,

  /** Pause all animations (Page Visibility / Director request). */
  pause():         void,

  /** Resume paused animations. */
  resume():        void,

  /** Reset to initial visual state — used by ExperienceDirector.replayCurrent(). */
  reset():         void,

  /** Section-defined cinematic enter transition. Returns Promise on complete. */
  transitionIn():  Promise<void>,

  /** Section-defined cinematic exit transition. Returns Promise on complete. */
  transitionOut(): Promise<void>,
}
```

**Named section controllers:**

| Index | ID | Controller | Default transitionIn |
|---|---|---|---|
| 0 | `section-countdown` | `Countdown` | fade |
| 1 | `section-intro` | `Intro` | zoom |
| 2 | `section-levelup` | `LevelUp` | slide up |
| 3 | `section-gallery` | `Gallery` | parallax |
| 4 | `section-game` | `MiniGame` | slide up |
| 5 | `section-finale` | `Finale` | cinematic reveal |

Default transitions are defined per-section but can be overridden by the Director for special moments (e.g., playing a camera effect mid-transition).

---

## 16. ParticleSystem (Stub)

Manages the shared overlay layer. All floating visual effects use this — no section creates its own floating elements.

```javascript
ParticleSystem = {
  init(): void,

  /** Spawn a named effect into the overlay layer. */
  spawn(effect: 'balloons' | 'hearts' | 'sparkles' | 'fireworks', options?): void,

  /** Stop and clear a named effect. */
  clear(effect): void,

  pause(): void,
  resume(): void,
  clearAll(): void,

  // Listens to particles:pause / particles:resume via EventBus
}
```

Foundation phase: all methods are stubs. Effects implemented per-section build.

---

## 17. AudioManager

Wraps `Utils.Audio` with global state awareness and autoplay gate.

```javascript
AudioManager = {
  tracks: Map<id, AudioController>,

  register(id, src, options?): void,
  play(id): void,
  pause(id): void,
  pauseAll(): void,
  resumeAll(): void,
  toggle(id): void,       // toggles play/pause, emits 'music:toggle'
  setVolume(id, vol): void,
  fadeIn(id, duration?): Promise<void>,
  fadeOut(id, duration?): Promise<void>,

  // play() is a no-op if AppState.music === false
  // pauseAll/resumeAll called by AnimationManager on visibility change
}
```

---

## 18. App.init()

Entry point. Wires all modules together in dependency order.

```javascript
App = {
  async init() {
    // 1.  Restore AppState from Utils.Storage
    // 2.  Init EventBus
    // 3.  Init AnimationManager
    // 4.  Init AssetManager → preload (no-op in foundation phase)
    // 5.  Init CameraManager
    // 6.  Init NavigationManager (reads sections dynamically)
    // 7.  Init AudioManager
    // 8.  Init ParticleSystem
    // 9.  Register all section controllers with AnimationManager
    // 10. Init ExperienceDirector (binds all EventBus listeners)
    // 11. Wire Page Visibility API → AnimationManager.pause/resume
    // 12. ExperienceDirector.resume()  ← handles fresh start OR refresh resume
    // 13. Mark app ready
  }
}

document.addEventListener('DOMContentLoaded', () => App.init());
```

---

## 19. Code Quality Requirements

- **JSDoc comments** on all public methods (params, return type, one-line description)
- **No magic numbers** — all constants live in `CONFIG`
- **No duplicate logic** — shared behavior in Utils or SectionBase
- **Small focused functions** — single responsibility; prefer under 20 lines
- **`async`/`await` + Promise timing** — no nested `setTimeout`; use `AnimationTimeline` or `Utils.Timing.wait()`
- **Extensible core** — adding a 7th section requires only: new HTML element + new controller registered in `App.init()`
- **Animate only** `transform`, `opacity`, `filter` — never layout properties
- **Self-documenting names** — no abbreviations, no single-letter variables outside loop counters
- **Director is sole navigation authority** — no module except `ExperienceDirector` may call `NavigationManager.goToSection()`

---

## 20. What This Spec Does NOT Include

- Section visual content (backgrounds, text, illustrations)
- Countdown timer implementation
- Gallery photo layout
- Mini-game mechanics
- Finale animations
- Confetti configuration details
- Music track selection

These are out of scope for the foundation build and will be specified per-section.
