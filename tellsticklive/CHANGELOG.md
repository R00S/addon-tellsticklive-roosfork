## 3.5.0.0.20261129231244

Dev-channel build from `main`.

### New

- **TellStick as an RF receiver (experimental).** Every TellStick entry now
  also exposes a receiver in Home Assistant's Radio frequency subsystem, so
  other integrations can subscribe to the signals it hears. TellStick
  hardware and its daemon hand over an already decoded event, so the timings
  published to the subscriber are rebuilt from the code with this project's
  own encoder — they describe the signal, they are not a capture of it. A
  protocol the project cannot encode is not published at all.

### Fixed

- Unchanged from 3.4.2.10, and worth repeating: a radio frequency entry sends
  the full 10-repeat burst again, so a receiver in learn mode accepts it.

### After updating

- Nothing to reconfigure. A new **RF receiver (experimental)** entity appears
  on each TellStick device. Nothing in this project uses it yet, and no
  consumer integration has been tried with it.
