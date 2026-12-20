# Qualcomm QSDK Wi-Fi bring-up profile

Scope: Qualcomm QSDK and Qualcomm vendor OpenWrt-derived source trees. These
products may use vendor kernel branches, proprietary WLAN drivers, firmware,
board/calibration data, and vendor build orchestration. Do not treat upstream
OpenWrt Wi-Fi instructions as authoritative for a QSDK release.

## Identify the product implementation

Inspect the repository's product documentation, manifest/release markers,
build scripts, target configuration, enabled feeds/layers, kernel revision,
and package/image definitions. Establish the exact QSDK release, SoC, board
and revision, WLAN chipset/radio generation, and whether the relevant vendor
sources and firmware are present.

Trace the active implementation from the board description to the running
radio:

- DTS/board config for the WLAN bus, power/reset, clocks, pinctrl, reserved
  memory, regulators, and radio/antenna topology.
- The actual kernel driver branch and configuration, including vendor modules
  or offload components when present.
- Firmware and board-data loading paths and the source/revision matching each
  artifact.
- Calibration/NVMEM/EEPROM/ART provisioning and image packaging.
- Regulatory integration, hostapd/wpa components, and product startup.

QSDK release families and products can differ substantially. Verify paths,
symbols, firmware names and driver interfaces from this checkout; do not infer
them from an IPQ-family chip name or another QSDK release. Treat calibration,
MAC, and RF data as device-specific; never fabricate or copy artifacts from
another board. Do not bypass regulatory restrictions.

## Implement and validate

Make persistent changes through the product's documented layer, patch, or
build mechanism. Ensure driver, firmware, board data, kernel configuration,
image contents, and userspace integration agree. If proprietary sources or
authorized board artifacts are unavailable, report the exact dependency and
stop short of inventing substitutes.

Run the narrowest checks supported by the actual tree, then its documented
product build. Report release, machine/product target, component revisions,
commands and results. On authorized hardware, verify firmware and board-data
loading, driver probe, radio registration, regulatory state, interface
creation, supported band operation, and traffic. Build success alone does not
prove RF calibration or radio operation. Do not flash, provision, or reboot
automatically.
