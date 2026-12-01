# TEO CYBER ZERO

A responsive, browser-only cybersecurity learning dashboard by TEO. Version 1.0.0 — “YOUR PERSONAL CYBER LAB”.

## Run it

Open `index.html` in a modern browser. No build step, backend, or package installation is required. You can also publish the repository with GitHub Pages by selecting the `main` branch and `/ (root)` as the source.

## Included modules

- Dashboard with live clock, local activity feed, and animated decorative radar.
- Bluetooth and Wi-Fi learning simulators. They do not access radios or scan networks; any fictional demo results are labeled.
- BadUSB text preview. Scripts are never executed and no keystrokes are generated.
- Virtual IR remote. Button presses only update the local interface; no signal is transmitted.
- Local-only demo terminal (`help`, `status`, `scan`, `version`, `clear`). The `scan` command does not scan anything.
- Browser-local password generator and copy button.
- Browser-provided device information and locally stored preferences.

The app has no backend and does not perform hardware, network, USB, Bluetooth, Wi-Fi, or infrared actions. Preferences are stored in localStorage. The optional Google Fonts import requires internet access; the interface remains usable with fallback fonts if it is unavailable.
