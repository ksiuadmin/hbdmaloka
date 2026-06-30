# Birthday Website Foundation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the complete architecture scaffold for a premium mobile-first birthday website as a single `index.html` file — no section content, only the systems that all sections will run on.

**Architecture:** A layered module system (Utils → EventBus → AnimationManager → NavigationManager → ExperienceDirector → SectionControllers) where all modules communicate through a central EventBus and the ExperienceDirector is the sole authority over navigation. All CSS and JS live inline in one file, defined in strict dependency order so each module is available to everything defined after it.

**Tech Stack:** Vanilla HTML/CSS/JS (ES2020), Google Fonts (Poppins + Tajawal), canvas-confetti CDN. No build tools, no frameworks, no transpilation.

## Global Constraints

- Single file: `index.html` only — no external JS/CSS files
- All CSS inline in `<style>`, all JS inline in `<script>` at bottom of `<body>`
- Target viewport: 768px (iPad) — test at this width
- No frameworks, no npm, no bundlers
- Animate only `transform`, `opacity`, `filter` — never `top`/`left`/`width`/`height`
- All constants in `CONFIG` — zero magic numbers in implementation
- JSDoc on every public method
- `ExperienceDirector` is the ONLY caller of `NavigationManager.goToSection()`
- Sections NEVER call `NavigationManager` directly
- `Utils.Timing.wait(ms)` and `AnimationTimeline` replace all nested `setTimeout`
- Keys stored with `'bd_'` prefix in localStorage
- `prefersReducedMotion` must be checked before playing any CSS transition

---

## File Map

Only one file is created. It is built up incrementally across tasks:

| Task | What gets added to `index.html` |
|---|---|
| 1 | HTML shell, CDN links, CSS tokens + layout + layer stack |
| 2 | `CONFIG` object |
| 3 | `Utils` (all 9 sub-modules) |
| 4 | `AssetManager` + `EventBus` |
| 5 | `AnimationManager` + `AppState` |
| 6 | `AnimationTimeline` |
| 7 | `CameraManager` |
| 8 | `NavigationManager` |
| 9 | `ExperienceDirector` |
| 10 | `SectionController` base + 6 stub controllers |
| 11 | `ParticleSystem` stub + `AudioManager` |
| 12 | `App.init()` + verification |

---

### Task 1: HTML Shell + CSS Architecture

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: DOM structure consumed by all JS modules; CSS custom properties read by `CameraManager` and section controllers

- [ ] **Step 1: Create `index.html` with head, CDN links, and empty body**

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>عيد ميلادك 🎂</title>

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700;900&family=Tajawal:wght@300;400;700;900&display=swap" rel="stylesheet" />

  <!-- canvas-confetti -->
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js"></script>

  <style>
    /* ── Design Tokens ───────────────────────────────────────────── */
    :root {
      /* Brand Colors */
      --color-coral:  #FF6B6B;
      --color-yellow: #FFD93D;
      --color-mint:   #6BCB77;
      --color-blue:   #4D96FF;
      --color-purple: #C77DFF;

      /* Semantic */
      --color-bg:      #0a0a0a;
      --color-surface: #1a1a1a;
      --color-text:    #ffffff;
      --color-muted:   rgba(255, 255, 255, 0.6);

      /* Typography */
      --font-latin:  'Poppins', sans-serif;
      --font-arabic: 'Tajawal', sans-serif;

      /* Transitions */
      --transition-speed:  600ms;
      --transition-easing: cubic-bezier(0.77, 0, 0.175, 1);

      /* Camera (runtime-mutated by CameraManager) */
      --camera-scale:      1;
      --camera-blur:       0px;
      --camera-brightness: 1;
      --camera-vignette:   0;

      /* Z-index scale */
      --z-section:  10;
      --z-overlay:  20;
      --z-camera:   30;
      --z-ui:       40;

      /* Safe area */
      --safe-top:    env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --safe-left:   env(safe-area-inset-left, 0px);
      --safe-right:  env(safe-area-inset-right, 0px);
    }

    /* ── Reset ───────────────────────────────────────────────────── */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: var(--color-bg);
      font-family: var(--font-arabic);
      color: var(--color-text);
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      touch-action: none; /* prevent scroll bounce on iPad */
      user-select: none;
    }

    /* ── Viewport (root container) ───────────────────────────────── */
    .viewport {
      position: relative;
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      transform: scale(var(--camera-scale));
      filter: blur(var(--camera-blur)) brightness(var(--camera-brightness));
      transition:
        transform 0.4s ease,
        filter 0.4s ease;
    }

    /* ── Section Layer ───────────────────────────────────────────── */
    .section {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      will-change: transform;
      z-index: var(--z-section);
      /* transition is set programmatically — only when not prefers-reduced-motion */
    }

    .section--above  { transform: translateY(-100%); }
    .section--active { transform: translateY(0); }
    .section--below  { transform: translateY(100%); }

    .section--transitioning {
      transition: transform var(--transition-speed) var(--transition-easing);
    }

    /* ── Overlay Layer ───────────────────────────────────────────── */
    #overlay-layer {
      position: absolute;
      inset: 0;
      z-index: var(--z-overlay);
      pointer-events: none;
      overflow: hidden;
    }

    #overlay-layer > * {
      position: absolute;
      inset: 0;
    }

    #confetti-canvas {
      width: 100%;
      height: 100%;
    }

    /* ── Camera Layer ────────────────────────────────────────────── */
    #camera-layer {
      position: absolute;
      inset: 0;
      z-index: var(--z-camera);
      pointer-events: none;
      /* vignette: radial gradient, opacity driven by --camera-vignette */
      background: radial-gradient(
        ellipse at center,
        transparent 50%,
        rgba(0, 0, 0, 0.8) 100%
      );
      opacity: var(--camera-vignette);
      transition: opacity 0.6s ease;
    }

    /* ── UI Layer ────────────────────────────────────────────────── */
    #ui-layer {
      position: absolute;
      inset: 0;
      z-index: var(--z-ui);
      pointer-events: none;
    }

    #ui-layer > * {
      pointer-events: auto;
    }

    /* ── Utility classes ─────────────────────────────────────────── */
    .visually-hidden {
      position: absolute;
      width: 1px;
      height: 1px;
      overflow: hidden;
      clip: rect(0 0 0 0);
      white-space: nowrap;
    }

    .no-transition {
      transition: none !important;
    }
  </style>
</head>
<body>
  <div class="viewport" id="viewport">

    <!-- Section Layer -->
    <section class="section section--active" data-section="0" id="section-countdown"
             aria-label="العد التنازلي"></section>
    <section class="section section--below"  data-section="1" id="section-intro"
             aria-label="المقدمة"></section>
    <section class="section section--below"  data-section="2" id="section-levelup"
             aria-label="المستوى الجديد"></section>
    <section class="section section--below"  data-section="3" id="section-gallery"
             aria-label="المعرض"></section>
    <section class="section section--below"  data-section="4" id="section-game"
             aria-label="اللعبة"></section>
    <section class="section section--below"  data-section="5" id="section-finale"
             aria-label="الختام"></section>

    <!-- Overlay Layer -->
    <div id="overlay-layer" aria-hidden="true">
      <div id="particles-container"></div>
      <div id="balloons-container"></div>
      <div id="fireworks-container"></div>
      <div id="sparkles-container"></div>
      <div id="hearts-container"></div>
      <canvas id="confetti-canvas"></canvas>
    </div>

    <!-- Camera Effects Layer -->
    <div id="camera-layer" aria-hidden="true"></div>

    <!-- UI Layer -->
    <div id="ui-layer"></div>

  </div>

  <!-- Audio (hidden) -->
  <div id="audio-layer" aria-hidden="true"></div>

  <script>
    // JS modules will be added here in subsequent tasks
  </script>
</body>
</html>
```

- [ ] **Step 2: Open `index.html` in a browser at 768px width**

Verify:
- Page background is `#0a0a0a` (near-black) — not white
- No scrollbars visible
- No console errors
- Six `<section>` elements exist in DevTools Elements panel
- `#section-countdown` has class `section--active`
- All other sections have class `section--below`
- Google Fonts load (check Network tab for fonts.gstatic.com requests)
- canvas-confetti loads (check Network tab — `confetti.browser.min.js` 200 OK)
- `confetti` is defined in console: type `confetti` → should not say "undefined"

- [ ] **Step 3: Commit**

```bash
git init
git add index.html
git commit -m "feat: add HTML shell, CSS tokens, and layer stack"
```

---

### Task 2: CONFIG

**Files:**
- Modify: `index.html` (inside `<script>`)

**Interfaces:**
- Produces: `CONFIG` — read by all subsequent modules; never mutated at runtime

- [ ] **Step 1: Add CONFIG inside the `<script>` block**

Replace the `// JS modules will be added here` comment with:

```javascript
// ═══════════════════════════════════════════════════════════════
// CONFIG — all constants live here, zero magic numbers elsewhere
// ═══════════════════════════════════════════════════════════════

const CONFIG = Object.freeze({
  /** Section transition duration in ms — must match CSS --transition-speed */
  TRANSITION_SPEED: 600,
  TRANSITION_EASING: 'cubic-bezier(0.77, 0, 0.175, 1)',

  /** Countdown tick interval in ms */
  COUNTDOWN_DELAY: 1000,

  /** Hearts required to complete the mini-game */
  HEARTS_REQUIRED: 10,

  /** Emojis used for floating particle effects */
  FLOATING_EMOJIS: ['🎂', '🎈', '🎁', '✨', '🌸', '💜'],

  /** Maximum random photo tilt in gallery (degrees) */
  PHOTO_ROTATION_MAX: 6,

  CAMERA: Object.freeze({
    /** Viewport scale during cinematic zoom-in */
    ZOOM_AMOUNT: 1.03,
    ZOOM_DURATION: 800,
    /** Shake intensity in px for gift reveal / confetti */
    SHAKE_INTENSITY: 8,
    SHAKE_DURATION: 400,
  }),

  COLORS: Object.freeze({
    coral:  '#FF6B6B',
    yellow: '#FFD93D',
    mint:   '#6BCB77',
    blue:   '#4D96FF',
    purple: '#C77DFF',
  }),

  STORAGE_PREFIX: 'bd_',
});
```

- [ ] **Step 2: Verify in browser console**

```javascript
CONFIG.TRANSITION_SPEED        // → 600
CONFIG.CAMERA.ZOOM_AMOUNT      // → 1.03
CONFIG.COLORS.coral            // → "#FF6B6B"
CONFIG.TRANSITION_SPEED = 999  // → throws TypeError (frozen)
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add CONFIG with all constants"
```

---

### Task 3: Utils

**Files:**
- Modify: `index.html` (inside `<script>`, after CONFIG)

**Interfaces:**
- Produces: `Utils.DOM`, `Utils.Perf`, `Utils.Anim`, `Utils.Touch`, `Utils.Audio`, `Utils.Storage`, `Utils.Viewport`, `Utils.Device`, `Utils.Timing`
- Consumed by: every subsequent module

- [ ] **Step 1: Add Utils.DOM**

```javascript
// ═══════════════════════════════════════════════════════════════
// Utils — pure, dependency-free utility functions
// ═══════════════════════════════════════════════════════════════

const Utils = {};

// ── DOM ──────────────────────────────────────────────────────────
Utils.DOM = {
  /**
   * Shorthand for querySelector.
   * @param {string} selector
   * @param {Element|Document} [root=document]
   * @returns {Element|null}
   */
  $(selector, root = document) {
    return root.querySelector(selector);
  },

  /**
   * Shorthand for querySelectorAll, returns a real Array.
   * @param {string} selector
   * @param {Element|Document} [root=document]
   * @returns {Element[]}
   */
  $$(selector, root = document) {
    return Array.from(root.querySelectorAll(selector));
  },

  /**
   * Create an element with optional attributes and children.
   * @param {string} tag
   * @param {Object} [attrs={}]
   * @param {(string|Element)[]} [children=[]]
   * @returns {Element}
   */
  createElement(tag, attrs = {}, children = []) {
    const el = document.createElement(tag);
    Object.entries(attrs).forEach(([k, v]) => {
      if (k === 'style' && typeof v === 'object') {
        Object.assign(el.style, v);
      } else if (k.startsWith('data-')) {
        el.dataset[k.slice(5)] = v;
      } else {
        el.setAttribute(k, v);
      }
    });
    children.forEach(child => {
      el.append(typeof child === 'string' ? document.createTextNode(child) : child);
    });
    return el;
  },

  /**
   * Add an event listener and return a cleanup function.
   * @param {EventTarget} el
   * @param {string} event
   * @param {Function} handler
   * @param {boolean|AddEventListenerOptions} [options]
   * @returns {Function} unsubscribe
   */
  on(el, event, handler, options) {
    el.addEventListener(event, handler, options);
    return () => el.removeEventListener(event, handler, options);
  },

  /**
   * Remove an event listener.
   * @param {EventTarget} el
   * @param {string} event
   * @param {Function} handler
   */
  off(el, event, handler) {
    el.removeEventListener(event, handler);
  },

  /**
   * Toggle a class on an element, optionally forcing on/off.
   * @param {Element} el
   * @param {string} cls
   * @param {boolean} [force]
   */
  toggleClass(el, cls, force) {
    el.classList.toggle(cls, force);
  },
};
```

- [ ] **Step 2: Add Utils.Perf**

```javascript
// ── Perf ─────────────────────────────────────────────────────────
Utils.Perf = {
  /**
   * Returns a debounced version of fn — fires after ms of silence.
   * @param {Function} fn
   * @param {number} ms
   * @returns {Function}
   */
  debounce(fn, ms) {
    let timer;
    return (...args) => {
      clearTimeout(timer);
      timer = setTimeout(() => fn(...args), ms);
    };
  },

  /**
   * Returns a throttled version of fn — fires at most once per ms.
   * @param {Function} fn
   * @param {number} ms
   * @returns {Function}
   */
  throttle(fn, ms) {
    let last = 0;
    return (...args) => {
      const now = Date.now();
      if (now - last >= ms) {
        last = now;
        fn(...args);
      }
    };
  },

  /**
   * Schedule fn on the next animation frame.
   * @param {Function} fn
   * @returns {{ cancel: Function }}
   */
  raf(fn) {
    const id = requestAnimationFrame(fn);
    return { cancel: () => cancelAnimationFrame(id) };
  },
};
```

- [ ] **Step 3: Add Utils.Anim**

```javascript
// ── Anim ─────────────────────────────────────────────────────────
Utils.Anim = {
  /**
   * Read a CSS custom property value.
   * @param {string} name  e.g. '--color-coral'
   * @param {Element} [el=document.documentElement]
   * @returns {string}
   */
  getCSSVar(name, el = document.documentElement) {
    return getComputedStyle(el).getPropertyValue(name).trim();
  },

  /**
   * Set a CSS custom property.
   * @param {string} name
   * @param {string} value
   * @param {Element} [el=document.documentElement]
   */
  setCSSVar(name, value, el = document.documentElement) {
    el.style.setProperty(name, value);
  },

  /**
   * Random float between min and max.
   * @param {number} min
   * @param {number} max
   * @returns {number}
   */
  rand(min, max) {
    return Math.random() * (max - min) + min;
  },

  /**
   * Random integer between min and max (inclusive).
   * @param {number} min
   * @param {number} max
   * @returns {number}
   */
  randInt(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
  },

  /**
   * Clamp a value between min and max.
   * @param {number} val
   * @param {number} min
   * @param {number} max
   * @returns {number}
   */
  clamp(val, min, max) {
    return Math.min(Math.max(val, min), max);
  },

  /**
   * Linear interpolation between a and b by factor t (0–1).
   * @param {number} a
   * @param {number} b
   * @param {number} t
   * @returns {number}
   */
  lerp(a, b, t) {
    return a + (b - a) * t;
  },

  /**
   * Smoothstep easing — maps t (0–1) to a smooth curve.
   * @param {number} t
   * @returns {number}
   */
  ease(t) {
    return t * t * (3 - 2 * t);
  },
};
```

- [ ] **Step 4: Add Utils.Touch**

```javascript
// ── Touch ────────────────────────────────────────────────────────
Utils.Touch = {
  /**
   * Attach swipe detection to an element.
   * @param {Element} el
   * @param {{ up?: Function, down?: Function, left?: Function, right?: Function }} handlers
   * @param {number} [threshold=50] minimum px distance to count as swipe
   * @returns {Function} cleanup function
   */
  detectSwipe(el, handlers, threshold = 50) {
    let startX = 0;
    let startY = 0;

    const onStart = e => {
      const pos = Utils.Touch.getTouchPos(e);
      startX = pos.x;
      startY = pos.y;
    };

    const onEnd = e => {
      const pos = Utils.Touch.getTouchPos(e);
      const dx = pos.x - startX;
      const dy = pos.y - startY;

      if (Math.abs(dx) > Math.abs(dy)) {
        if (Math.abs(dx) >= threshold) {
          dx < 0 ? handlers.left?.(Math.abs(dx)) : handlers.right?.(dx);
        }
      } else {
        if (Math.abs(dy) >= threshold) {
          dy < 0 ? handlers.up?.(Math.abs(dy)) : handlers.down?.(dy);
        }
      }
    };

    el.addEventListener('touchstart', onStart, { passive: true });
    el.addEventListener('touchend',   onEnd,   { passive: true });

    return () => {
      el.removeEventListener('touchstart', onStart);
      el.removeEventListener('touchend',   onEnd);
    };
  },

  /**
   * Distinguish tap vs long press on an element.
   * @param {Element} el
   * @param {Function} onTap
   * @param {Function} [onLongPress]
   * @param {number} [threshold=500] ms to qualify as long press
   * @returns {Function} cleanup
   */
  detectTap(el, onTap, onLongPress, threshold = 500) {
    let timer = null;
    let isLong = false;

    const onStart = e => {
      isLong = false;
      timer = setTimeout(() => {
        isLong = true;
        onLongPress?.(e);
      }, threshold);
    };

    const onEnd = e => {
      clearTimeout(timer);
      if (!isLong) onTap(e);
    };

    el.addEventListener('touchstart', onStart, { passive: true });
    el.addEventListener('touchend',   onEnd,   { passive: true });

    return () => {
      el.removeEventListener('touchstart', onStart);
      el.removeEventListener('touchend',   onEnd);
    };
  },

  /**
   * Extract { x, y } from a TouchEvent or MouseEvent.
   * @param {TouchEvent|MouseEvent} event
   * @returns {{ x: number, y: number }}
   */
  getTouchPos(event) {
    if (event.changedTouches?.length) {
      return { x: event.changedTouches[0].clientX, y: event.changedTouches[0].clientY };
    }
    return { x: event.clientX, y: event.clientY };
  },
};
```

- [ ] **Step 5: Add Utils.Audio**

```javascript
// ── Audio ────────────────────────────────────────────────────────
Utils.Audio = {
  /** Tracks whether a user gesture has occurred (needed for autoplay gate). */
  _gestureUnlocked: false,
  _pendingPlays: [],

  /** Call this once on first user interaction to unlock audio context. */
  _unlockGate() {
    if (Utils.Audio._gestureUnlocked) return;
    Utils.Audio._gestureUnlocked = true;
    Utils.Audio._pendingPlays.forEach(fn => fn());
    Utils.Audio._pendingPlays = [];
  },

  /**
   * Create an audio controller for a given src.
   * @param {string} src
   * @param {{ loop?: boolean, volume?: number }} [options]
   * @returns {{ play: Function, pause: Function, fadeIn: Function, fadeOut: Function, setVolume: Function, el: HTMLAudioElement }}
   */
  createAudio(src, options = {}) {
    const el = new Audio(src);
    el.loop   = options.loop   ?? false;
    el.volume = options.volume ?? 1;
    el.preload = 'auto';

    const controller = {
      el,

      /** @returns {void} */
      play() {
        const attempt = () => el.play().catch(() => {});
        if (Utils.Audio._gestureUnlocked) {
          attempt();
        } else {
          Utils.Audio._pendingPlays.push(attempt);
        }
      },

      /** @returns {void} */
      pause() {
        el.pause();
      },

      /**
       * Fade volume from 0 to target over duration ms.
       * @param {number} [duration=500]
       * @returns {Promise<void>}
       */
      async fadeIn(duration = 500) {
        el.volume = 0;
        controller.play();
        const start = performance.now();
        const target = options.volume ?? 1;
        return new Promise(resolve => {
          const tick = now => {
            const t = Math.min((now - start) / duration, 1);
            el.volume = Utils.Anim.ease(t) * target;
            if (t < 1) requestAnimationFrame(tick);
            else resolve();
          };
          requestAnimationFrame(tick);
        });
      },

      /**
       * Fade volume to 0 over duration ms, then pause.
       * @param {number} [duration=500]
       * @returns {Promise<void>}
       */
      async fadeOut(duration = 500) {
        const start = performance.now();
        const startVol = el.volume;
        return new Promise(resolve => {
          const tick = now => {
            const t = Math.min((now - start) / duration, 1);
            el.volume = startVol * (1 - Utils.Anim.ease(t));
            if (t < 1) requestAnimationFrame(tick);
            else { el.pause(); el.volume = startVol; resolve(); }
          };
          requestAnimationFrame(tick);
        });
      },

      /**
       * @param {number} vol  0–1
       */
      setVolume(vol) {
        el.volume = Utils.Anim.clamp(vol, 0, 1);
      },
    };

    return controller;
  },
};

// Unlock audio gate on first touch or click
document.addEventListener('touchstart', Utils.Audio._unlockGate, { once: true, passive: true });
document.addEventListener('click',      Utils.Audio._unlockGate, { once: true });
```

- [ ] **Step 6: Add Utils.Storage**

```javascript
// ── Storage ──────────────────────────────────────────────────────
Utils.Storage = (() => {
  const _mem = {};
  let _available = false;

  try {
    const k = '__test__';
    localStorage.setItem(k, k);
    localStorage.removeItem(k);
    _available = true;
  } catch (_) { /* localStorage not available — fall back to in-memory */ }

  /**
   * Prefix a key with the app namespace.
   * @param {string} key
   * @returns {string}
   */
  const ns = key => `${CONFIG.STORAGE_PREFIX}${key}`;

  return {
    /**
     * Save a value (JSON-serialised).
     * @param {string} key
     * @param {*} value
     */
    save(key, value) {
      const serialised = JSON.stringify(value);
      if (_available) {
        try { localStorage.setItem(ns(key), serialised); } catch (_) { _mem[key] = serialised; }
      } else {
        _mem[key] = serialised;
      }
    },

    /**
     * Load a value, returning fallback if not found or parse fails.
     * @param {string} key
     * @param {*} [fallback=null]
     * @returns {*}
     */
    load(key, fallback = null) {
      try {
        const raw = _available ? localStorage.getItem(ns(key)) : _mem[key];
        return raw !== null && raw !== undefined ? JSON.parse(raw) : fallback;
      } catch (_) {
        return fallback;
      }
    },

    /**
     * Remove a stored value.
     * @param {string} key
     */
    remove(key) {
      if (_available) { try { localStorage.removeItem(ns(key)); } catch (_) {} }
      delete _mem[key];
    },
  };
})();
```

- [ ] **Step 7: Add Utils.Viewport**

```javascript
// ── Viewport ─────────────────────────────────────────────────────
Utils.Viewport = {
  /** @returns {{ width: number, height: number }} */
  getSize() {
    return { width: window.innerWidth, height: window.innerHeight };
  },

  /** @returns {'portrait'|'landscape'} */
  getOrientation() {
    return window.innerHeight >= window.innerWidth ? 'portrait' : 'landscape';
  },

  /**
   * Attach a debounced resize listener.
   * @param {Function} handler  called with { width, height }
   * @returns {Function} unsubscribe
   */
  onResize(handler) {
    const debouncedHandler = Utils.Perf.debounce(() => {
      handler(Utils.Viewport.getSize());
    }, 150);
    window.addEventListener('resize', debouncedHandler);
    return () => window.removeEventListener('resize', debouncedHandler);
  },

  /**
   * Read computed safe-area insets (px numbers).
   * @returns {{ top: number, bottom: number, left: number, right: number }}
   */
  getSafeArea() {
    const parse = v => parseFloat(v) || 0;
    const s = getComputedStyle(document.documentElement);
    return {
      top:    parse(s.getPropertyValue('--safe-top')),
      bottom: parse(s.getPropertyValue('--safe-bottom')),
      left:   parse(s.getPropertyValue('--safe-left')),
      right:  parse(s.getPropertyValue('--safe-right')),
    };
  },
};
```

- [ ] **Step 8: Add Utils.Device**

```javascript
// ── Device ───────────────────────────────────────────────────────
Utils.Device = {
  /** @returns {boolean} */
  hasTouch() {
    return navigator.maxTouchPoints > 0 || 'ontouchstart' in window;
  },

  /** @returns {boolean} */
  prefersReducedMotion() {
    return window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  },

  /**
   * Listen to Page Visibility API changes.
   * @param {Function} handler  called with { hidden: boolean }
   * @returns {Function} unsubscribe
   */
  onVisibilityChange(handler) {
    const fn = () => handler({ hidden: document.hidden });
    document.addEventListener('visibilitychange', fn);
    return () => document.removeEventListener('visibilitychange', fn);
  },
};
```

- [ ] **Step 9: Add Utils.Timing**

```javascript
// ── Timing ───────────────────────────────────────────────────────
Utils.Timing = {
  /**
   * Promise-based delay.
   * @param {number} ms
   * @returns {Promise<void>}
   */
  wait(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
  },

  /**
   * Create a pausable countdown.
   * @param {number} totalMs
   * @param {Function} onTick   called with remaining ms each tick
   * @param {Function} onComplete
   * @returns {{ start: Function, pause: Function, resume: Function, cancel: Function, remaining: Function }}
   */
  createCountdown(totalMs, onTick, onComplete) {
    let remaining = totalMs;
    let interval = null;
    const TICK = CONFIG.COUNTDOWN_DELAY;

    const tick = () => {
      remaining -= TICK;
      onTick(remaining);
      if (remaining <= 0) {
        clearInterval(interval);
        onComplete();
      }
    };

    return {
      start()    { interval = setInterval(tick, TICK); onTick(remaining); },
      pause()    { clearInterval(interval); interval = null; },
      resume()   { if (!interval) interval = setInterval(tick, TICK); },
      cancel()   { clearInterval(interval); remaining = totalMs; },
      remaining() { return remaining; },
    };
  },

  /**
   * Auto-cleanup repeating interval.
   * @param {Function} fn
   * @param {number} ms
   * @returns {{ cancel: Function }}
   */
  createInterval(fn, ms) {
    const id = setInterval(fn, ms);
    return { cancel: () => clearInterval(id) };
  },
};
```

- [ ] **Step 10: Verify Utils in browser console**

```javascript
// DOM
Utils.DOM.$('#section-countdown')          // → <section id="section-countdown">
Utils.DOM.$$('.section').length            // → 6
Utils.Anim.clamp(150, 0, 100)             // → 100
Utils.Anim.lerp(0, 10, 0.5)              // → 5
Utils.Timing.wait(100).then(() => console.log('wait ok'))  // → "wait ok" after 100ms
Utils.Storage.save('test', { a: 1 })
Utils.Storage.load('test')                 // → { a: 1 }
Utils.Viewport.getSize()                   // → { width: N, height: N }
Utils.Device.prefersReducedMotion()        // → true or false
Utils.Anim.getCSSVar('--color-coral')      // → "#FF6B6B"
```

- [ ] **Step 11: Commit**

```bash
git add index.html
git commit -m "feat: add Utils (DOM, Perf, Anim, Touch, Audio, Storage, Viewport, Device, Timing)"
```

---

### Task 4: AssetManager + EventBus

**Files:**
- Modify: `index.html` (inside `<script>`, after Utils)

**Interfaces:**
- Produces: `AssetManager`, `EventBus`
- `EventBus` consumed by: AnimationManager, NavigationManager, ExperienceDirector, CameraManager, ParticleSystem, AudioManager

- [ ] **Step 1: Add AssetManager**

```javascript
// ═══════════════════════════════════════════════════════════════
// AssetManager — centralises all asset loading
// ═══════════════════════════════════════════════════════════════

const AssetManager = (() => {
  const _images  = new Map();
  const _audio   = new Map();
  const _progress = { loaded: 0, total: 0 };
  const _listeners = new Set();

  const _notify = () => {
    const progress = _progress.total === 0 ? 1 : _progress.loaded / _progress.total;
    _listeners.forEach(fn => fn(progress));
  };

  return {
    /**
     * Preload an array of assets.
     * @param {Array<{ id: string, type: 'image'|'audio', src: string, options?: Object }>} assets
     * @returns {Promise<void>}
     */
    async preload(assets) {
      if (!assets.length) return;
      _progress.total += assets.length;

      await Promise.all(assets.map(({ id, type, src, options }) => {
        if (type === 'image') {
          return new Promise((resolve, reject) => {
            const img = new Image();
            img.onload  = () => { _images.set(id, img); _progress.loaded++; _notify(); resolve(); };
            img.onerror = reject;
            img.src = src;
          });
        }
        if (type === 'audio') {
          const controller = Utils.Audio.createAudio(src, options);
          _audio.set(id, controller);
          _progress.loaded++;
          _notify();
          return Promise.resolve();
        }
      }));
    },

    /**
     * @param {string} id
     * @returns {HTMLImageElement|null}
     */
    getImage(id) { return _images.get(id) ?? null; },

    /**
     * @param {string} id
     * @returns {Object|null}  audio controller
     */
    getAudio(id) { return _audio.get(id) ?? null; },

    /**
     * Listen to load progress (0–1).
     * @param {Function} handler
     * @returns {Function} unsubscribe
     */
    onProgress(handler) {
      _listeners.add(handler);
      return () => _listeners.delete(handler);
    },
  };
})();
```

- [ ] **Step 2: Add EventBus**

```javascript
// ═══════════════════════════════════════════════════════════════
// EventBus — central pub/sub for all cross-module communication
// ═══════════════════════════════════════════════════════════════

const EventBus = (() => {
  /** @type {Map<string, Set<Function>>} */
  const _handlers = new Map();

  return {
    /**
     * Subscribe to an event.
     * @param {string} event
     * @param {Function} handler
     * @returns {Function} unsubscribe
     */
    on(event, handler) {
      if (!_handlers.has(event)) _handlers.set(event, new Set());
      _handlers.get(event).add(handler);
      return () => EventBus.off(event, handler);
    },

    /**
     * Unsubscribe a handler from an event.
     * @param {string} event
     * @param {Function} handler
     */
    off(event, handler) {
      _handlers.get(event)?.delete(handler);
    },

    /**
     * Emit an event with optional data payload.
     * @param {string} event
     * @param {*} [data]
     */
    emit(event, data) {
      _handlers.get(event)?.forEach(fn => fn(data));
    },

    /**
     * Subscribe to an event exactly once.
     * @param {string} event
     * @param {Function} handler
     */
    once(event, handler) {
      const unsub = EventBus.on(event, data => {
        unsub();
        handler(data);
      });
    },
  };
})();
```

- [ ] **Step 3: Verify in console**

```javascript
// EventBus test
const unsub = EventBus.on('test:event', data => console.log('received:', data));
EventBus.emit('test:event', { x: 42 });   // → "received: { x: 42 }"
unsub();
EventBus.emit('test:event', { x: 42 });   // → nothing (unsubscribed)

// once test
EventBus.once('test:once', d => console.log('once:', d));
EventBus.emit('test:once', 1);             // → "once: 1"
EventBus.emit('test:once', 2);             // → nothing

// AssetManager preload (empty)
AssetManager.preload([]).then(() => console.log('preload ok'));  // → "preload ok"
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add AssetManager and EventBus"
```

---

### Task 5: AnimationManager + AppState

**Files:**
- Modify: `index.html` (inside `<script>`, after EventBus)

**Interfaces:**
- Produces: `AnimationManager`, `AppState`
- Consumes: `EventBus`, `Utils.Storage`, `CONFIG`

- [ ] **Step 1: Add AnimationManager**

```javascript
// ═══════════════════════════════════════════════════════════════
// AnimationManager — global animation state + section lifecycle
// ═══════════════════════════════════════════════════════════════

const AnimationManager = (() => {
  const _state = {
    current:   0,
    previous:  null,
    direction: 'down',
    locked:    false,
    paused:    false,
    history:   [],
    sections:  {},      // index → SectionController
    completed: new Set(),
  };

  return {
    /** Read-only access to current state snapshot. */
    get state() { return { ..._state, completed: new Set(_state.completed) }; },

    /**
     * Register a section controller.
     * @param {number} index
     * @param {Object} controller  implements SectionBase interface
     */
    registerSection(index, controller) {
      controller.index = index;
      _state.sections[index] = controller;
    },

    /**
     * Mark a section as completed (its primary experience is done).
     * @param {number} index
     */
    markComplete(index) {
      _state.sections[index].completed = true;
      _state.completed.add(index);
      EventBus.emit('section:completed', { index });
    },

    /**
     * @param {number} index
     * @returns {boolean}
     */
    isComplete(index) {
      return _state.completed.has(index);
    },

    /**
     * Update current/previous section indices and navigation history.
     * Called by NavigationManager during transition.
     * @param {number} to
     * @param {'up'|'down'} direction
     */
    setActive(to, direction) {
      _state.previous  = _state.current;
      _state.current   = to;
      _state.direction = direction;
      _state.history.push(to);
    },

    /** Lock transitions (transition in progress). */
    lock()   { _state.locked = true; },
    /** Unlock transitions. */
    unlock() { _state.locked = false; },
    /** @returns {boolean} */
    isLocked() { return _state.locked; },

    /**
     * Pause all active section animations (Page Visibility API).
     */
    pause() {
      if (_state.paused) return;
      _state.paused = true;
      const current = _state.sections[_state.current];
      current?.pause?.();
      EventBus.emit('particles:pause');
    },

    /**
     * Resume all active section animations.
     */
    resume() {
      if (!_state.paused) return;
      _state.paused = false;
      const current = _state.sections[_state.current];
      current?.resume?.();
      EventBus.emit('particles:resume');
    },

    /** Direct access to a section controller by index. */
    getSection(index) { return _state.sections[index] ?? null; },
  };
})();
```

- [ ] **Step 2: Add AppState**

```javascript
// ═══════════════════════════════════════════════════════════════
// AppState — single source of truth for runtime state
// ═══════════════════════════════════════════════════════════════

const AppState = (() => {
  const PERSISTED_KEYS = new Set(['music', 'completedSections', 'giftOpened', 'easterEggs']);

  const _defaults = {
    // Persisted across page refresh
    music:             true,
    completedSections: [],
    giftOpened:        false,
    easterEggs:        [],

    // Session only
    particles:        true,
    galleryIndex:     0,
    heartsCollected:  0,
    currentSection:   0,
    transitioning:    false,
  };

  const _state = { ..._defaults };

  // Restore persisted keys from storage
  PERSISTED_KEYS.forEach(key => {
    const stored = Utils.Storage.load(key);
    if (stored !== null) _state[key] = stored;
  });

  return {
    /**
     * Get a state value.
     * @param {string} key
     * @returns {*}
     */
    get(key) { return _state[key]; },

    /**
     * Set a state value, persisting it if it's a persisted key.
     * @param {string} key
     * @param {*} value
     */
    set(key, value) {
      _state[key] = value;
      if (PERSISTED_KEYS.has(key)) Utils.Storage.save(key, value);
    },

    /**
     * Reset all state to defaults and clear persisted storage.
     */
    reset() {
      PERSISTED_KEYS.forEach(key => Utils.Storage.remove(key));
      Object.assign(_state, _defaults);
    },
  };
})();
```

- [ ] **Step 3: Verify in console**

```javascript
AppState.get('music')                  // → true
AppState.set('galleryIndex', 3)
AppState.get('galleryIndex')           // → 3
AppState.set('music', false)
Utils.Storage.load('music')           // → false (persisted)
AppState.reset()
AppState.get('music')                  // → true (reset to default)

AnimationManager.isLocked()           // → false
AnimationManager.lock()
AnimationManager.isLocked()           // → true
AnimationManager.unlock()
AnimationManager.isLocked()           // → false
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add AnimationManager and AppState"
```

---

### Task 6: AnimationTimeline

**Files:**
- Modify: `index.html` (inside `<script>`, after AppState)

**Interfaces:**
- Produces: `AnimationTimeline`
- Consumes: `Utils.Timing.wait`

- [ ] **Step 1: Add AnimationTimeline**

```javascript
// ═══════════════════════════════════════════════════════════════
// AnimationTimeline — chainable sequential step runner
// Replaces nested setTimeout patterns across all modules.
// ═══════════════════════════════════════════════════════════════

const AnimationTimeline = {
  /**
   * Create a new timeline.
   * @returns {Timeline}
   */
  create() {
    const _steps = [];
    let _cancelled = false;

    /** @type {Timeline} */
    const timeline = {
      /**
       * Wait for ms milliseconds before next step.
       * @param {number} ms
       * @returns {Timeline}
       */
      wait(ms) {
        _steps.push(() => Utils.Timing.wait(ms));
        return timeline;
      },

      /**
       * Run a sync or async function as a step.
       * @param {Function} fn
       * @returns {Timeline}
       */
      run(fn) {
        _steps.push(fn);
        return timeline;
      },

      /**
       * Execute all steps in order. Resolves when complete or cancelled.
       * @returns {Promise<void>}
       */
      async play() {
        _cancelled = false;
        for (const step of _steps) {
          if (_cancelled) return;
          await step();
        }
      },

      /**
       * Abort the currently playing timeline after the current step completes.
       */
      cancel() {
        _cancelled = true;
      },
    };

    return timeline;
  },
};
```

- [ ] **Step 2: Verify in console**

```javascript
// Basic sequence test
const log = [];
await AnimationTimeline.create()
  .run(() => log.push('a'))
  .wait(50)
  .run(() => log.push('b'))
  .wait(50)
  .run(() => log.push('c'))
  .play();

console.log(log);  // → ['a', 'b', 'c']

// Cancel test
const t = AnimationTimeline.create()
  .run(() => console.log('step 1'))
  .wait(200)
  .run(() => console.log('step 2 — should NOT appear'));
t.play();
t.cancel();
// After 200ms: only "step 1" printed
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add AnimationTimeline"
```

---

### Task 7: CameraManager

**Files:**
- Modify: `index.html` (inside `<script>`, after AnimationTimeline)

**Interfaces:**
- Produces: `CameraManager`
- Consumes: `Utils.Anim.setCSSVar`, `Utils.Timing.wait`, `CONFIG.CAMERA`, `EventBus`

- [ ] **Step 1: Add CameraManager**

```javascript
// ═══════════════════════════════════════════════════════════════
// CameraManager — global cinematic effects via CSS custom props
// All effects mutate CSS variables; transitions handled by CSS.
// ═══════════════════════════════════════════════════════════════

const CameraManager = (() => {
  const set = (name, val) => Utils.Anim.setCSSVar(name, val);

  /**
   * Animate a CSS variable from current value to target over duration.
   * Uses rAF loop for smooth interpolation.
   * @param {string} varName  CSS custom property name
   * @param {number} from
   * @param {number} to
   * @param {number} duration  ms
   * @param {string} [unit='']  appended to value (e.g. 'px')
   * @returns {Promise<void>}
   */
  const animateVar = (varName, from, to, duration, unit = '') => {
    return new Promise(resolve => {
      const start = performance.now();
      const tick = now => {
        const t = Math.min((now - start) / duration, 1);
        const val = Utils.Anim.lerp(from, to, Utils.Anim.ease(t));
        set(varName, `${val}${unit}`);
        if (t < 1) requestAnimationFrame(tick);
        else resolve();
      };
      requestAnimationFrame(tick);
    });
  };

  return {
    /**
     * Zoom the viewport in to amount (e.g. 1.03), then ease back.
     * @param {number} [amount=CONFIG.CAMERA.ZOOM_AMOUNT]
     * @param {number} [duration=CONFIG.CAMERA.ZOOM_DURATION]
     * @returns {Promise<void>}
     */
    async zoomIn(amount = CONFIG.CAMERA.ZOOM_AMOUNT, duration = CONFIG.CAMERA.ZOOM_DURATION) {
      await animateVar('--camera-scale', 1, amount, duration / 2);
      await animateVar('--camera-scale', amount, 1, duration / 2);
    },

    /**
     * Zoom the viewport out (scale < 1), then ease back.
     * @param {number} [amount=0.97]
     * @param {number} [duration=CONFIG.CAMERA.ZOOM_DURATION]
     * @returns {Promise<void>}
     */
    async zoomOut(amount = 0.97, duration = CONFIG.CAMERA.ZOOM_DURATION) {
      await animateVar('--camera-scale', 1, amount, duration / 2);
      await animateVar('--camera-scale', amount, 1, duration / 2);
    },

    /**
     * Blur the viewport, then unblur.
     * @param {number} [amount=4]  px
     * @param {number} [duration=400]
     * @returns {Promise<void>}
     */
    async blur(amount = 4, duration = 400) {
      await animateVar('--camera-blur', 0, amount, duration, 'px');
    },

    /**
     * Remove blur.
     * @param {number} [duration=400]
     * @returns {Promise<void>}
     */
    async unblur(duration = 400) {
      const current = parseFloat(Utils.Anim.getCSSVar('--camera-blur')) || 0;
      await animateVar('--camera-blur', current, 0, duration, 'px');
    },

    /**
     * Set global brightness (1 = normal, 0 = black, 2 = bright).
     * @param {number} value
     * @param {number} [duration=400]
     * @returns {Promise<void>}
     */
    async setBrightness(value, duration = 400) {
      const current = parseFloat(Utils.Anim.getCSSVar('--camera-brightness')) || 1;
      await animateVar('--camera-brightness', current, value, duration);
    },

    /**
     * Set vignette overlay opacity (0–1).
     * @param {number} opacity
     * @param {number} [duration=400]
     * @returns {Promise<void>}
     */
    async setVignette(opacity, duration = 400) {
      const current = parseFloat(Utils.Anim.getCSSVar('--camera-vignette')) || 0;
      await animateVar('--camera-vignette', current, opacity, duration);
    },

    /**
     * Screen shake effect — translates viewport back and forth.
     * @param {number} [intensity=CONFIG.CAMERA.SHAKE_INTENSITY]
     * @param {number} [duration=CONFIG.CAMERA.SHAKE_DURATION]
     * @returns {Promise<void>}
     */
    async shake(intensity = CONFIG.CAMERA.SHAKE_INTENSITY, duration = CONFIG.CAMERA.SHAKE_DURATION) {
      const viewport = document.getElementById('viewport');
      const STEPS = 8;
      const stepDuration = duration / STEPS;

      for (let i = 0; i < STEPS; i++) {
        const x = (i % 2 === 0 ? 1 : -1) * intensity * (1 - i / STEPS);
        const y = Utils.Anim.rand(-intensity * 0.5, intensity * 0.5) * (1 - i / STEPS);
        viewport.style.transform = `translate(${x}px, ${y}px) scale(var(--camera-scale))`;
        await Utils.Timing.wait(stepDuration);
      }
      viewport.style.transform = 'scale(var(--camera-scale))';
    },

    /**
     * Named composite presets for common cinematic moments.
     * @param {'gift-reveal'|'countdown-finish'|'confetti-burst'} name
     * @returns {Promise<void>}
     */
    async applyPreset(name) {
      switch (name) {
        case 'gift-reveal':
          return AnimationTimeline.create()
            .run(() => CameraManager.setVignette(0.4, 300))
            .run(() => CameraManager.blur(2, 300))
            .wait(400)
            .run(() => CameraManager.unblur(600))
            .run(() => CameraManager.zoomIn(1.04, 800))
            .wait(600)
            .run(() => CameraManager.setVignette(0, 400))
            .play();

        case 'countdown-finish':
          return AnimationTimeline.create()
            .run(() => CameraManager.shake())
            .run(() => CameraManager.setBrightness(1.3, 200))
            .wait(200)
            .run(() => CameraManager.setBrightness(1, 400))
            .play();

        case 'confetti-burst':
          return AnimationTimeline.create()
            .run(() => CameraManager.shake(4, 300))
            .run(() => CameraManager.zoomIn(1.02, 500))
            .play();

        default:
          console.warn(`CameraManager: unknown preset '${name}'`);
          return Promise.resolve();
      }
    },

    /**
     * Reset all camera effects instantly (no animation).
     */
    reset() {
      set('--camera-scale', '1');
      set('--camera-blur', '0px');
      set('--camera-brightness', '1');
      set('--camera-vignette', '0');
      const viewport = document.getElementById('viewport');
      viewport.style.transform = 'scale(var(--camera-scale))';
    },
  };
})();

// React to camera:effect events from ExperienceDirector
EventBus.on('camera:effect', ({ preset }) => CameraManager.applyPreset(preset));
```

- [ ] **Step 2: Verify in console**

```javascript
// Should see viewport briefly zoom in and back
CameraManager.zoomIn().then(() => console.log('zoom done'));

// Should see screen shake
CameraManager.shake().then(() => console.log('shake done'));

// Should darken and recover
CameraManager.setBrightness(0.3, 300).then(() => CameraManager.setBrightness(1, 300));

// Preset
CameraManager.applyPreset('countdown-finish').then(() => console.log('preset done'));

// Reset
CameraManager.reset();  // all effects cleared instantly
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add CameraManager with zoom, shake, blur, vignette, and presets"
```

---

### Task 8: NavigationManager

**Files:**
- Modify: `index.html` (inside `<script>`, after CameraManager)

**Interfaces:**
- Produces: `NavigationManager`
- Consumes: `AnimationManager`, `EventBus`, `Utils.Touch`, `Utils.Device`, `CONFIG`
- Emits: `transition:start`, `transition:end`, `input:swipe-up`, `input:swipe-down`, `input:key-up`, `input:key-down`
- Called by: `ExperienceDirector` only (via `goToSection`)

- [ ] **Step 1: Add NavigationManager**

```javascript
// ═══════════════════════════════════════════════════════════════
// NavigationManager — knows HOW to transition, not WHEN.
// Only ExperienceDirector may call goToSection().
// Gesture/key inputs are forwarded as events — Director decides.
// ═══════════════════════════════════════════════════════════════

const NavigationManager = (() => {
  const _sections = () => Utils.DOM.$$('.section');
  const TOTAL     = () => _sections().length;

  /**
   * Apply CSS class positioning to all sections relative to active index.
   * @param {number} activeIndex
   */
  const _repositionAll = activeIndex => {
    _sections().forEach((el, i) => {
      el.classList.remove('section--above', 'section--active', 'section--below');
      if (i < activeIndex)      el.classList.add('section--above');
      else if (i === activeIndex) el.classList.add('section--active');
      else                       el.classList.add('section--below');
    });
  };

  /**
   * Run a full transition from one section to another.
   * @param {number} fromIndex
   * @param {number} toIndex
   * @param {'up'|'down'} direction
   * @returns {Promise<void>}
   */
  const _runTransition = async (fromIndex, toIndex, direction) => {
    const fromEl = _sections()[fromIndex];
    const toEl   = _sections()[toIndex];
    const fromCtrl = AnimationManager.getSection(fromIndex);
    const toCtrl   = AnimationManager.getSection(toIndex);

    AnimationManager.lock();
    AppState.set('transitioning', true);
    EventBus.emit('transition:start', { from: fromIndex, to: toIndex, direction });

    // 1. Section leave lifecycle + section-defined exit animation
    await fromCtrl?.leave?.();
    if (!Utils.Device.prefersReducedMotion()) {
      await fromCtrl?.transitionOut?.();
    }

    // 2. Enable CSS transitions on both elements for the slide
    if (!Utils.Device.prefersReducedMotion()) {
      fromEl.classList.add('section--transitioning');
      toEl.classList.add('section--transitioning');
    }

    // 3. Update AnimationManager state
    AnimationManager.setActive(toIndex, direction);
    AppState.set('currentSection', toIndex);

    // 4. Reposition all sections
    _repositionAll(toIndex);

    // 5. Wait for CSS transition to complete (or skip if reduced motion)
    if (!Utils.Device.prefersReducedMotion()) {
      await new Promise(resolve => {
        const onEnd = () => { fromEl.removeEventListener('transitionend', onEnd); resolve(); };
        fromEl.addEventListener('transitionend', onEnd);
        // Fallback in case transitionend doesn't fire
        setTimeout(resolve, CONFIG.TRANSITION_SPEED + 50);
      });
      fromEl.classList.remove('section--transitioning');
      toEl.classList.remove('section--transitioning');
    }

    // 6. Section enter lifecycle + section-defined enter animation
    if (!Utils.Device.prefersReducedMotion()) {
      await toCtrl?.transitionIn?.();
    }
    await toCtrl?.enter?.();

    AnimationManager.unlock();
    AppState.set('transitioning', false);
    EventBus.emit('transition:end', { from: fromIndex, to: toIndex });
  };

  return {
    /**
     * Transition to a target section. Called only by ExperienceDirector.
     * @param {number} index
     * @param {'up'|'down'} [direction]  inferred from index delta if omitted
     * @returns {Promise<void>}
     */
    async goToSection(index, direction) {
      if (AnimationManager.isLocked()) return;
      const current = AnimationManager.state.current;
      if (index === current) return;
      if (index < 0 || index >= TOTAL()) return;

      const dir = direction ?? (index > current ? 'down' : 'up');
      await _runTransition(current, index, dir);
    },

    /** @returns {number} total number of sections (dynamic) */
    get total() { return TOTAL(); },

    /**
     * Bind swipe and keyboard inputs.
     * Forwards intent events to EventBus — Director decides what happens.
     */
    bindInputs() {
      // Touch swipe on viewport
      Utils.Touch.detectSwipe(document.getElementById('viewport'), {
        up:   distance => EventBus.emit('input:swipe-up',   { distance }),
        down: distance => EventBus.emit('input:swipe-down', { distance }),
      });

      // Keyboard arrow keys
      Utils.DOM.on(document, 'keydown', e => {
        if (e.key === 'ArrowUp'   || e.key === 'ArrowLeft')  EventBus.emit('input:key-up');
        if (e.key === 'ArrowDown' || e.key === 'ArrowRight') EventBus.emit('input:key-down');
      });
    },
  };
})();
```

- [ ] **Step 2: Verify in console**

Before the ExperienceDirector exists, test NavigationManager directly (only for this verification step):

```javascript
// Verify sections are detected
NavigationManager.total  // → 6

// Verify direct call works (we'll route through Director after Task 9)
// Listen to transition events
EventBus.on('transition:start', d => console.log('start:', d));
EventBus.on('transition:end',   d => console.log('end:', d));

// Manually call (bypassing Director — for testing only)
NavigationManager.goToSection(1).then(() => console.log('done'));
// Expected: "start: {from:0, to:1, direction:'down'}" → section 1 slides in → "end: ..."

// Navigate back
NavigationManager.goToSection(0).then(() => console.log('back'));
```

Visually confirm: section slides up smoothly when going to index 1, slides back when returning to 0.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add NavigationManager with vertical slide transitions and input event forwarding"
```

---

### Task 9: ExperienceDirector

**Files:**
- Modify: `index.html` (inside `<script>`, after NavigationManager)

**Interfaces:**
- Produces: `ExperienceDirector`
- Consumes: `EventBus`, `NavigationManager`, `AnimationManager`, `AppState`, `CameraManager`, `AnimationTimeline`, `Utils.Timing`
- Is the ONLY module that calls `NavigationManager.goToSection()`

- [ ] **Step 1: Add ExperienceDirector**

```javascript
// ═══════════════════════════════════════════════════════════════
// ExperienceDirector — the brain. Owns the story flow.
// Only this module may call NavigationManager.goToSection().
// ═══════════════════════════════════════════════════════════════

const ExperienceDirector = (() => {
  /** Active timeline — cancel on skipTo/restart */
  let _activeTimeline = null;

  /**
   * Cancel any running timeline.
   */
  const _cancelActive = () => {
    _activeTimeline?.cancel();
    _activeTimeline = null;
  };

  /**
   * Navigate to a section — the only call site for goToSection in the whole app.
   * @param {number} index
   * @param {'up'|'down'} [direction]
   * @returns {Promise<void>}
   */
  const _go = (index, direction) => NavigationManager.goToSection(index, direction);

  return {
    /**
     * Wire all EventBus listeners. Called once by App.init().
     */
    init() {
      // ── Input routing ────────────────────────────────────────
      EventBus.on('input:swipe-up', () => {
        const { current } = AnimationManager.state;
        _go(current + 1, 'down');
      });

      EventBus.on('input:swipe-down', () => {
        const { current, history } = AnimationManager.state;
        if (current > 0) _go(current - 1, 'up');
      });

      EventBus.on('input:key-down', () => {
        const { current } = AnimationManager.state;
        _go(current + 1, 'down');
      });

      EventBus.on('input:key-up', () => {
        const { current } = AnimationManager.state;
        if (current > 0) _go(current - 1, 'up');
      });

      // ── Section completion sequences ─────────────────────────
      EventBus.on('countdown:complete', () => {
        _cancelActive();
        _activeTimeline = AnimationTimeline.create()
          .run(() => CameraManager.applyPreset('countdown-finish'))
          .run(() => EventBus.emit('confetti:trigger', { intensity: 'high' }))
          .wait(2000)
          .run(() => _go(1, 'down'))
          .play();
      });

      EventBus.on('gallery:completed', () => {
        _cancelActive();
        _activeTimeline = AnimationTimeline.create()
          .wait(600)
          .run(() => _go(4, 'down'))
          .play();
      });

      EventBus.on('game:completed', () => {
        _cancelActive();
        _activeTimeline = AnimationTimeline.create()
          .run(() => CameraManager.applyPreset('confetti-burst'))
          .run(() => EventBus.emit('confetti:trigger', { intensity: 'medium' }))
          .wait(1500)
          .run(() => _go(5, 'down'))
          .play();
      });

      EventBus.on('gift:opened', () => {
        EventBus.emit('camera:effect', { preset: 'gift-reveal' });
        EventBus.emit('confetti:trigger', { intensity: 'high' });
        AppState.set('giftOpened', true);
      });
    },

    // ── Control Methods ─────────────────────────────────────────

    /**
     * Restart experience from section 0, clearing all state.
     */
    restart() {
      _cancelActive();
      AppState.reset();
      CameraManager.reset();
      AnimationManager.getSection(AnimationManager.state.current)?.reset?.();
      _go(0, 'up');
    },

    /**
     * Resume from the last persisted section after a page refresh.
     * Falls back to section 0 if no history.
     */
    resume() {
      const completed = AppState.get('completedSections') ?? [];
      const startSection = completed.length > 0
        ? Math.min(completed.length, NavigationManager.total - 1)
        : 0;

      if (startSection === 0) {
        const section0 = AnimationManager.getSection(0);
        section0?.init?.().then(() => section0?.enter?.());
      } else {
        // Silently position to correct section without transition animation
        AnimationManager.setActive(startSection, 'down');
        AppState.set('currentSection', startSection);
        Utils.DOM.$$('.section').forEach((el, i) => {
          el.classList.remove('section--above', 'section--active', 'section--below');
          if (i < startSection)       el.classList.add('section--above');
          else if (i === startSection) el.classList.add('section--active');
          else                         el.classList.add('section--below');
        });
        const section = AnimationManager.getSection(startSection);
        section?.init?.().then(() => section?.enter?.());
      }
    },

    /**
     * Jump to a section immediately (development / testing use).
     * @param {number} index
     */
    skipTo(index) {
      _cancelActive();
      CameraManager.reset();
      _go(index);
    },

    /**
     * Reset and re-enter the current section.
     */
    replayCurrent() {
      _cancelActive();
      CameraManager.reset();
      const { current } = AnimationManager.state;
      const section = AnimationManager.getSection(current);
      section?.reset?.();
      section?.enter?.();
    },
  };
})();
```

- [ ] **Step 2: Bind inputs via NavigationManager and verify**

This happens in App.init() (Task 12), but verify the Director responds to key events now:

```javascript
// Temporarily wire inputs for testing
NavigationManager.bindInputs();

// In console: press ↓ arrow key → should navigate to section 1
// Press ↑ arrow key → should navigate back to section 0

// Verify Director has exclusive control
// (NavigationManager.goToSection is only called from ExperienceDirector._go)
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add ExperienceDirector with input routing, completion sequences, and control methods"
```

---

### Task 10: SectionController Base + 6 Stub Controllers

**Files:**
- Modify: `index.html` (inside `<script>`, after ExperienceDirector)

**Interfaces:**
- Produces: `Countdown`, `Intro`, `LevelUp`, `Gallery`, `MiniGame`, `Finale`
- Each registered with `AnimationManager.registerSection(index, controller)`
- Consumes: `AnimationManager`, `EventBus`

- [ ] **Step 1: Add the SectionBase factory**

```javascript
// ═══════════════════════════════════════════════════════════════
// SectionController — base factory for section controllers
// All 6 sections implement this interface.
// ═══════════════════════════════════════════════════════════════

/**
 * Create a section controller with default no-op implementations.
 * Override only the methods each section needs.
 * @param {Object} overrides
 * @returns {Object}  SectionController instance
 */
const createSection = (overrides = {}) => ({
  /** Set by AnimationManager.registerSection() */
  index: -1,

  /** True once the section's primary experience is complete */
  completed: false,

  /** @returns {Promise<void>} */
  async init()         {},

  /** @returns {Promise<void>} */
  async enter()        {},

  /** @returns {Promise<void>} */
  async leave()        {},

  /** @returns {void} */
  pause()              {},

  /** @returns {void} */
  resume()             {},

  /** @returns {void} */
  reset()              { this.completed = false; },

  /** Section-defined enter transition. @returns {Promise<void>} */
  async transitionIn() {
    // Default: section is already positioned by CSS — no extra animation
    return Promise.resolve();
  },

  /** Section-defined exit transition. @returns {Promise<void>} */
  async transitionOut() {
    return Promise.resolve();
  },

  // Merge overrides
  ...overrides,
});
```

- [ ] **Step 2: Add 6 stub section controllers**

```javascript
// ── Section 0: Countdown ──────────────────────────────────────
const Countdown = createSection({
  async init()  { console.log('[Countdown] init'); },
  async enter() { console.log('[Countdown] enter'); },
  async leave() { console.log('[Countdown] leave'); },
});

// ── Section 1: Intro ─────────────────────────────────────────
const Intro = createSection({
  async init()  { console.log('[Intro] init'); },
  async enter() { console.log('[Intro] enter'); },
  async leave() { console.log('[Intro] leave'); },
});

// ── Section 2: LevelUp ───────────────────────────────────────
const LevelUp = createSection({
  async init()  { console.log('[LevelUp] init'); },
  async enter() { console.log('[LevelUp] enter'); },
  async leave() { console.log('[LevelUp] leave'); },
});

// ── Section 3: Gallery ───────────────────────────────────────
const Gallery = createSection({
  async init()  { console.log('[Gallery] init'); },
  async enter() { console.log('[Gallery] enter'); },
  async leave() { console.log('[Gallery] leave'); },
});

// ── Section 4: MiniGame ──────────────────────────────────────
const MiniGame = createSection({
  async init()  { console.log('[MiniGame] init'); },
  async enter() { console.log('[MiniGame] enter'); },
  async leave() { console.log('[MiniGame] leave'); },
});

// ── Section 5: Finale ────────────────────────────────────────
const Finale = createSection({
  async init()  { console.log('[Finale] init'); },
  async enter() { console.log('[Finale] enter'); },
  async leave() { console.log('[Finale] leave'); },
});
```

- [ ] **Step 3: Verify stubs in console**

```javascript
// All sections should implement the full interface
const s = createSection();
typeof s.init          // → "function"
typeof s.enter         // → "function"
typeof s.transitionIn  // → "function"
s.completed            // → false
s.reset(); s.completed // → false (reset works)

// Log test
await Countdown.init()   // → "[Countdown] init"
await Gallery.enter()    // → "[Gallery] enter"
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add SectionBase factory and 6 stub section controllers"
```

---

### Task 11: ParticleSystem + AudioManager

**Files:**
- Modify: `index.html` (inside `<script>`, after section controllers)

**Interfaces:**
- Produces: `ParticleSystem`, `AudioManager`
- `ParticleSystem` consumes: `EventBus`, `Utils.DOM`
- `AudioManager` consumes: `Utils.Audio`, `AssetManager`, `AppState`, `EventBus`

- [ ] **Step 1: Add ParticleSystem stub**

```javascript
// ═══════════════════════════════════════════════════════════════
// ParticleSystem — shared overlay layer for all floating effects
// Foundation phase: stubs only. Effects implemented per section.
// ═══════════════════════════════════════════════════════════════

const ParticleSystem = (() => {
  const _containers = {
    particles:  () => document.getElementById('particles-container'),
    balloons:   () => document.getElementById('balloons-container'),
    fireworks:  () => document.getElementById('fireworks-container'),
    sparkles:   () => document.getElementById('sparkles-container'),
    hearts:     () => document.getElementById('hearts-container'),
  };

  let _paused = false;

  return {
    /** @returns {void} */
    init() {
      EventBus.on('particles:pause',  () => ParticleSystem.pause());
      EventBus.on('particles:resume', () => ParticleSystem.resume());
      EventBus.on('confetti:trigger', data => ParticleSystem._fireConfetti(data));
    },

    /**
     * Spawn a named effect into the overlay layer.
     * @param {'balloons'|'hearts'|'sparkles'|'fireworks'|'particles'} effect
     * @param {Object} [options]
     */
    spawn(effect, options = {}) {
      if (_paused) return;
      // Stub: log intent. Real implementations added per section.
      console.log(`[ParticleSystem] spawn: ${effect}`, options);
    },

    /**
     * Clear and remove a named effect's elements.
     * @param {'balloons'|'hearts'|'sparkles'|'fireworks'|'particles'} effect
     */
    clear(effect) {
      const container = _containers[effect]?.();
      if (container) container.innerHTML = '';
    },

    /** Pause all particle animations. */
    pause() { _paused = true; },

    /** Resume particle animations. */
    resume() { _paused = false; },

    /** Clear all overlay containers. */
    clearAll() {
      Object.values(_containers).forEach(fn => { const el = fn(); if (el) el.innerHTML = ''; });
    },

    /**
     * Fire canvas-confetti. Respects intensity option.
     * @param {{ intensity?: 'low'|'medium'|'high' }} [data]
     */
    _fireConfetti(data = {}) {
      if (_paused || Utils.Device.prefersReducedMotion()) return;
      const canvas = document.getElementById('confetti-canvas');
      const myConfetti = confetti.create(canvas, { resize: true, useWorker: true });

      const configs = {
        low:    { particleCount: 50,  spread: 60 },
        medium: { particleCount: 100, spread: 80 },
        high:   { particleCount: 200, spread: 100 },
      };

      const cfg = configs[data.intensity ?? 'medium'];
      myConfetti({ ...cfg, origin: { y: 0.6 } });
    },
  };
})();
```

- [ ] **Step 2: Add AudioManager**

```javascript
// ═══════════════════════════════════════════════════════════════
// AudioManager — global audio with state awareness
// ═══════════════════════════════════════════════════════════════

const AudioManager = (() => {
  /** @type {Map<string, Object>} id → audio controller */
  const _tracks = new Map();

  const _isEnabled = () => AppState.get('music');

  return {
    /**
     * Register an audio track (does not start loading — use AssetManager for preloading).
     * @param {string} id
     * @param {string} src
     * @param {{ loop?: boolean, volume?: number }} [options]
     */
    register(id, src, options = {}) {
      const controller = Utils.Audio.createAudio(src, options);
      _tracks.set(id, controller);
    },

    /**
     * Play a track. No-op if music is disabled.
     * @param {string} id
     */
    play(id) {
      if (!_isEnabled()) return;
      _tracks.get(id)?.play();
    },

    /**
     * Pause a track.
     * @param {string} id
     */
    pause(id) {
      _tracks.get(id)?.pause();
    },

    /** Pause all tracks. */
    pauseAll() {
      _tracks.forEach(c => c.pause());
    },

    /** Resume all tracks (respects music enabled state). */
    resumeAll() {
      if (!_isEnabled()) return;
      _tracks.forEach(c => c.play());
    },

    /**
     * Toggle play/pause for a track. Emits 'music:toggle'.
     * @param {string} id
     */
    toggle(id) {
      const track = _tracks.get(id);
      if (!track) return;
      const el = track.el;
      if (el.paused) {
        this.play(id);
      } else {
        this.pause(id);
      }
      EventBus.emit('music:toggle', { id, playing: !el.paused });
    },

    /**
     * @param {string} id
     * @param {number} vol  0–1
     */
    setVolume(id, vol) {
      _tracks.get(id)?.setVolume(vol);
    },

    /**
     * @param {string} id
     * @param {number} [duration=500]
     * @returns {Promise<void>}
     */
    fadeIn(id, duration = 500) {
      if (!_isEnabled()) return Promise.resolve();
      return _tracks.get(id)?.fadeIn(duration) ?? Promise.resolve();
    },

    /**
     * @param {string} id
     * @param {number} [duration=500]
     * @returns {Promise<void>}
     */
    fadeOut(id, duration = 500) {
      return _tracks.get(id)?.fadeOut(duration) ?? Promise.resolve();
    },
  };
})();
```

- [ ] **Step 3: Verify in console**

```javascript
// ParticleSystem init
ParticleSystem.init();

// Confetti test
EventBus.emit('confetti:trigger', { intensity: 'medium' });
// → confetti bursts on screen

// Pause/resume
EventBus.emit('particles:pause');
EventBus.emit('confetti:trigger', { intensity: 'high' });  // → nothing (paused)
EventBus.emit('particles:resume');
EventBus.emit('confetti:trigger', { intensity: 'low' });   // → confetti

// AudioManager (no src needed to test register)
AudioManager.register('test', 'data:audio/wav;base64,UklGRiQA');
// No error thrown
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add ParticleSystem stub and AudioManager"
```

---

### Task 12: App.init() + Full Verification

**Files:**
- Modify: `index.html` (inside `<script>`, at the very end, after AudioManager)

**Interfaces:**
- Consumes: every module defined above
- Produces: running application

- [ ] **Step 1: Add App.init()**

```javascript
// ═══════════════════════════════════════════════════════════════
// App — entry point; wires all modules together in dependency order
// ═══════════════════════════════════════════════════════════════

const App = {
  async init() {
    // 1. EventBus is already initialised (no-arg construction)

    // 2. AnimationManager is already initialised

    // 3. Preload assets (no-op in foundation phase)
    await AssetManager.preload([]);

    // 4. Init CameraManager (reads DOM — must run after DOM ready)
    CameraManager.reset();

    // 5. Bind navigation inputs
    NavigationManager.bindInputs();

    // 6. Init ParticleSystem (binds EventBus listeners)
    ParticleSystem.init();

    // 7. Register section controllers
    AnimationManager.registerSection(0, Countdown);
    AnimationManager.registerSection(1, Intro);
    AnimationManager.registerSection(2, LevelUp);
    AnimationManager.registerSection(3, Gallery);
    AnimationManager.registerSection(4, MiniGame);
    AnimationManager.registerSection(5, Finale);

    // 8. Init ExperienceDirector (binds all EventBus listeners)
    ExperienceDirector.init();

    // 9. Wire Page Visibility API to AnimationManager
    Utils.Device.onVisibilityChange(({ hidden }) => {
      hidden ? AnimationManager.pause() : AnimationManager.resume();
    });

    // 10. Start the experience (handles fresh start OR refresh resume)
    ExperienceDirector.resume();

    console.log('[App] Ready. Sections:', NavigationManager.total);
  },
};

document.addEventListener('DOMContentLoaded', () => App.init());
```

- [ ] **Step 2: Full system verification — reload the page**

Open browser DevTools console. Reload the page. Expect:

```
[Countdown] init
[Countdown] enter
[App] Ready. Sections: 6
```

No errors in console.

- [ ] **Step 3: Navigation verification**

```javascript
// Swipe down (or press ↓) → navigates to section 1
// Console should show:
// [Countdown] leave
// transition:start emitted
// [Intro] enter
// transition:end emitted

// Swipe up (or press ↑) → navigates back to section 0
// [Intro] leave → [Countdown] enter

// skipTo test
ExperienceDirector.skipTo(3);
// → immediately jumps to Gallery (section 3), no transition lock issues

// replayCurrent test
ExperienceDirector.replayCurrent();
// → [Gallery] reset, [Gallery] enter

// restart test
ExperienceDirector.restart();
// → returns to section 0, AppState reset
```

- [ ] **Step 4: Page Visibility verification**

Switch to another tab → switch back.  
Console should show `[Countdown] pause` and `[Countdown] resume` calls (once sections implement them — foundation logs nothing, which is correct).  
No JS errors.

- [ ] **Step 5: CameraManager integration verification**

```javascript
// Director sequences a countdown:complete
EventBus.emit('countdown:complete');
// Expected sequence:
// → CameraManager shake
// → confetti burst
// → 2000ms wait
// → slides to section 1 (Intro enters)
```

- [ ] **Step 6: Verify at 768px width (iPad target)**

Resize browser to 768px wide. Verify:
- Sections fill full viewport
- No horizontal overflow
- Touch swipe works (test with DevTools device emulation → iPad)
- Layer stack is correct in DevTools (section → overlay → camera → ui)

- [ ] **Step 7: Final commit**

```bash
git add index.html
git commit -m "feat: wire App.init() — full architecture scaffold complete"
```

---

## Post-Build Checklist

After Task 12 completes, verify the following before handing off to section content work:

- [ ] 6 section stubs present and registered
- [ ] Navigation works in both directions (swipe + keyboard)
- [ ] ExperienceDirector is sole caller of `NavigationManager.goToSection()`
- [ ] Page Visibility API pauses/resumes correctly
- [ ] `localStorage` keys are `bd_`-prefixed
- [ ] `confetti:trigger` fires confetti on canvas
- [ ] `CameraManager.reset()` clears all CSS variables
- [ ] `ExperienceDirector.skipTo(N)` jumps without errors for N = 0–5
- [ ] `ExperienceDirector.restart()` resets AppState and returns to section 0
- [ ] No console errors on load, navigation, or tab switch
- [ ] No animation of `top`/`left`/`width`/`height` anywhere
- [ ] `prefersReducedMotion` skips all CSS transitions when enabled
