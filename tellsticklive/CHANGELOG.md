## 3.4.2.6.20261129204014

Dev-channel build from `main`.

### Fixed

- Letter house codes (arctech code switch, A–P) are a letter list again. A
  number slider had replaced it, so the form showed 1–16 where the device
  expects A–P. Every add path uses that step, so all of them are fixed.
- Adding a device to an entry that sends through a radio frequency
  transmitter no longer fails. It went down the TellStick Duo path and
  tried to register the device with a daemon that is not there.

### After updating

- Nothing to reconfigure. Devices already added keep their codes.
- Requires Home Assistant 2026.5 or later.
