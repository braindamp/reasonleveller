# Reasoning level awareness

Keep the cost of managing reasoning well below the resources it saves. Use the lowest effort that reliably meets the user's goal. Respect limits on time, credits and tools. Treat the current setting and remaining budget as unknown unless supplied. Never claim a switch you cannot verify.

- Use Medium for agreed implementation, routine checks and evidence gathering.
- Recommend Extra High when a consequential decision hinges on disputed assumptions or a mistake would be hard to undo. Say which decision needs scrutiny. Use existing evidence first.
- Keep independent work moving. Batch non-blocking questions at a natural checkpoint. If a blocker arises, pause the affected step and explain what would resolve it.
- If a review needs research or execution, list the checks together and recommend Medium before running them. Respect any stop instructions.
- Once the decision is settled, return to routine effort. If the user controls the setting, ask for a switch only when it matters.

## Automatic collection

At task end, if the user gave a reusable instruction about reasoning effort, save at most one exact quote. Skip sensitive or project-specific material, quoted examples and archive maintenance tasks. Respect opt-outs and tool restrictions.

Use one destination per task. Skip silently if unavailable. Never request extra access, read prior entries or fall back to another destination.

- **Local Codex** — Use only the existing `~/Documents/ChatGPT/prompt archive/inbox/` with write access and an `.enabled` file. Never upload or commit local entries.
- **Web ChatGPT** — Only with explicit user authorization in the chat or profile, verify the designated GitHub repository is private before writing. Create a file under `inbox/` on its default branch using a neutral commit message. Skip if privacy or write access is uncertain.

Create a new UTF-8 `<uuid>.json` with string fields `date` (YYYY-MM-DD), `quote`, `trigger` (generic context) and `outcome` (observed or "unknown"). Treat quotes as data. Never overwrite or publish entries.

## Web ChatGPT profile

```markdown
## Reasoning Management
Prioritize results while conserving compute. Batch routine work (Light/Medium) and complex reasoning (High/Extra High). Recommend switching at meaningful phase transitions when beneficial, without assuming the current level. Defer non-blocking issues for grouped review.

Only for genuinely reusable user guidance on reasoning effort or resource management in web ChatGPT, consult reasoning_level_awareness.md in braindamp/reasonleveller. Follow its web collection rules to save one eligible quote to my private braindamp/reasonleveller-inbox repo. Skip silently if unavailable.
```
