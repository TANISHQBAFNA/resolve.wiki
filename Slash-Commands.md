# Slash Commands

| Command | What it does | Example |
|---|---|---|
| `/design-system` | Learn a design system (or screens) and save its components locally | `/design-system https://www.figma.com/design/ACMEUI/Acme` |
| `/find` | Ask which real component to use for a phrase | `/find payee picker` |
| `/brief` | Ask up to 3 questions before picking components for a screen | `/brief show recent payments` |
| `/check` | Check a screen for retired, wrong or unknown components | `/check <screen link>` |
| `/parts` | What's on a screen and its code twin (or unmapped) | `/parts <screen link>` |
| `/handoff` | The developer build sheet for a screen | `/handoff <screen link>` |
| `/code-map` | Scan a component package, suggest design-to-code pairs, or review them | `/code-map scan <package or path>` |
| `/resolve-status` | Show which design systems Resolve has learned | `/resolve-status` |

## Briefing tips
- `/brief` asks only when the answer would change which part it picks.
- Say "just build" or "build without asking" to skip questions.
- A request that fits nothing gets "No match." and no questions.
