# Qualcomm Linux Yocto Ethernet bring-up profile

Scope: Qualcomm Linux/QLI products built from `meta-qcom` and related Yocto
layers. This profile is not a substitute for QSDK, OpenWrt, prplOS, or RDK-B
product procedures.

## Establish the build and board

Inspect the top-level documentation, manifests/lock files, `kas` or other
build configuration, enabled layers, machine configuration, kernel recipe,
release branch, and kernel version. Identify the exact SoC, board/revision,
machine name, and supported build target from the checkout; do not infer a
machine name from the marketing name.

Trace Ethernet support across:

- The selected machine/board configuration and DTS/DTSI or overlays.
- Kernel recipe, patches, config fragments, and the actual Ethernet MAC/PCS,
  MDIO, PHY/switch drivers.
- Firmware and package/image dependencies.
- Any required userspace or network-manager integration.

Use the matching board documentation and existing reference-board sources.
Confirm PHY address, interface mode, reset, clocks, power, and switch wiring
from the schematic or documented design. Do not copy data from another QLI
release or SoC without verifying compatibility.

## Build and validate

Follow the checked-out release's build instructions and lock/config
selection. Make persistent changes in the layer/recipe/patch location used
by that release, not generated work directories. Confirm the patch is applied
and the selected kernel config includes the required driver before building.
Run the narrowest applicable kernel/DTS check, followed by the documented
machine image build. Report the exact machine, layer revisions, commands, and
results.

For board validation, check kernel probe logs and PHY/switch discovery, then
link state, speed/duplex, port mapping, and traffic. A successful Yocto build
does not prove the board hardware works. Do not flash, provision, or reboot a
target unless explicitly requested and the correct recovery procedure is
known.
