## 3.6.0.4.20261130012744

Dev-channel build from `main`.

### Fixed

- **A hub that could not subscribe to its receiver said nothing.** The failure
  was logged at debug level, which no one sees, so a hub looked configured
  while hearing nothing. It is now a visible warning, and a successful start
  says which receivers the hub is listening on.

### After updating

- If a hub hears nothing, look for "Could not subscribe to RF receiver" in
  **Settings → System → Logs**. Receiving stays experimental.
