# Cloud Compute Stewardship

## Preflight before anything bills

- Verify capacity, region, hourly price, balance, and what still bills while stopped, including disks and snapshots, before creating or starting any billed machine. Treat free credits exactly like money the user paid.

- Stage everything the run needs before the meter starts. Code, model weights or download source, assets, prompts, output path, and the exact test the user ordered are ready and named first.

- Prove the access path before grabbing scarce hardware. Confirm console login, SSH or API access, and any tunnel or port forwarding, and check whether that access survives a restart. A tunnel that dies on restart is found in preflight, not after an hour of billing.

- Name the finish condition, the spend ceiling, and the fallback route before starting. If the first choice has no capacity, the switch is a decision already made, not a new round of waiting.

## One billed machine at a time

- Stop or delete the old machine before creating its replacement, then verify the stopped state in the provider list. Never leave two machines billing while deciding which one works.

- Close browser windows and tasks that are finished, failed, or superseded as soon as they end. Leave only the window doing live work, so the user never has to ask which windows are still running.

## Test now when a test was ordered

- Run the ordered test in the same session, immediately after deployment. Deploying for a later session is only the plan when the user said later, and a deployment that was never tested is not done.

- Test only when a test was ordered. When the order is deploy, grab, or report readiness only, report what was secured and wait for the user's task before generating anything, because an unasked test spends the same quota as an ordered one. Name which of the two orders you are executing before the meter starts.

- Test at the exact scale, subject, and model the user ordered. A tame smoke test proves the pipe runs and nothing more, so label it as an intermediate step and continue to the real test without stopping the machine or reporting completion.

- Keep the machine running through the real test and its audit. Stopping to save money before the ordered test passes spends the deployment twice, once now and once again next time.

- Report a blocked test by what the route actually returned. When a worker or review blocks the ordered content, say so plainly and hand the step to the user if they asked to take over, instead of quietly shrinking the test.

## Supervise delegated work against the clock

- Give any delegated worker a checkpoint cadence, a named next artifact, and a timebox. Track elapsed time from when billing started and report it without being asked.

- Intervene when a worker shows no artifact progress inside its timebox, repeats page scrolling or login loops, or cannot state its current step. Take the direct route yourself where one exists, switch route, or stop the meter, instead of sending another round of urging.

- Prefer the route you can operate and inspect directly, such as SSH or an API, over a console only a browser worker can see. When only the browser route exists, say what you cannot observe instead of guessing at progress.

## Shutdown and ledger

- Verify shutdown by listing every machine and disk across regions in the provider console, not from a worker claim. Report elapsed time, balance before and after, and amount spent, and name anything still billing, what it costs per day, and what deleting it would lose. A stopped machine with a kept disk may still bill daily.

- Save the redeploy recipe before deleting anything that holds state. The next session should rebuild from the recipe, not rediscover the setup while a meter runs.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Price the whole job before choosing hardware. A faster machine that finishes and stops can cost less than a cheaper one that downloads slowly or waits for capacity, so compare expected total spend and elapsed time, not hourly rate alone.

- Reuse a kept disk or snapshot when redeploying the same model, and delete it when the daily disk charge will eat the balance before the next planned use. State that trade in numbers when asking the user to choose.
