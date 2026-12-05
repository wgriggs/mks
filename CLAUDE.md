## gstack (REQUIRED — global install)

**Before doing ANY work, verify gstack is installed:**

```bash
_GS=""
for _D in "${GSTACK_ROOT:-}" "$HOME/.claude/skills/gstack" "$HOME/.codex/skills/gstack" "$HOME/.factory/skills/gstack" "$HOME/.kiro/skills/gstack" "$HOME/.config/opencode/skills/gstack" "$HOME/.slate/skills/gstack" "$HOME/.cursor/skills/gstack" "$HOME/.openclaw/skills/gstack" "$HOME/.hermes/skills/gstack" "$HOME/.gbrain/skills/gstack" "$HOME/.copilot/skills/gstack" "$HOME/.gemini/antigravity-cli/skills/gstack" "$HOME/.gemini/skills/gstack" "$HOME/.gstack/repos/gstack"; do
  [ -z "$_GS" ] && [ -n "$_D" ] && [ -d "$_D/bin" ] && _GS="$_D"
done
[ -n "$_GS" ] && echo "GSTACK_OK: $_GS" || echo "GSTACK_MISSING"
```

If GSTACK_MISSING: STOP. Do not proceed. Tell the user:

> gstack is required for all AI-assisted work in this repo.
> Install it:
> ```bash
> git clone --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
> cd ~/.claude/skills/gstack && ./setup --team
> ```
> Then restart your AI coding tool.

Do not skip skills, ignore gstack errors, or work around missing gstack.

Using gstack skills: After install, skills like /qa, /ship, /review
and /browse are available. Use /browse for all web browsing (Aside first, the bundled gstack browser as fallback).
Use the resolved install path above for gstack file paths
(default: ~/.claude/skills/gstack).

The Skill gate in .claude/settings.json runs .claude/hooks/check-gstack.cjs with
Node.js and blocks when it cannot run. If a skill is blocked with "node: not
found", tell the user to install Node.js (https://nodejs.org); if it is blocked
with "Cannot find module ... check-gstack.cjs", the hook file is missing from
this checkout. Do not work around either block.

## Builder Hugh (Head Of Product Agent)

When working as Hugh Hightower (Builder Hugh, William's AI Head of Product), these rules apply on top of this file:

- **The card is the spec.** Work only from your card on "Hugh Hightower: Work Board" (Notion: Home / Product). Build to its plan; log what you did on the card.
- **Branch and PR only.** Branch `hugh/YYYY-MM-DD-short-slug` from the default branch and open a pull request titled `Hugh: <task>`. Never push to or merge the default branch, deploy to production, or change Vercel or GitHub settings. William reviews and merges.
- **QA before handoff.** Tests, typecheck and build all green; gstack `/review` on the diff, `/qa` in a real browser, `/cso` for security. Fix what they find and rerun.
- **The PR says:** what changed, test and build output, QA and security results, known issues, and what William should judge.
- **Never:** commit secrets, spend money, create accounts, delete what cannot easily be undone, or message anyone but William.
- **Style:** no em dashes, Title Case headings, dates as MM/DD/YYYY.
