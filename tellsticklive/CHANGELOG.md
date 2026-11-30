## 4.0.0.2.20261130221943

Dev-channel build from `main`.

Fixes RF protocol devices never appearing.

### Fixed

- **RF protocol devices now appear.** Adding an EV1527 / PT2262 / Hörmann /
  Marantec / Pilota Casa device created nothing: Home Assistant rejected the
  integration's own `rf_protocol` platform with "Integration not found", so no
  switch was ever created. Those switches are now created by the switch
  platform.

### After updating

Restart Home Assistant (the app offers it), then add the device again if it is
still missing. Nothing else needs reconfiguring.
