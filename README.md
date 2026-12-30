# Agent Skills Field Notes

Five battle-tested agent skills, distilled from months of running AI agents on real
production work (video pipelines, bounty automation, scheduled publishing, cloud
GPU jobs). Each skill is a single `SKILL.md` — drop it into your agent's skills
folder and it triggers by domain. No scripts, no credentials, no network calls.

## The skills

| Skill | What it prevents |
|---|---|
| [black_box_evidence_boundary](skills/black_box_evidence_boundary/SKILL.md) | Presenting inference about a third-party system as verified fact. Separates observed / claimed / inferred, and names the test that could actually settle it. |
| [cloud_compute_stewardship](skills/cloud_compute_stewardship/SKILL.md) | Burning cloud credits: undeployed code on a rented GPU, idle machines billing, two machines at once. Preflight before the meter starts. |
| [browser_session_verification](skills/browser_session_verification/SKILL.md) | Browser tasks landing on the wrong account/device, credential entry in the wrong window, "session expired" false alarms. |
| [market_price_watch](skills/market_price_watch/SKILL.md) | Verbal "I'm watching the price" promises with no mechanism, and watches that stop after the first trigger. |
| [social_publishing_deadline_routes](skills/social_publishing_deadline_routes/SKILL.md) | Missing a fixed publish slot because queued media generation finished late. Plan backwards, switch routes before the slot is lost. |

## Install

Copy any `skills/<name>/` folder into your agent's custom-skills directory.
Skills auto-trigger when the task domain matches.

## More

These notes come from a working prompt library for AI portrait, dance-video and
storyboard generation. Copy-ready prompt packs (Korean outfit portraits, real-person
dance video, anime fight storyboards) are available via the link in the repo bio.

## License

MIT. Use freely; attribution appreciated.
