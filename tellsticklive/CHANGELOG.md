## 3.4.2.7.20261129205320

Dev-channel build from `main`.

### Fixed

- Devices added to a radio frequency transmitter now send correctly. The
  stored model keeps its brand suffix (for example `codeswitch:proove`) and
  the encoder only understood the bare model, so every command was refused.
- Same release as 3.4.2.6 otherwise: letter house codes are a letter list
  again, and devices can be added to a radio frequency entry.

### After updating

- Nothing to reconfigure. Requires Home Assistant 2026.5 or later.
