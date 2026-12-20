# Qualcomm BSP Agent Skills

Agent skills for bringing up and developing Linux BSP features on Qualcomm-based
modems, routers, and access points. The initial workflow is Ethernet bring-up.

Skills are written for GitHub Copilot's repository skill discovery format:
`.github/skills/<skill-name>/SKILL.md`.

## Middleware branches

Use the branch matching the source tree being developed. Each stack branch
provides the same Ethernet and Wi-Fi bring-up entry points, with stack-specific
investigation and validation guidance:

- `/bsp-qualcomm-bring-up-ethernet`
- `/bsp-qualcomm-bring-up-wifi`

| Branch | Intended source tree |
|---|---|
| `stack/openwrt` | Upstream OpenWrt |
| `stack/qsdk` | Qualcomm QSDK / vendor OpenWrt-derived trees |
| `stack/prplos` | prplOS / prplMesh-based products |
| `stack/rdkb` | RDK-B |
| `stack/yocto-qli` | Qualcomm Linux / `meta-qcom` Yocto |

These are separate development profiles, not claims that one workflow or
source layout applies to every product in that ecosystem. Confirm the exact
SoC, board revision, BSP release, repository, and enabled layers from evidence
before making changes.

## Getting started

```sh
git switch stack/openwrt
```

In a Copilot agent session, invoke the skill and provide the available board
details, for example:

```text
/bsp-qualcomm-bring-up-ethernet IPQ9574 <board-model>
```

The skill should inspect the checked-out source and ask for details it cannot
establish. A chip name alone is not enough to determine board wiring or the
correct driver and configuration.

## Current scope

- Shared evidence-first and change-safety contract on `main`.
- Ethernet and Wi-Fi bring-up skills on each middleware branch.
- No automatic flashing, rebooting, provisioning, or publishing.
- No claim of support for a board until its source tree and hardware evidence
  have been checked.

See [CONTRIBUTING.md](CONTRIBUTING.md) before adding workflows or board
profiles.
