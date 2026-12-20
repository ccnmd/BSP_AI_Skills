---
name: bsp-qualcomm-bring-up-wifi
description: >-
  Investigate and implement Wi-Fi bring-up in a Qualcomm modem, router, or
  access-point BSP. Use when asked to add, enable, debug, or develop Qualcomm
  WLAN support for a named SoC and board in the current middleware source tree.
  Identify the middleware and release before editing. Do not use for runtime
  Wi-Fi configuration alone, unrelated Ethernet work, or flashing/provisioning.
---

# Qualcomm BSP Wi-Fi bring-up

Qualcomm Wi-Fi support is highly dependent on the SoC generation, board RF
design, WLAN firmware, calibration data, kernel/driver branch, and middleware.
Work from evidence in the checked-out product source and authorized board
documentation. Never infer board support from the SoC name alone.

## Required context

Establish these facts from the user or repository:

- Middleware and source tree (OpenWrt, QSDK, prplOS, RDK-B, or Qualcomm Linux
  Yocto).
- Qualcomm SoC, exact board/model/revision, and BSP release or active
  branch/commit.
- WLAN hardware and topology, if known: radio/chip generation, bus/interface,
  RF front-end, antenna paths, bands, and supported capabilities.
- Available firmware and board-specific calibration/artifact sources, without
  exposing private material.
- Requested outcome and available build/test environment.

If a missing hardware or regulatory fact affects implementation, ask instead
of guessing. Do not assume upstream OpenWrt, QSDK, and vendor forks share
drivers, firmware formats, paths, or build procedures.

## Workflow

1. **Identify the stack.** Read this skill's
   `references/stack-workflow.md`. Inspect root documentation, build
   configuration, target/machine metadata, kernel version, and existing board
   support. If the branch profile does not match the source tree, stop and
   clarify.
2. **Trace current support.** Search the repository and its kernel/firmware
   integration for the board and SoC compatible strings, WLAN devices and bus,
   driver, firmware loader, calibration/board data, regulatory handling,
   package selection, and initialization scripts. Follow working boards using
   the same radio and driver branch.
3. **Record evidence.** For each proposed hardware property, identify its
   source: DTS, schematic, board documentation, firmware metadata, known-good
   implementation, or user confirmation. Mark unknowns explicitly. Never
   fabricate calibration data, board identifiers, regulatory settings,
   antenna mappings, GPIOs, firmware names, or RF parameters.
4. **Locate persistent change points.** Determine whether the change belongs
   in DTS, kernel config/driver, firmware packaging, board data integration,
   regulatory configuration, image metadata, or userspace initialization.
   Avoid edits to generated build output and do not replace vendor artifacts
   with guessed alternatives.
5. **Make the minimal change.** Follow the checked-out tree's conventions.
   Preserve existing changes. If required hardware data or authorized firmware
   is missing, provide a diagnosis or conditional patch plan instead of
   encoding assumptions.
6. **Validate.** Run the narrowest available syntax, configuration, build, and
   relevant tests. State what was and was not verified. A successful build
   does not establish RF calibration correctness or over-the-air operation.
7. **Report.** Summarize findings, changed files, validation results,
   assumptions, and on-board checks still needed (driver probe, firmware load,
   radio registration, regulatory state, scan/AP operation, and per-band
   connectivity as applicable).

## Safety and scope

- Do not flash, provision, erase, reboot, or alter a live target unless the
  user explicitly requests it.
- Do not bypass regulatory restrictions or invent country/DFS settings.
- Do not fetch proprietary firmware, calibration data, or access private
  vendor systems unless the user provides an authorized source and asks.
- Never expose credentials, signing material, private source, or calibration
  data in reports.
- Do not claim hardware or RF validation without actual target evidence.

## Stack-specific instructions

Read `references/stack-workflow.md` before proposing stack-specific files or
commands. If it is missing, treat the workflow as undocumented and inspect the
checked-out repository rather than assuming a procedure.
