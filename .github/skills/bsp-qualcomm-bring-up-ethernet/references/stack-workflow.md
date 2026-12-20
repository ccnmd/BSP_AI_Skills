# OpenWrt Ethernet bring-up profile

Scope: upstream OpenWrt source trees. For Qualcomm vendor QSDK trees, use the
`stack/qsdk` branch instead. A downstream fork may differ from both; identify
its actual build system before proceeding.

## Establish the target

Inspect the checkout's `README`, `feeds.conf*`, `.config`, `target/linux/`,
and build documentation. Derive the target/subtarget, kernel version, board
identifier, and DTS from the tree. OpenWrt layout and kernel version vary by
release; paths below are search hints, not guaranteed locations.

For an existing target, inspect:

- The board DTS and included SoC DTSI files (often under
  `target/linux/<target>/dts/`).
- Board detection and network setup scripts (often below the target's
  `base-files/etc/board.d/`).
- Target image definitions and device package declarations (often under
  `target/linux/<target>/image/`).
- Kernel patches, config fragments, and the relevant Ethernet driver in the
  kernel source used by the build.

Search sibling boards using the same SoC and Ethernet controller. Establish
what hardware is present from schematics, board documentation, existing
validated DTS, or user confirmation. Do not copy PHY addresses, GPIOs, delay
values, or switch topology by resemblance alone.

## Trace the Ethernet path

Trace from the SoC MAC through any PCS/SerDes, MDIO bus, PHY or switch, and
board port. Verify:

- Controller compatible, register/interrupt resources, clocks, resets,
  pinctrl, power domains and regulators against the SoC DTSI and hardware
  evidence.
- PHY/switch address, interface mode, reset sequencing, RGMII delays or
  fixed-link details from the board design; avoid double-applying delays.
- Port/switch topology and network interface setup against the target's
  existing conventions.
- Required kernel driver and config symbols, firmware, packages, and image
  metadata from the checked-out release.

Use the tree's existing DTS style and binding checks. Do not invent a
`compatible` or add a new driver if a matching upstream/vendor driver exists;
search the kernel source and its patch series first.

## Build and validate

Read the checkout's build instructions and verify the configured target
before starting a build. Use the narrowest applicable DTS/kernel validation
available, then the documented OpenWrt build target for that tree. Report the
exact command and result. Do not clean build output or change feeds/toolchain
configuration without explaining why and obtaining approval when destructive.

On hardware, distinguish boot/driver probe from working link. With the user's
authorization and a suitable test setup, check kernel logs, MDIO/PHY
detection, interface state and negotiated speed, then test traffic per port.
Never flash or reboot automatically.
