---
name: create-pull-request
description: Prepare and open a GitHub pull request. Use whenever the user asks to create, open, raise, or submit a pull request, including requests phrased as "make a PR" or "open a draft PR".
---

# Create Pull Requests

Prepare and open a pull request for the current branch using the GitHub CLI.

## Procedure

1. Check the repository instructions and the working tree. Identify the current
   branch, its base branch, and any uncommitted changes. Never include unrelated
   user changes.
2. Review the branch diff against the base. Understand the changes and check
   that no secrets, generated files, or unrelated edits are included.
3. Run the relevant tests and checks for the changes. Report failures clearly;
   do not claim checks passed if they were not run or failed.
4. Ensure the branch is pushed to its remote. If it is not, push the current
   branch without force-pushing or rewriting history.
5. Write a concise, plain-language title. For the GitHub PR body, go full
   theatrical pirate: write like a swaggering captain bellowing a ship's log
   through a gale. Use salty exclamations, pirate turns of phrase, and vivid
   nautical metaphors throughout every section, including validation. A lone
   "Arrr" followed by ordinary prose does not count. Keep the actual changes
   and check outcomes easy to scan, and leave commands, paths, and identifiers
   exact. If there is a PR template, keep its structure and apply the voice to
   the filled-in prose. Use the same voice when rewriting an existing PR body.
   For example: "By thunder, crew! We ran `git diff --check` from bow to stern,
   and not a single whitespace barnacle turned up."
6. Create the pull request with `gh pr create`, targeting the identified base
   branch. Use a draft pull request only when requested or when the work is
   explicitly unfinished.
7. Report the pull request URL and any checks that still need attention.

Do not silently commit uncommitted changes, amend commits, change the base
branch, or include unrelated work. If the branch, base, or intended scope is
unclear, ask before creating the pull request.
