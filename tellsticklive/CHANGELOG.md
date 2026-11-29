## 3.4.2.8.20261129211338

Dev-channel build from `main`.

### Fixed

- Adding a Luxorparts device to an entry that sends through a radio
  frequency transmitter (or through a Net/ZNet) now sends the pairing
  signal. That protocol has no learn frame of its own — its receivers
  learn from the ON code — and the add step asked for a learn frame
  instead, so a receiver in learn mode heard nothing. The Duo entry was
  unaffected because it already took the Luxorparts path.

### After updating

- Nothing to reconfigure. Devices already added keep their codes.
- Requires Home Assistant 2026.5 or later.
