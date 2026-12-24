# Changelog

Weekly updates are planned. Each entry matches a [GitHub release](https://github.com/Pacamaraprogress/agent-ready/releases), whose `agent-ready.zip` is the file to upload to claude.ai or Claude Desktop.

## 2026.12.25

- Build counts corrected in the guide, the README and the plugin description: the notes come from nine builds (eight for WordPress, one for Next.js), six of them on live sites. The earlier texts left out one WordPress build from December.
- Nothing else changed since 2026.12.24.

## 2026.12.24

The build guide is corrected for Chrome 162 (due in Stable on 2 February 2027), which changes the new WebMCP API again and one thing in the old one. If you copied the code for both APIs from an earlier release, take the new version.

- **Hints have new names in the new API** (spec PR #407, 23 December 2026). `readOnlyHint: true` becomes `effectHint: 'none'`, and so on: section 2 has a table. The example code now translates them. With the earlier code the hints were lost without an error.
- **The old API stops reading hints from Chrome 162.** Tools keep working, but an agent may ask the user before a simple lookup.
- **Removing a tool:** Chrome 162's code reads the abort signal from the tool itself, not from a second argument. The example code now passes it in both places.
- **Listing and calling tools:** `ToolSource` replaces `getTools()` in the spec, and `tool.execute()` gives a value instead of a JSON string.
- **Also from the spec changes of 23 December:** the `toolactivated` and `toolcancel` events are gone from the new API, the permissions policy is now called `tool-composition`, and an error a tool throws now reaches the caller with its message.
- **Tests:** three more checks for the new API, which gives no error when a description or a hint is missing.
- README (English and Turkish): one sentence on the hints.

Tested on the old and the new API in Chrome 161, and on stand-ins that follow Chrome 162's code and the spec. Not yet tested in a real Chrome 162.

## 2026.12.18

Two corrected facts, both checked on 17 December 2026:

- Build guide, section 7: Microsoft's page now lists 25 May 2027 as the end of Edge's origin trial. The guide still said 30 March 2027. A token you already have keeps the expiry date it was issued with.
- README, English and Turkish: today's Brave is 1.101, not 1.100. It still needs the flag; we tested it again without and with the flag.

## 2026.12.17

**WebMCP tools have to move to a new API.** On 14 December 2026 the spec moved tool registration from `document.modelContext` to `window.toolManager`. Chrome plans to ship the new API before Chrome 166 and to end the trial of the old one with that version (Stable due 30 March 2027). Today's tools keep working until then.

- Build guide, section 1: new part, "Moving to `window.toolManager`": what changed, the dates, six steps, and loader and registration code that works on both APIs. Tried in Chrome 159 with the old API for real and the new one as a stand-in, because no released browser had it on that day. No live site uses the pattern yet.
- Build guide, rule 24: every tool needs an `outputSchema` in the new API. `{ type: 'object' }` is the least that counts; a detailed schema is still only worth it where the answer feeds another tool or holds many fields.
- Corrected: the Chrome trial runs to Chrome 166, not 162, and the new API is now in the spec and in Chrome's code behind a flag (the guide still said "not in any browser").
- Opera: its built-in assistants use a site's tools since 10 December 2026. Not tested with the reference builds.
- Build guide, new rules 26 to 29, from Chrome's best practices and imperative API pages: register all tools or none, name a tool that only starts something `initiate_…`, write descriptions in positive words, and give the answer before the page changes.
- Build guide, rule 5: declarative forms in Chrome 158. A field hidden with CSS is still offered to the agent as a parameter, and a form without `toolautosubmit` waits for the visitor's Submit.
- Build guide, sections 6, 8 and 9: clear the caches after the plugin update has finished, compare the version of the route and of the home page before the after-install checks, and note the webmcp-evals version with every result. Three new checklist lines.
- README and SKILL.md: the same facts, in English and Turkish (README).

## 2026.12.6

Notes from the WebMCP spec repository, 4 to 6 December 2026.

- Tool hints: the open spec PR #407 (drop the false defaults) was argued against on 4 Dec (issue #53), and making the current hints required came up instead. The rule is unchanged: write only the hints that are true. If the hints become required, every tool needs all three, so set them where the tool is defined.
- Build guide, section 1: a draft spec PR (#408) moves `getTools()` from `document.modelContext` to `window.getTools()`. Only agents and test scripts call it; list the tools through one helper in test scripts so the move is one edit.
- Build guide, section 1 (issue #328): a page that registers its tools during hydration, after DOMContentLoaded, needs a small inline script in `<head>` to call `waitForToolsUntil()`. Tools that are ready are registered, not necessarily able to read the page: after a view change, a tool waits inside `execute` for what it reads. The cutoff is still open.
- Two sources added: PR #408 and issue #53.

## 2026.12.4

Notes from the WebMCP spec repository, early December 2026.

- Build guide, section 1: the generic tool calling explainer (merged 2 Dec 2026) is a proposal, not spec text and not in any browser: `window.toolManager.registerTool()` with the description, schemas and hints grouped under `naturalLanguageProperties`, a `user-agent-tools` permission policy, and thrown errors passed on to the model. Nothing changes until it reaches the spec and Chrome's updates page; keep every `registerTool()` call behind one helper so a move is one edit.
- Build guide, section 1: any script in the page (a tag manager, a chat widget) can register tools or rewrite the site's own (issue #394, no protection yet). The after-install check should compare the page's whole tool list with the build's own list.
- Rule 7: when nothing matches, say why and what to try, so the agent does not read an empty list as "the site has none of this" (issue #402).
- Rule 9: a fixed list of allowed values comes from what the current page accepts, not from every page the tool runs on (issue #402).
- Tool hints: an open spec PR (#407) drops the false defaults, so a hint left out would read as "not set". The rule is unchanged: write only the hints that are true.
- Four sources added: the explainer, issues #402 and #394, PR #407.

## 2026.11.31

Tool readiness: one failed registration must not end the wait.

- Build guide, section 5 (the tools file's `announceToolsReady()`): use `Promise.allSettled()`, not `Promise.all()`, over the registration promises behind `waitForToolsUntil()`. `Promise.all()` rejects at the first failed registration, which ends the wait while the other tools are still registering. Anything that handles a failure, such as retrying a fetch a tool needs before it registers, goes inside the promise passed to the wait, so the wait covers it too.

## 2026.11.30

Build counts brought up to date.

- README, plugin and marketplace descriptions: field notes from eight real builds (seven for WordPress, one for Next.js), five of them on live sites. The eighth is a WordPress plugin with 11 tools, live since 26 Nov 2026.
- Build guide, opening line: seven WordPress builds (six plugins, with 15, 13, 11, 11, 10 and 7 tools, and a mu-plugin) and one Next.js build.

## 2026.11.29

Browser table checked again against the official sources and in five installed browsers (28 Nov 2026).

- README table:
  - ChatGPT Desktop: the engine column said "Not a browser". OpenAI's help page says site tools work only in the app's built-in browser, so the row now says that, with the link. The intro line changed with it.
  - Brave: from Brave 1.102 WebMCP is on by default for every page, not only for Leo ([brave-core #40616](https://github.com/brave/brave-core/pull/40616)). 1.102.2 was the first Nightly build; the Release channel is expected on 5 January 2027 ([Brave release schedule](https://github.com/brave/brave-browser/wiki/Brave-Release-Schedule)). In our test, Brave Nightly 1.102.48 exposed the tools with no flag and no trial token. The row now cites brave-core and the release schedule in place of spec PR #383.
  - Comet: in our test it behaved like Chrome (the flag or a Chrome token exposes the tools). Opera and Vivaldi are still not tested.
  - Chrome: links to Chrome Status (trial milestones) and Chrome's WebMCP API updates page (the `Tool` interface under Chrome 160).
  - Meta Ray-Ban Display: engine column now "Smart glasses (Web Apps)", with a link to Meta's docs.
  - Footer and "Official WebMCP sources": Chrome's WebMCP API updates page and the Chrome Status entry. The Turkish section has the same changes.
- SKILL.md: Brave and Comet lines in "Browsers"; check Chrome's API updates page and Chrome Status, too, before quoting a version or date; both pages added to the sources.
- Build guide:
  - Section 1: the `Tool` interface bullet cites Chrome's public WebMCP API updates page in place of a Canary build number. The flag bullet says Chrome and Edge 158 and adds that the flag turns on the same feature as `--enable-features=WebMCP`. The Brave bullet has the 1.102 change described above.
  - Section 7: the Edge trial page lists 30 March 2027 as the expiry date (checked 28 Nov 2026). The 2026.11.27 entry below said 29 March.
  - Rule 18: the example no longer names an industry or a form vendor.
  - Sources: Chrome's WebMCP API updates page, the Chrome Status entry, brave-core #40616 and Brave's release schedule.

## 2026.11.28

Build guide: `waitForToolsUntil()` is in Chrome, and forms embedded from another service.

- Section 1: `waitForToolsUntil()` is in Chrome from version 160 ([Chrome for Developers, "Signal tool readiness"](https://developer.chrome.com/docs/ai/webmcp/imperative-api), updated 26 Nov 2026). It can be called more than once; tools count as ready once every promise has settled, or after 10 seconds. It throws `NotAllowedError` where the tools feature is not allowed and `InvalidStateError` in a document that is not fully active, so wrap it in `try`. Also the open question in [issue #328](https://github.com/webmachinelearning/webmcp/issues/328) (by which point in page loading a page must call it), what it means for footer loaders, and load timings from three live sites.
- Section 5: a loader pattern. The footer loader calls `waitForToolsUntil()` where it exists and hands the promise's resolver to the tools file, which settles it once every registration has settled; the script's load or error event settles it if the tools file never takes it over.
- Section 8: how to test the readiness signal before a browser has it (stand-in pages in `node:vm`, then real Chrome with a stand-in `document.modelContext`). Section 9: a release-checklist line for it.
- Rules 18 and 19, a form embedded from another service (a CRM's form in a frame):
  - Before a tool opens another page, read that page (one GET, DOMParser) and say in the answer whether its form can be filled. If the page cannot be read, say an embedded form would have to be filled in by the user.
  - Read every address attribute of a frame: lazy-loading plugins set `src="about:blank"` and keep the real address in `data-lazy-src`.
  - Tools now register before the page is fully read, so look again for the form while the page is loading (up to 10 s), and for up to 3 s more while an embedded form's frame is on the page but hidden: one embed script moves its frame into a new box that stays hidden for about half a second after the page loads.
- Sources: Chrome's "Signal tool readiness" page and issue #328.

## 2026.11.27

- Build guide, section 7: how to get the origin-trial tokens. Links to the Chrome and Edge WebMCP trial registration pages, the sign-in each asks for (Google account for Chrome, GitHub for Edge), the `origin-trial` meta tag and the `Origin-Trial` response header, and how Chrome renewals work. Edge's trial page lists 29 March 2027 as its expiry date. Checked against Chrome's and Microsoft's own pages on 26 Nov 2026; the three pages are now in Sources.
- SKILL.md: the section 7 row now says it covers getting the tokens.

## 2026.11.26

The skill is now about WebMCP only.

- The general agent-readiness material moved to its own skill, [agent-readiness](https://github.com/Pacamaraprogress/agent-readiness), where it was rewritten and checked again on 26 November 2026: robots.txt for AI bots, Content Signals, llms.txt, Markdown for agents, AGENTS.md, MCP Server Cards, AI Catalog, API Catalog, the audit checklist and the file templates. These 14 files left this repo (git history keeps them):
  - `assets/checklists/audit-checklist.md`
  - `assets/templates/`: `AGENTS.md`, `agent-skills-index.json`, `ai-catalog.json`, `api-catalog.json`, `llms.txt`, `mcp-server-card.json`, `robots.txt`
  - `references/`: `adoption-stats.md`, `agents-md.md`, `bot-access-control.md`, `content-accessibility.md`, `discoverability.md`, `protocol-discovery.md`
- `SKILL.md` rewritten for WebMCP: which guide section answers which request, the order of work, the browser list and the official sources.
- Build guide:
  - New note on spec PR #373, `waitForToolsUntil()` (merged 24 Nov 2026): what it does, and how to use it once a browser ships it.
  - The two links to `protocol-discovery.md` now point to the agent-readiness skill, and the opening says when tools are worth building.
- README: "What's inside" lists the two files, and the "smaller reference" paragraph is replaced by a link to agent-readiness. The "seo" keyword is gone from the plugin files.

## 2026.11.25

Fixes from an independent review. Factual corrections were checked against their sources; the wording changes are judgement calls.

- Correction to the 2026.11.24 notes below: the Chrome 160 `Tool` interface is *expected* to reach Stable on 5 January 2027, not certain.

- `assets/templates/robots.txt`: the named AI-bot groups are gone. Each had its own `Allow: /`, and a crawler uses only the group that names it (RFC 9309), so those bots skipped the blocked paths. The comments now explain the rule and show how to opt a bot out or give it its own group safely.
- Content Signals now use the official syntax, `yes`/`no` separated by commas (`ai-train=no, search=yes, ai-input=no`), in the template, `bot-access-control.md` and `discoverability.md`.
- Build guide:
  - Continuations need the same **origin**, not only the same site.
  - Local testing uses `chrome://flags/#enable-webmcp-testing` (Chrome docs); `--enable-features=WebMCP` stays for automated tests.
  - The Chrome 160 `Tool` interface is "expected" in Stable on 5 January 2027.
  - The Brave Leo line links spec PR #383 and no longer says "first".
  - `document.modelContext` is the only entry point the spec defines.
  - Tool hints are signals, not guarantees.
  - Each manual redirect hop goes through `wp_safe_remote_get` again.
  - Some examples are more generic: no brand or hosting names, no exact plugin versions or speed scores, and one example uses neutral numbers.
- README:
  - ChatGPT Desktop and Meta Ray-Ban Display rows from the implementation status page.
  - Testing flag and Chrome 160 wording.
  - "Weekly updates planned".
- Dead links replaced: OpenAI Codex AGENTS.md, the Linux Foundation AAIF press release, the Cursor rules page. The MCP Server Card `$schema` line is removed from the template and the example until the official schema address is live.
- `SKILL.md`: a WebMCP mode comes first, and the description leads with WebMCP.
- Version numbers no longer use a hyphen suffix (a suffix reads as a pre-release in semver).

## 2026.11.24-2

- The build guide's source list now starts with the two official WebMCP sources it was missing: the [specification](https://webmachinelearning.github.io/webmcp/) and the [official polyfill repo](https://github.com/w3c-oss/webmcp-polyfill) (`@w3c/webmcp-polyfill` 0.2.0, for test pages only).

## 2026.11.24

First public release.

- WebMCP build guide: field notes from seven builds (six for WordPress, one for Next.js; October and November 2026). It covers tool design rules, the three tool hints, `outputSchema` (with an error branch that matches it too), never throwing errors, reading answers from the site's own content, the WordPress traps, a security pass, tool use in GA4, the origin-trial token, the testing ladder, the release checklist and working with the site owner.
- Status as of November 2026:
  - The Chrome 160 `Tool` interface, which reaches Stable on 5 January 2027.
  - Brave Leo uses WebMCP tools by default from Brave 1.102.2, which Brave expects in January 2027.
  - The W3C `@w3c/webmcp-polyfill` (0.2.0): use it for testing only, never on a live site.
- Also included: a smaller reference on making a site readable for AI agents in general (robots.txt for AI bots, llms.txt, AGENTS.md, Content Signals, Markdown content negotiation, MCP Server Card, AI Catalog, API Catalog).
