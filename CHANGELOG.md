# Changelog

Public release notes for [Subti](https://subti.app). Same words as
[subti.app/changelog](https://subti.app/changelog), which is where they are written; this file
mirrors them after each release is published.

Each entry lists the version, the build number and the SHA-256 of the DMG that subti.app serves, so
a download can be checked against a second source. The app itself is attached to its entry under
[Releases](https://github.com/troshkinpavel/subti-releases/releases), with a `SHA256SUMS.txt`:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

---

## 0.4.0 — build 13

*8 December 2026 · requires macOS 14.0 or later*

**Subti now works with IINA as well as VLC.**

### New

- **IINA support.** Play a film in IINA and Subti works the same way it does in VLC: hold ⌥ and
  click a word, drag across an expression, and press ⌥H to see what you looked up. With both
  players open, Subti follows the one in front.
- IINA needs one setting before it shares its playback with other apps. **Settings ▸ Player**
  shows the steps and gives you the value to copy. You do this once.
- In IINA, Subti uses the subtitle IINA has open: a track inside the film, or a subtitle file you
  added from any folder. A subtitle you choose in Subti for a film still comes first.
- Audio for clips works with IINA too. Subti cuts clips from the track you're hearing, and switches
  IINA to the track you pinned for a film.
- **Open in IINA.** In History and the Dictionary, the button that opens a word's moment in the film
  uses the player you watch in.

### Changed

- **Settings ▸ VLC** is now **Settings ▸ Player**, with a new IINA section.

### Fixed

- Subti no longer opens VLC when it starts. If you watch in IINA, VLC now stays closed.

### Known limits

- Subti follows one IINA window at a time. With several open, it may not be the one you're watching,
  so keep one IINA window open.

**SHA-256** · `Subti-0.4.0.dmg` `7de2dfd83dfcf233a557764791086db26931958c6a23ed7bad85147d85870758`
## 0.3.8 — build 12

*8 December 2026 · requires macOS 14.0 or later*

**Press the History shortcut again to go back to the film — and History no longer starts the film playing behind it.**

### Improved

- **Press ⌥H again to go back.** With History in front, the History shortcut — ⌥H or your own —
  puts it away and returns you to VLC, still full screen. History keeps its film, search and
  selection for next time. With History behind another app, the shortcut brings it forward instead.
- Subti's diagnostic log (`~/Library/Logs/Subti.log`) no longer records the names or locations of
  your films and subtitle files, or the words you look up — only what kind of file is playing. It
  also writes a line when playback changes rather than every second.

### Fixed

- Opening History with ⌥H no longer resumes the film. Holding ⌥ paused it, and opening History used
  to start it playing again behind the window; now it stays paused until you resume it in VLC.
- With the library window on its Dictionary tab, the History shortcut now switches it to History.

**SHA-256** · `Subti-0.3.8.dmg` `6578b75816542a7a861924a77a9e3d38eb69fa63b3e9ed3ad59182354c507007`
## 0.3.7 — build 10

*21 November 2026 · requires macOS 14.0 or later*

**Open History from VLC — full screen included — and export History straight from its toolbar.**

### Improved

- Open History's shortcut needs ⌥ or ⌃ now that it works in every app — a ⌘-only one would take
  ⌘C or ⌘W away from all of them. A ⌘-only shortcut set in 0.3.6 goes back to ⌥H.

### Fixed

- **The History shortcut works while you watch.** ⌥H — or your own shortcut — opens History with VLC
  in front, full screen included, without opening Subti's menu first. Before, it only worked while
  that menu was open.
- The shortcut is the same physical key under any keyboard layout, Russian and Greek included.
- History opens over a full-screen film, on the Space you are watching, and on the History tab.
- **History's Export menu was missing in 0.3.6.** It is now on History's toolbar: Export Selected…,
  Export All for This Movie… and Export List…, and Export… appears when you tick rows in Select mode.
  Nothing needs adding to the Dictionary first.

**SHA-256** · `Subti-0.3.7.dmg` `22451b7eee2d1485dd7a36bcda90b212311fca7e9c5cc5c944b067a8479d2dee`
## 0.3.6 — build 9

*17 November 2026 · requires macOS 14.0 or later*

**Export a whole film's History in one go, however many words it holds, and choose your own History shortcut.**

### Added

- **Export All for This Movie…** in History: every word and phrase you looked up in a film, written
  out with its line, timestamp and translation — no need to add them to the Dictionary first.
- Choose your own shortcut for **Open History** in Settings ▸ Shortcuts, with Reset to Default.

### Improved

- History's JSON export now keeps everything History records: how often you looked a word up, which
  translator answered, where the line starts and ends, the audio track, and whether the word is in
  your Dictionary.
- Two films with the same file name in different folders are kept apart in the film filter.

### Fixed

- History no longer stops at 500 entries. A film with more lookups than that showed only some of
  them — or none at all, once newer films had filled the first 500 — and exported only what it showed.

**SHA-256** · `Subti-0.3.6.dmg` `a23b63e16fb1ba68c8611cf7f734c821a98c12e760b7611259e7ceb7f9710340`
## 0.3.4 — build 7

*10 September 2026 · requires macOS 14.0 or later*

**Licence keys issued by subti.app are accepted by this build.**

### Fixed

- A licence key bought from subti.app now verifies. This build carries the signing key those keys
  are made with; earlier ones checked against an older key and refused every one of them.

**SHA-256** · `Subti-0.3.4.dmg` `6a4303122d4e8a9b381d2b875776dda2ed91a3a20edb6e4adade287b98201a82`
