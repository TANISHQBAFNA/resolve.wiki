# Version history

Newest first. One short entry per version. Dates are the day each pull request was merged on GitHub (UTC). For full detail, open the pull request.

- **Oct 23, 2026.** License changed from MIT to use only: install and use Resolve unchanged in your AI tools; no changes, copies or redistribution without written permission.
- **Oct 20, 2026 — [PR #70](https://github.com/TANISHQBAFNA/resolve/pull/70).** Decision records: every brief, compose and handoff can say what was asked, which parts were picked and why, and what was rejected, as JSON + Markdown.
- **Oct 20, 2026 — [PR #68](https://github.com/TANISHQBAFNA/resolve/pull/68).** A real public library added as a second example, with its own code-map and phrase scores.
- **Oct 20, 2026 — [PR #59](https://github.com/TANISHQBAFNA/resolve/pull/59).** Default tap target is 24×24 (WCAG 2.2 AA); `--a11y wcag-aaa` keeps 44×44.
- **Oct 20, 2026 — [PR #59](https://github.com/TANISHQBAFNA/resolve/pull/59).** Icon shelves stay searchable, and a plain Button beats a bar that only holds buttons.
- **Oct 20, 2026 — [PR #69](https://github.com/TANISHQBAFNA/resolve/pull/69).** When no saved recipe fits, `recipe --compose` (MCP `compose: true`, advanced only) builds one from the parts you name, each filled by `recommend`.
- **Oct 20, 2026 — [PR #67](https://github.com/TANISHQBAFNA/resolve/pull/67).** On a screen request, `brief` (also `resolve brief` and `/brief`) asks at most 3 multiple-choice questions before `recommend`.
- **Oct 20, 2026 — [PR #65](https://github.com/TANISHQBAFNA/resolve/pull/65).** Docs only: new README pictures with Acme screens.
- **Oct 20, 2026 — [PR #64](https://github.com/TANISHQBAFNA/resolve/pull/64).** Docs only: brighter teal (#2DD4BF) for pictures, logo and badge.
- **Oct 20, 2026 — [PR #63](https://github.com/TANISHQBAFNA/resolve/pull/63).** `code-map scan` reads a component package and suggests Figma-to-code pairs for a person to confirm.
- **Oct 20, 2026 — [PR #61](https://github.com/TANISHQBAFNA/resolve/pull/61).** `pass` is false in JSON whenever the check does not fully pass.
- **Oct 20, 2026 — [PR #62](https://github.com/TANISHQBAFNA/resolve/pull/62).** Docs only: pictures, logo and badge changed from purple to teal.
- **Oct 19, 2026 — [PR #60](https://github.com/TANISHQBAFNA/resolve/pull/60).** Docs only: the README became a short visual tour.
- **Oct 13, 2026 — [PR #58](https://github.com/TANISHQBAFNA/resolve/pull/58).** `resolve learn` reads a JSON component file the same way the agent does, including a libraries list.
- **Oct 13, 2026 — [PR #48](https://github.com/TANISHQBAFNA/resolve/pull/48).** Re-learning Acme's Home page replaces that page: a field that left is gone, and a master that left is marked removed.
- **Oct 13, 2026 — [PR #57](https://github.com/TANISHQBAFNA/resolve/pull/57).** Checks now flag a library used badly: detached copies, hard-coded values, wrong property values, placeholder text, contrast, small tap targets and unlabelled icon buttons.
- **Oct 12, 2026 — [PR #56](https://github.com/TANISHQBAFNA/resolve/pull/56).** Better matching of everyday words: the sample phrase board rose to top-1 83/88 (was 66/88), with nothing invented.
- **Oct 12, 2026 — [PR #55](https://github.com/TANISHQBAFNA/resolve/pull/55).** Tidy-up, no new feature: repeated rules now live in one place.
- **Oct 12, 2026 — [PR #54](https://github.com/TANISHQBAFNA/resolve/pull/54).** Tidy-up, no new feature: thirteen old MCP tools removed; a call to one names its replacement.
- **Oct 12, 2026 — [PR #53](https://github.com/TANISHQBAFNA/resolve/pull/53).** Resolve reads Figma component properties when a library is learned: variant, boolean, text, and instance swap, with the default, the allowed values, and a rename note for a placeholder name like `Property 1`.
- **Oct 11, 2026 — [PR #52](https://github.com/TANISHQBAFNA/resolve/pull/52).** CI builds once and runs faster.
- **Oct 11, 2026 — [PR #50](https://github.com/TANISHQBAFNA/resolve/pull/50).** Resolve installs once, as a plugin, in Claude Code and in Cursor.
- **Oct 7, 2026 — [PR #47](https://github.com/TANISHQBAFNA/resolve/pull/47).** A frame checked with `resolve verify` (the AIDLC add-on's design-check) now counts as a mapped screen, the same as one checked by the agent.
- **Oct 7, 2026 — [PR #46](https://github.com/TANISHQBAFNA/resolve/pull/46).** Ask the agent for an "inquiry screen" and it answers from Acme's mapped inquiry screens: Search and List, in the order those screens use them, with their Figma ids.
- **Oct 7, 2026 — [PR #45](https://github.com/TANISHQBAFNA/resolve/pull/45).** `code-map --check` answers like the AIDLC add-on: an unknown button is `not-found`, and a retired part says so.
- **Oct 7, 2026 — [PR #44](https://github.com/TANISHQBAFNA/resolve/pull/44).** New `resolve gaps` lists what designers asked `recommend` for that found nothing or only a weak match, most asked first, from a local, git-ignored `<store>/scoreboard/gaps.jsonl`.
- **Oct 7, 2026 — [PR #42](https://github.com/TANISHQBAFNA/resolve/pull/42).** MCP tools return a Markdown card.
- **Oct 7, 2026 — [PR #40](https://github.com/TANISHQBAFNA/resolve/pull/40).** `resolve code-map --check` answers from the committed handoff and code map only (no learned cache).
- **Oct 7, 2026 — [PR #39](https://github.com/TANISHQBAFNA/resolve/pull/39).** Linking a context pack to a recipe no longer leaves that recipe's slots empty in handoff or on the recipe card.
- **Oct 7, 2026 — [PR #38](https://github.com/TANISHQBAFNA/resolve/pull/38).** `resolve-setup` installs six slash commands for Claude Code and Cursor.
- **Oct 7, 2026 — [PR #41](https://github.com/TANISHQBAFNA/resolve/pull/41).** Context from the requirements or FSD.
- **Oct 6, 2026 — [PR #37](https://github.com/TANISHQBAFNA/resolve/pull/37).** New `resolve handoff`: one sheet per screen with every part, its Figma id and code, checks, decisions and open questions.
- **Oct 6, 2026 — [PR #36](https://github.com/TANISHQBAFNA/resolve/pull/36).** The code map takes selector entries (selector, module, inputs, outputs).
- **Oct 6, 2026 — [PR #35](https://github.com/TANISHQBAFNA/resolve/pull/35).** New `resolve ingredients`: the parts inside a component, each with its code or "no code link yet".
- **Oct 6, 2026 — [PR #34](https://github.com/TANISHQBAFNA/resolve/pull/34).** New `resolve score phrases`: 118 designer-worded phrases; right part first 66/88 at the time.
- **Oct 5, 2026 — [PR #33](https://github.com/TANISHQBAFNA/resolve/pull/33).** The same ask gets the same top pick from `resolve` and `recommend`: an exact component name (letter case ignored) stays that component on both.
- **Oct 3, 2026 — [PR #32](https://github.com/TANISHQBAFNA/resolve/pull/32).** Install by asking your AI tool: new `INSTALL-FOR-AI.md` checklist (Claude Code, Cursor, Codex; Codex not verified), linked from the README top and `AGENTS.md`.
- **Oct 3, 2026 — [PR #31](https://github.com/TANISHQBAFNA/resolve/pull/31).** README rewritten in plain language for designers: the problem, what Resolve does, numbered setup steps with "what you should see".
- **Oct 3, 2026 — [PR #30](https://github.com/TANISHQBAFNA/resolve/pull/30).** `RESOLVE_HOME` is the name of the store setting and `.resolve/` the project folder; the old names still work as fallbacks and nothing is moved.
- **Oct 3, 2026 — [PR #28](https://github.com/TANISHQBAFNA/resolve/pull/28).** Map Figma components to team-owned code twins; retired parts stay mapped but are never recommended. 612 tests.
- **Oct 1, 2026 — [PR #27](https://github.com/TANISHQBAFNA/resolve/pull/27).** Prefer filled sets over same-name stubs; icon libraries file; stricter retire rules. 582 tests.
- **Sep 30, 2026 — [PR #26](https://github.com/TANISHQBAFNA/resolve/pull/26).** Treat layer names as labels, not component identity. 541 tests.
- **Sep 29, 2026 — [PR #25](https://github.com/TANISHQBAFNA/resolve/pull/25).** "Primary button" returns Button; ordinary words find the right part; honest "weak match". 517 tests.
- **Sep 29, 2026 — [PR #24](https://github.com/TANISHQBAFNA/resolve/pull/24).** Resolve is the first step on every Figma design task (short MCP instructions, `resolve-setup`). 490 tests.
- **Sep 28, 2026 — PRs #18 to #23.** Live text in `verify`, a real example with every pick, better matching of component words, Claude setup fixes, performance wording. 429 to 479 tests.
- **Sep 25 to 27, 2026 — PRs #4 to #17.** Recommend and frame checks, screen recipes, multi-file workspaces, bind rules and approvals, usage rules, the accuracy scoreboard.
- **Sep 20 to 24, 2026 — PRs #1 to #3.** First public release (personal and client leftovers scrubbed), toolchain upgrade (Vite 8, React 19, Vitest 5), product renamed from Keyline to Resolve. 219 tests.

Every merged pull request: [pull request history](https://github.com/TANISHQBAFNA/resolve/pulls?q=is%3Apr+is%3Amerged).
