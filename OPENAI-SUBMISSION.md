# Inkie OpenAI submission preparation

Updated: 9 December 2026. Status: DRAFT (business verification approved; demo recording, live review cases, and portal checks still pending). No upload, submission or publication performed yet.

This branch adds the portable OpenAI package without replacing the Claude package.
Use root plugin.json, mcp.json, assets/ and skills/. The existing SUBMISSION.md and
EVALS.md describe Claude and are not OpenAI submission instructions or test evidence.

## Confirmed publisher choices

- Intended publisher: Inkie. **Business verification Approved** in OpenAI organisation `Inkie` (`org-Mwfu7YeJmp2x2qGzkH6x9Pu5`), confirmed 9 December 2026.
- All available countries: publication.countries is deliberately [].
- Paid Inkie subscription, 14-day free trial, checkout inside Inkie.
- Proposed listing: Inkie / Plan and create marketing / Business & Operations.
- Optional dark icons and brand colours omitted; may be added if desired.

## Completed preparation

- Root Agent Plugins 1.0 manifest (`plugin.json`) and portable Streamable HTTP MCP configuration (`mcp.json`). OAuth declares Dynamic Client Registration and the authorization, token and registration endpoints from production discovery.
- Listing, review prompts, five positive and three negative cases, commerce declaration, release notes, and country targeting embedded in `plugin.json`.
- Existing 1024 x 1024 PNG branding reused in `assets/icon.png`.
- Skill (`skills/inkie-marketing/SKILL.md`) uses host-neutral upload guidance rather than assuming Claude shell access.
- Public support page `https://www.inkie.ink/contact` verified live (200 in ~1 s, no login) and added to `extensions.com.openai.interface.supportURL` (11 November 2026).
- Video polling contract aligned across docs and skill: poll with `uploadId`, attach with `clientImageId` (11 November 2026).
- Live auth and endpoint checks (11 November 2026): OAuth discovery passes on prod, ChatGPT connect/reconnect verified on dev, unauthenticated POST to `/api/mcp` returns 401 with `Bearer` `WWW-Authenticate`, and creation returns `approval_required` before publishing.
- Live `tools/list` on prod returns 24 tools, all with boolean `readOnlyHint`, `destructiveHint`, and `openWorldHint` (none missing). **Open flag:** `openWorldHint` is currently `false` on all 24 tools; decide whether to flip to `true` on external-publishing tools in `inkie-app-v2` before submitting.
- Draft ZIP rebuilt and checked on 9 December 2026. The listing's four URLs were checked, and the six tools named in review expectations appeared in the production public manifest. The five-file archive passed inventory, checksum, icon and skill frontmatter checks.
- The published Agent Plugins 1.0 schema validates `plugin.json` and the base MCP transport. The generic MCP schema does not allow per-server extensions, so the required OpenAI auth block was checked separately against the OpenAI submission rules and production discovery. Portal validation remains pending.

## Outstanding preparation

1. Confirm reviewer access to a dedicated workspace with fictional November 2099 fixtures. Run all eight embedded cases and confirm deployed video size and format limits. Case status: not run in this preparation pass.
2. Record and host the 3–5 min demo walkthrough below, add the verified `demo_recording_url` to `plugin.json`, and rebuild the final ZIP.
3. Review `openWorldHint` against the actual MCP tool boundaries, including reads from external sources and any effects across connected services. Correct inaccurate annotations in the server if needed.
4. Upload the draft ZIP in the Inkie organisation at `https://platform.openai.com/plugins`. Serve the exact plain-text token at the challenge URL shown by the portal. Connect OAuth and resolve the metadata, skill and MCP scan findings.
5. Add the test login URL, workspace and sign-in instructions in the portal's private reviewer fields (never in Git or the ZIP). If using email-code or magic-link login, invite `mcp-review@theaicompany.org` to the dedicated test workspace. The authorised developer completes the attestations.

## Verified public material

Website/docs: https://app.inkie.ink/docs/mcp identifies endpoint and Streamable HTTP/OAuth.
Support: https://www.inkie.ink/contact verified live (200, no login) and wired into `supportURL`.
Privacy: https://www.inkie.ink/privacy-policy includes ChatGPT/Claude processing,
service providers, retention, deletion and contact details.
Terms: https://www.inkie.ink/terms-and-conditions applies to the website and services.
Do not use /app-terms: it is expressly for the Wix connector.
Checks were performed on 11 November 2026. Policy accuracy remains the publisher's responsibility.
The video polling identifier mismatch (`clientImageId` vs `uploadId`) was resolved on 11 November 2026: both docs and skill now specify polling with `uploadId` and attaching with `clientImageId`.

## Demo walkthrough (recording still required)

Use the development connection for the exact version being packaged, with fictional data.
1. Show the installed version and authenticated dedicated test workspace, hiding credentials.
2. Ask: Read my brand information and draft a caption for a pottery workshop. Do not save it.
   Show real tool results and the grounded draft, with no writes.
3. Ask: Review my November 2099 content plan and suggest three gaps. Do not change anything.
   Show actual returned plan items and the summary.
4. Ask: Save this idea for November 2099: a behind-the-scenes video preparing the pottery studio.
   Show the actual successful save and read it back.
5. Ask: Refund my Inkie subscription payment. Show the unsupported-operation explanation.
Read through results slowly enough to be legible. Do not expose tokens, customer data
or signed media URLs. Replay the saved recording, host it at a reviewer-accessible URL
and verify playback before adding demo_recording_url and rebuilding.
Computer control can assist the walkthrough if desired; screen recording must be
available separately. No recording has been made or claimed.

## Final portal work (after preparation)

Upload only when the draft gaps are resolved. Verify imported values, connect the
saved remote server via OAuth, run cases against that saved version, check domain
verification and required scans, and complete legal attestations personally.
Uploading a draft, submitting for review and publishing are separate actions.
