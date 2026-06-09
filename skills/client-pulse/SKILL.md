---
name: client-pulse
description: "Surface clients who are owed a touch and threads that have gone cold, then draft the follow-up. Use this skill when the user wants a proactive per-client sweep across their inbox and project tracker. Signals include 'who haven't I followed up with,' 'any clients I'm ghosting,' 'what threads have gone cold,' 'client pulse,' 'weekly client sweep,' or 'draft a status update for [client].' Produces a per-client digest grouped by urgency, with a ready-to-review follow-up email or status note for each. Do NOT trigger on one-off 'send X to Y' requests (just write the email), on generic inbox triage that isn't client-scoped, or on post-meeting recap requests. Requires read access to a mail connector and benefits from a project-tracker connector."
license: "MIT"
metadata:
  permissions:
    connectors:
      read: ["~~mail", "~~project tracker"]
      write: ["~~mail (drafts only, never sends)"]
---

# Client Pulse

Most slipped follow-ups aren't ignored on purpose; they get buried under newer activity and the consultant never sees the gap until the client emails first. Client Pulse is the proactive sweep that catches them before that happens.

## What this skill does

Produce a per-client digest that answers three questions:

1. **Who's owed a reply?** Threads where the client wrote last and more than the configured threshold (default 3 business days) has passed.
2. **What's gone cold?** Active threads with no movement in 10+ days.
3. **Who's overdue for a status update?** Clients with no outbound update from the user in 14+ days, even if there's no open thread.

For each finding, draft the appropriate response (follow-up reply, nudge, or status update) using the templates in `references/templates.md`. Output a single markdown digest the user can skim and approve from top to bottom.

## How to run it

When invoked, walk this sequence:

1. **Identify the client list.** Ask once: "Use the client list you've shared before, or scan for active clients?" If scanning, read recent items from `~~project tracker` to enumerate distinct project owners or clients. Cache the list for the session.
2. **Pull mail signal.** For each client, search `~~mail` for threads in the last 21 days involving that client's domain. Capture: last sender, last message timestamp, thread subject, brief snippet.
3. **Pull project signal.** Query `~~project tracker` for each client's open items: count overdue, recent updates, recent comments from the client.
4. **Classify each finding.**
   - `owed-reply`: client wrote last AND more than the threshold of business days ago.
   - `cold-thread`: thread is 10+ days without movement, regardless of who wrote last.
   - `status-overdue`: no outbound from user in 14+ days AND at least one open item in `~~project tracker`.
5. **Draft the response.** Use the matching template from `references/templates.md`. Pull concrete context (project name, last topic discussed, open item count) into the template. Never invent project status the user didn't mention.
6. **Compose the digest.** Group by urgency (`owed-reply` first), then by client. For each item: one-line summary, suggested action, and the drafted message in a fenced block the user can copy.
7. **Optionally create drafts.** If the user says "save these as drafts" and the `~~mail` connector supports draft creation, create draft messages in their mail tool. Never send.

## Output structure

```
# Client Pulse: [date]

## Owed a reply (most urgent)
### [Client A]
- Thread: "[subject]" (they wrote 4 business days ago)
- Suggested action: brief acknowledgment plus question on next step
- Draft:
  > [drafted message]

## Gone cold (worth nudging)
### [Client B]
...

## Status update overdue
### [Client C]
- Last outbound: 16 days ago
- Open items in tracker: 3 (1 overdue)
- Draft status update:
  > [drafted message]
```

End with a one-line summary count: "3 owed replies, 2 cold threads, 1 status update due."

## Scheduling

If the user wants to run this on a cadence, surface this snippet at the end of the digest on the first run (or when they ask):

> Want this every Monday at 8am? I can set it up as a scheduled task that runs automatically.

Use the host's scheduled-tasks tool if available. Do not auto-create the schedule without asking.

## Edge cases

- **No clients found.** Tell the user the project tracker returned nothing and ask them to share a client list (name plus domain).
- **Connector missing.** If `~~mail` is unreachable, abort and tell the user which connector to install. If `~~project tracker` is unreachable, run with mail-only signal and note the missing dimension at the top of the digest.
- **Empty digest.** Say so plainly ("All clear: 0 owed replies, 0 cold threads, 0 status updates due"). Don't pad with filler.
- **Client wrote and user already replied.** Exclude. Owed-reply means the client is still waiting.

## Style

- Drafts should sound like a busy consultant: warm, brief, action-oriented. Not formal, not chatty.
- Always include the recipient's first name if available.
- Never use the phrase "just checking in"; it reads as filler. Use "wanted to circle back on" or "following up on" instead.
- Status updates lead with the most important open item, not pleasantries.
