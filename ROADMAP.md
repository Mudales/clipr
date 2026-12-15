# Roadmap

Ideas for the next fixes and features. Not committed to any version yet.

- [ ] **CI on every PR**: `cargo check` and `cargo test` on macOS, Windows and Linux.
  Today Windows and Linux are only built when a release tag is pushed.
- [ ] **Auto-delete sensitive clips**: one-time codes, tokens and password-like text
  are removed after a few minutes. Clips marked by password managers are already skipped.
- [ ] **Export / import saved clips**: for backup, or to move them between computers.
- [ ] **Update notice**: check for a new version at startup and say so in the picker.
  Check first how "Check for updates" is triggered today.
- [ ] **Windows: admin apps**: Windows blocks pasting into apps running as administrator.
  Detect it and show a clear message, like the macOS Accessibility warning.
- [ ] **Windows: test the ✕ fix (0.10.4)** after a reboot on a real Windows machine.
