# Upstream OpenWrt Wi-Fi bring-up profile

Scope: upstream OpenWrt source trees. For Qualcomm QSDK or a vendor fork, use
the matching middleware branch; WLAN driver, firmware and board-data
integration often differ substantially.

## Identify support in this release

Inspect the checkout's README, `feeds.conf*`, `.config`, `target/linux/`,
wireless package definitions, kernel patches/config and build documentation.
Derive target/subtarget, kernel version, board identifier and DTS from the
tree. Paths and driver versions vary across OpenWrt releases.

Trace the exact WLAN implementation in use. Determine from source whether the
radio uses an upstream mac80211/cfg80211 driver (for example a relevant
ath10k/ath11k/ath12k generation) or a vendor-specific driver. Do not select a
driver family based only on the Qualcomm SoC model. Inspect:

- Board and SoC DTS/DTSI, WLAN bus, power/reset, clocks, pinctrl, reserved
  memory, regulators, and radio/antenna descriptions where present.
- Kernel source, driver config symbols, patches and firmware package recipes.
- Any driver-specific board/calibration data lookup rules and the target's
  image/package selection. For example, inspect `board-2.bin`, EEPROM/NVMEM,
  ART/caldata, or firmware-directory integration only if the active driver
  actually uses that mechanism.
- Regulatory database/configuration, board scripts, wireless defaults and
  hostapd/wpad variant selected by this target.

Treat calibration and board data as device-specific inputs. Never generate,
copy from an unrelated device, publish, or overwrite calibration contents.
Do not invent country/DFS settings, antenna chains, MAC addresses, RF paths,
or firmware filenames.

## Trace device enablement

Follow a working board using the same radio and driver branch, then compare
against the target board's schematic and documentation. Verify each DTS
property and firmware/caldata filename against the release's driver and
binding. Confirm that kernel options, firmware packages, wpad/hostapd
capabilities, image metadata and initialization scripts are all consistent.
Use upstream bindings and the checkout's validation conventions.

## Build and validate

Check the selected target/subtarget and documented build prerequisites before
building. Run the narrowest applicable DTS/kernel checks and the documented
OpenWrt image build. Report the exact target and results; avoid destructive
cleaning or unrelated feed/toolchain changes.

On the board, separate driver probe from usable radio operation. With
authorization and appropriate RF test conditions, check firmware/calibration
load logs, radio registration, regulatory state, interface creation, scan and
AP/client operation on supported bands, and traffic. Do not claim RF
performance or regulatory compliance from compilation alone. Never flash or
reboot automatically.
