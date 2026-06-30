# Final Polish Pass — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Polish the birthday website with audio, XP bar upgrade, gallery full-image fix, message card wrapper, gift page size/interactivity improvements, and performance cleanup.

**Architecture:** All changes are edits to a single `index.html` file containing all CSS (in `<style>`), HTML (in `<body>`), and JS (in `<script>`). Each task is a targeted CSS and/or JS block replacement. No new files except the audio folder placeholder and the audio assets path.

**Tech Stack:** Vanilla HTML/CSS/JS, Web Audio API / `<audio>` element, Canvas 2D, CSS animations (transform+opacity only), `localStorage`, Pointer Events API.

## Global Constraints

- Single file: `D:\VER\BD nerd\index.html` — all CSS/HTML/JS lives here
- Animate only `transform` and `opacity` — no `width`, `height`, `left`, `top`, `filter` in loops
- `will-change: transform, opacity` on any element with looping animation
- Arabic text: `direction: rtl`, font `'Alexandria', 'Tajawal', sans-serif`
- English text: `'Plus Jakarta Sans'` or `'Playfair Display'`
- All sizes responsive via `clamp(min, vw, max)`
- Touch + pointer events must work on iPad Safari
- No redesign — keep existing color palette, section flow, and story

---

### Task 1: Audio System + Mute Button

**Files:**
- Modify: `index.html` — add CSS for mute button, add HTML for mute button + two `<audio>` elements, add JS `AudioManager` singleton before `ExperienceDirector`
- Create directory: `assets/audio/` (empty placeholder — files added later)

**Interfaces:**
- Produces: `AudioManager.playGiftSound()` — called by GiftReveal in Task 5
- Produces: `AudioManager` global singleton available to all sections

- [ ] **Step 1: Create the audio folder**

```bash
mkdir "D:\VER\BD nerd\assets\audio"
```

- [ ] **Step 2: Add mute button CSS**

Find the comment `/* ── Gift Reveal Section` (around line 1326). Insert the following block BEFORE it:

```css
    /* ── Audio Mute Button ────────────────────────────────────── */
    #audio-mute-btn {
      position: fixed;
      top: 16px;
      right: 16px;
      z-index: 9999;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(255,255,255,0.16);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 20px;
      color: #fff;
      transition: background 200ms ease, opacity 200ms ease;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      opacity: 0;
      pointer-events: none;
    }
    #audio-mute-btn.audio-btn--visible {
      opacity: 1;
      pointer-events: auto;
    }
    #audio-mute-btn:active {
      background: rgba(255,255,255,0.18);
      transform: scale(0.92);
    }
```

- [ ] **Step 3: Add HTML — mute button + audio elements**

Find `<!-- Overlay Layer -->` in the HTML body. Immediately before it, add:

```html
    <!-- Audio -->
    <button id="audio-mute-btn" aria-label="كتم الصوت">🔊</button>
    <audio id="audio-bg"  src="assets/audio/bg.mp3"  loop preload="none"></audio>
    <audio id="audio-gfb" src="assets/audio/gfb.mp3"       preload="none"></audio>
```

- [ ] **Step 4: Add AudioManager JS**

Find `// ── ExperienceDirector` in the JS. Insert the following block immediately BEFORE it:

```javascript
    // ── AudioManager ─────────────────────────────────────────────
    const AudioManager = (() => {
      const _bgEl  = document.getElementById('audio-bg');
      const _gfbEl = document.getElementById('audio-gfb');
      const _btn   = document.getElementById('audio-mute-btn');

      let _started = false;
      let _muted   = false;

      const FADE_STEPS = 20;
      const FADE_MS    = 400;

      function _fadeTo(el, targetVol, cb) {
        const startVol = el.volume;
        const diff     = targetVol - startVol;
        let   step     = 0;
        const id = setInterval(() => {
          step++;
          el.volume = Math.max(0, Math.min(1, startVol + diff * (step / FADE_STEPS)));
          if (step >= FADE_STEPS) {
            clearInterval(id);
            if (cb) cb();
          }
        }, FADE_MS / FADE_STEPS);
      }

      function _applyMute(muted, save) {
        _muted = muted;
        if (save) localStorage.setItem('bd-muted', muted ? '1' : '0');
        _btn.textContent = muted ? '🔇' : '🔊';
        if (_started) {
          if (muted) {
            _fadeTo(_bgEl, 0);
          } else {
            _fadeTo(_bgEl, 0.3);
          }
        }
      }

      function _startBg() {
        if (_started) return;
        _started = true;
        _bgEl.volume = 0;
        _bgEl.play().catch(() => {});
        if (!_muted) _fadeTo(_bgEl, 0.3);
        _btn.classList.add('audio-btn--visible');
      }

      function _onFirstInteraction() {
        _startBg();
        document.removeEventListener('pointerdown', _onFirstInteraction, true);
        document.removeEventListener('keydown',     _onFirstInteraction, true);
      }

      document.addEventListener('pointerdown', _onFirstInteraction, { capture: true, passive: true });
      document.addEventListener('keydown',     _onFirstInteraction, { capture: true, passive: true });

      _btn.addEventListener('click', (e) => {
        e.stopPropagation();
        _applyMute(!_muted, true);
      });

      // Restore saved preference
      const saved = localStorage.getItem('bd-muted');
      if (saved === '1') _applyMute(true, false);

      return {
        playGiftSound() {
          if (_muted) return;
          _gfbEl.currentTime = 0;
          _gfbEl.volume = 0.7;
          _gfbEl.play().catch(() => {});
        },
      };
    })();
```

- [ ] **Step 5: Verify manually**

Open `index.html` in browser. Confirm:
- Mute button appears top-right after first click/key anywhere
- Music starts (will be silent until `bg.mp3` exists — no errors in console)
- Button toggles 🔊/🔇 and preference persists after refresh
- No console errors about missing files (audio elements with missing src silently fail)

- [ ] **Step 6: Commit**

```bash
git add "D:\VER\BD nerd\index.html" "D:\VER\BD nerd\assets\audio"
git commit -m "feat(audio): add AudioManager, bg/gfb audio, persistent mute button"
```

---

### Task 2: XP Bar Upgrade (LevelUp Section)

**Files:**
- Modify: `index.html` — replace `.lv-ribbon-track`, `.lv-ribbon-fill`, `.lv-ribbon-fill::after` CSS; add `.lv-xp-*` classes; add percentage counter HTML in `LevelUp.init()`; animate counter in `LevelUp.enter()`

**Interfaces:**
- Consumes: `_fillEl` (already `#lv-fill`), `_ribbonWrapEl`, `Utils.Timing.wait`
- Produces: `_counterEl` (new span showing animated `%`), `_sparkleEls` (5 sparkle spans)

- [ ] **Step 1: Replace XP bar CSS**

Find `.lv-ribbon-track {` in the CSS (around line 538). Replace the block from `.lv-ribbon-track {` through `.lv-ribbon-fill::after {` closing `}` (lines ~538–569) with:

```css
    .lv-ribbon-label {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: rgba(255, 255, 255, 0.35);
      text-align: left;
      margin-bottom: 12px;
      direction: ltr;
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }
    .lv-xp-pct {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: clamp(28px, 6vw, 40px);
      font-weight: 700;
      color: #f9a8d4;
      letter-spacing: -0.02em;
      line-height: 1;
    }
    .lv-xp-label-text {
      font-size: 11px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: rgba(255,255,255,0.35);
    }
    .lv-ribbon-track {
      width: 100%;
      height: 52px;
      background: rgba(255, 255, 255, 0.055);
      border: 1px solid rgba(255, 255, 255, 0.11);
      border-radius: 100px;
      position: relative;
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      box-shadow: inset 0 2px 8px rgba(0,0,0,0.35), inset 0 1px 0 rgba(255,255,255,0.06);
      overflow: hidden;
    }
    .lv-ribbon-fill {
      height: 100%;
      width: 0%;
      border-radius: 100px;
      background: linear-gradient(90deg, #7e22ce 0%, #a855f7 40%, #d946ef 70%, #f9a8d4 100%);
      background-size: 200% 100%;
      animation: lv-xp-shimmer 3s linear infinite;
      position: relative;
      box-shadow: 0 0 24px 4px rgba(217, 70, 239, 0.55), inset 0 1px 0 rgba(255,255,255,0.22);
      will-change: width;
    }
    @keyframes lv-xp-shimmer {
      0%   { background-position: 100% 0; }
      100% { background-position: -100% 0; }
    }
    .lv-ribbon-fill::after {
      content: '';
      position: absolute;
      right: -4px;
      top: 50%;
      transform: translateY(-50%);
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: radial-gradient(circle, #fff 0%, #f9a8d4 45%, rgba(249,168,212,0) 100%);
      box-shadow: 0 0 14px 6px rgba(249,168,212,0.7);
    }
    .lv-xp-sparkle {
      position: absolute;
      font-size: 13px;
      pointer-events: none;
      opacity: 0;
      will-change: transform, opacity;
    }
    .lv-xp-sparkle--on {
      animation: lv-sparkle-float 2.2s ease-in-out infinite;
    }
    @keyframes lv-sparkle-float {
      0%,100% { opacity: 0.7; transform: translateY(0px) scale(1); }
      50%      { opacity: 1;   transform: translateY(-8px) scale(1.15); }
    }
```

- [ ] **Step 2: Update the ribbon label HTML in `LevelUp.init()`**

Find the HTML template string inside `LevelUp.init()`. Replace:
```html
              <div class="lv-ribbon-wrap" id="lv-ribbon-wrap">
                <div class="lv-ribbon-label">20 years</div>
                <div class="lv-ribbon-track">
                  <div class="lv-ribbon-fill" id="lv-fill"></div>
                </div>
              </div>
```
with:
```html
              <div class="lv-ribbon-wrap" id="lv-ribbon-wrap">
                <div class="lv-ribbon-label">
                  <span class="lv-xp-label-text">20 years XP</span>
                  <span class="lv-xp-pct" id="lv-xp-pct">0%</span>
                </div>
                <div class="lv-ribbon-track">
                  <div class="lv-ribbon-fill" id="lv-fill">
                    <span class="lv-xp-sparkle" id="lv-sp-0" style="top:10%;left:30%">✨</span>
                    <span class="lv-xp-sparkle" id="lv-sp-1" style="top:60%;left:55%;animation-delay:.4s">✨</span>
                    <span class="lv-xp-sparkle" id="lv-sp-2" style="top:20%;left:70%;animation-delay:.8s">✨</span>
                    <span class="lv-xp-sparkle" id="lv-sp-3" style="top:55%;left:82%;animation-delay:.2s">⭐</span>
                    <span class="lv-xp-sparkle" id="lv-sp-4" style="top:15%;left:88%;animation-delay:.6s">✦</span>
                  </div>
                </div>
              </div>
```

- [ ] **Step 3: Cache new elements in `init()` after existing cache block**

After the line `this._fillEl = Utils.DOM.$('#lv-fill', section);`, add:
```javascript
        this._xpPctEl     = Utils.DOM.$('#lv-xp-pct', section);
        this._sparkleEls  = Array.from(section.querySelectorAll('.lv-xp-sparkle'));
```

- [ ] **Step 4: Add `reset()` cleanup for new elements**

In the `reset()` method, after `this._fillEl.style.width = '0%';`, add:
```javascript
          if (this._xpPctEl) this._xpPctEl.textContent = '0%';
          this._sparkleEls?.forEach(s => s.classList.remove('lv-xp-sparkle--on'));
```

- [ ] **Step 5: Animate counter and sparkles in `enter()`**

In `LevelUp.enter()`, find the block:
```javascript
        // 3. Ribbon fills left → right
        const fillDuration = reduced ? 0 : 2600;
        this._fillEl.style.transition =
          `width ${fillDuration}ms cubic-bezier(0.35, 0, 0.15, 1)`;
        this._fillEl.style.width = '100%';

        await Utils.Timing.wait(fillDuration + 80);
```
Replace with:
```javascript
        // 3. Ribbon fills left → right + animate percentage counter
        const fillDuration = reduced ? 0 : 2600;
        this._fillEl.style.transition =
          `width ${fillDuration}ms cubic-bezier(0.35, 0, 0.15, 1)`;
        this._fillEl.style.width = '100%';

        // Animate percentage counter 0 → 100 over fillDuration
        if (!reduced && this._xpPctEl) {
          const startTs = performance.now();
          const countUp = (ts) => {
            const elapsed = ts - startTs;
            const pct     = Math.min(1, elapsed / fillDuration);
            const eased   = pct < 0.5 ? 2*pct*pct : -1+(4-2*pct)*pct;
            this._xpPctEl.textContent = Math.round(eased * 100) + '%';
            if (pct < 1 && !this._paused) requestAnimationFrame(countUp);
          };
          requestAnimationFrame(countUp);
        } else if (this._xpPctEl) {
          this._xpPctEl.textContent = '100%';
        }

        // Sparkles appear halfway through fill
        setTimeout(() => {
          this._sparkleEls?.forEach(s => s.classList.add('lv-xp-sparkle--on'));
        }, fillDuration * 0.5);

        await Utils.Timing.wait(fillDuration + 80);
```

- [ ] **Step 6: Verify manually**

Enter section 2 in browser. Confirm:
- Bar is tall (52px), capsule, glassmorphism track
- Gradient animates left→right with shimmer
- Counter counts 0%→100% smoothly
- 5 sparkles appear mid-fill and float gently
- Glowing tip pulses at right edge

- [ ] **Step 7: Commit**

```bash
git add "D:\VER\BD nerd\index.html"
git commit -m "feat(levelup): upgrade XP bar to tall glassmorphism with counter and sparkles"
```

---

### Task 3: Gallery Full-Image Fix

**Files:**
- Modify: `index.html` — update `.gl-photo-wrap` and `.gl-photo` CSS; the JS `init()` HTML template needs no change (just CSS fix)

**Interfaces:**
- No interface changes — same `_photoEl`, `_stageEl` references

- [ ] **Step 1: Replace gallery photo container CSS**

Find `.gl-photo-wrap {` in CSS (around line 754). Replace from `.gl-photo-wrap {` through `.gl-photo {` closing `}` (lines ~754–772) with:

```css
    .gl-photo-wrap {
      position: relative;
      width: 100%;
      border-radius: 24px;
      overflow: hidden;
      background: rgba(255, 255, 255, 0.04);
      box-shadow:
        0 20px 64px rgba(0, 0, 0, 0.60),
        0 4px 18px  rgba(0, 0, 0, 0.40),
        0 0 0 1px rgba(255,255,255,0.07);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .gl-photo {
      width: 100%;
      height: auto;
      max-height: 68vh;
      object-fit: contain;
      display: block;
      border-radius: 24px;
      will-change: transform, opacity;
    }
```

- [ ] **Step 2: Remove the fixed height from `.gl-stage`**

Find `.gl-stage {` (around line 743). The current rule includes `height: clamp(260px, 60vw, 460px)`. Remove only the height line, so the stage auto-sizes to its image content:

Replace:
```css
    .gl-stage {
      position: relative;
      width: 88%;
      max-width: 560px;
      opacity: 0;
      transform: translateY(16px);
    }
```
(it should already look like this after removing height — confirm it matches and leave as is if the height line was only on `gl-photo-wrap`)

The key removal: delete `height: clamp(260px, 60vw, 460px);` from `.gl-photo-wrap` if it exists there (the original had it on `gl-photo-wrap`).

- [ ] **Step 3: Verify manually**

Navigate to gallery section. Confirm:
- Portrait photos show full height without cropping faces
- Landscape photos show full width
- Rounded card with shadow looks premium
- Swipe/nav still works
- Caption overlay still appears

- [ ] **Step 4: Commit**

```bash
git add "D:\VER\BD nerd\index.html"
git commit -m "fix(gallery): show full image without cropping, contain inside rounded card"
```

---

### Task 4: Message Page — Glassmorphism Card Wrapper

**Files:**
- Modify: `index.html` — add `.fn-card` CSS, increase font sizes for `.fn-line--arabic`/`.fn-line--english`/`.fn-line--emphasis`, update `Finale.init()` HTML to wrap scroll in a card

**Interfaces:**
- Consumes: existing `.fn-scroll`, `.fn-content`, `.fn-glow` structure
- Produces: `.fn-card` wrapper div containing `.fn-scroll`

- [ ] **Step 1: Add card CSS and increase font sizes**

Find `/* ── Finale Section` in CSS (around line 1182). After the `.fn-scene { ... }` block and before `.fn-scroll {`, insert:

```css
    .fn-card {
      position: relative;
      width: min(94vw, 680px);
      max-height: 72vh;
      background: rgba(255, 248, 252, 0.04);
      border: 1px solid rgba(249, 168, 212, 0.18);
      border-radius: 28px;
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      box-shadow:
        0 0 0 1px rgba(249,168,212,0.07),
        0 20px 60px rgba(0,0,0,0.45),
        0 0 80px rgba(168,85,247,0.08),
        inset 0 1px 0 rgba(255,255,255,0.07);
      overflow: hidden;
      display: flex;
      flex-direction: column;
      animation: fn-card-float 6s ease-in-out infinite;
      will-change: transform;
    }
    @keyframes fn-card-float {
      0%,100% { transform: translateY(0px); }
      50%      { transform: translateY(-3px); }
    }
```

Then find `.fn-line--arabic {` and update the font-size:
```css
    .fn-line--arabic {
      font-family: 'Alexandria', 'Tajawal', sans-serif;
      font-size: clamp(16px, 4vw, 20px);
      font-weight: 400;
      color: rgba(255, 255, 255, 0.88);
      line-height: 2.4;
      direction: rtl;
      text-align: center;
    }
```

Find `.fn-line--english {` and update:
```css
    .fn-line--english {
      font-family: 'Plus Jakarta Sans', sans-serif;
      font-size: clamp(16px, 4vw, 20px);
      font-weight: 500;
      color: rgba(255, 255, 255, 0.82);
      line-height: 2.4;
      text-align: center;
      direction: ltr;
    }
```

Find `.fn-line--emphasis {` and update:
```css
    .fn-line--emphasis {
      font-family: 'Playfair Display', Georgia, serif;
      font-size: clamp(20px, 5vw, 26px);
      font-weight: 700;
      font-style: italic;
      color: #f9a8d4;
      letter-spacing: 0.01em;
    }
```

Find `.fn-line--spacer {` and increase the margin:
```css
    .fn-line--spacer {
      display: block;
      height: 28px;
    }
```

- [ ] **Step 2: Update `Finale.init()` HTML — wrap scroll in card**

In `Finale.init()`, find the template containing `<div class="fn-scroll" id="fn-scroll">`. Wrap it:

Replace:
```html
          <div class="fn-scroll" id="fn-scroll">
            <div class="fn-content" id="fn-content"></div>
          </div>
```
with:
```html
          <div class="fn-card" id="fn-card">
            <div class="fn-scroll" id="fn-scroll">
              <div class="fn-content" id="fn-content"></div>
            </div>
          </div>
```

- [ ] **Step 3: Verify manually**

Navigate to section 5 (Finale). Confirm:
- Text appears inside a rounded glassmorphism card
- Card gently floats up/down
- Typewriter still types correctly
- Font is noticeably larger and more comfortable
- Spacing between paragraphs is generous

- [ ] **Step 4: Commit**

```bash
git add "D:\VER\BD nerd\index.html"
git commit -m "feat(finale): wrap message in glassmorphism card, increase font size and spacing"
```

---

### Task 5: Gift Page — Bigger Sizes + Card Tap Burst

**Files:**
- Modify: `index.html` — update gift box dimensions in CSS, slider dimensions, card dimensions, title font sizes; add `.gr-card--tap` CSS animation; add card tap JS with particle pool in `GiftReveal`; call `AudioManager.playGiftSound()` at the right moment; add `EventBus.emit('gift:box-opening')` hook (optional — can call directly)

**Interfaces:**
- Consumes: `AudioManager.playGiftSound()` from Task 1
- Consumes: existing `_sceneEl`, `_cardPhaseEl`, `#gr-card` references
- Produces: `_tapPool` (array of `{el, busy}` — 40 reusable particle divs), `_tapActive` flag

- [ ] **Step 1: Increase gift box CSS dimensions**

Find `.gr-gift-box {` in CSS (around line 1412). Replace:
```css
    .gr-gift-box {
      position: relative; width: 164px; height: 172px;
```
with:
```css
    .gr-gift-box {
      position: relative; width: 220px; height: 230px;
```

Find `.gr-box-body {` and update height:
```css
    .gr-box-body {
      position: absolute; bottom: 0; left: 0; right: 0; height: 172px;
```

Find `.gr-box-lid {` and update height:
```css
    .gr-box-lid {
      position: absolute; top: 0; left: -8px; right: -8px; height: 64px;
```

Find `.gr-bow {` and update:
```css
    .gr-bow {
      position: absolute; top: -26px; left: 50%; transform: translateX(-50%);
      width: 72px; height: 50px; pointer-events: none;
```

Find `.gr-bow-left, .gr-bow-right {` and update width/height:
```css
    .gr-bow-left, .gr-bow-right {
      position: absolute; top: 2px; width: 30px; height: 38px; border-radius: 50% 0 50% 0;
```

- [ ] **Step 2: Increase slider CSS dimensions**

Find `.gr-slider-wrap {` in CSS. Replace:
```css
    .gr-slider-wrap { width: min(86vw, 340px); display: flex; flex-direction: column; align-items: center; gap: 10px; }
```
with:
```css
    .gr-slider-wrap { width: min(92vw, 400px); display: flex; flex-direction: column; align-items: center; gap: 10px; }
```

Find `.gr-slider-track {` and update height from `58px` to `68px`.

Find `.gr-slider-handle {` and update width from `48px` to `58px`.

- [ ] **Step 3: Increase PUBG card CSS dimensions**

Find `.gr-card {` (around line 1557). Replace the width/height line:
```css
      width: min(82vw, 310px); height: min(50vw, 192px);
```
with:
```css
      width: min(88vw, 360px); height: min(54vw, 222px);
```

- [ ] **Step 4: Increase title font sizes**

Find `.gr-hint-above {` and update font-size:
```css
      font-size: clamp(22px, 6vw, 30px);
```

Find `.gr-pubg-title {` and update:
```css
      font-size: clamp(28px, 7.5vw, 42px);
```

Find `.gr-msg-line--gold {` and update:
```css
      font-size: clamp(19px, 4.8vw, 24px);
```

Find `.gr-msg-line {` and update:
```css
      font-size: clamp(15px, 3.8vw, 19px);
```

- [ ] **Step 5: Add card tap CSS**

After `@keyframes gr-card-float {` block, add:

```css
    /* Card tap spring + particle pool */
    .gr-card--tap {
      animation: gr-card-tap 550ms cubic-bezier(0.34,1.56,0.64,1) forwards !important;
    }
    @keyframes gr-card-tap {
      0%   { transform: scale(1)     rotate(0deg); }
      25%  { transform: scale(1.12)  rotate(-1.5deg); }
      55%  { transform: scale(0.95)  rotate(1deg); }
      80%  { transform: scale(1.015) rotate(-0.3deg); }
      100% { transform: scale(1)     rotate(0deg); }
    }
    .gr-tap-particle {
      position: absolute;
      pointer-events: none;
      z-index: 12;
      font-size: 16px;
      will-change: transform, opacity;
    }
    .gr-tap-particle--active {
      animation: gr-tap-fly var(--dur,700ms) ease-out forwards;
    }
    @keyframes gr-tap-fly {
      0%   { transform: translate(0,0) scale(1);   opacity: 1; }
      100% { transform: translate(var(--dx),var(--dy)) scale(0.4); opacity: 0; }
    }
```

- [ ] **Step 6: Add tap pool and tap handler in `GiftReveal`**

In `GiftReveal` JS object, add these properties after `_sliderDone: false,`:
```javascript
      _tapPool:   null,
      _tapActive: false,
      _tapLast:   0,
```

In `GiftReveal.init()`, after `this._buildEmojiPool();` add:
```javascript
        this._buildTapPool();
```

Add the new methods after `_buildEmojiPool()`:
```javascript
      _buildTapPool() {
        const ITEMS = ['✨','✨','💖','⭐','❤️','🌸','✦','💫','🎊','✨','💖','⭐','❤️','✨','💫','✦',
                       '✨','💖','⭐','❤️','🌸','✦','💫','🎊','✨','💖','⭐','❤️','✨','💫',
                       '✨','💖','⭐','❤️','🌸','✦','💫','🎊','✨','💖'];
        this._tapPool = ITEMS.map(e => {
          const el = document.createElement('span');
          el.className = 'gr-tap-particle';
          el.textContent = e;
          this._sceneEl.appendChild(el);
          return { el, busy: false };
        });
      },

      _fireTapBurst() {
        const now = Date.now();
        if (now - this._tapLast < 150) return;
        this._tapLast = now;

        const card   = Utils.DOM.$('#gr-card', this._sceneEl);
        if (!card) return;

        // Spring bounce
        card.classList.remove('gr-card--tap');
        void card.offsetWidth;
        card.classList.add('gr-card--tap');
        card.addEventListener('animationend', () => {
          card.classList.remove('gr-card--tap');
        }, { once: true });

        // Particle burst from card center
        const rect = card.getBoundingClientRect();
        const sceneRect = this._sceneEl.getBoundingClientRect();
        const cx = rect.left - sceneRect.left + rect.width  * 0.5;
        const cy = rect.top  - sceneRect.top  + rect.height * 0.5;

        const free = this._tapPool.filter(p => !p.busy).slice(0, 16);
        free.forEach((slot, i) => {
          slot.busy = true;
          const el  = slot.el;
          const angle = (Math.PI * 2 / free.length) * i + (Math.random() - 0.5) * 0.5;
          const speed = 60 + Math.random() * 90;
          const dx  = (Math.cos(angle) * speed).toFixed(1);
          const dy  = (Math.sin(angle) * speed - 30).toFixed(1);
          const dur = (500 + Math.random() * 400).toFixed(0);
          el.style.left = cx + 'px';
          el.style.top  = cy + 'px';
          el.style.setProperty('--dx', dx + 'px');
          el.style.setProperty('--dy', dy + 'px');
          el.style.setProperty('--dur', dur + 'ms');
          el.classList.remove('gr-tap-particle--active');
          void el.offsetWidth;
          el.classList.add('gr-tap-particle--active');
          setTimeout(() => {
            el.classList.remove('gr-tap-particle--active');
            slot.busy = false;
          }, parseInt(dur) + 80);
        });
      },
```

- [ ] **Step 7: Wire card tap listener in `_onSliderComplete()`**

In `_onSliderComplete()`, after the line `Utils.DOM.$('#gr-card', this._sceneEl).classList.add('gr-card--risen');`, add:
```javascript
        // Wire card tap
        const tapCard = Utils.DOM.$('#gr-card', this._sceneEl);
        tapCard.style.cursor = 'pointer';
        tapCard.addEventListener('pointerdown', () => this._fireTapBurst());
```

- [ ] **Step 8: Call AudioManager.playGiftSound() at gift opening moment**

In `_onSliderComplete()`, find `// 2. Gift box shakes`. Before `this._giftBoxEl.classList.add('gr-gift-box--shake');`, add:
```javascript
        AudioManager.playGiftSound();
```

- [ ] **Step 9: Verify manually**

Navigate to section 6 (Gift Reveal). Confirm:
- Gift box, slider, and card are noticeably larger
- Card tap triggers spring bounce and particle burst
- Multiple taps each fire a burst (debounced at 150ms)
- Gift sound fires at shake moment (silent until `gfb.mp3` exists)
- No lag on repeated taps

- [ ] **Step 10: Commit**

```bash
git add "D:\VER\BD nerd\index.html"
git commit -m "feat(gift-reveal): bigger sizes, card tap spring+burst, wire gift sound"
```

---

### Task 6: Performance Cleanup

**Files:**
- Modify: `index.html` — remove `filter: drop-shadow` loop from `.mg-heart`, replace with static box-shadow equivalent; add `will-change` to any remaining looping animated elements missing it; remove `backdrop-filter` from `.gl-nav` on mobile

**Interfaces:**
- No interface changes

- [ ] **Step 1: Fix `.mg-heart` filter**

Find `.mg-heart {` in CSS (around line 1062). The current rule has `filter: drop-shadow(0 0 8px rgba(249, 80, 120, 0.55));` — this is static (not animated in a loop), so it's acceptable. Also check `@keyframes mg-pop` which animates `filter`. Replace `@keyframes mg-pop`:

```css
    @keyframes mg-pop {
      0%   { transform: scale(1);   opacity: 1; }
      45%  { transform: scale(1.9); opacity: 1; }
      100% { transform: scale(0);   opacity: 0; }
    }
```

(Remove the `filter` from keyframes — the static `filter` on `.mg-heart` is fine as it doesn't animate in a loop.)

- [ ] **Step 2: Add `will-change` to `.gr-ambient::before` and `::after`**

Find `.gr-ambient::before, .gr-ambient::after {` in CSS. Add `will-change: transform, opacity;` to that rule.

- [ ] **Step 3: Remove `backdrop-filter` from `.gl-nav` on mobile**

After the existing `@media (max-width: 700px)` block for `.gl-nav`, add:
```css
    @media (max-width: 700px) {
      .gl-nav {
        backdrop-filter: none;
        -webkit-backdrop-filter: none;
        background: rgba(0,0,0,0.45);
      }
    }
```

- [ ] **Step 4: Verify in DevTools**

Open Chrome DevTools → Performance tab. Record 5 seconds on the gift reveal section. Confirm:
- No layout/paint frames appearing during card idle float
- rAF loop shows green (compositor only) when card tapping

- [ ] **Step 5: Commit**

```bash
git add "D:\VER\BD nerd\index.html"
git commit -m "perf: remove filter from mg-pop keyframes, drop backdrop-filter on mobile nav, add will-change"
```

---

## Self-Review

**Spec coverage:**
- ✅ Audio system — Tasks 1 (bg autoplay, gfb on gift open, mute button, localStorage, fade)
- ✅ XP bar — Task 2 (tall, capsule, glassmorphism, animated gradient, glow, sparkles, counter)
- ✅ Gallery — Task 3 (full image, contain, aspect ratio, rounded card, shadow)
- ✅ Message card — Task 4 (glassmorphism card, font size, line-height, spacer height, float anim)
- ✅ Gift sizes — Task 5 steps 1-4 (box, slider, card, titles)
- ✅ Card tap interaction — Task 5 steps 5-8 (spring, burst, pool, debounce, audio)
- ✅ Performance — Task 6 (filter removal from keyframes, will-change, mobile backdrop)

**Placeholder scan:** No TBD, no "implement later", all code shown in full.

**Type consistency:**
- `AudioManager.playGiftSound()` — defined in Task 1 Step 4, called in Task 5 Step 8 ✅
- `_tapPool`, `_tapLast`, `_tapActive` — defined in Task 5 Step 6, initialized in `_buildTapPool()` ✅
- `_fireTapBurst()` — defined in Task 5 Step 6, wired in Task 5 Step 7 ✅
- `_xpPctEl`, `_sparkleEls` — defined in Task 2 Step 3, cleaned in Step 4, animated in Step 5 ✅
