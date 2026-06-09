---
name: meeting-prep
description: "Produce a one-pager brief for a specific upcoming client meeting, pulling recent mail, calendar context, doc activity, and open project items into a single page the user can skim before the call. Use this skill when the user is preparing for a known client meeting and wants context surfaced in one place. Signals include 'prep me for my [client] meeting,' 'brief me on [client] before our call,' 'meeting prep [client],' 'one-pager on [client] before the meeting,' 'what do I need to know for our call with [client],' or 'what is the state of things with [client] going into Tuesday.' Defaults to inferring the client from the user's next calendar event if no client is named. Do NOT trigger on post-meeting recap requests, on generic 'tell me about [client]' with no meeting context, or on internal team meetings (this is client-meeting-scoped). Requires either a calendar connector or an explicit client name."
license: "MIT"
metadata:
  permissions:
    connectors:
      read: ["~~mail", "~~calendar", "~~docs", "~~project tracker"]
      write: ["~~docs (only when user passes --to-doc)"]
---

# Meeting Prep

Walking into a client meeting cold means the first ten minutes go to reconstructing what was happening last time you talked. Meeting Prep collapses that work into a one-pager you read on the way to the call.

## What this skill does

Produce a structured one-page brief for a specific client meeting with five sections:

1. **Meeting context.** Who's attending, when, what's on the agenda (from the calendar event).
2. **What's new since last contact.** Mail and doc activity since the previous meeting or, if none, the last 14 days.
3. **Open items.** In-flight work for this client in `~~project tracker`, sorted by closest deadline.
4. **Talking points.** Three to five specific things to bring up, derived from the activity above. Concrete, not generic.
5. **Suggested next steps.** Clean ways to leave the meeting (next deliverable, decision needed, scope confirmation).

## How to run it

1. **Identify the meeting.**
   - If the user names a client (e.g. "prep me for my Acme meeting"), find the next upcoming `~~calendar` event matching that client. If multiple, ask which.
   - If no client is named, pull the user's next 24 hours of `~~calendar` events, filter for events with external attendees, and infer the client from the attendees' email domain. If ambiguous, ask.
   - If no calendar connector is available, require an explicit client name and skip the "Meeting context" section.

2. **Establish the time window.** Look at the user's previous meeting with this client (in `~~calendar`). If found, the window is "since that meeting." Otherwise, default to the last 14 days.

3. **Pull signal in parallel.**
   - `~~mail`: threads with the client's domain in the time window. Capture subject, last sender, last message, brief summary.
   - `~~docs`: documents shared with or recently edited by the client, plus any internal docs tagged with the client name in the time window.
   - `~~project tracker`: open items for this client, plus items completed in the time window.

4. **Assemble the brief.** Use `references/one-pager-template.md` as the structure. Keep each section short: meeting context = 3 lines, what's new = bullets capped at 5, open items = bullets capped at 7 sorted by deadline, talking points = 3 to 5 specific items, next steps = 2 to 3.

5. **Output.**
   - Default: print the brief into chat as markdown.
   - If the user passes `--to-doc` or says "save this as a doc," create a new doc in `~~docs` titled "[Client] meeting prep, [date]" and paste the brief into it.

## Style rules for the brief

- **Specific, not generic.** "Acme asked for the integration scope by Friday" not "discuss project status."
- **Lead with the thing that could derail the meeting.** If a deliverable is late or a question is unanswered, it goes at the top of "Talking points."
- **Never invent.** If signal is thin, say so ("Only one email this period, no doc activity") rather than padding with filler.
- **Time-bounded.** Every fact in the brief includes "when" (e.g. "Tuesday's email," "open since 5/18"). Vague references defeat the point.

## Edge cases

- **No prior meeting found.** Set window to last 14 days and note "(no prior meeting on calendar; pulling last 14 days)" at the top of the brief.
- **External meeting with no clear client.** If attendees span multiple domains, ask the user to confirm which side is the "client" before continuing.
- **Empty signal across all sources.** Tell the user plainly: "No mail, doc, or project activity this period. Either you're fully caught up or the connectors aren't seeing this client. Want me to check connector setup?"
- **Recurring meeting.** Default to the time since the last instance of this recurring event, not the last meeting of any kind.

## Output structure

See `references/one-pager-template.md` for the canonical structure.

## When NOT to use

- Post-meeting recaps: out of scope; this skill is forward-looking.
- "Tell me about [client]" with no meeting context: this skill is meeting-scoped. Suggest a different approach (or, eventually, a Client Dashboard skill).
- Internal team meetings: this is for external client meetings.
