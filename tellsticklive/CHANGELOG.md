## 4.0.0.1.20261130150402

Dev-channel build from `main`.

Adds the protocols Home Assistant has no RF integration for, imports codes from
files, and fixes two off-by-one repeat counts.

### New

- **RF protocol devices** (RF entry only): EV1527 / RT1527, PT2262 / HX2262,
  Hörmann HSM, Marantec and Pilota Casa, encoded by `rf-protocols`. Add device →
  Add by protocol → **RF protocol device**. Each device is one switch; the
  impulse remotes send the same frame for ON and OFF.
- **Generic RF — import a .sub / RAW code.** Paste a Flipper `.sub` RAW file or
  a timing list instead of recording: ON/OFF for a switch or light, UP/DOWN/STOP
  for a cover.
- **Recording works with an RF receiver.** Generic RF capture now also takes the
  last signal heard by this entry's receiver (an SDR or ESPHome CC1101), not
  only rtl_433's log or MQTT.
- **Unknown signals get a family hint.** Diagnostics' `last_signal` now says
  whether an unrecognised train looks like EV1527/PT2262 or Pilota Casa.

### Fixed

- **Repeat count was one frame off in both directions.** `rf-protocols` counts
  *additional* sends, this integration counts total frames. Incoming commands
  sent one frame too many on an RF transmitter; commands sent out to another
  integration's consumer produced one frame too few.
- **The RF transmitter advertised the whole 433 band.** It now reports the
  crystal's real range (433.79–434.05 MHz), so integrations asking for 433.42 MHz
  (Somfy RTS) are no longer offered a transmitter that would send
  off-frequency.
- **Generic RF replay on an RF transmitter** now sends the recorded timings
  unchanged, instead of rounding them to 10 µs and clamping long gaps.

### Note

Somfy RTS, KAKU, Novy and Honeywell String Lights are not added here: their own
Home Assistant integrations can already send through this hub's RF transmitter.
