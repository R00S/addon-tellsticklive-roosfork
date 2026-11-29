## 3.4.2.10.20261129224303

Dev-channel build from `main`.

### Fixed

- A radio frequency entry now sends the full 10-repeat ON burst. Any entry
  created before the backend was stored was treated as a TellStick Net v1,
  and Net v1's 199-byte payload budget silently shortened every frame it sent
  to 3 repeats. A receiver that already knows the code still switches on
  three packets, which is why on/off looked fine — but a receiver in learn
  mode needs the whole burst and refused to learn from it.
- That budget no longer shortens repeats at all: the repeat count is a
  firmware byte, not payload, so only a packet that is itself too long is
  refused.

### After updating

- Nothing to reconfigure. If a receiver did not learn from an RF entry, put
  it in learn mode and switch the device on again.
- Diagnostic log lines (`LXDIAG`) are still present in this build and go away
  in the next one.
