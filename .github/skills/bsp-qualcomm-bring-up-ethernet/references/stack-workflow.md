# RDK-B Ethernet bring-up profile

Scope: RDK Broadband products using Qualcomm SoCs. RDK-B integrations vary
across operator/vendor forks, SoC generations, and release branches. Do not
assume a public RDK component tree contains the vendor BSP or board
configuration needed for bring-up.

## Identify layers and ownership

Inspect the product's manifests, Yocto layers, machine configuration, kernel
provider/recipe, release branch, and build instructions. Identify the exact
SoC, board revision, and which repositories are available. Confirm that the
requested work is source-level Ethernet board support rather than a runtime
RDK service/configuration issue.

Trace the full implementation and ownership:

- Machine/board metadata and layer overrides.
- Kernel source, DTS/DTSI, kernel configuration, patches, PHY/switch drivers,
  and any required vendor firmware.
- Image/package recipes and board startup/network initialization.
- RDK interfaces or data-model integration, if the product exposes the new
  Ethernet device/ports through them.

Do not assume generic RDK-B repositories define the proprietary machine,
kernel, or Ethernet implementation. Use the actual product layers and source
revision. Validate hardware properties against schematics, board docs, or a
known-good board for the same design.

## Implement and validate

Make persistent changes in the correct layer/recipe/patch location established
from the tree. Check that the selected machine, kernel provider, DTS,
configuration, firmware, and image composition are consistent. Preserve
operator/vendor customizations and do not change unrelated RDK components.

Use the repository's documented environment setup and build commands. Run the
narrowest supported recipe/kernel/device-tree checks before a full image
build. Report the exact layer revisions, machine, commands, and results.
Compile success is not proof of board link or data-model behavior.

On hardware, validate driver probe, PHY/switch enumeration, link and port
mapping, traffic, and any required RDK interface/data-model visibility.
Distinguish failures in kernel bring-up from management-plane integration.
Do not flash, provision, or restart production devices without explicit
authorization and a recovery plan.
