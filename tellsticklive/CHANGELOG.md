## 3.6.0.7.20261130014919

Dev-channel build from `main`.

### Fixed

- **Codes heard on a radio frequency receiver were decoded and then dropped.**
  The decoded code was handed to Home Assistant with `hass.add_job()`, which
  runs a plain function in an executor thread, so every code died with
  "custom integration 'tellstick_local' calls async_dispatcher_send from a
  thread other than the event loop" before reaching the event bus or
  automatic add. Received codes are now scheduled on the event loop, so a
  receiver hub decodes and reacts like a TellStick does.

**Note:** 3.6.0.6 was a temporary diagnostic build (extra logging only, no
behaviour change) and can be skipped.
