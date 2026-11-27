# Sizing skills: start here

Paste this to Claude after adding this folder to a chat (Claude desktop app, + menu, "Add folder"):

> Look through this folder and set up the sizing skills for me.

---

## Instructions for Claude

This folder holds three skills that work together to judge how clothing will fit:

- `size-translator/SKILL.md`: the entry point. Reads a listing, checks the user's sizing records vault in memory, runs intake forms the first time, then rates the fit.
- `sizing-build-intake/SKILL.md`: a one-time form about the user's build.
- `sizing-garment-intake/SKILL.md`: a one-time form per clothing type (jacket, pants, shoes, and so on).

To set them up:

1. Read all three SKILL.md files in full.
2. Call the `propose_skills` tool once with all three as new skills (`kind: "new"`). Use each file's `name` and `description` from its frontmatter, and pass the whole file content as `skillMd`, unchanged.
3. Tell the user in two or three sentences: save all three cards, since `size-translator` hands off to the other two. Then send a screenshot of any clothing listing to start. The first run shows a short build form, then a form for that clothing type, and every run after that goes straight to a fit table.

Don't change the skill content, and don't create files elsewhere. The vault fills itself in the user's own memory as they use the skills.
