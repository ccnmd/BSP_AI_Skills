# Contributing

## Branch model

Keep middleware-specific procedures on their own branches:

- `stack/openwrt`
- `stack/qsdk`
- `stack/prplos`
- `stack/rdkb`
- `stack/yocto-qli`

Each branch keeps the common repository contract and a stack-specific
`bsp-qualcomm-bring-up-ethernet` skill. Make stack-specific edits only on the
matching branch. Do not copy assumptions from one vendor tree to another.

## Skill requirements

Skills live at `.github/skills/<skill-name>/SKILL.md`. A skill must:

1. State its scope, trigger phrases, inputs, and exclusions in YAML frontmatter.
2. Identify the middleware, release/branch, SoC, board and revision from
   repository or user-provided evidence.
3. Inspect the checked-out source and relevant build metadata before naming
   files or proposing edits.
4. Separate verified facts, assumptions, and unknowns. Ask before proceeding
   when missing information changes the implementation.
5. Make the smallest persistent source change and run the narrowest applicable
   validation.
6. Report files changed, checks run, results, unresolved gaps, and rollback
   considerations.
7. Stop before destructive or device-facing actions such as flashing,
   provisioning, or rebooting unless the user explicitly requests them.

Do not include proprietary source, credentials, signing keys, private artifact
URLs, or customer data. Link to public vendor documentation when it is
appropriate and permitted.

## Adding a middleware profile

Create a new `stack/<name>` branch from `main`. Add
`.github/skills/bsp-qualcomm-bring-up-ethernet/references/stack-workflow.md`
with verified stack-specific workflow details, then update the skill to use
that reference. Document any product-specific limitations and validation
requirements. Keep the slash-command skill name consistent across branches.

## Validation

At minimum, check that the skill has valid YAML frontmatter, its referenced
files exist, and its instructions do not prescribe unverified paths or
silently assume a board configuration. There is no automated validator yet.
