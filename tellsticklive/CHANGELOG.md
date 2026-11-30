## 3.6.0.20.20261130120109

Dev-channel build from `main`.

### Fixed

- **New switches appear even when the entry is set to not enable new
  entities.** Home Assistant registers such entities as disabled by the
  integration, so a learned or newly discovered device was created but never
  showed up. The switch entity is now claimed as enabled before it is added.

### After updating

Restart Home Assistant. Devices added while the entity was hidden will appear.
