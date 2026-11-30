## 3.6.0.11.20261130103057

Dev-channel build from `main`.

### New

- **Clear all ignored devices, in one click.** Removing a device ticks "also
  ignore" by default, so emptying a hub also blacklists every code it had on
  it and nothing ever shows up there again. Options → **Clear all ignored
  devices** now drops that whole list in one click, so the next signal is
  detected again — no restart needed.

### After updating

Restart Home Assistant. If a hub has stopped detecting anything, open it in
**Settings → Devices & services → TellStick Local → Configure** and choose
**Clear all ignored devices**.
