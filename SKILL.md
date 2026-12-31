---
name: zack-d-films-3d
description: Produce vertical (9:16, 30 fps) Zack D. Films-style 3D animated YouTube Shorts in Blender (EEVEE Next or Cycles) via Blender MCP. Use whenever the user asks to create a Zack D. Films-style 3D explainer, fable, biomechanics breakdown, comparison short, 3D X-ray visualization, or fast-paced narrated 3D vertical Short—even if they only mention "Zack D style", "3D explainer short", "X-ray animation", or "make a 3D short like Zack D Films". Handles scriptwriting, camera crane/whip-pan choreography, character rigging (procedural or imported GLB), Fresnel X-ray & glowing 3D callout VFX, energetic TTS voiceover, bottom-third captions, and fast EEVEE MP4 export.
---

# Zack D. Films 3D Short Pipeline

Build punchy, high-retention vertical (`1080×1920` or `2160×3840`, `30 fps`, `<60s`) 3D animated Shorts in Blender using the exact visual grammar, camera language, shading, VFX devices, and audio-caption pacing documented in [references/style-bible.md](references/style-bible.md).

## 1. Narrative & Script Formula (20–30s Target)

Write tight, visual-first narration (~`2.8–3.6 words/s`, ~`65–100` words for a 22–28s Short). Every clause must trigger an immediate visual change:

1. **0–3s Hook (Immediate Action / Question)**: Start mid-action or with a sharp curiosity gap—zero greetings or intros.
2. **Mechanism / Escalation (Middle 65%)**: Rapid causal chain breaking down 3–4 concrete physical, biomechanical, or mathematical advantages/steps (`1 → 2 → 3`). Pair each beat with an in-world **3D X-ray cutaway, glowing highlight pulse, or floating 3D callout**.
3. **Payoff / Twist (Final 15–20%)**: Decisive visual finish (crossing the line, dramatic freeze/push-in, or ironic reversal).

Time the voiceover **before** finalizing animation frame counts so camera moves and VFX reveals hit the exact spoken words.

## 2. Voiceover, Captions & SFX Prep

Lock voiceover timing first so the exact audio duration determines `scene.frame_end = int(math.ceil(dur * 30))`:

- **User-Supplied Voiceover (when user provides an audio file)**: Measure exact duration with `ffprobe`, extract word/phrase timestamps using `whisperx` (`~/.cache/watch/whisperx-venv/Scripts/whisperx.exe`, `--output_format json`) so camera moves, VFX pops, and captions lock onto the user's actual spoken words, and normalize/mix directly into the final WAV.
- **TTS Voiceover (`edge-tts`, when no audio is supplied)**: Use `edge-tts` neural voices (`en-US-AndrewMultilingualNeural`, `en-US-GuyNeural`, or `en-US-RogerNeural`). For energetic, curious, fast-paced delivery, tune `--rate="+15%" --pitch="+4Hz"` (or `"+12%"` / `"+3Hz"` for steady baritone) with `boundary="WordBoundary"` timestamps.
- **Captions (`.ass`)**: Centered bottom-third (`MarginV=400–410` on `1080×1920`, ~78% down), bold clean sans-serif (`Arial` 72–76pt), crisp white (`&H00FFFFFF`) with thick black outline (`Outline=5.5`, `Shadow=2.0`), **2–4 words per line**.
  - **PowerShell trap**: Never put `$` currency/numbers inside double-quoted PowerShell here-strings (`@"..."@`); use single-quoted `@'...'@` so `$1,000` isn't stripped.
- **Micro-SFX**: Sync crisp `whoosh` (whip-pans), `ding` / `pop` (3D callout/label pops), `thud` (impacts/landings), and `heartbeat`/`pulse` (X-ray scans) to exact keyframe timestamps.

## 3. Blender 5.3 Setup & Fast High-Quality EEVEE Config

Connect via Blender MCP (`get_addon_status`, `get_scene_info`) and apply these verified Blender `5.3` settings:

- **Safe scene reset**: Never call `bpy.ops.wm.read_factory_settings()` (it disconnects the MCP addon). Delete objects/collections and zero-user datablocks manually.
- **Render & EEVEE Next**:
  - `scene.render.engine = "BLENDER_EEVEE"`
  - `1080×1920` (9:16 vertical), `30 fps`, `use_motion_blur = True`, `motion_blur_shutter = 0.45`.
  - `eevee.taa_render_samples = 24`–`32`, `use_raytracing = True`, `use_shadows = True`, `shadow_ray_count = 2`, `shadow_step_count = 6`, `gi_diffuse_bounces = 2`, `motion_blur_steps = 2`.
  - `scene.view_settings.view_transform = "AgX"`, `look = "AgX - Medium High Contrast"` (assign inside `try/except TypeError`).
- **Blender 5.3 API rules**:
  - `file_format` lives on `scene.render.image_settings.bl_rna.properties["file_format"]`.
  - Look up shader nodes by `n.type` (e.g. `"BSDF_PRINCIPLED"`), never localized `n.name`.
  - Textures written via NumPy must be saved cleanly (e.g. pure-Python `zlib` PNG writer or PIL) and loaded via `bpy.data.images.load(..., check_existing=False)` + `.pack()` so EEVEE GPU buffers never sample blank pixels.

## 4. Environment, Characters & Rigging

Choose the environment mode from [references/style-bible.md](references/style-bible.md):
- **Mode A (Studio Explainer)**: Infinite curved cyan cyclorama (`#55B4D0`–`#6BB9D3`), satin-matte studio table (`Roughness ~0.44` to avoid blown-out area-light glare), 3-point key/fill/rim rig.
- **Mode B (3D Diorama / Imported GLB)**: Clean outdoor/track/workshop stage with directional sunlit key (`SUN` energy `3.5–4.2`, crisp shadows) + cool sky fill + warm rim light to separate athletes/characters from trees and barriers.

### Imported `.glb` Character Handling
1. Inspect imported objects, scale, `minZ`, armatures, bone names, and existing actions before animating.
2. Normalize character height to realistic scale (`~1.75–1.85m` tall, feet grounded at `minZ = 0.0`). Delete stray untextured `Icosphere`/stand meshes.
3. **Rigged characters** (e.g. 283-bone Fortnite/Unreal skeletons): Clear or replace static idle actions, verify bone local axes with a 1-frame `look` test before keyframing run cycles, and drive `FACIAL_*` jaw/lid/brow bones or shape keys for expressive reactions.
4. **Static unrigged `.glb` meshes**: Join child meshes preserving UVs/materials, bind a clean human `Armature` using spatial coordinate vertex groups (left/right leg split cleanly at `x=0`, smooth hip/knee/ankle falloff, torso/head weights, and isolated elbow/arm weights only where arms separate from hips) so both characters sprint dynamically.
5. **Never use `parent_type = "BONE"`** for face/clothing parts without accounting for bone-tail offset; bind via `ARMATURE` modifier + vertex group weights in character local space instead.

## 5. Signature Zack D. Films Camera & 3D VFX Devices

- **Continuous Camera Motion (`Main_Camera` + `Cam_Target` + `Cam_Focus`)**:
  - Wide-to-macro Bezier cranes (`lens 35–42mm` → `60–75mm` with shallow DoF `f/2.0–2.4`).
  - **6–12 frame whip-pans** (`~0.2–0.4s`) with `motion_blur_shutter = 0.45` to swap angles cleanly (side tracking → low-angle footstrike → front close-up → overhead).
- **In-World 3D VFX (Never Flat 2D Stickers)**:
  - **Fresnel X-Ray Shell**: Duplicate or wrap hero anatomy/props in a smooth shell using `Layer Weight (Fresnel) → ColorRamp → Alpha` + bright cyan `Emission` (`#26BFFF`) so inner glowing muscles/skeleton/parts shine through (`DITHERED` or `BLENDED` surface render method).
  - **Emissive Muscle/Part Pulse**: Highlight fast-twitch calves, thighs, core, or mechanical parts with pulsing red/orange/cyan emission (`Emission Strength 0 → 5.0 → 0`).
  - **3D Floating Callouts & Speed Lines**: Extruded beveled 3D text labels (`+STRIDE`, `FAST-TWITCH`, `FORWARD LEAN`, `24 MPH`), glowing 3D arrows/arcs showing stride angles, and aerodynamic speed-streak ribbons trailing behind the sprinter.

## 6. Three-Gate Production Workflow (Save Time & Tokens)

Never animate the entire timeline or run a full `1080×1920` EEVEE export before user approval:

1. **Gate 1 — Script/VO + Keyframe Storyboard Strip**:
   - Lock the script and voiceover (user audio or `edge-tts`), then share the beat-by-beat shot table.
   - Pose **only 1 representative keyframe per beat** (`4–6` keyframes total) with stage, lighting, and 3D VFX blocked in, capture one `look` strip (`mode="frames"`, `view="camera"`, `shading="rendered"`), and wait for user approval before full animation.
2. **Gate 2 — Fast Draft Playblast (`540×960` @ `8` EEVEE samples or Viewport OpenGL)**:
   - Once Gate 1 is approved, animate the full 30 fps timeline organized by clear **per-beat frame ranges** (e.g., `f1–124`, `f124–324`, `f324–500`), render a fast low-res draft (`540×960`, `8` samples, or `bpy.ops.render.opengl(animation=True)`), and mux with VO + captions so the user can check real-time pacing and transitions in seconds.
3. **Gate 3 — Final `1080×1920` Render & Modular Revisions**:
   - Once Gate 2 is approved, run the full `1080×1920` `24`-sample EEVEE render in the background (`blender.exe -b scene.blend -o frames/frame_#### -F PNG -a`).
   - For later edits on a single beat, re-render **only that shot's frame range** (`-s <start> -e <end>`) into the existing `frames/` folder and re-mux with `ffmpeg`.

## 7. Final Export & Verification

1. **Verify final beats with `look`** (`mode="frames"`, `view="camera"`, `shading="rendered"`) before launching the Gate 3 render.
2. **Final Encode (`ffmpeg`)**: Combine PNG sequence + mixed voiceover/SFX WAV + burned `.ass` captions into `libx264 -crf 15 -pix_fmt yuv420p` MP4, plus a clean `_raw.mp4`, then inspect a contact sheet of the final MP4 with `ffmpeg` + `read_file` to confirm zero subtitle or render errors.
