# CLAUDE.md

## Pull requests

- Always merge a pull request once its CI passes. Don't wait to be asked.
  - "CI passes" means every check on the PR's current head commit is green, there is no merge conflict, and no review is requesting changes.
  - If the repository has no CI checks, merge once the PR is open with no conflicts and no outstanding review comments.
  - Use squash merge.
  - Never skip, disable or weaken a check to make CI pass.

## Skills

`.claude/skills/` holds Matt Pocock's skills, copied from
https://github.com/mattpocock/skills (MIT licensed, see
`.claude/skills/LICENSE-mattpocock-skills`). They are plain files: to update,
re-copy them from upstream.
