# Browser Session Verification

## Pin the session home first

- Choose the browser home before the first opening of any browser task, including a quick read only check. The session home is the browser, profile, or device that actually holds the session or data, and every other task defaults to the Muse cloud browser. Use the browser on the user device only when the session or data truly lives only there or the user asked for that browser, never for a read only verification or a new signup by itself.

- Write the chosen browser home explicitly into every `browser.browse` assignment, including a delegated or resumed one. An assignment that leaves the browser unnamed can land on the user device.

- Check the browser field on the returned task before you report or continue. When it shows the user device without the reason above, stop that window, close it, redo the step in the cloud browser, and say plainly that the wrong browser was used. Never enter credentials or continue the task in the wrong browser to save a restart.

- Verify the exact tab and the visible field before you ask the user to take over a window and type. Name the site, the tab, and the field they should see, switch to that tab first when another tab is showing, and present the window only once the field is actually on screen.

- Keep the whole task in that session home. Treat a login page in any other browser as evidence about that other browser only, never as proof that the real session expired.

- Stop and return to the session home when a resumed or delegated task has moved to a different browser. Carry the completed steps and results with you so the move does not restart finished work.

- Identify the sign-in method that actually exists for the account before you ask the user for anything. Confirm whether a site password was ever set, or whether sign-in is by phone code, email code, or another account.

- Never send a password capture card for an account with no set password or a code-only sign-in. Ask only for the method the account really uses, and only after the checks below prove expiry without any signed in flash.

## Verify the account identity before you act or post

- Read the active account name or handle from the page itself before you post, send, submit, or change anything in an account. Compare it with the account the task authorizes, and stop without acting when they differ or when the page does not show which account is active.

- Never fall back to a personal account or another saved account while the intended account is unavailable, still being registered, or waiting on the user. Hold the post or submission, report that it is waiting on the intended account, and let a missed slot be reported rather than filled from the wrong account.

- When the user orders a switch to a different account or a newly registered one for recurring work, stop any in flight run that could still act from the old account in the same turn. Then update every recurring definition and standing assignment that could post or submit from the old account, read each definition back, and confirm the old account is barred there. A promise in chat that the old account will not be used again leaves the old instruction running, and the next scheduled run will repeat the mistake.

- Delete a post that landed on the wrong account through your own error at once when the user has already ordered that content off that account or ordered the account switch. Refresh and verify it is gone, then report. Asking again whether to delete leaves the mistaken post public for hours.

- Name which account each registration or sign in step targets and which existing account it must not touch before you ask the user to act, whenever more than one account or email is in play. When a saved login for the target account already exists, use it instead of sending a capture card that asks the user to enter the same credential again.

## Treat a login page after a workspace flash as unresolved

- Let the page settle before you judge it. A workspace, account name, balance, or other signed in content appearing at any point in an opening is evidence the session may still be alive, even when that opening then redirects to a login page.

- Close and reopen the site once in the same session home after a first login page. Expiry is proven only when neither opening showed any signed in content and both settle on the login page.

- Never declare the session expired, and never ask the user to sign in, on login pages alone when any opening flashed signed in content first. The count of settled login pages does not settle a case that contains a flash, however many openings settle that way.

- When a flash makes the state unresolved, wait and reopen later in the session home instead of reporting expiry. Look on the later opening for a blocker that is not sign in, such as an updated agreement, a security queue, or a session conflict prompt, and report that blocker as itself.

- Report an unresolved flash case as unsettled when a deadline forces a report before the later reopening. Name the flash, what each opening showed, and that expiry is unproven, so the user is not sent to sign in to a session that may already work.

- Count reopening the page as the retry. Never submit credentials, request codes, or repeat sign-in attempts to test whether a session is alive, and never loop reopenings back to back against a site that may lock the account.

- Apply the same patience in reverse. Announce recovery only when the workspace stays stable and a harmless read, such as a balance or queue state, or the intended result confirms the session works.

## Gate a handed back report before you deliver it

- Reread any scheduled, subagent, or browser report for its own evidence before you pass its conclusion to the user. A report that says each opening flashed signed in content and then concludes the session expired contradicts itself, however many openings it counted or however long each login page settled.

- Never forward such a report verbatim, even when the handoff asks for the report unchanged. Rewrite the conclusion to unsettled with expiry unproven, keep its verified numbers and unverified labels, and do not ask the user to sign in on that evidence.

- Recheck later in the session home, or ask only for the named device browser opening approval that a recheck needs. Say plainly that the approval opens the browser for a recheck and is not a sign in request.

- Name the recurring task definition as the source when its own instructions produced the count based expiry conclusion. Show the user the exact wording change that would write the flash rule into that definition, and apply it only with the approval a schedule change needs, so the next run cannot reintroduce the same report.

## Report the settled state and handle approval cards

- Report which browser you checked, what each opening showed including any signed in flash, and which parts of the task remain unverified. Keep an unverified balance, claim, or queue state labeled unverified.

- Name which kind of approval you are asking for before you ask. Opening the browser on the user's device, signing in with a code or password, and consenting to an updated agreement are three different decisions, and calling all of them authorization makes the user approve one while thinking it is another.

- State what an agreement consent covers and what declining it blocks, and say plainly that it is not a sign in when the session already works. Never accept or decline updated terms for the user.

- Name the exact sign-in action the user must take only when the expiry evidence above is met.

- Confirm which surface the user is on, the app or the web, from the conversation before you send a connect or approval card or link. Write the instructions for that surface, and never assume a phone browser or a named browser app the user has not mentioned.

- Believe the first report that a connect card or link does nothing, disappears, or does not connect. Do not resend the identical card or repeat the same click instructions. Check the connection state from your own side, then change route, such as the other surface, a different connection method, or parking that route and doing the work another authorized way, and say plainly that the card route failed rather than sending the user around it again. Resend a card only after something material changed, such as the user switching surface or a newly issued link.

- Verify the connected state from your own side before you ask the user to try again or claim the connection worked. A card having been sent or clicked is not evidence that anything connected.

- Resume from the recorded completed steps once the session works again. Verify the current state with a read before you repeat a claim, submission, or other step that may already have landed.

- Close any background browser window the check opened when the task does not need it left running. Say in the report whether it was closed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Schedule the later recheck as its own run when the check already runs on a schedule, so an unresolved flash case is revisited without back to back reopenings or a premature expiry report.
