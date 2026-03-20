## New skill proposal

> Use this template when adding or modifying a skill in `.github/skills/`.

### Skill details

| Field | Value |
|---|---|
| **File** | `.github/skills/{category}/{name}.md` |
| **Category** | naming / security / style / architecture |
| **Severity** | required / recommended / optional |
| **Owner** | team name |

### Checklist

- [ ] Skill file has `Category`, `Severity`, and `Owner` in the header
- [ ] Rule is stated clearly in one sentence under `## Rule`
- [ ] `## Rationale` explains why this matters specifically on GCP
- [ ] `## Good` and `## Bad` examples are present with real code
- [ ] Skill is referenced in `.github/copilot-instructions.md`
- [ ] CI validation passes (`Validate skills library` workflow is green)

### What does this rule enforce?

<!-- One paragraph. What behaviour does Copilot exhibit with this rule active? -->

### Are there cases where this rule should not apply?

<!-- e.g. "Not applicable to scripts in /tools/local" -->

### Reviewer

> Tag the owning team: `@platform-team` / `@security-team`
