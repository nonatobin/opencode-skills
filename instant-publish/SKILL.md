---
name: instant-publish
description: Automatically publish working code to GitHub before making further changes.
---

# Instant Publish Skill

## When to Use This Skill
- Whenever a feature, bug fix, or any new code has been successfully tested and passed evaluation (e.g., it works).
- IMMEDIATELY BEFORE applying any further code changes or refactors to a working state.

## Instructions
1. Verify the code is in a working state.
2. Check if the current project is a git repository (`git status`).
3. If it is not a git repository, initialize one, add the remote (using the `nonatobin` GitHub account), commit, and push.
4. If it is already a git repository, add all changes (`git add -A`), commit with a descriptive message (`git commit -m "..."`), and push to the remote (`git push origin HEAD`).
5. Ensure the remote is configured for the `nonatobin` GitHub account. Use `git remote set-url origin` if it is not.
6. Once pushed, you may safely proceed with the next set of code changes.
