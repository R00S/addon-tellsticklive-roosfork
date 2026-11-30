## 3.6.0.13.20261130110758

Dev-channel build from `main`.

### Fixed

- **Both buttons of a learned Luxorparts remote work.** Learning the second
  button into a device updated the stored pair but left the switch with only
  the first code, so one direction did nothing. The entry now reloads when the
  second button is learned.
- **A learned device on a receive-only hub no longer fails to send.** Pressing
  it reports a warning instead of a service error; it still follows the remote
  it hears.

### After updating

Restart Home Assistant. If a learned Luxorparts device was created with only
one button before this version, learn the other button again — it now applies.
