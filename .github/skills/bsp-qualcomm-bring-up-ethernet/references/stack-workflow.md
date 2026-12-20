# Qualcomm QSDK Ethernet bring-up profile

Scope: Qualcomm QSDK and Qualcomm vendor OpenWrt-derived source trees. These
trees may combine OpenWrt build infrastructure with vendor kernel branches,
proprietary drivers, firmware, switch/PHY components, and product-specific
packaging. Do not treat upstream OpenWrt instructions as authoritative for a
QSDK release.

## Identify the product tree

Before suggesting file paths or build commands, inspect the repository
documentation, manifests, branch/release markers, scripts, feeds, and build
configuration. Establish the exact QSDK release, target/SoC, product board and
revision, and which vendor components are present. Determine whether the
Ethernet path uses upstream MAC/PHY drivers, vendor NSS/EDMA/GMAC components,
an external switch, or a mixture; do not infer this from an IPQ family name.

Trace the current implementation in the checked-out tree:

- Board and SoC DTS/DTSI, overlays, pinctrl, clocks, resets and regulators.
- Kernel source revision, config fragments, patches, and Ethernet/PHY/switch
  drivers.
- Vendor-specific switch/PCS configuration and firmware dependencies, if
  evidenced in this release.
- Product image/package manifests and scripts that install or enable
  components.

Use the product's own working reference board and source history as primary
comparators. Validate hardware details against schematics, vendor design
documents, or user-provided evidence. Do not assume a QSDK command, directory,
driver name, proprietary API, or configuration symbol from another release.

## Implement and validate

Keep changes in the persistent layer or patch mechanism documented by this
checkout. Check that kernel config, driver, DTS graph, firmware and product
packaging agree. Follow any vendor build and license constraints present in
the repository. If required vendor sources or hardware facts are unavailable,
report the gap rather than fabricating a substitute implementation.

Run the narrowest validations supported by the actual tree, then its
documented product build. Report the exact target and commands; separate
compile-time evidence from board validation. On hardware, check driver probe,
MDIO/PHY or switch discovery, link negotiation, port mapping, and traffic
forwarding. Avoid changing NSS/offload paths unless the requested Ethernet
feature requires it and the exact implementation is understood.

Do not flash, provision, reboot, access restricted vendor services, or
redistribute proprietary material unless explicitly authorized.
