## 3.4.2.4.20261129183911

Dev-channel build from `main`.

### New

- TellStick Local can now send through any radio frequency transmitter
  Home Assistant knows about, so you no longer need a TellStick of your
  own. Add the integration and pick **Radio frequency transmitter**, then
  choose the sender: an ESPHome device with a CC1101 module, a Broadlink
  RM4 Pro, or whatever else Home Assistant lists. Devices are added
  exactly as before; this integration still supplies the protocol.
- A TellStick entry can use such a transmitter as its mirror, so one
  extra sender covers a part of the house your TellStick does not reach.

### After updating

- Requires Home Assistant 2026.5 or later, and a radio frequency
  transmitter that is already visible under Settings, Connectivity.
- Nothing to reconfigure. Existing devices, codes and automations are
  untouched, and no new entry is created until you add one.
