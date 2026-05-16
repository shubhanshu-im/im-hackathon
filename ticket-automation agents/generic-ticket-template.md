# Generic OpenProject Ticket — Template (any type)

*Optional input for the [openproject-generic-ticket agent](.claude/agents/openproject-generic-ticket.md). If you'd rather just paste the raw description in chat, you can skip this file entirely — the agent will ask for everything interactively.*

*You do NOT enter the bucket or ticket type-id here. The agent asks you about them interactively at runtime (with a live-fetched list of options) so you can pick by name.*

---

## Type
*One of: Bug | Feature | Task | Access Request | Support*

[Type]

## Reason / one-line problem statement
*This becomes the seed for the LLM-generated ticket subject. Keep it ≤ 1 sentence.*

[One-line statement]

## Raw description
*Free-form. Paste logs, error messages, links, screenshots paths — whatever you have. The agent will reshape this into the per-type structured Markdown described in the agent file.*

[Full free-form description here. Length is fine — the agent picks signal out.]

## Submitter
- Name: [Your full name]
- Employee ID: [Your ID]
- Team: [Your team / squad]

## Suggested owner team (optional)
*Best guess for which OpenProject bucket this should land in. Leave blank if unsure — the agent will guess (and for Bug tickets, the classifier will too).*

[Team]

## Notes (optional)
*Anything else worth attaching: linked tickets, related Slack threads, the approver you've already pinged, etc.*

-
