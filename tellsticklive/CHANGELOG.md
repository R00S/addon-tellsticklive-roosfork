## 4.0.1.2.20261202101044

Dev-channel build from `main`.

Clears the last warnings from the 2026.12 Health dialog.

### Fixed

- **No more startup warning about the RF receiver.** A receiver that another
  integration creates during its own startup was reported as a warning while
  the hub waited for it. The first attempts are now debug-only, and a receiver
  that is still missing after a minute gets one warning instead of one every
  ten seconds.
- **The prototype services no longer log at warning level.** Registering the
  three `poc_*` services is normal; it now logs at info, so the Health dialog
  does not count it as a problem.

### After updating

Restart Home Assistant. Nothing else needs reconfiguring.
