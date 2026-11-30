## 3.6.0.9.20261130065553

Dev-channel build from `main`.

### New

- **Diagnostics show the last signal a receiver heard.** Settings → Devices &
  services → TellStick Local → Download diagnostics now includes
  `rf_receivers.last_signal`: the raw durations a receiver reported, whether or
  not they decoded. That is the one thing this app cannot see for itself, so
  it is also what a report about "it hears my remote but names nothing" needs.
