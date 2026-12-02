## 4.0.1.0.20261202091329

Dev-channel build from `main`.

Works with Home Assistant 2026.12 and recovers by itself when the TellStick is
not reachable yet.

### New

- **Listed by type in Home Assistant's new Add device dialog.** TellStick Local
  now appears under **Hubs & protocols**, so it can be found by what it is,
  not only by name.
- **The Health dialog has a report link.** The integration declares its issue
  tracker, so the Health dialog can send you to the right place.

### Fixed

- **A TellStick that is not up yet no longer leaves the integration failed.**
  If the app is still starting, Home Assistant now retries the connection with
  backoff instead of showing a permanent setup error.
- **Reconfiguring the host is warning-free.** Changing the hostname or ports no
  longer uses a deprecated Home Assistant reload path.

### Changed behaviour

- **Home Assistant's global Add device button adds a new entry.** The button on
  the **Devices** page opens Home Assistant's *Add device or integration*
  dialog and creates a new TellStick Local entry. Use the integration card's
  **Add device** button to add a 433 MHz device to an entry you already have.

### After updating

Restart Home Assistant. No reconfiguration is needed.
