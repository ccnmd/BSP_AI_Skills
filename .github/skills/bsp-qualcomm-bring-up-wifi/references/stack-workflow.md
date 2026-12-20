# RDK-B Wi-Fi bring-up profile

Scope: RDK Broadband products using Qualcomm WLAN hardware. RDK-B products
vary across operator/vendor forks, SoC generations, release branches, and
proprietary WLAN integrations. Do not assume a generic RDK-B repository
contains the machine BSP, WLAN driver, firmware, or calibration data.

## Identify layers and component ownership

Inspect the product manifests, Yocto layers, machine configuration, kernel
provider/recipe, release branch, build instructions, and available vendor
repositories. Establish the exact SoC, board/revision, radio generation, and
the source of authorized firmware/calibration artifacts.

Trace:

- Machine/board metadata and DTS/DTSI for WLAN bus, power/reset, clocks,
  pinctrl, regulators, reserved memory, RF front-end and antennas.
- Kernel source/provider, driver/config fragments, patches, and vendor
  firmware/offload components, if present.
- Firmware/calibration lookup and packaging, including release compatibility.
- Regulatory integration, product image composition, startup services, and
  RDK management interfaces only where required for radio bring-up.

Use the actual product layers and source revisions. Do not infer machine
configuration, artifact names or RDK data-model behavior from public component
repositories or another operator's fork. Never fabricate or copy calibration,
MAC, antenna or regulatory data.

## Implement and validate

Place persistent changes in the correct product layer/recipe/patch established
from the tree. Check that the selected machine, kernel provider, DTS, driver
config, firmware/calibration, regulatory policy, image contents and startup
integration match. Preserve vendor/operator customizations.

Use the documented build environment. Run the narrowest supported DTS/kernel
checks and relevant recipe checks before the image build. Report exact layer
revisions, machine, commands and results. On authorized hardware, verify
firmware/calibration loading, kernel probe, radio registration and regulatory
state, then validate any required RDK management visibility and actual radio
operation. Do not equate image build success with RF validation. Do not flash,
provision, or restart production devices without explicit authorization and a
recovery plan.
