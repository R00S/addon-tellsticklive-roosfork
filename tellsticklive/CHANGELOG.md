## 3.6.0.18.20261130114842

Dev-channel build from `main`.

### Fixed

- **A deleted learned device no longer blocks its code.** The learned code
  pairs outlive the device they belonged to, so learning the same remote again
  was refused as "already added". Only pairs whose device still exists count
  now.
- Diagnostics lists the learned pairs and whether each device is still there.

### After updating

Restart Home Assistant.
