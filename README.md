# GCP Skills Library

A lightweight skills library that enforces GCP best practices when using
**GitHub Copilot in agent mode**. No extension required — just a repo, a few
markdown files, and one VS Code setting.

---

## How it works

```
.github/
  copilot-instructions.md        ← Copilot reads this automatically in agent mode
  skills/
    naming/
      resources.md               ← Full rule detail + examples
      terraform.md
      python.md
    security/
      iam.md
      secrets.md
      network.md
    style/
      terraform.md
      python.md
    architecture/
      compute.md
      storage.md
      pubsub.md
  workflows/
    validate-skills.yml          ← CI checks every PR that touches skills
  PULL_REQUEST_TEMPLATE/
    skill_proposal.md            ← Template for proposing new rules

.vscode/
  settings.json                  ← Scoped per-language instruction wiring
  extensions.json                ← Recommended extensions
```

Copilot agent mode picks up `.github/copilot-instructions.md` automatically —
no configuration required beyond having the file in the repo.

Individual skill files in `.github/skills/` contain the full detail: rationale,
good and bad examples, and Terraform/Python snippets. The root instructions file
is a concise summary that references them.

---

## Getting started in 3 steps

### 1. Clone this repo into your project (or copy the `.github/` folder)

```bash
git clone https://github.com/your-org/gcp-skills-library.git
# or just copy .github/ and .vscode/ into your existing repo
cp -r gcp-skills-library/.github your-project/
cp -r gcp-skills-library/.vscode your-project/
```

### 2. Open in VS Code with Copilot

Make sure you have:
- GitHub Copilot extension installed and signed in
- Copilot Chat enabled (required for agent mode)

VS Code will prompt to install recommended extensions from `.vscode/extensions.json`.

### 3. Use Copilot in agent mode

Open Copilot Chat (`Ctrl+Shift+I` / `Cmd+Shift+I`), switch to **Agent mode**,
and start writing code. The skills library is active automatically.

Try: *"Write a Cloud Run service in Terraform for a payments API"*

Copilot will apply naming conventions, include VPC connector annotations,
use variables instead of hardcoded IDs, and add standard labels — all from
the skills library.

---

## Skill severity levels

| Severity | Meaning | Copilot behaviour |
|---|---|---|
| `required` | Security or compliance rule | Never generate violating code; offer compliant alternative |
| `recommended` | Strong team convention | Apply by default; explain any deviation |
| `optional` | Useful but context-dependent | Apply when clearly relevant |

---

## Adding a new skill

1. Create a new file in the appropriate category folder:

```bash
# Example: a rule about Cloud Run concurrency settings
touch .github/skills/architecture/cloudrun-concurrency.md
```

2. Use this template:

```markdown
# Skill: [Title]
**Category**: [naming|security|style|architecture] | **Severity**: [required|recommended|optional] | **Owner**: [team]

---

## Rule

> One sentence.

## Rationale

Why does this matter on GCP?

## Examples

### Good
\`\`\`hcl
# compliant code
\`\`\`

### Bad
\`\`\`hcl
# non-compliant code
\`\`\`
```

3. Reference the new skill in `.github/copilot-instructions.md`:

```markdown
> Full reference: `.github/skills/architecture/cloudrun-concurrency.md`

**Cloud Run concurrency [RECOMMENDED]**: ...summary of the rule...
```

4. Open a pull request using the **Skill proposal** template.
   CI will validate that the file is referenced and has the required frontmatter.

---

## Per-language instruction scoping (`.vscode/settings.json`)

The root `copilot-instructions.md` applies to all files. For tighter scoping,
`.vscode/settings.json` also injects specific skill files per language:

- `*.tf` files → additionally loads `naming/terraform.md` and `style/terraform.md`
- `*.py` files → additionally loads `naming/python.md` and `style/python.md`

This means when a junior dev is editing a `.py` file, Copilot has the Python
naming and style rules foregrounded — not buried in a large combined document.

---

## CI validation

Every PR that touches `.github/skills/` or `.github/copilot-instructions.md`
runs `.github/workflows/validate-skills.yml`, which checks:

- All skill files are referenced in `copilot-instructions.md`
- All skill files have `Category`, `Severity`, and `Owner` in their header
- `copilot-instructions.md` has not been accidentally emptied

PRs that fail validation are blocked from merge.

---

## Repo layout for a typical GCP project

When you adopt this library into a real project, the full layout looks like:

```
your-project/
  .github/
    copilot-instructions.md
    skills/...
    workflows/...
  .vscode/
    settings.json
    extensions.json
  terraform/
    modules/
      cloud-run-service/
      vpc-network/
    environments/
      dev/
      prod/
  services/
    order-api/
    fulfillment-worker/
  README.md
```

The `.github/` and `.vscode/` folders are the only additions needed.
Everything else is your existing project structure.
