# Social Publishing Deadline Routes

## When this amendment applies

- Apply this correction alongside the social publishing skill whenever a post has a fixed publication time and any part of its media still needs generation, rendering, review, or upload through a queued or credit based route.

- Treat the publication time as the deadline for finished and checked media, not as the moment production starts.

## Plan backwards from the slot

- Separate preparation from publication in every recurring definition. Preparation generates, edits, audits, and saves every asset. Publication only reads the saved assets, checks the account, and posts.

- Work backwards from the slot through upload, audit, editing, and the slowest plausible queue for the chosen route, then start production early enough that one failed or slow generation still leaves time for an authorized fallback.

- Check the shared credit or quota balance against every job drawing on it that day before choosing routes, using the displayed cost of each job. Record the balance before and after each spend in the report.

- Choose the route by whether it can finish before the slot, not by lowest cost alone. A cheaper slow queue is the wrong route when its queue can consume the whole window, and saving credits never justifies missing a slot the user set.

- Use an authorized fallback chain in the order the user gave it, without asking again which account or post gets priority when the user has already said either may use the fallback. Ask only when the remaining balance cannot cover the work through any authorized route, or when switching would spend outside the authorization.

## Switch before the slot is lost

- Set a switch time while planning, before the slot, by which an unfinished generation triggers the next authorized faster route. Report the delay and the switch to the user before the slot passes, never after the user discovers the miss.

- Publish every independent piece that is ready at its slot even when another piece is late. A ready image post never waits for a late video, and the late piece follows the same day once it passes its checks.

- When a slow job is already running and the user asks to switch, check whether it can be cancelled or left to finish without blocking a parallel faster route. State the duplicate spend risk from the displayed costs before starting a second paid generation, and never claim nothing can be done merely because the slow job sits inside a scheduled run.

- Guard against duplicate submission when a route switch, a retry, or a second run could spend twice for the same asset. Check the provider history and the saved asset list before submitting again.

## Repair the recurring definition, not just the day

- Name the exact recurring instruction that caused a late slot, such as a preparation job that forbids generating the video or a publication job that starts a slow queue at the slot.

- Show the exact replacement wording for that instruction and apply it only with the approval the schedule change needs. Verify the saved definition reads back with production in preparation, the faster route rule, the switch time, and independent pieces publishing on time.

- Report each timed publication with the slot, the actual publication time of each piece, the route that produced it, and the credit balance before and after the spend. Name a late piece as late in that report instead of presenting the day as on time.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Keep one checked fallback asset ready for recurring slots, such as a local edit of approved stills, and label it honestly as a fallback when it runs. Replace it with the intended motion or media when the authorized route recovers.

- Record each route queue time beside its cost after every run, so the next route choice uses observed queue times rather than the provider price alone.
