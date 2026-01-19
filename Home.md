### Bump Gala/Mutter/GSD ?

TODO: revisit all incidents and write them below :upside_down_face: 

**Multitasking view:**

- [x] Select a window
  - <sub>Mutter 3.38 -> 42: https://github.com/elementary/gala/issues/1413</sub>
- [x] Select an empty place
  - <sub>Regression from DnD fixes: https://github.com/elementary/gala/issues/1473</sub>
- [x] Drag a window to another workspace
  - <sub>Mutter 3.38 -> 42: https://github.com/elementary/gala/issues/1467</sub>
- [x] Switch to another workspace / window preview
  - <sub>Mutter 3.38 -> 40: https://github.com/elementary/gala/issues/1354</sub>
- [x] Close a window
  - <sub>Mutter 3.38 -> 42: https://github.com/elementary/gala/issues/1578</sub>

**Zoom:**

- [x] Zoom in and out (<kbd>Super</kbd> + <kbd>+</kbd>)
  - <sub>?: https://github.com/elementary/gala/issues/1484</sub>

**Window manager:**

- [x] Workspace switching animation
  - <sub>Mutter 3.36 -> 3.38: https://github.com/NixOS/nixpkgs/issues/148185</sub>

**Media keys:**

- [x] Volume up, down and mute
  - <sub>Manage user session with systemd: https://github.com/NixOS/nixpkgs/pull/140429#issuecomment-985178348</sub>
- [x] Take a screenshot
  - <sub>Binding regeneration: https://github.com/NixOS/nixpkgs/issues/139404</sub>


**Window switcher:**

- [x] Alt+Tab
  - <sub>Session crashes: https://github.com/elementary/gala/issues/1312</sub>

**Picture in picture:**

- [x] Resize window
  - <sub>Mutter 3.38 -> 42: https://github.com/elementary/gala/issues/1474</sub>
- [x] Move the window
  - <sub>Mutter 3.38 -> 42: https://github.com/elementary/gala/pull/1506</sub>

**Settings:**

- [x] All plugins opens
  - <sub>Ubuntu-only / Removed schema key: https://github.com/elementary/switchboard-plug-keyboard/pull/427</sub>
- [x] No weird mouse icon on GTK4 app
  - <sub>GTK 4.20: https://github.com/NixOS/nixpkgs/issues/470695</sub>

**Notifications:**

- [x] Test other changes while `watch -n0.2 notify-send hello`
  - <sub>Crash: https://github.com/elementary/gala/issues/1456</sub>