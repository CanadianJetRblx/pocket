# Studio Pocket

Studio Pocket is a fork of [rustudio](https://github.com/rustudio-org/rustudio)
tuned for Android phones, especially low-end ones. It is not affiliated with
Roblox or with the rustudio project. Like rustudio, it is licensed under the
[GPL-3.0](LICENSE); rustudio's copyright and attribution are kept as they are.

## Changes from rustudio

- **Power saver** (Performance settings, and the mobile settings sheet): caps
  redraws at 30 FPS and the 3D scene at 50% resolution. On *Auto* it turns on
  by itself while Android's Battery Saver is on or the phone reports that it is
  getting hot (thermal status Moderate or worse), and off again afterwards.
- **Frame limit in the mobile settings sheet** (30, 60, 90 or Max), which was
  only reachable from the desktop settings dialog.
