## 3.6.0.10.20261130072153

Dev-channel build from `main`.

### Fixed

- **Receivers now decode the frames a real radio hears.** Tested on air (a Duo
  transmits every protocol, an RTL-SDR hub receives): repeats are decoded one at
  a time instead of as one long train, the 10 us pulses no receiver resolves are
  folded into their neighbours (x10, hasta, KP100, Ecosavers), and a decoded
  frame has to end its transmission, so a doorbell press is no longer reported
  as an arctech code switch and a risingsun frame is no longer reported as UPM.
