# Tetorica MIDI Playground

Website: https://kyorohiro.github.io/tetorica-midi-playground/

Download: [GitHub Releases](https://github.com/kyorohiro/tetorica-midi-playground/releases) · [itch.io](https://kyorohiro.itch.io/tetorica-midi-playground)

## macOS connection experiment

The first Tauri/CoreMIDI experiment is available. It lists MIDI ports, receives
MIDI Clock/Start/Continue/Stop, displays tick position and estimated BPM, and
sends MIDI note 60 on channel 1 for 250 ms. The optional test pattern emits that
note at each received 24-clock boundary (first note after 24 ticks).

The FM2612-style interface always fills the window, with FILES on the left.
The upper tabs are Code / YM2612 / Sega PSG / MIDI / Mixer; the independently
selected lower tabs are Console / Shell / Keyboard / Helper. **Panel** and **×**
show or hide the lower panel. Drag either divider to resize FILES or the lower
panel; sizes are remembered, and double-clicking a divider resets it.
Run / Stop, JS import/export and Monaco editing with MIDI helper completion are included.
The tab controller and file tree are snapshots of the original Playground modules
under `ui/shared`; the original Browser application is unchanged. Monaco is not
loaded from a CDN: it is bundled locally, with a textarea fallback. The editor
checks JavaScript types and syntax, isolates each FILES script's scope, and
provides MIDI API/JSDoc completion, hover and argument hints across relative imports.
FILES supports folders, binary voice import and project cassettes. Right-click
a file or folder for Copy Relative Path / Copy / Paste / Delete / Cut / Rename /
New File / New Folder. Rename changes the name within its folder; Cut / Paste
or dragging moves it. Copy keeps a snapshot of text and binary files and chooses
an unused name when pasting into a folder with the same name.
Git commands in Shell provide local staging, diffs, commits, history and branch creation;
Git history travels with the cassette. Menu → Git settings manages saved tokens;
HTTPS remotes (including GitHub) use native approval and OS-stored PATs.
Clone, fetch, current-branch fast-forward pull and push are supported; checkout and merge are not.
`livePrepare()` caches inferred initialization results across Apply; `tween()`
animates MIDI controls over seconds or beats with loop cancellation.
Links in API completion details and hover open read-only type declarations and
JavaScript implementations; F12 also follows definitions in FILES.

Connect an output in **MIDI settings**, select `/index.js` in **Run file**, and press **Run**.
The viewed file and Run file are independent. Select `/examples/05_live_loop.js` in Run file to try a loop. `examples/05_live_loop.js` repeats notes until **Stop**. GarageBand needs no Clock
setup for this. Code defaults to **internal BPM**. External beat waits are experimental; see the in-app guide.

```js
setBpm(120);
await play("C4", { duration: 0.5, channel: CH1, velocity: 90 });
await beat(0.5);
liveLoop("melody", async () => {
  await play(choose(["C4", "E4", "G4"]), { duration: 0.5 });
});
```

`play` waits for its duration in beats. Native code releases notes independently
of Worker timers. Each Run restarts loops. Apply keeps the Worker and beat clock, replaces same-name loops and restarts their cycle counters. Stop terminates the Worker and releases tracked
notes. Native run IDs reject late requests from an earlier run. Files persist in
app local storage; Export file provides a separate backup. Imports never auto-run.
Scripts are trusted code running in a Worker, not a complete security sandbox.

FILES modules can be loaded with `await import("./notes.js")` from the Run file.
Imported modules support static relative imports and exports; see the in-app guide.

Native YM2612/Sega PSG audio and YM2612 voice editing/import are included.
Effects, SPP/seek, predictive scheduling and Windows builds are not implemented yet.
External play now uses native pulse deadlines; real-device timing validation remains open.
BPM display in the MIDI tab is an interval estimate, not a PLL.

### Run

Install Node.js/npm, Rust and the macOS Xcode command-line tools first.
From this repository (`w/tetorica-midi-playground`):

```sh
npm ci
npm test
npm run dev
```

Build a local app bundle (Developer ID signing/notarization is not configured):

```sh
npm run build -- --debug
# src-tauri/target/debug/tetorica-midi-playground
```

### Play GarageBand instruments

Open GarageBand, select a Software Instrument track, then choose its virtual
input in Tetorica's MIDI output list when available. Selection connects
automatically. Test C4, then Run. IAC setup and Clock input are not required for
this route. See the in-app English/Japanese guides for the optional IAC route.

### Optional DAW Clock test

1. In Audio MIDI Setup, open MIDI Studio, enable IAC Driver, and create two
   buses: `DAW Clock` and `Tetorica Notes`.
2. Configure the DAW to send MIDI Clock and transport to `DAW Clock`.
   Select that bus as the app's Clock input and click **Connect input**.
3. Select `Tetorica Notes` as MIDI output (connects automatically).
   Route that bus to a MIDI instrument track in the DAW. Enable monitoring.
4. Click **Play C4** and check that the DAW receives note 60, then Note Off.
   Octave labels vary between DAWs; note number 60 is the reference.
5. Start the DAW. Check `running`, `ticks` and `bpm`. Enable the quarter-note
   test to hear returned notes. Do not route the note bus back into the clock bus.
6. Test Stop/Continue, tempo changes and stopping Clock transmission. The test
   stops active notes on Stop or after one second without Clock. **Stop notes**
   also disables the pattern. **Disconnect** closes both connections.

The native worker checks deadlines every 2 ms; OS scheduling can delay it.
It follows received boundaries, does not compensate input/output latency, and
skips intermediate boundaries if the worker stalls rather than bursting notes.
The MIDI callback currently shares a short session lock with the worker. This
prototype does not guarantee real-time callback latency; a bounded event queue
is a next refinement before performance measurements or live runtime integration.
UI polling is only for display; Note Off deadlines are native.
Connection loss may require Disconnect/Refresh/Reconnect. No output is selected
or played automatically at launch. Use a dedicated test track/channel.

### Tests

```sh
npm test
# CoreMIDI integration test: creates its own private virtual port, not a DAW port
cargo test --manifest-path src-tauri/Cargo.toml --locked private_virtual_port_loopback -- --ignored
```

On 2026-09-20: the initial four unit tests and the private CoreMIDI loopback test passed on
macOS. The loopback verifies MIDI bytes, not DAW timing or WebView interaction.
DAW recording/latency/jitter and actual UI operation still need manual verification.

`src-tauri/src/clock.rs` is platform-independent transport/tempo logic.
`main.rs` currently holds the small connection experiment and native note worker;
`NoteOutput` provides a fake-testable output boundary. `ui/` uses Tauri commands,
with no CoreMIDI timestamps or types exposed to JavaScript.

See [research and Windows interface notes](docs/issues/tauri_midi_feasibility.md).

## Project direction


A JavaScript live coding playground for MIDI, audio, and external music devices.

Tetorica MIDI Playground extends the live coding / algorithmic music environment currently developed for Tetorica FM2612 Playground to MIDI, CoreMIDI, and CoreAudio.

https://kyorohiro.github.io/hello_ymfm_wasm/playground/index.html

Goals

The first target is macOS.

* MIDI Clock synchronization
* MIDI output
* Audio output via CoreAudio
* MIDI input (optional)

The goal is to make it possible to write music and control external software or hardware directly from JavaScript.

DAW / MIDI Clock
       ↓
Tetorica MIDI Playground
       ↓
JavaScript
liveLoop / beat / tween / choose
       ↓
 ┌─────┴─────┐
MIDI OUT   Audio OUT
   ↓           ↓
DAW / MIDI   CoreAudio
devices

Output

Initial output targets:

* MIDI
* Audio
* Sound chips (under consideration)

Future

In the future, Tetorica MIDI Playground may also work as a VST host.

This would make it possible to load and control VST instruments and effects from JavaScript, including parameter control and audio/MIDI routing.

The current goal is not to replace a DAW.

The goal is to provide a programmable music environment where JavaScript can control MIDI, audio, sound devices, and eventually VST plugins.

UI migration validation: JavaScript helper tests and native tests cover note
spelling, BPM durations, parameter bounds, polyphonic Note Off, and stale run
rejection. Test the new UI manually with GarageBand using `examples/melody.js`, `examples/05_live_loop.js`,
Stop, rerun, and output disconnect. Cmd/Ctrl+Enter runs; Shift+Escape stops.

Release packaging and itch.io page draft: [RELEASE.md](RELEASE.md).
The in-app guides live under `/sys/` so project README files can be tracked in Git. They are read-only, but can be deleted from FILES or Shell; deletion survives restarts, cassette export/import and cloning. **New Project** restores the bundled guides. Their source is maintained in `ui/README.md` (English) and `ui/README_jp.md` (Japanese); `scripts/prepare.mjs` embeds it before dev/build.

### MIDI Clock test sender (macOS)

Run `npm run clock:send` to create a local **Tetorica Test Clock** MIDI source. No IAC setup or external Clock master is required. Commands: `start`, `stop`, `continue`, `bpm 90`, `drop` (silent dropout), `quit`. See [test instructions](docs/issues/clock_sender.md). `npm run clock:test` checks commands; `npm run clock:send -- --self-test` checks real virtual-port transport.

### Low-level MIDI control

Alongside `play()` and live coding helpers, scripts can use `noteOn`, `noteOff`,
`cc`, `programChange`, `pitchBend`, `channelPressure`, `polyPressure` and raw
`send`. These target the MIDI output selected in the UI and are also available
through `pg` and loop-local helpers. Channels are 1–16; programs are 0–127;
pitch bend is normalized to -1…1. Tracked notes are released on Stop/restart.
Raw `send()` notes require explicit cleanup.

See [the API guide](ui/README.md#low-level-midi-api) or
[日本語ガイド](ui/README_jp.md#低レベルmidi-api) for validation, lifecycle and receiver support.
The bend and CC examples in FILES can be tested with the internal YM2612 or Sega PSG selected in MIDI settings, or a compatible external instrument. Internal Program Change mapping is pending.


## Shell and GitHub

Open **Shell** for project commands (`help`, `pwd`, `ls`, `cd`, `cat`, `mkdir`, `cp`, `mv`, `rm`, `find`, `rg`, `read`, `edit`, `patch`), pipes and redirection. Commands operate on virtual FILES; they do not invoke the host shell or evaluate arbitrary JavaScript. Editor changes are synchronized before commands. File mutations stop playback; read-only commands do not. Tab completes paths; Ctrl+A/E and related line-editing keys work inside Shell. At the FILES root, `rm -rf sys` deletes the bundled guides, and `rm -rf .` clears all FILES, including guides and Git history. The empty project can be saved, exported, reopened and cloned into; saved app tokens are retained.

**Menu → Git settings…** manages saved tokens, like FM2612 Playground. Register a named PAT in the native dialog; macOS Keychain stores the secret. It is never sent to JavaScript or included in a cassette. The credential service is separate from FM2612 Playground. Run Git commands in **Shell** for local history and HTTPS remotes. Choose a token in the native connection dialog; it offers your previous selection. Native approval identifies the remote and, for push, the branch and commit.

Start with an **empty** GitHub repository, commit locally, set its HTTPS `.git` URL, then push. Later fetch or fast-forward pull on the current branch. To open an existing repository as this FILES project, export the current cassette first, then run `git clone --replace HTTPS_URL .` from `/`. Plain clone refuses a nonempty project; checkout and merge remain unavailable. Public reads can proceed anonymously after native confirmation when no token matches the host. See the in-app [English](ui/README.md#github-and-https-remotes) / [Japanese](ui/README_jp.md#githubとhttps-remote) guide for commands.

Native Git dependency notices are shipped in [ui/vendor/native-git](ui/vendor/native-git/README.md); the shared JavaScript Git engine notices remain in [ui/vendor/virtual-git](ui/vendor/virtual-git/README.md).

## macOS DMG notarization

Run `./deploy_mac.sh` with `APPLE_PASSWORD` set in the environment to build and notarize the signed disk images.
Use `./deploy_mac.sh --notarize-only` to process existing signed images for the configured version without rebuilding.
DMG submission can also use a Keychain profile set via `NOTARY_PROFILE`. Valid stapled tickets skip submission.
Stapling updates each DMG in place. Distribute only after the signature, ticket and Gatekeeper checks pass.
