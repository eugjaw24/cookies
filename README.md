# Cookies

A Levain-style base cookie and the flavors built from it.

- `source/base-recipe-handwritten.jpg` — the original handwritten card (authoritative base).
- `source/cookie-skill-knowledge.md` — notes from the earlier flavor-development session.
- `.claude/skills/cookie-flavor/` — the Claude skill that turns a flavor idea into a recipe.
  - `references/base-recipe.md` — the card transcribed, including the chocolate-base split.
  - `references/adjustment-framework.md` — technique, spread diagnosis, fix kits, proven flavors.
  - `templates/recipe-template.md` — the format every generated recipe follows.
- `recipes/` — one file per generated flavor: `<YYYY-MM-DD>-<flavor>.md`.

## Making a new flavor

Open Claude Code in this folder (`cookies/`) and ask for a flavor, for example:

> /cookie-flavor chocolate base with mint chips and Oreo chunks

or just "make me a brown butter pecan cookie". The skill writes a new file into `recipes/`
and never overwrites an earlier one. Add what happened under **Bake notes** after you bake.
