## 3.6.0.19.20261130115446

Dev-channel build from `main`.

### Fixed

- **A newly learned switch is not disabled any more.** Learning the second
  button reloaded the entry, which made Home Assistant disable the entities it
  had just created. The switch now takes the second code directly.

### After updating

Restart Home Assistant. If a learned Luxorparts switch shows as disabled, enable
it in its device page (or remove it and learn the remote again).
