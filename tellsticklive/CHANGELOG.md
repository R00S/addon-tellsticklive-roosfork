## 3.6.0.15.20261130112958

Dev-channel build from `main`.

### New

- **Learning a Luxorparts remote asks for both buttons.** After the ON code
  is heard, a second step waits for the OFF button and stores it on the same
  device, so the switch can send in both directions from the start.
- **Luxorparts is now a device type inside "Add by brand" and "Add by
  protocol"** instead of an entry of its own in the Add device menu.

### Fixed

- A learned Luxorparts switch that only had one button could not turn the
  other way; learning the missing button now rebuilds it with both codes.

### After updating

Restart Home Assistant. An existing learned device missing a button can be
completed with Add device → by brand/by protocol → Luxorparts → choose it
under "Add to".
