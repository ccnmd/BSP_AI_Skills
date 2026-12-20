# prplOS Wi-Fi bring-up profile

Scope: prplOS/prplMesh-based products using Qualcomm WLAN hardware. prplOS
products may use different vendor layers, WLAN drivers, calibration flows,
management stacks, and release processes; identify the implementation rather
than assuming a generic prplOS layout.

## Identify source and ownership

Inspect the product's manifests, build system, release/branch, board
configuration, kernel revision, and enabled layers. Confirm the exact SoC,
board/revision, radio generation, and whether the source tree contains the
vendor WLAN integration and authorized firmware/calibration inputs.

Trace:

- Board DTS/board config for the radio bus, power/reset, clocks, pinctrl,
  regulators, reserved memory, RF front-end and antennas.
- Active kernel driver/configuration and any vendor firmware/offload
  components.
- Firmware and calibration/board-data lookup, packaging, and release matching.
- Regulatory configuration and product-level startup.
- prplOS networking and management integration (for example TR-181/amx,
  prplMesh, hostapd or vendor services) only where it relates to bringing up
  the radio.

Do not assume runtime data-model configuration can fix missing kernel/firmware
support. Verify object names, service behavior, artifact naming and source
paths in this product's code. Do not copy calibration data, antenna mappings
or regulatory settings from another platform.

## Implement and validate

Make persistent changes in the product's documented layer or patch mechanism.
Keep board enablement separate from product management integration. Ensure
the driver, firmware, calibration data, regulatory handling, image packages
and service configuration are consistent for the same release.

Run the narrowest applicable DTS/kernel checks and the documented product
build. Report commands and results. With authorized hardware access, check
firmware/calibration load, driver probe, radio registration, regulatory state,
then verify management visibility and actual scan/AP/client operation. Do not
claim RF operation based solely on a successful build. Do not flash, provision
or reboot automatically.
