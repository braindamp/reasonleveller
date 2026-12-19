# ReasonLeveller

A working archive of prompts for choosing how much reasoning to spend on a task. The first version is a reference you consult on demand. You control the reasoning setting.

**Foundational principle** — The cost of managing reasoning must remain substantially lower than the resources it saves.

## Lightweight Codex profile

Paste this into Codex personal instructions on the machine with the local archive.

```markdown
## Reasoning Management
Prioritize results while conserving compute. Batch routine work (Light/Medium) and complex reasoning (High/Extra High). Recommend switching at meaningful phase transitions when beneficial, without assuming the current level. Defer non-blocking issues for grouped review.

For reusable user guidance on reasoning or resource management, follow "~/Documents/ChatGPT/prompt archive/reasoning_level_awareness.md" inbox instructions. Skip silently if inaccessible.
```

Routine tasks need no archive reads or inbox checks. A useful steering instruction alone can trigger collection even when the current level is appropriate.

## Web ChatGPT profile

For the owner of the [private inbox](https://github.com/braindamp/reasonleveller-inbox), paste this into ChatGPT custom instructions. The chat needs a GitHub integration that can verify private visibility and create files there. Other users should substitute their own private repository.

```markdown
## Reasoning Management
Prioritize results while conserving compute. Batch routine work (Light/Medium) and complex reasoning (High/Extra High). Recommend switching at meaningful phase transitions when beneficial, without assuming the current level. Defer non-blocking issues for grouped review.

Only for genuinely reusable user guidance on reasoning effort or resource management in web ChatGPT, consult reasoning_level_awareness.md in braindamp/reasonleveller. Follow its web collection rules to save one eligible quote to my private braindamp/reasonleveller-inbox repo. Skip silently if unavailable.
```

## Use in another project

Link the [standalone guide](reasoning_level_awareness.md) or paste its contents if the assistant cannot open links. No checkout is required.

> Apply https://raw.githubusercontent.com/braindamp/reasonleveller/main/reasoning_level_awareness.md to this task. Read only that file from ReasonLeveller.

## Local inbox

Agents following the guide can automatically save one useful quote per task when their permissions allow it. Collection requires this checkout at `~/Documents/ChatGPT/prompt archive` and an empty marker file at `inbox/.enabled`. Rename the marker to `.disabled` to pause collection. The entire inbox is ignored by Git. No background service runs.

To enable collection on a fresh checkout at that location, run once from the repository root in PowerShell.

```powershell
New-Item -ItemType Directory -Path inbox -Force | Out-Null
New-Item -ItemType File -Path inbox/.enabled
```

## Review both inboxes on demand

From the local archive with GitHub access, ask “Review both ReasonLeveller inboxes.” Pending quotes stay in their original inbox. The review groups duplicates across both sources, flags sensitive details and recommends public notes for your approval. No scheduled review, automatic publication or synchronization runs. See [AGENTS.md](AGENTS.md) for the review steps.

## Pick a prompt

| What you need | Suggested setting | Copy from |
| --- | --- | --- |
| Carry out an agreed plan and collect open questions | Medium | [002 · Implementation](prompts/002-implementation.md) |
| Challenge preliminary findings before a consequential decision | Extra High | [001 · Critical review](prompts/001-review.md) |
| Assess peer feedback and batch follow-up checks for Medium | Extra High | [003 · Peer feedback](prompts/003-peer-feedback.md) |

Set the level in your client if available. Copy the reusable prompt and fill in the brackets. The labels come from the original notes. A prompt alone cannot verify or change the client's setting.

### Ask an LLM to choose for you

Give it this repository and the following request.

> Read AGENTS.md and the prompt index in README.md. My task is [task]. The plan or findings so far are [context]. The cost of getting this wrong is [impact]. My limits are [time, credits, tools]. Recommend the lowest adequate reasoning level, explain why in one sentence, and return a ready-to-paste prompt. Include what would justify escalating or stepping back down. Stop before doing the task.

For example, implement an agreed export format on Medium. If two optional naming conventions remain open, batch them for later. If the plan could overwrite existing exports, pause that step and flag the risk immediately. Once the decision is settled, resume implementation on Medium.

## Where this could go

1. **On demand, available now.** Look up or adapt a prompt for the task at hand.
2. **Proactive advice.** A future intermediary could compare the task with the known reasoning setting and suggest a change.
3. **Bounded autonomy.** An agent could adjust effort within user-defined limits.
4. **Closed-loop resource management.** With permission, use outcomes, credit balances, replenishment patterns and expected demand to recommend which tasks to advance or defer.

Only the first stage is in scope today. The rest are brainstorming notes. See [AGENTS.md](AGENTS.md) for the instructions to give an LLM working with this archive.
