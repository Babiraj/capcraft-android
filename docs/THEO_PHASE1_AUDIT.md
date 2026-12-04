# THEO VIDEO STUDIO — Phase 1 Technical Audit
Audit date: 2026-12-04
Audited branch: `feature/theo-video-studio-branding`

## 1. Repository and current architecture

- Repository: `Babiraj/capcraft-android` (public fork).
- Default branch: `main`; active THEO branches include `feature/theo-video-studio-branding` and `feature/theo-video-studio-audit`.
- Android UI: Kotlin + Jetpack Compose + Material 3.
- Media engine: Rust workspace, exposed to Kotlin through UniFFI-generated bindings.
- Native media stack: FFmpeg; speech/audio runtime includes sherpa-onnx.
- Android minimum: API 29 (Android 10).
- Current configured build ABI: `arm64-v8a`.
- Android Gradle project: `src/crates/capcraft-android/android`.
- Rust workspace: `src`.

## 2. Existing capabilities documented by this branch

The repository README marks the following as implemented: project creation/import and autosave; timeline operations (trim, move, split, delete, duplicate, replace, undo/redo, zoom); speed/reverse/freeze; overlays/layers/keyframes; filters/adjustments/effects/transitions; text/stickers/drawing; captions; sound effects/voiceover/audio extraction and processing; background removal; aspect ratios/covers/collage; export up to 4K, 24–60 fps, GIF and photo.

The README lists a downloadable music/effects/templates library as not started. The THEO project note explicitly says this branding branch does not implement new generative-AI features.

## 3. Branding state

- A THEO-specific documentation file and APK workflow are present.
- The Android app's package/namespace remains `io.github.artcraftandroid.capcraft`; the project note says not to change it casually because it is the app identity.
- MainActivity still uses the existing CapCraft Compose theme and Home/Editor navigation.
- Theme.kt still contains CapCraft naming and the existing black/cyan palette. This is a branding/UI follow-up, not evidence of a complete white-label conversion.
- The manual APK workflow uploads an artifact named `theo-video-studio-apk`.
- The workflow warns that manual builds without a configured release keystore are debug-signed; use those only for testing. A public/tagged release requires signing secrets.

## 4. License and distribution gate

The repository is AGPL-3.0-or-later and includes third-party notices. Before distributing modified binaries, review AGPL source-offer and notice obligations and all bundled asset/model licences. Do not remove upstream copyright, attribution, licence, or third-party notices. Do not copy CapCut-owned templates, sounds, fonts, or effects without permission. THEO templates should be original or properly licensed.

## 5. Phase 1 acceptance plan

### 1A — Baseline verification
- Build the current branch through the existing GitHub Actions workflow.
- Install the artifact on a real Android device.
- Verify import, preview, audio playback, timeline editing, project reopen, and export.
- Record device model, Android version, sample media codec/resolution/duration, and logs for any playback/audio defect.

### 1B — THEO identity
- Replace visible app/product naming and artwork with original THEO assets.
- Keep application ID unchanged for this iteration.
- Add Hindi/English string resources without rewriting media-engine code.

### 1C — Reliability before feature expansion
- Reproduce long-video audio loss and preview stutter with test clips.
- Check source audio track detection, decoder support, timestamp continuity, audio routing, and export muxing before changing codecs or engine architecture.
- Add regression clips/tests where redistribution rights permit.

### 1D — Advanced feature foundation
- Preserve the existing Rust render/edit engine.
- Add capability layers as separate modules: project schema/versioning, template manifests, asset registry, effect graph, keyframe curves, audio routing/mixing, and export presets.
- Build new features incrementally; do not claim AI features until implemented and tested.

### 1E — Admin-managed templates (local-first, free MVP)
- Define a versioned template manifest with ID, title, category, aspect ratio, preview, required assets, editable text slots, timeline/effect configuration, attribution, and licence.
- Start with importing signed/validated template packs from local storage or a GitHub release.
- Add admin authoring/approval workflow later. A public cloud admin backend is not assumed free or implemented.

## 6. Immediate next action

Do not change the Rust engine or package ID yet. First build and install the current branch, then capture the first screen after launch and run the import/playback/export smoke test. Use a release keystore only for a real public release; never commit signing keys or passwords.
