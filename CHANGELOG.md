# Changelog - VoiceInk (jellydn's modifications)

All notable changes by jellydn to the VoiceInk project are documented in this file.

## [2026-11] - Sync & Fixes

### Upstream Sync (v2.26 → v2.27)
Merged Beingpax/VoiceInk@b5d1be9a (VoiceInk 2.27 — 19 upstream commits). Highlights:
- ElevenLabs Scribe V3 transcription and streaming support
- Prevent display sleep and screen saver during active recording (#1064)
- Skip dashboard recent-history queries while its window is hidden (#1068)
- Cache definite API-key presence checks and log Keychain check failures (#1067)
- Avoid re-evaluating every app scene on recording and live-transcript updates (#1069)

Clean merge — no conflicts. Preserved the fork's `LOCAL_BUILD` flags in all four configurations, always-licensed local-build behavior, local-only storage and entitlements, single relative-path Whisper framework reference, custom Makefile targets, beta-release workflow, and existing changelog.

## [2026-09] - Sync & Fixes

### Upstream Sync (v2.20 → v2.21)
Merged Beingpax/VoiceInk@6fdf011c (VoiceInk 2.21). Highlights:
- Unified History and Quick History UI (#982)
- Insights UI refresh: removed productivity chart, refined design (#981)
- Parakeet Ultra support
- Voice activity detection for FluidAudio transcription
- Playback and mute restoration fixes after recording (#979)
- Unified dictionary pills + merged replacement rules (#978)
- Case-only word replacement cycle fix; Comet browser support; local CLI for Auto Learn
- Custom AI enhancement model IDs (#970)
- Mode duplication and context menu actions
- Global Auto Send setting with Return delivery (#969)
- OpenRouter transcription support (#962)
- Double-tap recording shortcut mode (#959)
- Mini recorder window dragging fix (#960)
- Updated enhancement defaults and AI model selections

Clean merge — no conflicts. All prior fork modifications preserved (LOCAL_BUILD flag, always-licensed LicenseViewModel, local-only dictionary CloudKit).

## [2026-08] - Sync & Fixes

### Upstream Sync (v2.13 → v2.20)
Merged Beingpax/VoiceInk@173cbb2b (VoiceInk 2.20). Highlights:
- Dashboard activity insights + accessibility improvements (#952)
- Grok Voice Transcribe 2.0 support (#951)
- French localization (#950)
- Modifier-only toggle shortcut fix (#945)
- Locked-session shortcut handling + centralized release handling (#944)
- Model download performance & cancellation hardening (#943)
- Dictionary JSON import/export workflows (#937)
- AI-reviewed Auto Learn for word replacements (#934) — a large feature
- Preserve AI prompt metadata after enhancement failures (#938)
- Quick history panel (#930)
- Mouse shortcuts (#926)
- Xcode warnings + Swift concurrency/persistence fixes (#925)
- OpenRouter reliability + qwen 3.8 support (#924)
- Gemini 3.8 Flash default enhancement model (#920)
- Major source reorganization by feature/responsibility (#912)
- Separate debug app identity (VoiceInk Dev, `.dev` bundle id)

Fork merge resolutions:
- `Makefile`: kept fork dev workflow (`fix-xcode-path`, `dev-hot`, `kill-app`, `run-release`, unsigned `release`); adopted upstream's `RUN_APP_NAME` dev-app handling + `LOCAL_CODESIGN_IDENTITY`.
- `project.pbxproj`: preserved fork's `LOCAL_BUILD` flag in all four VoiceInk configs; adopted upstream's 2.20 version + `.dev` debug bundle identity + `PRODUCT_MODULE_NAME`.
- `VoiceInk.swift` (now `App/VoiceInk.swift`): adopted upstream's `#if DEBUG || LOCAL_BUILD` dictionary-CloudKit guard (functionally identical to fork's hardcoded `.none`, since fork always builds with `LOCAL_BUILD`).

All prior fork modifications preserved after merge.

### Upstream Sync (v2.11 → v2.13)
Merged Beingpax/VoiceInk@68b871e (VoiceInk 2.13). Highlights:
- Gemini transcription support (#906)
- SenseVoice Small transcription support (#904)
- Audio lifecycle recovery: centralized lifecycle events (#903)
- Escape-cancel recording behavior fixes (#902)
- Recorder panel rebuilt after wake instead of reused (#900)
- Whisper language prompt fixes (#897)
- Mistral model defaults + refreshed macOS app icons; Gemini 3.7 Flash support
- Local build reliability: stable Apple Development signing when available (LOCAL_CODESIGN_IDENTITY), keychain fix
- Clamshell headset microphone routing fix (#888)
- Updated Deepgram models

Fork merge resolutions:
- `LicenseViewModel`: upstream now uses the same `#if LOCAL_BUILD` always-licensed approach the fork pioneered — adopted upstream's version verbatim (the fork's project.pbxproj already bakes `LOCAL_BUILD` into all four configurations). Removes future merge friction while preserving always-licensed behavior.
- `Makefile`: kept fork dev workflow (`fix-xcode-path`, `dev-hot`, `kill-app`, `run-release`, unsigned `release`), adopted upstream's stable-signing `local` target + `LOCAL_CODESIGN_IDENTITY`.

All prior fork modifications preserved after merge.

### Upstream Sync (v2.1 → v2.11)
Merged Beingpax/VoiceInk@eb5d0b3 (VoiceInk 2.11). Highlights:
- Simplified Chinese + complete German localizations (#877)
- Clamshell microphone routing fixes and closed-lid guidance (#871)
- Dashboard update availability via Sparkle (#870)
- Cohere Transcribe support (#869)
- License keychain resilience improvements (#865)
- Cleaner onboarding flow: 3 experience steps, GitHub star prompt (#864)
- VoiceInk Refine local enhancement (local MLX-based refinement) + model downloads
- Native provider key verification; gpt-5.6 models; unicode-aware word replacements
- New `VoiceInkRefineXPC` XPC service target

Fork merge resolutions:
- `LicenseViewModel`: kept always-licensed / `canUseApp` / no paywall while retaining upstream's `shared` singleton, `hasVerifiedLicense`, `diagnosticLicenseStatus`, and `validateLicense(_:)` signature
- `project.pbxproj`: kept single relative-path `whisper.xcframework` reference + `LOCAL_BUILD` flag; adopted upstream v2.11/211 version
- `Makefile`: kept fork dev workflow (`fix-xcode-path`, `dev-hot`, `kill-app`, `run-release`, unsigned release); added upstream `release-setup`
- `.gitignore`: kept fork `*.dmg` + `.claude/settings.local.json`

### Build fix: skip mlx-swift plugin/macro validation
Upstream's new VoiceInk Refine feature pulls in `mlx-swift` 0.31.6 (swift-tools 6.3 + `experimentalCGen`) which declares a `CudaBuild` build-tool plugin and `MLXHuggingFaceMacros` macro. Non-interactive `xcodebuild` can't validate these, failing the build at the dependency phase (before any VoiceInk source compiles). Added `-skipPackagePluginValidation -skipMacroValidation` to `make build` / `make local` / `make release` and the beta-release workflow.

All prior fork modifications preserved after merge.

## [2026-07] - Sync & Fixes

### Upstream Sync (v2.0 → v2.1)
Merged Beingpax/VoiceInk@aa0db43 (VoiceInk 2.1 — 17 commits). Includes:
- Mode model availability enforcement (#843)
- Onboarding per-step skip controls (#845)
- Enhancement failure diagnostics (#846)
- AI provider model updates, Gemini integration refresh (#844)
- Dia browser URL-based mode triggers (#835)
- Apple Speech asset reservation fix (#842)
- Mode availability and setup flow improvements (#841)
- License storage behavior restored upstream
- FluidAudio package revision update
- Multiple mode config, validation, and UX improvements

All prior fork modifications preserved after merge.

### Upstream Sync (v1.79 → v2.0)
Merged Beingpax/VoiceInk@69ed170 (VoiceInk 2.0). Highlights:
- Dashboard replaces legacy Metrics UI (`DashboardView`, productivity hover #826)
- FluidAudio transcription finalization and trailing silence padding (#824)
- License persistence hardening upstream (#823); fork still forces always-licensed
- Audio loopback channel exclusion (#818)
- Window presentation and menu-bar flow updates (#816)
- Swift source reformat; Nemotron language hints; recorder panel visibility

Fork merge resolutions:
- `LicenseViewModel`: kept always-licensed / `canUseApp` / no paywall (upstream 2.0 API retained where needed)
- `VoiceInk.swift`: transcript + dictionary + stats stores; dictionary CloudKit disabled (`.none`)
- Removed obsolete `MetricsView` / `MetricsContent` / `DashboardPromotionsSection` (upstream deleted)
- `ContentView`: upstream 2.0 sidebar + `MainWindowNavigation`

All prior fork modifications preserved after merge.

### Upstream Sync (v1.77 → v1.78)
Rebased fork onto Beingpax/VoiceInk@3898b52 (52 new upstream commits). Includes:
- Unified shortcut handling with custom recording shortcut (#706)
- Selectable built-in recording sounds (#731)
- Gemini 3.5 Flash enhancement model support
- Punctuation cleanup mode (#711)
- Copilot CLI enhancement template (#708)
- Improved paste reliability and clipboard restore (#721, #729)
- FluidAudio improvements: language hints, streaming minimum, ASR handling (#718)
- Recording shortcut interruption fixes (#724)
- Recorder session lifecycle fixes (#723)
- CustomSoundManager and SoundPlaybackEngine
- RecordingShortcutManager with ShortcutStore/Monitor/Validator
- Delegate update scheduling to Sparkle
- Various bug fixes and improvements

Removed stale WhisperState.swift and WhisperState+UI.swift (replaced by upstream's VoiceInkEngine + RecorderUIManager).

All fork modifications preserved after rebase.

### Upstream Sync (v1.76)
Rebased fork onto Beingpax/VoiceInk@cf3ebd2 (38 new upstream commits). Includes:
- Recorder session metrics with model performance dashboard (#678)
- Cloud STT providers: AssemblyAI, Cartesia Ink Whisper (#677)
- Transcript formatting options (remove punctuation) (#675)
- Improved download UI (#674)
- Selective backup import (#688)
- Native Apple Speech asset fixes (#681)
- Recording startup race and mute timing fixes (#680)
- Transcription paste delay fixes (#679)
- Parakeet V3 int4/int8 encoder
- Stats store with CloudKit sync disabled
- SessionMetric migration service
- Various bug fixes and improvements

All fork modifications preserved after rebase.

### License Fixes
- **Commit: 94a4388** - Fix LicenseViewModel: use raw Notification.Name string to avoid extension dependency
- **Commit: 2b3f5ae** - Fix LicenseViewModel: remove unused PolarService and LicenseManager references
- **Commit: 1411308** - Force `LicenseViewModel` to always remain licensed in fork builds
- **Commit: 1411308** - Make `canUseApp` always return `true`
- **Commit: 1411308** - Short-circuit `validateLicense()` and keep app usable after `removeLicense()`

These changes prevent trial-expired and paywall gating from reappearing after upstream rebases by enforcing free-fork behavior at the license state source.

### Infrastructure
- **Commit: cb0401a** - Add .claude/settings.local.json to gitignore
- **Commit: 954346a** - Remove DMG from repository and add to gitignore

## [2025] - Modifications

### Major Changes

#### Removed Paywall/Premium Restrictions
- **Commit: a3f4f27** - Removed all premium/paywall checks for free fork version

These modifications remove all paywall and premium feature restrictions from VoiceInk, making all features freely available to users. All changes comply with the GNU General Public License v3.0 (GPLv3) terms.

### Build & Release Improvements

#### Build System Enhancements
- **Commit: 89b911e** - Enhanced Makefile with hot reload and build configuration targets
- **Commit: a4cd8df** - Enhanced Makefile with automatic framework path management

#### Release Workflow
- **Commit: b2b013e** - Added beta release workflow from main branch
- **Commit: ba46e10** - Simplified beta workflow: attach DMG to release, remove PR
- **Commit: f49a924** - Fix beta workflow: use Release configuration consistently
- **Commit: da47d63** - Fix beta release workflow: use ad-hoc signing

### Upstream Integration
- **Commit: 9d75109** - Merged pull request #454 from Beingpax/dictionary-refactor (historical)

---

## License

This project retains the **GNU General Public License v3.0 (GPLv3)** license. All modifications are made available under the same license terms, ensuring that the freedoms granted to users and developers are preserved.

### GPLv3 Compliance

As per GPLv3 requirements:
- ✅ Complete source code is available
- ✅ Original copyright notices are retained
- ✅ Modifications are clearly documented
- ✅ The modified version uses the same GPLv3 license
- ✅ All freedoms are shared with downstream users

---

## Original Project

VoiceInk - Transcribe your thoughts with Whisper
- Original Repository: [Beingpax/VoiceInk](https://github.com/Beingpax/VoiceInk)
- License: GNU General Public License v3.0

---

## Contributing

To contribute to this fork, please follow the guidelines in [CONTRIBUTING.md](CONTRIBUTING.md).
