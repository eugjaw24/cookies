---
name: cookie-flavor
description: Turn the baker's Levain-style base cookie into a new flavor and save the full recipe as a markdown file in recipes/. Use whenever the user names a cookie flavor or flavor combination (e.g. "strawberry peanut butter", "chocolate base with mint chips", "ube white chocolate"), asks to adapt the base cookie recipe, or asks why a cookie flavor spread.
---

# Cookie Flavor Builder

Turns a flavor idea into a full, bake-ready recipe derived from the baker's base, and saves
it as a new file in this project's `recipes/` folder.

## Read first, every time

1. `references/base-recipe.md` — the authoritative base (vanilla and chocolate), transcribed
   from the handwritten card. Never rebuild from scratch.
2. `references/adjustment-framework.md` — technique, the four spread causes (A–D), the two
   fix kits, proven variations, salt conversions, operating rules.
3. `references/measurements.md` — spoon equivalents for small ingredients.
4. `templates/recipe-template.md` — the output format.

Also glance at existing files in `recipes/` (project root): if a close match already exists,
build on it and say so, rather than starting over.

## Workflow

1. **Parse the request.** List every add-in, coating, filling, and flavoring.
2. **Ask which base, with a recommendation.** The base is a decision the user should
   always make. Before writing anything, ask whether this flavor should use the
   **vanilla (plain)** base or the **chocolate** base (cake flour 230 g → 154 g cake + 76 g
   cocoa). Recommend one, with a one-line reason based on the flavor:
   - **Vanilla is the default.** Nearly every flavor works on it.
   - **The chocolate base is a flavor itself**, added to the cookie. Recommend it only when
     chocolate genuinely adds to the combination, e.g. peanut butter, mint, cherry, espresso,
     orange, s'mores, or when the request says chocolate dough/cocoa/double chocolate. Your
     reason should say what the chocolate adds, not just that it "goes with" the flavor.
   - If both would be good, say so and pick the one you'd bake first.
   Use the AskUserQuestion tool if it's available, with your recommendation as the first
   option marked "(Recommended)". Otherwise ask in chat and stop until they answer.
   - The user's choice always wins, even against your recommendation.
   - If they answer "I don't know", "unsure", "you pick", or similar, use your recommendation.
   - If there is no way to reach the user (e.g. you're running as a background helper), use
     your recommendation and say at the top of the recipe that the base was not confirmed.
   - Skip the question only when the request already names the base outright (e.g.
     "chocolate base with…", "plain dough"), since the user has already decided. State the base
     you're using.
3. **Diagnose before changing numbers.** Classify each add-in: A water / B melty fat+sugar /
   C surface sugar / D sugar-coated fruit / dryness risk (oats, extra powders, cocoa stacking)
   / neutral. Put this in the recipe's diagnosis table.
4. **Apply the smallest fix that solves it**, from the kits in the framework. When causes
   stack, scale the fix (e.g. B + D → white sugar 75, not 115). Use the proven variations as
   calibration points for how far to move each lever.
5. **Redirect wet ingredients** to a dry form (powders, extracts, spices) or a frozen stuffed
   core. Never mix purees, syrups, or jams into the dough. For every dry flavor powder, follow
   "Dry flavor add-ins" in the framework: if no moisture is coming in, replace whatever the
   powder behaves like (cake flour, AP flour, or white sugar) gram for gram. Add it on top
   only when a wet ingredient needs soaking up. State which, and why, in the recipe.
6. **Size the mix-ins.** The base total of 615 g (450 g chocolate + 165 g walnut) was set with
   mix-ins that don't spread: solid chocolate and nuts. It is a ceiling for spread-neutral
   mix-ins, not a target for every flavor.
   - **Spread-neutral mix-ins only** (dark/milk chocolate, M&Ms, nuts): use up to
     ~615 g. How to split it between them is a flavor choice.
   - **Peanut butter chips** are fine at about 250 g, up to 300 g in a dough with
     anti-spread changes. Don't split them 50/50 with chocolate
     (~307 g each): the baker sees more spread there. Start around 60/40, e.g. 365 g chocolate +
     250 g PB chips.
   - **Any mix-in with a spread cause** (white chocolate, caramel chips, toffee, sugar-coated
     dried fruit): keep that mix-in at its proven amount (e.g. white chocolate or caramel
     chips 280–300 g, dried cranberries 200–230 g) and let the total come in lower. Fewer or
     smaller cookies is an acceptable result; more of the melty mix-in is not.
   - **Bulking back up (optional):** to still get a hefty mix-in cookie, you may suggest a
     spread-neutral nut that suits the flavor (toasted macadamia, pecan, walnut, almond).
     Nuts add bulk without adding anything that melts. Always mark the nut **optional** in
     the mix-in table, and add this line under the table, filled in: "If not using the
     <nut>, keep the <spread-risk mix-in> at <amount> g. Don't add more to make up the
     weight, or the cookies will spread." Give the yield both with and without the nut.
   - Toast all nuts.
7. **Show the deltas.** Every number that differs from the base gets a "base → new" note and a
   one-line *why*. The baker wants to understand, not just get numbers.
8. **Preserve technique** in the method: cold cubed butter, minimal creaming, craggy
   150–180 g balls, chill until very cold (fridge is fine, freezing optional), bake from cold at **420 °F for 11–12 min** (vanilla and
   chocolate bases alike), pull underdone, cool on tray. Adjust time only when an
   ingredient calls for it (e.g. a frozen stuffed core may need +1 min), and say why.
   Add flavor-specific steps (stuffing cores, rolling in coating right before baking, pressing
   mix-ins on the outside).
9. **Write the file** (below), then reply with a short summary: what changed and why, the
   file path, and anything to watch on the first bake.

## Output file

- Path: `recipes/<YYYY-MM-DD>-<flavor-slug>.md` at the project root (the folder containing
  `.claude/`). Slug is lowercase, hyphenated, e.g. `2026-12-03-chocolate-mint-chip.md`.
- If that file already exists, append `-v2`, `-v3`, … Never overwrite an existing recipe:
  each one is a record of a bake.
- Follow `templates/recipe-template.md` exactly: all weights in grams. Every small
  ingredient (salt, baking soda, cornstarch, cream of tartar, spices, flavor powders) also gets
  a tsp/tbsp equivalent from `references/measurements.md`.

## Guardrails

- Don't change cake flour/AP flour/butter/brown sugar casually. Brown sugar stays 285 for
  chew unless there is a strong reason; butter stays 280.
- Don't reintroduce baking powder (the card shows it was tried and dropped).
- Let ingredients give their natural color. Never suggest food coloring or anything to
  enhance or protect color, and don't adjust numbers or bake time for color's sake.
- If an ingredient is ambiguous (e.g. "caramel" — sauce or chips? "pumpkin" — puree or
  spice?), pick the dry/structural interpretation, state the assumption in the file, and
  explain how the recipe would change for the other reading.
- If a flavor genuinely can't work without breaking the base (e.g. needs a lot of liquid),
  say so plainly and offer the closest version that keeps structure.
