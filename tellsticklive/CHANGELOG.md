## 3.4.2.9.20261129222913

Dev-channel build from `main`.

### Changed behaviour

- Temporary diagnostic logging (level WARNING, prefix `LXDIAG`) for every
  Luxorparts transmission: the frame the switch builds, the frame a radio
  frequency entry hands to its transmitter, and the frame that transmitter
  finally sends. Used to compare the ON burst of a Duo entry with the ON
  burst of an RF entry byte for byte. No behaviour changes.

### After updating

- Nothing to reconfigure. The extra log lines are removed again once the
  comparison is done.
