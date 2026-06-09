# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user
connects in that category. Plugins are tool-agnostic; they describe
workflows in terms of categories rather than specific products. When the
plugin runs, Claude uses whichever connector the user has installed in
each category.

## Connectors for this plugin

| Category        | Placeholder         | Examples                                    |
| --------------- | ------------------- | ------------------------------------------- |
| Mail            | `~~mail`            | Gmail, Outlook, Apple Mail                  |
| Calendar        | `~~calendar`        | Google Calendar, Outlook Calendar           |
| Docs            | `~~docs`            | Google Docs, Notion, Confluence             |
| Project tracker | `~~project tracker` | Asana, Linear, Jira, ClickUp, Monday        |

## Required vs optional

Both skills work better with all four connectors installed, but degrade gracefully:

- **Client Pulse** needs at minimum a `~~mail` connector. A `~~project tracker`
  connector enables surfacing of open project items and is strongly recommended.
- **Meeting Prep** needs at minimum a `~~calendar` connector or an explicit
  client name. Each additional connector (`~~mail`, `~~docs`, `~~project tracker`)
  adds a section to the one-pager.

If a needed connector is missing, the skill tells you which one to install
rather than failing silently.
