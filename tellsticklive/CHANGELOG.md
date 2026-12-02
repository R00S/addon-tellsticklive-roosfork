## 4.0.1.1.20261202093244

Dev-channel build from `main`.

Stops a Home Assistant 2026.12 deprecation warning when a device is deleted.

### Fixed

- **No more `deleted_devices` warning.** Deleting a device cleared Home
  Assistant's internal device tombstone, which 2026.12 reports as deprecated.
  The old area, labels and name are now cleared before the device is removed,
  so a re-added device still starts fresh without touching the internal
  registry.

### After updating

Restart Home Assistant. Nothing else needs reconfiguring.
