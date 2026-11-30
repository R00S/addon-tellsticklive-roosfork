## 3.6.0.3.20261130011208

Dev-channel build from `main`.

### New

- **Add a receiver-only hub.** **Add hub → Radio frequency device** no longer
  insists on a transmitter. Pick the receivers a device has, the transmitter,
  or both: an SDR that only hears can now be added as a hub of its own, and it
  decodes what it hears into devices just like a TellStick does.
- **Mirrors need not match their parent.** A mirror may hear through receivers
  the hub it mirrors has none of, so it can complement what the parent lacks
  as well as extend its range.

### Fixed

- **Nothing is sent from a hub without a transmitter.** It now says so in the
  log instead of failing quietly.

### After updating

- Add the SDR as a hub: **Settings → Devices & services → Add integration →
  TellStick Local → Radio frequency device**, pick the receiver under
  **Receivers**, then add devices as usual.
- Existing hubs and their devices are untouched. Receiving stays experimental.
