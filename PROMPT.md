# PROMPT — "The Fall of the Hive": A Procedural One-Shot Planetary Invasion

> Paste everything below this line into a coding agent (Claude Code, Codex, etc.), with the `refs/` folder in the same repository.

---

## 1. Role and goal

You are a senior technical artist and Python graphics engineer. Write a **self-contained, deterministic, CPU-only Python program** that renders a **75-second cinematic film as one continuous camera shot**: a planetary invasion in a grimdark gothic sci-fi setting. The output is a finished MP4 with picture and sound.

The film is built from **9 provided concept paintings** (`refs/`). Turn them into living footage with 2.5D parallax (multiplane camera), procedural VFX, a film-style grade and synthesized sound design. Do not try to make photoreal 3D geometry. The paintings are the footage, and your code adds camera movement, depth, atmosphere, motion and sound.

The result should feel like a high-end game cinematic or film title sequence: **one unbroken camera move from silent orbit to the mud of the battlefield, getting steadily more chaotic.**

---

## 2. Hard technical constraints

- **Language:** Python 3.10+. **Allowed libraries:** `numpy`, `Pillow`, `opencv-python`, `scipy`, plus the `ffmpeg` command-line tool for encoding. No GPU, no downloaded ML models, no network access at runtime.
- **Output:** `out/fall_of_the_hive.mp4`, **1920×804 (2.39:1), 24 fps, 75 s = 1800 frames**, H.264 (`-crf 16 -preset slow -pix_fmt yuv420p`), AAC 320k stereo 48 kHz.
- **Deterministic:** one global seed. The same config gives byte-identical frames.
- **Preview mode:** `--preview` renders at 960×402, 12 fps, with cheaper effects. `--from 37 --to 49` renders only a time range. `--frame 1234` writes a single PNG still.
- **Performance:** a full-quality render should finish in under about 60 minutes on a 4-core CPU. Use multiprocessing across frames and stream frames to ffmpeg through a pipe. Don't write 1800 PNGs unless `--keep-frames` is set.
- **Source resolution:** the refs are about 1939×811. Upscale each one 2× once at load (Lanczos plus a light unsharp mask) and cache it, so push-ins up to about 1.6× stay sharp. Never zoom a source more than 2.0× its native size.
- **Config-driven:** all timing, camera keys, layer definitions, effect events and audio cues live in **one file, `timeline.yaml`**. Python reads that file and contains no hard-coded timings. Changing a cue time must move the picture and the sound together.

---

## 3. Project structure

```
render.py              # CLI entry point
timeline.yaml          # the whole film: segments, camera keys, layers, events, audio
engine/
  loader.py            # load/upscale/cache refs, build layer stacks
  layers.py            # mask authoring (polygons + luma/sky keys), hole filling behind foreground
  camera.py            # continuous camera: position/zoom/rotation curves, shake
  compositor.py        # parallax compositing, depth-of-field, atmospheric haze
  transitions.py       # hidden-join wipes (cloud, smoke, hull, flash, debris)
  vfx/                 # particles.py, flak.py, tracers.py, explosions.py, smoke.py,
                       # embers.py, droppod_streaks.py, heat_shimmer.py, lightning.py,
                       # searchlights.py, muzzle_flashes.py, rain.py
  grade.py             # grade, bloom, halation, grain, vignette, letterbox, chromatic aberration
  audio/               # synth.py (sirens, booms, flak, rumble, wind, static, klaxon),
                       # mixer.py, loudspeaker.py (PA voice effect chain), events.py
audio/governor_vo.wav  # OPTIONAL user-recorded speech (see section 9); if missing, use a placeholder
out/
```

---

## 4. Reference images (`refs/`)

| File | Content | Role in the shot |
|---|---|---|
| `07_orbit.png` | Night-side planet curve, sunrise on the left limb, burning hive lights, a toothed Ork ship far right | **Opening.** Silent orbit |
| `08_kroozer.png` | Huge red/checkered Ork kroozer with a jaw-like prow, turrets, a burning planet below, two Imperial fighters | Kroozer flyover |
| `06_dogfight.png` | Imperial fighter (foreground left, eagle on the wing) chasing a red Ork fighter through fiery clouds; kroozer hull overhead | Dogfight in the upper atmosphere |
| `04_droppods_clouds.png` | Ork ships in storm clouds; burning checkered drop pods falling; flak fire from the city below | Descent with the pods |
| `05_hive_reveal.png` | Huge gothic hive city aerial, spires, burning districts, a train on a viaduct, bell towers and an eagle banner (foreground right), pods streaking in (top left) | **Cloud break and hive reveal** |
| `03_bridge_convoy.png` | Giant gothic bridge arch with a train overhead; tanks, a truck and troops moving under it; foundry fire | Under the bridge |
| `01_droppod_impact.png` | Red checkered drop pod crashing into a plaza next to an elevated railway; tank left; soldiers running | **Drop pod impact** |
| `02_ground_charge.png` | Screaming Guardsman charging toward camera; an Ork brute and Ork vehicle; train viaduct behind | Ground level |
| `09_battlefield_titans.png` | Huge battle: Titans (giant walkers), Ork ships overhead, soldiers, orks, a derailed train car, artillery on the walls | **Finale** |

---

## 5. Creative brief

- **Tone:** grim, operatic, desperate. The Imperium is losing and won't admit it. Gothic cathedral-industry, soot, rust, fire, red and gold heraldry, rain-slick mud.
- **The one-shot rule:** the audience must never see a cut. The camera moves continuously **forward and downward** the whole time, and every change of source image is hidden behind a **hand-off element** (section 7).
- **Escalation curve:** chaos goes up the whole way: particle density, shake amplitude, flash frequency, audio density and grade contrast. Ramp them from a global `intensity(t)` curve defined in the YAML: 0.05 in orbit, 0.3 in the dogfight, 0.6 at the hive reveal, 1.0 at the finale.
- **Camera personality:** in orbit it's a weightless, slow drift. In the atmosphere it's buffeted, as if strapped to a falling pod. On the ground it's a handheld war-correspondent camera with heavy shake and impact jolts. Speed should feel continuous between segments: match the outgoing and incoming velocity at every join.
- **Light motivation:** every explosion briefly lights the frame. Add a warm additive flash that falls off from the explosion's screen position, plus a global exposure kick.

---

## 6. Layer separation (2.5D parallax)

For each ref, build **3–5 depth layers** (sky/far, mid, near, foreground hero, optional extreme foreground) from data in `timeline.yaml`:

- **Polygon masks** in normalized coordinates (0–1), feathered 4–20 px. Write sensible starting polygons for each image from the descriptions in section 4: the spires in `05`, the foreground fighter in `06`, the kroozer hull in `08`, the soldiers and Ork brute in `02` and `09`, the bridge arch in `03`, and so on.
- **Sky/space keys:** luma and saturation thresholds pull dark space and bright cloud regions into the far layer automatically.
- **Hole filling:** where a foreground layer is lifted out, fill the gap behind it with OpenCV inpainting (`cv2.INPAINT_TELEA`) and then blur, so parallax never shows a black hole.
- **Depth values** per layer drive parallax amount, atmospheric haze (far layers lighter and bluer), and depth of field (blur the far layers slightly, keep the subject crisp).
- **Breathing:** on fire and smoke regions, apply a gentle displacement noise (sub-pixel to 2 px) so painted fire flickers and painted smoke drifts.
- Add a `--debug-layers` flag that renders a still with each layer tinted a different color, so masks can be checked by eye.

---

## 7. The shot: timeline and camera path (75 s)

Every join is a **hand-off**: an element fills or crosses the frame and the source changes underneath it. The incoming plate keeps the same motion vector as the outgoing one.

| # | Time | Source | Camera move | Featured VFX | Hidden join into the next segment |
|---|---|---|---|---|---|
| 1 | 0:00–0:09 | `07_orbit` | Start ~1.0×, very slow push in (to 1.25×) and drift right toward the Ork ship. Tiny roll (0.5°). | Star twinkle in black space, slow sun flare bloom on the limb, faint drifting debris particles, city lights pulsing | **Hull wipe:** a dark kroozer silhouette (procedurally extruded from the `08` hull mask) slides across the frame from the top right and fills it completely |
| 2 | 0:09–0:18 | `08_kroozer` | Reveal from inside the dark hull: pull back and tilt down under the prow, moving right to left past the teeth. The kroozer layer has strong parallax against the planet. | Turret muzzle flashes, rising engine soot, small fires on the hull, two fighter glints | **Flare:** the camera tilts down past the hull edge into the planet glow; white-orange bloom over-exposes into the atmosphere |
| 3 | 0:18–0:27 | `06_dogfight` | Lock behind the Imperial fighter (foreground layer, gentle bob). The background clouds rush past; mild buffeting shake. | Tracer streams from both fighters, afterburner heat shimmer, cloud particles streaking past, the Ork fighter shedding sparks | **Pod streak:** a burning drop pod (procedural streak with a smoke trail) crosses the lens left to right, flame fills the frame for 6–8 frames |
| 4 | 0:27–0:37 | `04_droppods_clouds` | Ride beside the pods: dive downward (vertical pan) with heavy buffeting. Rack zoom 1.0→1.4× toward the burning city glimpsed at the lower right. | Flak bursts (expanding black puffs with orange cores), searchlight beams sweeping up, the exploding ship getting a re-triggered burst, lightning inside the clouds | **Cloud wipe:** a procedural cloud deck (layered FBM noise, lit from below by orange fire) rushes up through the frame |
| 5 | 0:37–0:49 | `05_hive_reveal` | **Break through the clouds.** Start high and wide, then descend and push forward over the city toward the train viaduct. The bell-tower and banner foreground layer sweeps past on the right with strong parallax. | **Sirens start (0:37).** Pod streaks top left, AA tracers rising across the city, ember drift, smoke columns, banner flutter (sine displacement), fires flickering in districts | **Smoke column:** the camera passes into a thick grey smoke plume (procedural) that fills the frame for ~10 frames |
| 6 | 0:49–0:56 | `03_bridge_convoy` | Come out of the smoke at ground-vehicle height, pushing forward under the arch toward the convoy. The arch layer scales past fastest. | Tank exhaust, troops' breath and steam, sparks raining from the train overhead, foundry glow pulsing, **an explosion on the train above at 0:54** with falling debris | **Debris wipe:** a burning train car fragment (dark silhouette shape) tumbles across the lens |
| 7 | 0:56–1:02 | `01_droppod_impact` | Arrive just as the pod hits: **impact at 0:57**. Hard camera jolt, then a shaky push toward the pod. | Impact flash, radial shockwave distortion ring, flying rock chunks, mud spray, sparks, a dust wave rolling outward, the tank firing at 1:00 | **Mud splash / muzzle flash:** a mud spray covers the lens with a white muzzle flash on top |
| 8 | 1:02–1:08 | `02_ground_charge` | Handheld, low, retreating backwards in front of the charging Guardsman (foreground layer slowly scales up as if running at camera). Heavy shake. | Las-bolt streaks (red-pink), muzzle flashes from the Ork vehicle, mud kicks, rain, explosions behind | **Tank blast:** a fullscreen white flash plus bloom |
| 9 | 1:08–1:15 | `09_battlefield_titans` | **Final crane up:** start low behind the soldiers, rise and pull back to reveal the Titans, the ships overhead and the whole battlefield. Settle into a slow, terrible hold. | Maximum intensity: Titan cannon flashes, falling burning ships, artillery on the walls, ships drifting overhead. **At 1:13.0 the governor's voice dies in static.** | **1:14.0 hard cut to black.** The audio tail runs out to 1:15 (a lone distant siren winding down, one last explosion) |

Camera implementation: keyframes per segment (`t, x, y, zoom, rotation`) with Catmull-Rom or bezier easing. Shake = layered Perlin noise (low-frequency sway plus high-frequency jitter), with amplitude = `base_shake(segment) × intensity(t)`, plus decaying spring kicks on every impact event. Add slight motion blur when the camera moves fast (blend 3–5 sub-frame samples in full-quality mode).

---

## 8. VFX library (procedural, parameterized from YAML)

Each effect takes a `seed`, a `density` scaled by `intensity(t)`, a screen region or depth layer, and a color. Composite each one at the right depth, so it gets parallax and haze consistent with its layer.

- **Flak bursts:** a quick orange-white core, then a black expanding smoke puff, then fade. Add a light flash to the frame.
- **Tracers / las-bolts:** additive glowing line segments with a motion-blurred head; Imperial lasers red-pink, Ork rounds dirty yellow.
- **Explosions:** a flipbook-free procedural fireball (noise-displaced radial gradient), debris particles, a smoke column that keeps rising afterwards, and a lighting flash.
- **Drop pod streaks:** a bright head, a flame cone, a long curling smoke trail that persists.
- **Embers and ash:** thousands of tiny additive particles drifting upward with turbulence; ash falling in grey.
- **Smoke and clouds:** FBM noise volumes in 2–3 layers, lit by the fire colors below.
- **Searchlights:** soft volumetric cones sweeping the clouds.
- **Heat shimmer:** a displacement map behind engines and fires.
- **Rain:** thin diagonal streaks on the ground segments, plus splash particles.
- **Lens effects:** dirt and droplets on the lens in the ground segments, bloom and halation on bright fires, slight chromatic aberration on impacts.

---

## 9. Sound (synthesized in code, mixed against the same YAML events)

All audio is generated with numpy/scipy, 48 kHz stereo, and mixed to −14 LUFS integrated, peaks ≤ −1 dBTP. Every visual event in the YAML (`flak`, `explosion`, `impact`, `tank_fire`, `pod_streak`) automatically triggers its matching sound with **distance-based delay, low-pass and level**, based on the event's depth layer.

**Layers:**
1. **Space (0:00–0:18):** near silence: a deep sub drone, a faint hull groan, distant muffled vox chatter (filtered noise bursts). Pod launches are felt as low thumps, not heard.
2. **Atmosphere (0:18–0:37):** rising wind roar (filtered noise with an LFO), jet whines (sweeping sine/saw blends with distortion), tracer "zips," flak thuds, buffeting rumble.
3. **City (from 0:37):** **air-raid sirens** (two or three detuned rising/falling sawtooth sirens with slow pitch glides, spatialized left/right with distance reverb), distant bells tolling, a rumble bed, crackling fire, dense explosions.
4. **Ground (from 0:49):** close, dry explosions with sub-drop impacts, rubble falling, the screech of the train's metal, rain, mud squelch, a low distant crowd roar of chanting orks (layered formant-filtered noise).
5. **Finale:** everything at maximum, then at 1:14.0 a hard cut to near silence. One distant siren winds down, and a final far-off boom.

**Governor's speech over the PA:**
- If `audio/governor_vo.wav` exists, use it. If not, generate a placeholder: formant-filtered buzzy "speech-like" bursts timed to the script below, so the timing can be checked. Print a warning telling the user to record their own.
- **Loudspeaker chain:** high-pass 350 Hz, low-pass 3.2 kHz, soft-clip distortion, a 90 ms slapback echo plus a large outdoor reverb (city PA bouncing off stone), random 50–200 ms dropouts that get more frequent as `intensity(t)` rises, crackle bursts, and occasional feedback whine.
- Duck the music and sound beds by about 4 dB under the voice, but never fully: the PA should fight to be heard.

**Speech script** (timed; read with growing desperation):

| Time | Line |
|---|---|
| 0:37 | *"Citizens of the hive. This is your Planetary Governor."* |
| 0:41 | *"Remain calm. Proceed to your designated shelters in an orderly fashion."* |
| 0:46 | *"The xenos rabble in orbit pose no threat to the walls of this world."* |
| 0:51 | *"The Emperor protects. The Emperor— the Emperor protects those who labor."* |
| 0:57 | *(impact cuts across)* *"Every able-bodied citizen will report to the nearest—"* |
| 1:01 | *"—Munitorum depot to receive a lasgun. Production quotas remain in effect."* |
| 1:06 | *"Hold the line! Hold— they are inside the— all regiments, hold the—"* |
| 1:11 | *"In His name, we will not— we will n—"* **(1:13.0 dies in static)** |

---

## 10. Finishing (applied to every frame)

1. **Grade:** shared look across all segments, with teal-steel shadows, amber-orange highlights and slightly lifted blacks. Per-segment exposure matching so joins don't show a jump.
2. **Bloom and halation** on everything brighter than ~0.8 luma (red-orange halation around fire).
3. **Film grain:** animated, luminance-weighted, slightly stronger in the shadows.
4. **Vignette:** subtle, stronger in space and on the ground.
5. **Letterbox:** the frame is already 2.39:1. No bars.
6. **Gate weave:** sub-pixel slow drift (very subtle).
7. **Opening:** fade from black over 1.5 s. **Ending:** hard cut to black at 1:14.0, then **title card** fade-in at 1:14.3 to 1:15: *"THE FALL OF THE HIVE"* in a gothic serif, off-white, small, centered.

---

## 11. Acceptance criteria

- [ ] `python render.py` produces `out/fall_of_the_hive.mp4`: 1920×804, 24 fps, 75.0 s, with audio.
- [ ] Watched at full speed, **no visible cut**: every source change is hidden behind its hand-off element.
- [ ] No black holes, hard mask edges or stretched pixels during parallax.
- [ ] Every explosion has a matching sound with a plausible distance delay.
- [ ] Sirens first heard at 0:37; the governor's voice dies in static at 1:13.0; picture cut to black at 1:14.0.
- [ ] The chaos clearly escalates from the first second to the last.
- [ ] `--preview` renders the full film in under ~5 minutes.
- [ ] Changing any timing in `timeline.yaml` moves the picture and sound together.
- [ ] `README.md` explains how to render, preview, adjust masks, and record and drop in `governor_vo.wav`.

## 12. Things to avoid

- Visible crossfades between plates (use hand-off elements instead).
- Static images with a plain Ken Burns zoom. Every plate needs layered parallax and live effects.
- Cartoonish particles: no hard-edged circles or uniform sizes. Vary everything and add motion blur.
- Overblown, shapeless chaos. Every segment has one clear focal action, and the eye always knows where to look.
- Over-saturated colors. Keep it grim, desaturated and smoky, letting the fire carry the color.

---

## Appendix A: Master prompt for AI video generators (optional upgrade)

If AI-generated action clips become available later, generate them from the matching ref as the start frame and drop them into a segment in place of the parallax plate. Use this as the base prompt and add the per-segment action from section 7:

> Cinematic, photorealistic, 2.39:1 anamorphic, 35mm film grain, grimdark gothic sci-fi war epic. A colossal cathedral-spired industrial hive city under orbital invasion at dusk; rain, soot, rust, burning districts, red-and-gold eagle banners. Hulking green-skinned brutes in crude red-and-black checkered scrap armor; desperate soldiers in olive greatcoats and steel helmets with lasrifles. Debris-strewn mud, flak bursts, tracer fire, smoke columns lit orange from below. Handheld war-correspondent camera, continuous movement, no cuts. Teal-steel shadows, amber fire highlights, heavy atmosphere, volumetric light, epic scale.
>
> **Avoid:** cartoon, video game render, plastic skin, clean surfaces, text, watermark, extra limbs, morphing faces.

(Many video models refuse trademarked names. Describe the visuals, as above, rather than naming the franchise.)
