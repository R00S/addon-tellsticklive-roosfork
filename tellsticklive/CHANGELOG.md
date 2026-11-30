## 3.6.0.16.20261130113541

Dev-channel build from `main`.

### Fixed

- **Learning on a hub whose receiver is a mirror finds the code.** The
  receiver belongs to the mirror entry while the devices belong to the hub, so
  the learn step looked at the wrong one and never heard anything.

### After updating

Restart Home Assistant. Learn a Luxorparts remote from the hub entry (Add
device → by brand/by protocol → Luxorparts); both buttons are asked for.
