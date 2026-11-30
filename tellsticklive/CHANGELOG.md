## 3.6.0.12.20261130110007

Dev-channel build from `main`.

### New

- **Luxorparts codes can be learned from a remote.** A Luxorparts remote
  sends a 25-bit code this app could not hear at all before. Put the remote
  next to a radio frequency receiver, open **Add device → Add Luxorparts
  device (learn from a remote)**, press the button and submit: the code the
  receiver heard is stored and replayed verbatim, so the switch sends exactly
  what the remote sent. Learn ON first, then OFF and add it to the same device
  for a complete on/off switch.
- **Receivers decode Luxorparts frames.** A Luxorparts burst used to be heard
  and dropped — it is not a telldus protocol, so no decoder covered it. A
  learned code, and the generated pair of a Luxorparts device added the normal
  way, is now recognised, so the switch follows the remote.

### After updating

Restart Home Assistant, then add the device with **Add device → Add Luxorparts
device (learn from a remote)**. Receiving needs a radio frequency receiver on
the same hub; a TellStick's own radio does not decode Luxorparts.
