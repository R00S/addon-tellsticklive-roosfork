## 4.0.1.4.20261202172204

Dev-channel build from `main`.

Setup is much faster on installs with many devices.

### Fixed

- **No more "Failed to set up" with many devices.** Registering the stored
  devices with the TellStick daemon read the daemon's whole device list, and
  every device's parameters, again for each device. Around 40 devices meant
  thousands of short connections, and on slower hardware Home Assistant
  could cancel the setup ("Bootstrap stage 2 timeout"). The list is now read
  once per startup and kept up to date as devices are added or removed, so
  setup time grows with the number of devices instead of its square.

### After updating

Restart Home Assistant. Devices, codes and automations are unchanged.
