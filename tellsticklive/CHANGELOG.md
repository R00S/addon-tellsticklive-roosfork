## 4.0.1.3.20261202110649

Dev-channel build from `main`.

Stops a warning when a receive-only hub is used as a mirror.

### Fixed

- **No more "Mirror raw command failed" warning.** A hub added only as an RF
  receiver — an SDR, for example — can mirror another hub to extend range,
  but it has no transmitter. Recorded and replayed RF codes sent to it are
  now skipped quietly instead of raising an error in the log and the Health
  dialog. The primary hub and other mirrors still transmit normally.

### After updating

Restart Home Assistant. Nothing else needs reconfiguring.
