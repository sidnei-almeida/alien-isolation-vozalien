# Changelog

## 0.3.1 (unreleased)

- **People hear you farther: `[Humanos] RangeFraction` 0.20 -> 0.60.** At 0.20 nobody reacted to normal speech a
  few metres away. Now speech reaches people up to about 30 m (the Alien 50 m) and a whisper 5 to 15 m. If your
  `VozAlien.ini` has `RangeFraction=0.20`, change it to `0.60`.

## 0.3.0 (2026-12-09)

- **People hear you at a human range.** The game's humans fill their hearing meter faster than the Alien (an alert
  one up to four times faster), so at the Alien's 50 m a whisper brought every guard over. Now anyone but the Alien
  hears your voice up to `[Humanos] RangeFraction` of the Alien's distance (0.20: normal speech reaches 10 m, a
  whisper 1 to 2 m). Whoever is right next to you hears you as before; the Alien is unchanged. The `VOICE` log line
  shows both ranges and how many people heard the previous noise. If the hearing function is not recognised the
  mod logs a warning and keeps working as before.
- **Stream events.** A local UDP `NOISE <dB> <ms> <label>` message (`[Stream] Port`, `StaleMs`) becomes a noise
  the Alien hears like your voice.

## 0.2.3 (2026-11-29)

Lighter on the game thread. Nothing changes in how the Alien hears you.

- **Log written in the background.** `LOG()` only formats the line into a small in-memory queue; a separate thread
  writes `VozAlien.log` every 100 ms. In 0.2.2 every line was written and flushed on the caller's thread, which is
  the game thread inside `StimulusManager::Tick`, so a slow disk could hold a frame. If the queue ever fills up,
  lines are dropped and the log says how many, instead of blocking the game.
- **Character scan without probing.** Pointers are checked with `VirtualQuery` instead of `IsBadReadPtr`: no
  exception when an entry points to memory the game already freed, and no side effects on guard pages.
- **Fewer reads per tick.** The character lists (up to 512 entries) are walked only when they change or every
  2 s; the other ticks re-read just the player and the Aliens already found, after checking they are still in the
  same slot.
- The `STATUS` line (every 15 s) now shows how many list walks and memory queries happened since the last one.

## 0.2.2 (2026-11-18)

First public release.

- **Natural mode:** your voice is posted to the game's StimulusManager as a movement-noise stimulus (the same kind
  footsteps and the motion tracker use), every 250 ms while you speak. Distance along the walkable path, vents,
  sense sets, meter accumulation and the behaviour trees are all handled by the game.
- Loudness mapped onto the game's own scale (footsteps 0.2–0.6, motion tracker 0.75–1.0), 6 dB per doubling.
- Positional uncertainty when the Alien is far or in a vent: the noise comes from a spot on your recent trail,
  never closer to the Alien than you are, and it tightens as the Alien approaches.
- Microphone: room-noise calibration, adaptive floor, digital-silence (mute) detection with automatic
  recalibration, guard against continuous noise (`MaxUtteranceMs`).
- Hook on the call to `StimulusManager::Tick` (runs only while the AI simulates); every game address byte-checked
  at startup, fail-closed.
- Forced mode kept as a fallback (`Modo=forcado`): graded NPC_FakeSense events with distance/vent-aware certainty.
- Test hotkeys (F7/F8), English log messages, Linux and Windows installers.

## 0.1 (2026-11-17, unreleased)

- Prototype: forced NPC_FakeSense events with certainty computed from distance and loudness, hooked on
  START_NEXT_FRAME.
