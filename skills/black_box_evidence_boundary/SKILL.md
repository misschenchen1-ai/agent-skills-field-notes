# Black Box Evidence Boundary

## Separate what was seen from what is inferred

- Sort every claim about a third party site, app, payment page, or other system you cannot inspect from inside into what was directly observed, what the page or operator merely claims, and what is inference from how such systems usually work. Say which sort each claim is before you explain the system.

- Treat page copy such as automatic confirmation, instant delivery, or official integration as the operator claim it is. Copy on the page is not evidence that the backend does what the copy says.

- Present the usual architecture of this kind of system as the typical pattern, never as this system's logic. Name it as how a properly built version normally works, and keep the observed page separate from that pattern.

- List the alternatives that look identical from outside whenever the backend mechanism matters. A success screen after payment can come from a provider callback, from polling a provider query, from manual confirmation, or from a page that only pretends to confirm, and the outside view alone cannot tell them apart.

- Hold the boundary when the user asks the backend question directly. A direct question about whether the system has a callback, a real integration, or an automatic process gets an unknown answer with the indistinguishable alternatives, not an upgraded inference.

## Test only what a test can show

- State what a proposed test would actually observe and what would still be unproven before you propose it. A test payment shows what the buyer facing page does after payment and nothing about callbacks received, order state changes, or logs on a backend you cannot see.

- Never propose spending money, submitting data, or creating an account to verify a mechanism the test cannot observe. Offer the test only for the narrower question it can settle, with that limit stated first.

- Name what would actually prove the backend claim, such as the operator code or logs, a provider dashboard showing webhook deliveries, or confirmation from the operator. When none of that is reachable, say the claim stays unverified rather than naming a weaker test as verification.

## Price the build from the visible surface

- Split a build difficulty estimate into the visible surface you inspected and the backend, qualifications, and integrations you did not. Price the surface from what was seen and mark the rest as conditional on access and credentials the operator may or may not hold.

- Flag mismatches between parts of the visible surface, such as different amount sets or flows, as observations only. A mismatch suggests separate integrations or a stitched build, and it does not prove how either part is wired behind the page.

## Present the answer

- Lead with what was observed and the plain unknown, then give the typical pattern labeled as typical. Keep the three sorts visibly apart so the user never has to guess which sentence was seen and which was inferred.

- Correct an overstated claim in the same terms when the user catches one. Name the sentence that went past the evidence and restate what the available view can and cannot show, without repeating the inference as a softer fact.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the operator for a sandbox, a test mode, or delivery records when the backend mechanism decides a purchase or a build. Those reach the evidence a buyer side test cannot.

- Build the typical pattern as the design when the user wants their own version, and verify each backend step against the provider documentation for that build instead of copying claims from the inspected page.
