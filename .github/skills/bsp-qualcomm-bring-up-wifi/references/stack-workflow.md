# Qualcomm Linux Yocto Wi-Fi bring-up profile

Scope: Qualcomm Linux/QLI products built from `meta-qcom` and related Yocto
layers. This profile does not replace QSDK, OpenWrt, prplOS, or RDK-B
procedures.

## Establish machine and component versions

Inspect release documentation, manifests/lock files, kas/build configuration,
enabled layers, machine configuration, kernel recipe, release branch, and
kernel version. Establish the exact SoC, board/revision, machine name, WLAN
radio generation, and source of authorized firmware/calibration inputs.
Derive machine names and build targets from the checkout rather than the
marketing name.

Trace support across:

- Selected machine DTS/DTSI or overlays: WLAN bus, power/reset, clocks,
  pinctrl, regulators, reserved memory, RF front-end and antennas.
- Kernel recipe/provider, source revision, patches, config fragments, and
  active WLAN driver.
- Firmware/calibration lookup and image/package dependencies; verify artifact
  compatibility with the same release and board.
- Regulatory integration and any required userspace startup or network
  management.

Do not assume a generic Linux driver, QSDK artifact, or another QLI release's
firmware/calibration layout applies. Never synthesize board data or copy
calibration/MAC/RF data from a different device.

## Build and validate

Make persistent changes in the layer/recipe/patch location used by the
checked-out release, not generated work directories. Confirm the kernel config
and image packaging include the required driver, matching firmware and board
data. Follow that release's pinned build configuration and documented
commands. Run the narrowest applicable DTS/kernel/recipe checks, then the
documented image build. Report the exact machine, layer revisions, commands,
and results.

On authorized hardware, verify firmware/calibration load, driver probe, radio
registration, regulatory state, interface creation, and supported band
operation. Build success alone does not establish correct calibration or
over-the-air functionality. Do not flash, provision, or reboot a target unless
explicitly requested and the recovery path is understood.
