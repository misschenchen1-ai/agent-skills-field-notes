# Market Price Watch

## Arm a real watch before you say you are watching

- Pin the instrument, the levels, the direction at each level, and whether a touch or a candle close counts before you confirm the watch. Carry the levels already agreed in the conversation instead of asking the user to restate them.

- Create the checking mechanism before you tell the user you are watching. Use a scheduled check or a hook with a stated interval, and confirm it exists and when it next runs.

- Verify the first read before you confirm. Report the current price, its time, and the distance to each level, so the user can see the watch is live rather than promised.

- Say plainly when you cannot arm a real check, and give the closest check you can run. Never answer a watch request with a verbal promise and no mechanism behind it.

## Keep the watch alive past the first trigger

- Treat a trigger as a report, not as the end of the watch. Keep checking until the user tells you to stop, an agreed end condition is met, or the outcome the watch was for is known.

- Set the next levels in both directions as soon as one level triggers. Name the continuation level, the level that would prove the move false, and the invalidation level, and watch all of them without waiting to be asked again.

- Report a failed move with the same speed as the move itself. A breakout that falls back through its level, a breakdown that reclaims its level, and a run through the next level are each a report, not silence.

- Keep watching after the user acts on a signal. The exit, invalidation, and reversal levels matter more once a position is open, and the watch ends when the position outcome is known or the user stops it.

- Stay silent only between the agreed levels. Never let a trigger, a rest, or a topic change stop the watch quietly, and never write that it has stopped while it is still armed.

## Report in time to act

- Report the price, the time of the read, the level crossed, and what changed since the last report. End with the next levels you are watching in each direction.

- Label a stale read as stale. When a check was missed or the mechanism had a gap, say when the gap ran, give the current price, and never present an old signal as if it were live.

- Separate the signal from the decision. State what the price did and which agreed level it met, and leave the trade itself to the user unless they asked you to place it.

## Close the watch cleanly

- Stop the mechanism only on the user word or the agreed end condition. Confirm the stop with the last price and the levels that were still open.

- Hand the watch over intact when work moves to another chat or a scheduled run. Carry the instrument, levels, interval, last price, and what has already been reported, so the next watcher does not restart from zero or repeat a signal.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Agree a ladder of levels before the move when the user wants entries in both directions. A ladder turns one trigger into a sequence of reports and removes the gap where a fast move goes unreported.

- Add a close confirmation level beside a touch level when false breakouts are the risk. Reporting both separates a spike through a level from a move that holds it.
