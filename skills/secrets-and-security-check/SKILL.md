---
name: secrets-and-security-check
description: Check staged changes or a branch for exposed secrets, risky dependencies, and unsafe code patterns before committing or pushing, and explain how to fix them without printing full secrets. Use when someone asks if changes are safe to push, wants a pre-commit or pre-PR security check, or just added a new dependency or environment variable.
---

# Secrets and Security Check

---

## What This Skill Does

Reviews staged changes, unstaged edits, or a branch diff for security problems before they are committed or pushed. It looks for exposed secrets, `.env` values, private keys, unfamiliar dependencies, and common unsafe patterns, then reports each finding with its file and line and how to fix it. It never prints a full secret back and works using git and the project's existing tools without installing anything new.

---

## When to Use It

**Use it when:**

- Preparing to commit, push, or open a pull request.
- Someone asks "is this safe to push?" or "check for secrets".
- A new dependency or environment variable was just added.

**Do not use it when:**

- Someone wants a full penetration test or compliance audit of a deployed system.
- There are no local changes, staged files, or branch commits to inspect.

**Before you start, you need:**

- Access to the Git repository and its diff (`git diff --cached`, `git diff`, or `git diff main...HEAD`).

---

## How to Do It (Step-by-Step)

1. **Collect the changes to inspect.** Run `git status` and read the relevant diff (`git diff --cached` for staged changes, `git diff` for unstaged changes, or `git diff main...HEAD` for a branch). Check whether any commits with changes have already been pushed.
   Check: You have the exact list of modified files and added lines, and you know if anything is already on a remote branch.

2. **Scan for exposed secrets and sensitive files.** Look for API keys, tokens, passwords, connection strings, private key blocks, and `.env` files or hardcoded secret values in added lines. Redact any secret you reference (for example `sk-live-...`).
   Check: Every added credential-like value or sensitive file is flagged with its file path and line number, with no full secret printed.

3. **Check new dependencies.** Inspect any changes to package manifests or lockfiles (such as `package.json`, `requirements.txt`, or `go.mod`). Flag newly added packages from unknown sources, typosquatted names, or unpinned versions.
   Check: Every newly added dependency has been reviewed against the diff.

4. **Check for unsafe code patterns.** Scan added code for common issues such as user input passed directly into HTML (`innerHTML`, `dangerouslySetInnerHTML`), raw SQL string concatenation, shell command injection, or disabled TLS/auth checks.
   Check: Any risky pattern is noted with its file, line, and a safer alternative.

5. **Run existing project checks (optional).** If the project already has a security or lint script (such as `npm audit` or a linter in `package.json`), run it without installing new tools.
   Check: Only tools already present in the project or environment were used.

6. **Report findings and fixes.** List each issue with its file, line, why it is risky, and how to fix it (for example, moving a key to an environment variable and adding the variable name to `.env.example`). If a secret was already pushed, stop and tell the user to rotate it immediately because deleting it in a new commit leaves it in git history.
   Check: The report is actionable, never prints a full secret, and clearly states whether the changes are safe to push.

**Done when:**

- All staged, unstaged, or branch changes have been checked for secrets, new dependencies, and unsafe patterns.
- Every finding includes a file/line, redacted preview if needed, and a concrete fix.

---

## Rules

| Always | Never |
|---|---|
| Redact secrets when reporting them (e.g. `sk-live-...`) | Print a full secret, token, or private key |
| Work with `git` and existing project tools only | Install new tools or dependencies |
| Give a concrete fix for every finding | Leave vague warnings without next steps |
| Check whether a flagged secret was already pushed | Assume a new commit removes a pushed secret from history |

**Stop and ask if:** a secret has already been pushed to a remote branch (since it must be rotated and may require history cleanup), or you are unsure whether a flagged value is a real credential or a dummy test fixture.

---

## Example

**Input:**

```text
Is this safe to push? Check my staged changes for secrets.
```

**Steps taken:**

1. Ran `git status` and `git diff --cached`, which showed a staged edit in `src/lib/api.ts` adding `const key = "sk-live-..."` on line 12.
2. Flagged the live-looking API key without printing the full value.
3. Checked for new dependencies in the diff (none found).
4. Checked for unsafe code patterns in the diff (none found).
5. Skipped extra installs since no security script was configured.
6. Reported the finding, how to fix it, and whether it was already pushed.

**Result:**

```markdown
Not safe to push yet — 1 issue found:

1. **Possible secret in `src/lib/api.ts:12`** (looks like a live API key: `sk-live-...`).
   - **Fix:** Move the key to an environment variable (e.g. `process.env.API_KEY`) and add the variable name to `.env.example`.
   - **Important:** If this key was ever committed and pushed, rotate it immediately—removing it in a new commit does not erase it from git history.
```

