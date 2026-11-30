## 3.6.0.17.20261130114116

Dev-channel build from `main`.

### Fixed

- **A learned Luxorparts device gets the right identity.** The UID was derived
  before the heard code was stored, so a new device came out as
  `luxorparts_learned_0` and only its OFF code was usable.

### After updating

Restart Home Assistant, then delete any device named `luxorparts_learned_0`
and learn the remote again.
