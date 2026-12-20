# Middleware profile

This branch's middleware-specific Wi-Fi workflow belongs here.

Before adding instructions, verify them against the exact source tree and
release. Document:

- How to identify the relevant target/board and kernel version.
- The repository-specific locations of WLAN DTS, driver/configuration,
  firmware/calibration integration, regulatory metadata, and image/package
  definitions.
- How changes are applied persistently (patch, layer, package, or source).
- Narrow validation commands and expected outputs.
- Hardware/RF facts that require board documentation, authorized artifacts, or
  measurement.

Never include proprietary firmware or calibration contents. Do not rely only
on generic examples or remembered vendor paths. Keep this profile concise and
link to versioned, public documentation where possible.
