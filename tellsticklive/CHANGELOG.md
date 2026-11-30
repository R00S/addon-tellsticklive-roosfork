## 3.6.0.2.20261130004042

Dev-channel build from `main`.

### Fixed

- **No receivers to pick.** The list in **Configure → RF receivers** was
  always empty, even with a receiver installed, because it looked for a device
  class Home Assistant does not store on radio frequency entities. It now asks
  the Radio frequency building block, so any receiver covering 433.92 MHz OOK
  is offered — an SDR through SDR RF, for example.

### After updating

- Open **Settings → Devices & services → TellStick Local → Configure →
  RF receivers** again: receivers are now listed.
- Receiving stays experimental.
