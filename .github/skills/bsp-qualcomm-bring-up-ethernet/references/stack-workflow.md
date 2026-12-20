# prplOS Ethernet bring-up profile

Scope: prplOS products and prplMesh-enabled systems. A product may use an
OpenWrt-derived build, but the exact release, vendor layers, network
configuration model, and management data model are product-specific.

## Establish the implementation

Inspect the repository's build manifest, release documentation, layers/feeds,
board configuration, kernel revision, and product integration before naming
paths or commands. Identify whether the task is kernel/board bring-up or
runtime configuration; this skill is for source-level board Ethernet support.

Trace both the hardware and product integration:

- SoC/board DTS and included DTSI, MAC/PCS, pinctrl, clocks, resets, power
  supplies, MDIO, PHY/switch and port topology.
- Kernel driver/configuration and any board-specific patch or overlay.
- Image/package selection and network initialization for the product.
- If the product exposes Ethernet through TR-181/amx or another management
  model, identify the existing interface mapping and its source of truth.

Do not assume prplOS is identical to upstream OpenWrt, or that TR-181 runtime
configuration can compensate for missing DTS/driver support. Validate
hardware-specific properties from the schematic, board documentation, or a
known-good board implementation.

## Change and verify

Use the source tree's documented persistent patch/layer mechanism. Keep
hardware enablement separate from userspace management integration, and
update the latter only when the feature requires it. Follow the actual product
build instructions and run the narrowest applicable DTS, kernel, and image
checks.

For board validation, check kernel probe and PHY/switch discovery first, then
verify interface naming, management-model mapping if applicable, negotiated
link state, and packet traffic. Report source/build checks separately from
on-device results. Do not invent TR-181 object paths or daemon behavior.

Do not flash, provision, or reboot a live product unless explicitly asked and
the target/recovery path is clear.
