# Homebrew Cask for SystemEQ for Mac

> 🇬🇧 English | 🇮🇹 [Italiano](README.it.md) | 🇺🇦 [Українська](README.ua.md)

System-wide parametric equalizer for macOS 13+ — [main repository](https://github.com/denzam/SystemEQ-for-Mac).

## Installation

```bash
brew trust denzam/systemeq
brew install --cask denzam/systemeq/systemeq
```

Since Homebrew 6.0, third-party taps must be trusted explicitly before Homebrew
will load them — without `brew trust` the install fails with
`Refusing to load cask ... from untrusted tap`. A tap owner cannot grant this on
your behalf, so it is a one-time command on each Mac. On Homebrew 5 and older the
command does not exist; skip it there.

Starting with v1.4.6, official releases contain a Developer ID signed,
Apple-notarized app; the DMG is also signed and notarized. Open the app normally
without removing quarantine. Releases through v1.4.4 use ad-hoc signing; follow
the installation instructions in those older releases.

## Update

```bash
brew upgrade --cask systemeq
```

## Uninstall

```bash
brew uninstall --cask systemeq
```

The cask's `zap` stanza also cleans up Application Support, Preferences and Caches:

```bash
brew uninstall --cask --zap systemeq
```

## Troubleshooting

### `Error: Refusing to load cask ... from untrusted tap`

Homebrew 6.0 will not load a third-party tap until you mark it as trusted, and a
tap owner cannot grant that for you. Run this once per Mac, then install or
upgrade as usual:

```bash
brew trust denzam/systemeq
brew upgrade --cask systemeq   # or: brew install --cask denzam/systemeq/systemeq
```

On Homebrew 5 and older the `trust` command does not exist — skip it.

### The app asks for microphone access again after an update

A first audio permission request is required even for a signed, notarized app.
Ad-hoc builds or a change of signing identity can cause another request; compatible
Developer ID signatures allow macOS to recognize updates as the same app.
See [Apple’s code identity explanation](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements).

## Requirements

- macOS 13 (Ventura) or later
- Apple Silicon or Intel Mac
- Audio Backend: on macOS 14.4+, SystemEQ automatically captures system audio via Native Process Tap; [BlackHole 2ch](https://github.com/ExistentialAudio/BlackHole) is only required on macOS 13–14.3 or as a manual fallback backend (installable via the in-app Setup Assistant).

## For maintainers

Cask updates are fully automated: the release workflow in the [main repository](https://github.com/denzam/SystemEQ-for-Mac) automatically updates `Casks/systemeq.rb` with the new version and DMG SHA-256 upon every published release.

Manual editing of `Casks/systemeq.rb` is only necessary when changing cask metadata, dependencies, or structural stanzas.

## License

The cask formula in this repository is released under the same license as
SystemEQ for Mac itself — [GNU GPL v3](https://github.com/denzam/SystemEQ-for-Mac/blob/main/LICENSE).
