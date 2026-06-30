# Countdown Section Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the `Countdown` stub controller with a full cinematic countdown experience (5→4→3→2→1 + birthday text reveal) inside `#section-countdown`.

**Architecture:** Two changes to `index.html` only — CSS keyframes + styles added to the `<style>` block, and the `Countdown` stub controller replaced with a full implementation that uses `CameraManager`, `EventBus`, `AudioManager`, `AnimationManager`, and `Utils.Timing.wait`. No new managers, no new architecture.

**Tech Stack:** Vanilla JS/CSS inline in `index.html`. Uses `createSection` factory, `AnimationManager`, `CameraManager`, `EventBus`, `AudioManager`, `Utils.Timing.wait`.

## Global Constraints

- Modify `index.html` only — no new files
- No new CSS classes outside `.cd-*` prefix
- No new managers or architecture
- `ExperienceDirector` handles navigation after `countdown:complete` — Countdown never calls `NavigationManager`
- All animation only via `transform`, `opacity`, `filter` — no `top`/`left`/`width`/`height`
- `Utils.Timing.wait(ms)` replaces all `setTimeout` — no nested callbacks
- Arabic font (`var(--font-arabic)`) for birthday text, Latin (`var(--font-latin)`) for digits
- `prefersReducedMotion()` must skip all CSS transition animations but keep timing/events

## File Map

| File | Section | Change |
|---|---|---|
| `index.html` | `<style>` block | Add `.cd-*` styles + 4 `@keyframes` after existing utility classes |
| `index.html` | `<script>` block | Replace `Countdown` stub (lines ~1687–1691) with full controller |

---

### Task 1: Countdown CSS — Styles and Keyframe Animations

**Files:**
- Modify: `index.html` (`<style>` block, after `.no-transition` utility class)

**Interfaces:**
- Produces: CSS classes consumed by the Countdown controller in Task 2:
  - `.cd-stage` — fullscreen centering container
  - `.cd-number` — hero digit element
  - `.cd-number.cd-bounce-in` — triggers entry animation
  - `.cd-number.cd-exit` — triggers exit animation
  - `.cd-birthday` — birthday text (hidden by default)
  - `.cd-birthday--visible` — triggers reveal + glow-pulse

- [ ] **Step 1: Add countdown CSS to the `<style>` block**

Find the `.no-transition` rule near the end of the `<style>` block. Add the following immediately after it:

```css
    /* ── Countdown Section ───────────────────────────────────────────── */
    .cd-stage {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: var(--color-bg);
      overflow: hidden;
    }

    .cd-number {
      font-family: var(--font-latin);
      font-size: clamp(140px, 35vw, 280px);
      font-weight: 900;
      line-height: 1;
      letter-spacing: -0.05em;
      text-shadow: 0 0 40px currentColor, 0 0 80px currentColor;
      user-select: none;
      opacity: 0;
    }

    .cd-number.cd-bounce-in {
      animation: cd-bounce-in 400ms cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    }

    .cd-number.cd-exit {
      animation: cd-exit 180ms ease-in forwards;
    }

    .cd-birthday {
      position: absolute;
      bottom: 22%;
      left: 0;
      right: 0;
      font-family: var(--font-arabic);
      font-size: clamp(22px, 4.5vw, 38px);
      font-weight: 700;
      color: var(--color-yellow);
      text-align: center;
      padding: 0 2rem;
      opacity: 0;
      transform: scale(0.85) translateY(12px);
      pointer-events: none;
    }

    .cd-birthday--visible {
      animation:
        cd-birthday-in 700ms cubic-bezier(0.22, 1, 0.36, 1) forwards,
        cd-glow-pulse 1.6s ease-in-out 700ms infinite alternate;
    }

    @keyframes cd-bounce-in {
      0%   { transform: scale(0.08) rotate(-12deg); opacity: 0; }
      55%  { transform: scale(1.38) rotate(5deg);   opacity: 1; }
      75%  { transform: scale(0.93) rotate(-2deg); }
      90%  { transform: scale(1.06) rotate(1deg);  }
      100% { transform: scale(1)    rotate(0deg);  }
    }

    @keyframes cd-exit {
      0%   { transform: scale(1);    opacity: 1; }
      100% { transform: scale(0.75); opacity: 0; }
    }

    @keyframes cd-birthday-in {
      0%   { opacity: 0; transform: scale(0.85) translateY(12px); }
      100% { opacity: 1; transform: scale(1)    translateY(0); }
    }

    @keyframes cd-glow-pulse {
      0%, 100% {
        text-shadow:
          0 0 20px var(--color-yellow),
          0 0 60px var(--color-yellow),
          0 0 100px var(--color-coral);
        transform: scale(1);
      }
      50% {
        text-shadow:
          0 0 40px var(--color-yellow),
          0 0 100px var(--color-yellow),
          0 0 160px var(--color-purple),
          0 0 220px var(--color-coral);
        transform: scale(1.04);
      }
    }
```

- [ ] **Step 2: Verify CSS is valid**

Open `index.html` in a browser. Open DevTools → Elements. Inspect `<head>` → `<style>`. Confirm:
- `.cd-stage`, `.cd-number`, `.cd-birthday`, `.cd-birthday--visible` appear in the styles
- All 4 `@keyframes` (`cd-bounce-in`, `cd-exit`, `cd-birthday-in`, `cd-glow-pulse`) are present
- No CSS parse errors in the console

Also run this in the browser console to test the keyframe exists:
```javascript
// Should log a CSSKeyframesRule, not undefined
Array.from(document.styleSheets[0].cssRules)
  .find(r => r.name === 'cd-bounce-in')
// → CSSKeyframesRule { name: "cd-bounce-in", ... }
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat(countdown): add CSS animations and stage styles"
```

---

### Task 2: Countdown Controller — Full Implementation

**Files:**
- Modify: `index.html` (`<script>` block — replace the `Countdown` stub)

**Interfaces:**
- Consumes:
  - `createSection(overrides)` — factory that merges base interface + lazy-init enter wrapper
  - `Utils.DOM.$('#section-countdown')` → `Element`
  - `Utils.Timing.wait(ms)` → `Promise<void>`
  - `Utils.Device.prefersReducedMotion()` → `boolean`
  - `CameraManager.shake(intensity, duration)` → `Promise<void>`
  - `CameraManager.zoomIn(amount, duration)` → `Promise<void>`
  - `EventBus.emit(event, data)` — emits `'confetti:trigger'` and `'countdown:complete'`
  - `AudioManager.play(id)` — no-op if track not registered (safe)
  - `AnimationManager.markComplete(index)` — marks section 0 done
- Produces: `const Countdown` — registered as section 0 in `App.init()` (already wired)

- [ ] **Step 1: Find the Countdown stub**

In `index.html`, find this block (around line 1687):
```javascript
    // ── Section 0: Countdown ──────────────────────────────────────
    const Countdown = createSection({
      async init()  { console.log('[Countdown] init'); },
      async enter() { console.log('[Countdown] enter'); },
      async leave() { console.log('[Countdown] leave'); },
    });
```

Replace it entirely with the implementation in Step 2.

- [ ] **Step 2: Replace Countdown stub with full controller**

```javascript
    // ── Section 0: Countdown ──────────────────────────────────────
    const Countdown = createSection({
      /** @type {HTMLElement|null} */ _stage: null,
      /** @type {HTMLElement|null} */ _numberEl: null,
      /** @type {HTMLElement|null} */ _birthdayEl: null,
      /** Whether the digit loop or finale is running */
      _running: false,
      /** Set true by pause()/leave() to exit the loop at next check */
      _paused: false,
      /** Index into STEPS — allows resume from mid-sequence */
      _currentStep: 0,

      /**
       * Digit timing + color config. Defined here so it's accessible
       * across enter(), resume(), and reset() without closing over state.
       * @type {Array<{digit:string, color:string, hold:number, shake:{intensity:number, duration:number}}>}
       */
      get _steps() {
        return [
          { digit: '5', color: 'var(--color-mint)',   hold: 900, shake: { intensity: 2,   duration: 80  } },
          { digit: '4', color: 'var(--color-blue)',   hold: 780, shake: { intensity: 2.5, duration: 85  } },
          { digit: '3', color: 'var(--color-yellow)', hold: 650, shake: { intensity: 3,   duration: 90  } },
          { digit: '2', color: 'var(--color-coral)',  hold: 520, shake: { intensity: 3.5, duration: 95  } },
          { digit: '1', color: 'var(--color-purple)', hold: 420, shake: { intensity: 4,   duration: 100 } },
        ];
      },

      /**
       * Inject section HTML and cache DOM references.
       * Called once by the createSection lazy-init wrapper before first enter().
       * @returns {Promise<void>}
       */
      async init() {
        const section = Utils.DOM.$('#section-countdown');
        section.innerHTML = `
          <div class="cd-stage">
            <div class="cd-number" id="cd-number"></div>
            <div class="cd-birthday" id="cd-birthday">Happy Birthday Maloka ❤️✨</div>
          </div>
        `;
        this._stage      = Utils.DOM.$('.cd-stage',   section);
        this._numberEl   = Utils.DOM.$('#cd-number',  section);
        this._birthdayEl = Utils.DOM.$('#cd-birthday', section);
      },

      /**
       * Run the countdown sequence from _currentStep.
       * Called by the createSection lazy-init wrapper (which also calls init() once first).
       * Called directly by resume() when _running is false.
       * @returns {Promise<void>}
       */
      async enter() {
        if (this._running) return;
        this._running = true;
        this._paused  = false;

        const steps = this._steps;
        const reduced = Utils.Device.prefersReducedMotion();

        for (let i = this._currentStep; i < steps.length; i++) {
          if (this._paused) { this._running = false; return; }

          this._currentStep = i;
          const step = steps[i];

          // Audio tick (silent no-op if not registered)
          AudioManager.play(i === 4 ? 'cd-tick-final' : 'cd-tick');

          // Swap digit content and color
          this._numberEl.textContent = step.digit;
          this._numberEl.style.color = step.color;

          if (!reduced) {
            // Force reflow so removing+re-adding the class restarts the animation
            this._numberEl.classList.remove('cd-bounce-in', 'cd-exit');
            void this._numberEl.offsetWidth;
            this._numberEl.classList.add('cd-bounce-in');
            await Utils.Timing.wait(400); // entry animation duration
          } else {
            this._numberEl.style.opacity = '1';
          }

          if (this._paused) { this._running = false; return; }

          // Hold — full display time for this digit
          await Utils.Timing.wait(step.hold);
          if (this._paused) { this._running = false; return; }

          // Screen shake on each digit (escalating intensity)
          if (!reduced) {
            CameraManager.shake(step.shake.intensity, step.shake.duration);
            await Utils.Timing.wait(step.shake.duration + 60);
            if (this._paused) { this._running = false; return; }
          }

          // Exit animation — all digits except the last (finale handles "1" exit)
          if (i < steps.length - 1 && !reduced) {
            this._numberEl.classList.remove('cd-bounce-in');
            this._numberEl.classList.add('cd-exit');
            await Utils.Timing.wait(180); // exit animation duration
            this._numberEl.classList.remove('cd-exit');
            if (this._paused) { this._running = false; return; }
          }
        }

        // All digits shown — run finale
        await this._runFinale();
        this._running = false;
      },

      /**
       * Finale sequence after "1": silence → zoom+confetti → text reveal → hold → complete.
       * @returns {Promise<void>}
       */
      async _runFinale() {
        const reduced = Utils.Device.prefersReducedMotion();

        // Exit the "1" digit
        if (!reduced) {
          this._numberEl.classList.remove('cd-bounce-in');
          this._numberEl.classList.add('cd-exit');
          await Utils.Timing.wait(200);
        }
        this._numberEl.style.display = 'none';

        // ── Silence moment ────────────────────────────────────────
        await Utils.Timing.wait(600);
        if (this._paused) return;

        // ── Cinematic zoom + medium confetti burst (simultaneous) ─
        if (!reduced) CameraManager.zoomIn(1.03, 800);
        EventBus.emit('confetti:trigger', { intensity: 'medium' });

        await Utils.Timing.wait(200);
        if (this._paused) return;

        // ── Birthday text reveal ──────────────────────────────────
        AudioManager.play('cd-whoosh');
        this._birthdayEl.classList.add('cd-birthday--visible');

        // ── Hold — let glow pulse play ────────────────────────────
        await Utils.Timing.wait(1200);
        if (this._paused) return;

        // ── High-density confetti burst ───────────────────────────
        EventBus.emit('confetti:trigger', { intensity: 'high' });

        // ── Final hold — total scene ~2500ms from "1" exit ────────
        await Utils.Timing.wait(800);
        if (this._paused) return;

        // ── Hand off to ExperienceDirector ────────────────────────
        AnimationManager.markComplete(0);
        EventBus.emit('countdown:complete');
      },

      /**
       * Called before section transitions away.
       * Signals the running loop to exit at next check.
       * @returns {Promise<void>}
       */
      async leave() {
        this._paused = true;
      },

      /**
       * Pause animations (Page Visibility API).
       */
      pause() {
        this._paused = true;
      },

      /**
       * Resume from where we paused.
       * Re-enters the loop from _currentStep if not already running.
       */
      resume() {
        this._paused = false;
        if (!this._running) this.enter();
      },

      /**
       * Reset to initial state — used by ExperienceDirector.replayCurrent().
       */
      reset() {
        this._paused       = false;
        this._running      = false;
        this._currentStep  = 0;
        this.completed     = false;
        this._initialized  = false;

        if (this._numberEl) {
          this._numberEl.textContent = '';
          this._numberEl.style.color   = '';
          this._numberEl.style.display = '';
          this._numberEl.style.opacity = '';
          this._numberEl.classList.remove('cd-bounce-in', 'cd-exit');
        }
        if (this._birthdayEl) {
          this._birthdayEl.classList.remove('cd-birthday--visible');
        }
      },
    });
```

- [ ] **Step 3: Verify implementation by reading the file**

Confirm in `index.html`:
- Old stub (3-line `Countdown = createSection({...})`) is gone
- New controller is present with `_steps` getter, `init`, `enter`, `_runFinale`, `leave`, `pause`, `resume`, `reset`
- `_runFinale` emits `'countdown:complete'` AFTER `AnimationManager.markComplete(0)` — not before
- No call to `NavigationManager` anywhere in the Countdown controller

- [ ] **Step 4: Browser verification — open at 768px width**

Open `index.html` in browser at 768px. The countdown should auto-start on page load.

Expected sequence:
1. Dark screen → "5" bounces in (mint green glow) → settles → slight shake → exits
2. "4" bounces in (blue) → settles → shake → exits
3. "3" bounces in (yellow) → settles → shake → exits
4. "2" bounces in (coral/red) → settles → shake → exits
5. "1" bounces in (purple) — most dramatic, fastest hold → shake
6. "1" exits → 600ms silence → zoom begins → confetti (medium)
7. "Happy Birthday Maloka ❤️✨" fades in from below with glow pulse
8. 1200ms hold → high confetti burst → 800ms hold
9. Console shows: `[App] transitioning from section 0 to section 1` (or equivalent EventBus activity)

Verify in DevTools console:
```javascript
// After page load, confirm Countdown is registered
AnimationManager.getSection(0)  // → the Countdown controller object
AnimationManager.getSection(0)._steps  // → array of 5 steps

// After countdown completes (~7 seconds), confirm:
AnimationManager.isComplete(0)  // → true
AppState.get('currentSection')  // → 1 (Intro section)
```

- [ ] **Step 5: Verify reduced-motion behavior**

In browser DevTools → Rendering → check "Emulate CSS media feature prefers-reduced-motion: reduce". Reload.

Expected: Numbers still appear and change (no animation), birthday text appears, timing still runs, `countdown:complete` still emits. No JS errors.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat(countdown): implement cinematic countdown section with finale sequence"
```
