## 3.6.0.6.20261130014132

Dev-channel build from `main`.

### Fixed

- **Temporary diagnostics for the receiver path.** Logs each subscription and
  the first signals a hub hears, so a hub that hears nothing can be traced.


### Fixed

- **A hub that could not subscribe at startup never tried again.** When a
  receiver's integration loads after the hub (the usual order after a
  restart), the first subscription failed and the hub stayed deaf for the rest
  of the session. It now keeps retrying every 10 seconds until the receiver is
  there, and re-subscribes whenever a receiver reports a signal, so a receiver
  integration that reloads does not leave the hub on a dead handle.

### Added

- **Receiver state in diagnostics.** Download diagnostics for a hub to see its
  receivers, which ones are subscribed, how many signals were heard, how many
  codes decoded and the last decoded code. That separates "not hearing" from
  "hearing but cannot decode".

### After updating

- Restart Home Assistant once so the new code is loaded, then check
  **Settings → Devices & services → TellStick Local → [the SDR hub] →
  Download diagnostics** if a hub still hears nothing.
