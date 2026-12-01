---
name: update-deps
description: Audit npm dependencies across all workspaces and fix vulnerabilities. Use when the user asks to audit deps, check for vulnerabilities, run npm audit, or fix security issues in packages.
disable-model-invocation: true
---

## Steps

1. **Find all directories with a `package-lock.json`** using Glob to search from the repo root.

2. **For each directory**, run `npm audit --json` (with the working directory set to that package directory) to get structured results.

3. **Categorize vulnerabilities**:
   - Fixable without breaking changes: `npm audit` reports these as fixable without `--force`.
   - Breaking changes: require `--force` or manual `package.json` edits (semver-major bumps, peer dependency conflicts).

4. **For non-breaking fixable issues**: Run `npm audit fix` in that directory. Then re-run `npm audit` to confirm the remaining count. Report which packages were updated and their new versions.

5. **For breaking changes**: Do NOT run `npm audit fix --force`. Don't reject a fix as "breaking" only because it needs a manual `package.json` edit. If the vulnerable package is transitive, first check whether a scoped `overrides` entry fixes it without breaking anything:
   - Run `npm explain <pkg>` (and `npm ls <pkg>`) to find the parent chain, and scope the override to the offending parent only, for example `"overrides": { "<parent>": { "<pkg>": "<fixed-version>" } }`. Add it next to existing overrides.
   - Look for evidence that the fixed version works with that parent: which of the package's APIs the parent calls (search the parent's code in `node_modules`), the API and changelog difference (`npm diff --diff=<pkg>@<current> --diff=<pkg>@<fixed>`), and the fixed version's `engines` against this repo's Node version.
   - If the override crosses a major version, ask the user before applying it, and show the evidence.
   - Apply it, run `npm install`, then `npm audit` and the project's build. If anything breaks, or the evidence shows the parent uses an API that the fixed version removed, revert the override and report the package as breaking, with that evidence as the reason.

   Report as breaking only the fixes that fail this check, or that need a major bump of a direct dependency. For each affected package, report:
   - Package name
   - Current version → minimum safe version
   - Why it is a breaking change (e.g., major version bump, peer dep conflict)
   - What the developer must do (e.g., update the direct dependency in `package.json` to accept the new major, review the changelog, run tests)

6. **Final summary** to the user with three sections:
   - Directories where `npm audit fix` was run and lockfiles were updated (list packages + versions)
   - Directories with remaining breaking vulnerabilities (per-package details from step 5)
   - Directories that are fully clean (no vulnerabilities found)
