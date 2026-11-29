## 3.6.0.1.20261129234318

Dev-channel build from `main`.

### New

- **Use other RF receivers (experimental).** A radio frequency entry can now
  listen through receivers Home Assistant already has, not only send through a
  transmitter. Pick one or more receivers for the entry, and codes heard on
  them update the devices that entry knows — the same events a TellStick
  produces, so automations and device triggers work unchanged.

### Changed behaviour

- A received code is matched against your own devices first, with the same
  encoders that send them, so every protocol this project can transmit is
  recognised. A code that matches nothing is offered as a new device when it
  is arctech self-learning or arctech code switch; other codes are ignored.
- Receiving is experimental: without its own radio, the entry can only listen
  to what another integration's receiver actually delivers.

### After updating

- Nothing to reconfigure. To use a receiver, open the radio frequency entry's
  **Configure** menu and pick **RF receivers**. This project's own receiver
  entity is never used as an input, so a send cannot echo back as an event.
