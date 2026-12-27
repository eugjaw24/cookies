# Cookies

A Levain-style base cookie and the flavors built from it.

- `source/base-recipe-handwritten.jpg` — the original handwritten card (authoritative base).
- `source/cookie-skill-knowledge.md` — notes from the earlier flavor-development session.
- The `cookie-flavor` skill that turns a flavor idea into a recipe lives in my Claude library:
  `~/projects/ejaw/eugene-claude-lib/global/skills/cookie-flavor/`. It works from any folder.
- `recipes/` — one file per generated flavor: `<YYYY-MM-DD>-<flavor>.md`.

## Making a new flavor

Open Claude Code in any folder and ask for a flavor, for example:

> /cookie-flavor chocolate base with mint chips and Oreo chunks

or just "make me a brown butter pecan cookie". The skill writes a new file into this repo's `recipes/`
and never overwrites an earlier one. Add what happened under **Bake notes** after you bake.
