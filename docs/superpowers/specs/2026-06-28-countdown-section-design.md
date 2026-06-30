# Countdown Section — Design Spec

**Date:** 2026-06-28  
**Status:** Approved  
**Scope:** Section 0 (`#section-countdown`) only — replaces stub controller, no architectural changes

---

## 0. Experience Quality Standard

This is the emotional opening of the birthday experience. Every timing decision must serve anticipation-building and emotional release — not UI clarity. The countdown must feel like a movie intro, not a loading screen.

---

## 1. What Gets Modified

Only one thing changes in `index.html`:

1. **CSS** — countdown-specific `@keyframes` and styles added inside the existing `<style>` block
2. **Countdown controller** — the stub `const Countdown = createSection({...})` is replaced with a full implementation

Everything else (`AnimationManager`, `CameraManager`, `EventBus`, `ExperienceDirector`, `NavigationManager`) is unchanged.

---

## 2. HTML Structure

Injected by `Countdown.init()` into `#section-countdown`. The section element itself is not modified.

```
#section-countdown
  └── .cd-stage                  (fullscreen, dark bg, centers everything)
       ├── .cd-number             (the current digit — swapped each tick)
       └── .cd-birthday           (hidden until finale; "Happy Birthday Maloka ❤️✨")
```

- `.cd-stage`: `position:absolute; inset:0; display:flex; flex-direction:column; align-items:center; justify-content:center; background:#0a0a0a`
- `.cd-number`: large hero text, `font-size: clamp(140px, 35vw, 280px)`, `font-family: var(--font-latin)`, `font-weight: 900`, `line-height:1`, transitions via class swap
- `.cd-birthday`: `font-size: clamp(24px, 5vw, 42px)`, `font-family: var(--font-arabic)`, `text-align:center`, hidden initially (`opacity:0; transform:scale(0.85)`), revealed with smooth fade-in + glow animation

---

## 3. CSS Animations

All added to the existing `<style>` block.

### 3.1 Number Entry — `@keyframes cd-bounce-in`
```
0%   → scale(0.08) rotate(-12deg) opacity:0
55%  → scale(1.38) rotate(5deg)   opacity:1   [overshoot]
75%  → scale(0.93) rotate(-2deg)              [undershoot]
90%  → scale(1.06) rotate(1deg)               [micro-settle]
100% → scale(1)    rotate(0deg)
```
Duration: `400ms`, easing: `cubic-bezier(0.34, 1.56, 0.64, 1)` (spring feel)

### 3.2 Number Exit — `@keyframes cd-exit`
```
0%   → scale(1)    opacity:1
100% → scale(0.75) opacity:0
```
Duration: `180ms`, easing: `ease-in`

### 3.3 Birthday Text Reveal — `@keyframes cd-birthday-in`
```
0%   → opacity:0 scale(0.85) translateY(12px)
100% → opacity:1 scale(1)    translateY(0)
```
Duration: `600ms`, easing: `cubic-bezier(0.22, 1, 0.36, 1)`

### 3.4 Birthday Glow Pulse — `@keyframes cd-glow-pulse`
```
0%, 100% → text-shadow: 0 0 20px currentColor, 0 0 60px currentColor; scale(1)
50%      → text-shadow: 0 0 40px currentColor, 0 0 100px currentColor, 0 0 160px currentColor; scale(1.04)
```
Duration: `1.6s`, easing: `ease-in-out`, `infinite alternate`

Applied to `.cd-birthday` once revealed.

---

## 4. Number Sequence

### 4.1 Color per digit (using existing CSS custom properties)

| Digit | Color var | Hex |
|---|---|---|
| 5 | `--color-mint` | `#6BCB77` |
| 4 | `--color-blue` | `#4D96FF` |
| 3 | `--color-yellow` | `#FFD93D` |
| 2 | `--color-coral` | `#FF6B6B` |
| 1 | `--color-purple` | `#C77DFF` |

Color is applied as both `color` and `text-shadow` on `.cd-number`.

### 4.2 Timing schedule (accelerating)

| Digit | Hold duration | Total feel |
|---|---|---|
| 5 | 900ms | Spacious, slow |
| 4 | 780ms | |
| 3 | 650ms | |
| 2 | 520ms | |
| 1 | 420ms | Punchy |

Each step cycle: `entry animation (400ms)` → `hold` → `screen shake (80–120ms)` → `exit animation (180ms)` → next number

### 4.3 Screen shake per digit

After each number lands (after entry animation completes + hold):
- `CameraManager.shake(intensity, duration)` — `intensity: 2–4px`, `duration: 80–100ms`
- Shake intensity increases slightly toward 1:
  - 5: `{ intensity: 2, duration: 80 }`
  - 4: `{ intensity: 2.5, duration: 85 }`
  - 3: `{ intensity: 3, duration: 90 }`
  - 2: `{ intensity: 3.5, duration: 95 }`
  - 1: `{ intensity: 4, duration: 100 }`

---

## 5. Finale Sequence (after "1" exits)

Implemented as an `AnimationTimeline` chain inside the Countdown controller:

```
HOLD 600ms                           ← silence moment, no movement
CameraManager.zoomIn(1.03, 800)      ← slow cinematic zoom
EventBus.emit('confetti:trigger',    ← medium burst DURING zoom (parallel)
  { intensity: 'medium' })
HOLD 200ms
reveal .cd-birthday                  ← fade-in + glow starts
  (cd-birthday-in animation, 600ms)
HOLD 1200ms
EventBus.emit('confetti:trigger',    ← high density burst
  { intensity: 'high' })
HOLD 800ms                           ← final hold completes ~2500ms total scene
EventBus.emit('countdown:complete')  ← ExperienceDirector takes over
AnimationManager.markComplete(0)     ← mark section done
```

> The `countdown:complete` event is already wired in `ExperienceDirector`: it applies `countdown-finish` camera preset, triggers more confetti, waits 2000ms, then transitions to Intro. No navigation code in Countdown.

---

## 6. Audio

Uses `AudioManager.register()` + `AudioManager.play()` — no new audio infrastructure.

| Moment | Sound | Notes |
|---|---|---|
| Each number entry | `'cd-tick'` | Soft, percussive tick |
| Number "1" entry | `'cd-tick-final'` | Slightly stronger, deeper |
| Birthday text reveal | `'cd-whoosh'` | Soft, airy whoosh |

Audio calls are **optional chaining** — if no audio file is registered, playback silently no-ops (AudioManager already guards this). No audio files are bundled in the foundation phase; the calls are wired for when files are added.

---

## 7. Countdown Controller Interface

Replaces the stub. Implements the full `createSection` interface:

```javascript
const Countdown = createSection({
  // DOM refs (populated in init)
  _stage: null,
  _numberEl: null,
  _birthdayEl: null,
  _timer: null,          // Utils.Timing.createCountdown handle (unused — manual sequence)
  _activeTimeline: null, // AnimationTimeline handle for finale
  _currentStep: 0,       // 0–4 (index into STEPS array)

  async init()  { /* inject HTML, cache refs */ },
  async enter() { /* start countdown sequence */ },
  async leave() { /* cancel any active timeline */ },
  pause()       { /* pause active timeline if running */ },
  resume()      { /* resume */ },
  reset()       { /* cancel everything, restore stage to initial state, reset _currentStep */ },
})
```

### 7.1 STEPS configuration (defined inside the controller)

```javascript
const STEPS = [
  { digit: '5', color: 'var(--color-mint)',   hold: 900, shake: { intensity: 2,   duration: 80  } },
  { digit: '4', color: 'var(--color-blue)',   hold: 780, shake: { intensity: 2.5, duration: 85  } },
  { digit: '3', color: 'var(--color-yellow)', hold: 650, shake: { intensity: 3,   duration: 90  } },
  { digit: '2', color: 'var(--color-coral)',  hold: 520, shake: { intensity: 3.5, duration: 95  } },
  { digit: '1', color: 'var(--color-purple)', hold: 420, shake: { intensity: 4,   duration: 100 } },
];
```

### 7.2 Sequence execution

Uses `async/await` + `Utils.Timing.wait()` — no nested `setTimeout`, no `AnimationTimeline` for the digit loop (direct sequential awaits are cleaner here). `AnimationTimeline` is used only for the finale sequence.

Digit loop pseudocode:
```
for each step in STEPS:
  swap .cd-number text + color
  add 'cd-bounce-in' animation class
  await Utils.Timing.wait(400)          // entry animation
  await Utils.Timing.wait(step.hold)   // hold
  CameraManager.shake(step.shake.intensity, step.shake.duration)
  await Utils.Timing.wait(step.shake.duration + 50)
  add 'cd-exit' animation class
  await Utils.Timing.wait(180)         // exit animation
  remove animation classes
```

---

## 8. Pause/Resume/Reset

- **pause()**: sets a `_paused` flag; the digit loop and finale timeline are cancelled — on resume, `enter()` restarts from `_currentStep` (not from 0, so already-seen digits are skipped)
- **resume()**: clears `_paused`, calls `enter()` which re-enters the loop from `_currentStep`
- **reset()**: cancels `_activeTimeline`, clears DOM state, resets `_currentStep = 0`, restores `.cd-number` to empty + `.cd-birthday` to hidden

---

## 9. What This Spec Does NOT Include

- Actual audio files (wired but no-op until files are registered)
- Custom fonts or images
- Any change outside `#section-countdown` or the `Countdown` controller

---

## 10. Files Changed

| File | Change |
|---|---|
| `index.html` `<style>` | Add 4 `@keyframes` + `.cd-*` styles |
| `index.html` `<script>` | Replace `Countdown` stub with full controller |
