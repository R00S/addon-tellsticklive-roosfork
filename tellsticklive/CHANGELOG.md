## 3.6.0.14.20261130111230

Dev-channel build from `main`.

### Added

- **Pressing a Luxorparts remote raises a discovery card.** The frame is
  decoded and offered for adding, with a "which button did you press" choice,
  instead of being kept for the learn form only. Discovery is used even with
  automatic add on, because a raw code does not say whether it turns the device
  on or off — the stored code is replayed exactly as heard.
