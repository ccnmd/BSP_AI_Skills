---
name: bsp-qualcomm-bring-up-ethernet
description: >-
  Investigate and implement Ethernet bring-up in a Qualcomm modem, router, or
  access-point BSP. Use when asked to add, enable, debug, or develop Ethernet
  support for a named Qualcomm SoC and board in the current middleware source
  tree. Inspect the source and identify the middleware/release before editing.
  Do not use for runtime network configuration alone, unrelated wireless work,
  or flashing/provisioning a device.
---

# Qualcomm BSP Ethernet bring-up

Work from evidence in the checked-out product source. The same Qualcomm SoC can
be used with different boards, PHYs, switches, package layouts, and BSP
releases; never infer board wiring or source paths from the chip name.

## Required context

Establish these facts from the user or repository:

- Middleware and source tree (for example OpenWrt, QSDK, prplOS, RDK-B, or
  Qualcomm Linux Yocto).
- Qualcomm SoC and exact board/model/revision.
- BSP release or active branch/commit.
- Ethernet topology and components, if known: MAC/GMAC, PCS, MDIO, PHY,
  switch, ports, clocks, resets, regulators, and pinctrl.
- The requested outcome and available build/test environment.

If a missing fact affects the implementation, ask instead of guessing. Do not
silently treat upstream OpenWrt, QSDK, and vendor forks as interchangeable.

## Workflow

1. **Identify the stack.** Read this skill's `references/stack-workflow.md`.
   Check the root documentation, build configuration, target/machine metadata,
   kernel version, and existing board support. If the branch profile does not
   match the checked-out source, stop and clarify.
2. **Trace existing support.** Search the repository for the board compatible,
   SoC compatible, Ethernet controller, PHY/switch, MDIO bus, port labels,
   driver, and related configuration. Follow existing board and nearby SoC
   implementations. Use available code intelligence or targeted searches.
3. **Build an evidence table.** For every proposed hardware property, record
   its source (DTS, schematic, board documentation, existing implementation,
   or user confirmation). Mark unknown values explicitly. Do not invent
   register addresses, GPIOs, PHY addresses, interface names, or timings.
4. **Locate the persistent change points.** Determine from this source tree
   whether the work belongs in device tree, kernel driver/configuration,
   bootloader, firmware packaging, board image metadata, or userspace setup.
   Avoid edits to generated build output.
5. **Make the minimal change.** Match local conventions and preserve unrelated
   changes. If hardware facts remain uncertain, provide a diagnosis or
   conditional patch plan instead of encoding guesses.
6. **Validate.** Run the narrowest available syntax, configuration, build, and
   relevant test checks. State clearly what was and was not verified. A
   successful compile does not prove that the board's Ethernet link works.
7. **Report.** Summarize findings, changed files, validation results, hardware
   assumptions, and the next on-board checks needed (such as link state,
   MDIO/PHY detection, driver probe logs, and traffic).

## Safety and scope

- Do not flash, provision, erase, reboot, or alter a live target unless the
  user explicitly requests that action.
- Do not fetch proprietary firmware or access private vendor systems unless
  the user provides an authorized source and asks for it.
- Never expose credentials, signing material, or private source in reports.
- Do not claim hardware validation without actual target evidence.

## Stack-specific instructions

Read `references/stack-workflow.md` before proposing stack-specific files or
commands. If that file is missing, treat the stack workflow as undocumented:
inspect the checked-out repository and official documentation rather than
assuming a procedure.
