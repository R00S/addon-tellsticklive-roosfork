## 3.6.0.8.20261130063229

Dev-channel build from `main`.

### New

- **A receiver hub now understands every protocol this app can send.** A
  button or a sensor heard on a radio frequency receiver is decoded for
  arctech (self-learning, code switch, doorbell), comen, waveman, sartano,
  yidong, everflourish, upm, fuhaote, x10, brateck, hasta (both variants),
  ikea, silvanchip (KP100 and Ecosavers) and risingsun. A remote you never
  added still shows up, and automatic add can create the device.
- **Temperature and humidity sensors appear through a receiver too.** A
  fineoffset (Telldus/Nexa) sensor heard on a receiver hub creates the same
  sensor entities a TellStick creates, including automatic add.

### Changed behaviour

- A code that two protocols describe identically (arctech code switch and
  waveman send the same ON frame) is reported once, under the first name,
  so one remote cannot auto-add two devices.

### Not yet

- **mandolyn and oregon sensors are not decoded on the receive path.** Their
  frame layouts live in the TellStick firmware, not in telldus-core, so
  there is nothing to port from the source this app is built on. They keep
  working through a TellStick, whose radio decodes them.

### After updating

- Restart Home Assistant. Codes heard on a receiver hub still appear as
  `Heard on RF receiver ...` at info level, and a sensor that is heard is
  added when automatic add is on.
