## 4.0.0.0.20261130140505

Dev-channel build from `main`.

The first stable release since 3.4.2.3. It bundles everything built and
tested in 3.4.2.x, 3.5.0.x and 3.6.0.x: Luxorparts support, Home
Assistant's **Radio frequency** platform, and a long list of fixes.

### New

- **Learn a Luxorparts / Cleverio remote.** Add device → Add by brand (or
  Add by protocol) → **Luxorparts / Cleverio — learn from a remote**. Press
  the remote's ON button, then its OFF button. The switch replays exactly
  what the remote sent, so no pair number, house or unit has to be guessed.
  A remote with only one button can be added with ON only.
- **Luxorparts / Cleverio 50969, 50970, 50972 by pair number.** The sockets
  can also be added from the recorded list, or from the generated list that
  has not been tried at a receiver.
- **Radio frequency support (Home Assistant 2026.5+).** A TellStick Duo or
  an original TellStick Net (v1) now appears as an RF **transmitter**, so
  integrations such as Novy Cooker Hood or Honeywell String Lights can send
  through it.
- **TellStick RF entry.** Add the integration with no TellStick of its own
  and send this project's devices through an ESPHome CC1101, a Broadlink
  RM4 Pro or any other 433.92 MHz sender Home Assistant lists.
- **Hear through receivers in Home Assistant (2026.11+, experimental).**
  The same entry can listen through RF receivers other integrations expose.
  Codes heard update its devices, or are offered as new ones.
- **TellStick as an RF receiver (experimental).** Every TellStick entry can
  publish what it hears to other integrations.
- **TellStick Net (v1)** sends every Duo protocol as raw pulse frames
  (experimental; arctech verified on hardware).
- **RTL-433 sensors** can be imported from the rtl_433 add-on over MQTT.
- **Generic RF record/replay** for remotes no protocol can decode.

### Changed behaviour

- A Luxorparts code heard on air that no device owns is offered as a new
  device, with **Add to** so a missing OFF button can be added to an
  existing switch instead of creating a second one.
- A device added while the entry is set not to enable new entities now
  appears enabled instead of being hidden.
- Many fixes for sensors, dimming, mirrors, duplicate devices and Net/ZNet
  command handling across the 3.4.2.x and 3.6.0.x lines.

### After updating

Restart Home Assistant. For a Luxorparts remote, use the new learn path:
press the ON button, then the OFF button, and the switch will send both.
