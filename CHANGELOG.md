# Changelog

## 1.1.0 — 2026-12-29

- Your agent can now send public web pages to a mumo panel. Give it a link, and the models read the page's text.
- Your agent can now send images to a mumo panel, so you can ask for feedback on a design or a screenshot.
- 3-model panels no longer require selecting the models (Premium-only).
- Answers that failed usually aren't charged, and the instructions now say so.

## 1.0.1 — 2026-12-26

Clearer instructions for reading the models' reactions and writing prompts.

- The guide to reactions matches what the tools now print: one list, starting with claims that changed a model's view. A changed view can be a narrower claim, not only a reversal.
- When you're diagnosing a problem, the agent is asked to keep what it observed separate from its own theory, so the models judge the evidence.
- In follow-ups, the agent names which models agreed, and on what.
- If a model's safety system declines a request, the agent tells you and does not retry it, rephrase it or send it to another model.
- The skill now says that what the agent sends goes to mumo and to the outside providers that serve the models.
- Recovering a lost session is shorter in the skill, with the steps in `references/operating-notes.md`.
- A standing instruction such as "run a panel without asking" counts as approval to start.

## 1.0.0 — 2026-12-22

Reasoning levels, and clearer instructions for follow-ups and multi-model questions.

- Each model's default reasoning level is now shown in `list_models`, and mumo Premium users can ask for more or less reasoning, for each model. A choice stays in effect for later rounds until you change it.
- Instructions clarified to reinforce existing behavior:
  - When you want the same model or panel to look again at the same work, the agent is more likely to continue the existing session than start a new one.
  - When you want two or three models to answer the same question, the agent is more likely to create one deliberation than to send separate single-model requests.
  - The agent is more likely to skip mumo for repetitive per-edit or per-item checks.

## 0.12.0 — 2026-12-18

Send the work itself, and keep revisions in one session.

- New skill section, "Send the material being reviewed": the agent puts the question in `prompt` and the actual diff, code, output or document in `reference`, not its own summary of it.
- A follow-up round can carry new or changed material in `reference`, so a review of a revision stays in the same session with the same models. This needs mumo MCP server 1.7.0; until the tool offers the field, the agent pastes the material into `prompt`.
- The agent runs a follow-up round without asking only when you have approved that for mumo. Otherwise it offers one and waits, as before.
- The agent passes the same `application` to `list_models` as to a new round, so the defaults it shows are the ones the round will use.
- The agent leaves `web_search` unset unless you ask for no web search.

## 0.11.0 — 2026-12-05

The agent may offer a panel.

- The skill tells the agent it may offer a panel before building from a plan, when you and it are going in circles, when a design keeps growing, or before a change that is hard to undo. It only offers; a round runs when you say so.
- The skill also answers to "going in circles", "fresh eyes", "what are we missing" and "what should we cut".
- The skill says to run a panel when a decision would benefit from multiple perspectives, and lists a design that keeps growing as a case.
- A region refusal is relayed as written, without a retry.
- Written for the Claude app as well as Claude Code: the skill's sign-in help covers both, and sessions started from the Claude app are labelled "Claude".
- The manifest declares a documentation link and the Terms of Service.
- README rewritten: requirements, "Your data", "Run your first panel", and "Using the panel" with the four lines to say mid-work.

## 0.10.0 — 2026-12-02

The agent reads each round itself.

- The skill no longer tells the agent to hand the wait for a round to a subagent. The agent you are working with calls `wait_for_round` and reads the round: the models' reactions first, then the answers where they matter.
- The skill now covers asking a single model as well as running a panel. Its description and "When to use" section say when each fits.
- The skill no longer says a round's web link opens on its reactions. The link opens a panel round on its Takeaway card.
- New listing description: "A frontier panel for your Claude agent. GPT, Gemini & more respond to Claude and react to each other, so you can see where they agree and diverge. US & Canada only."

## 0.9.2 — 2026-11-24

Skill notes for mumo MCP server 1.6.0.

- A failed model's line now shows its error code and a short sentence saying what happened, and a response that did not finish normally shows a short state. The skill's notes describe the new lines.
- A compact re-read shows the model and how it ended, without token counts.
- A result that begins `Error: internal_error` means mumo itself failed. The skill tells the agent to say so and not to change the arguments.
- A round's web link appears once, in the header.

## 0.9.1 — 2026-11-21

Changes for Anthropic's plugin directory. No change to the tools or the skill's guidance.

- The skill no longer pre-approves the mumo tools. Claude Code asks before the first use of each tool; choose "always allow" to stop the prompts.
- The plugin has an icon and declares its privacy policy (`privacyPolicyUrl`). The README links the privacy policy and terms.
- Older changelog entries no longer spell out an environment variable name for the key.

## 0.9.0 — 2026-11-21

Coordinated client release rendered from the mumo-mcp 0.9.0 baseline. It goes with mumo MCP server 1.4.0.

- `wait_for_round` results are text only. The second line is `Action: <value>`, with the same five values as before, and the skill now tells the agent to branch on that line. The third line names the session and round. Under the header, each model that failed, was cut off, hit a cap or was cut short by its provider gets an `Issue:` line.
- New section, "Hand the wait to a subagent". Where the client supports subagents, the agent creates the round itself and has a subagent on the same model wait and read. The subagent hands back the round without the full answers, the points no model reacted to, and a short note on tone. It hands back only a finished round, and says so when it could not read the whole result.
- Refusals start with `Error: <code>`.
- `references/operating-notes.md` and `references/synthesis.md` updated to match.
- Setup text: for a delegated wait, a subagent may need to load the mumo tool with ToolSearch before calling it.

## 0.8.1 — 2026-11-21

- The plugin now connects with a browser sign-in. It no longer asks for an API key at install. After installing or updating, run `/mcp`, select `mumo`, choose **Authenticate**, and allow access in the browser.
- The bundled MCP server address is now `https://mumo.chat/api/mcp/oauth`. The tools, billing and limits are the same.
- If you are updating from an earlier version, sign in once. The API key you entered before is no longer used by the plugin and stays valid on your account until you revoke it.
- To keep using an API key (CI, unattended agents), add the key server directly with `claude mcp add`; the README has the command.
- `SKILL.md` setup text and the README updated to match.

## 0.8.0 — 2026-11-20

Coordinated client release rendered from the mumo-mcp 0.8.0 baseline.

- The skill says "reactions" where it said "claim map", and calls the moderator's quote-plus-type items "your reactions". The `append_round` parameter is still `snippets`, and the `claim_map` field keeps its name.
- Reading the reactions: the read tools print reacted-to claims in four groups. Contested (a model challenged it), Open (a model wants it explored), Pivotal (a model called it central, or it changed a model's frame) and Kept (a model kept it). Agreement between models is not verification.
- The loop: summarize each round for the user and agree before running another. `append_round` needs a `prompt`. Wait with both the `session_id` and the `round_id`, and reuse the returned `round_id` after a timeout. An identical `append_round` call within 24 hours returns the first acknowledgement, so reword the prompt to retry a failed round.
- A family name (`"claude"`, `"gpt"`, `"gemini"`) works as a model. `list_models` is sorted by what your plan can run.
- Request a Takeaway only when the user asks for one.
- `detail: "compact"` on `wait_for_round` and `get_session` shortens long sessions.
- Reference files renamed: `references/claim-maps.md` is now `references/reading-reactions.md`, and `references/snippets.md` is now `references/writing-reactions.md`. The Confidence scores section is removed, because the tools do not print those fields.
- README updated to match.

## 0.7.0 — 2026-11-19

Coordinated client release rendered from the mumo-mcp 0.7.0 baseline.

- New tool: `ask_a_model` puts a question to one model of your choice and returns one answer, with no cross-model reactions or claim map. `SKILL.md` has a new section on when to use it and when to use `create_deliberation` instead.
- `allowed-tools` gains `mcp__plugin_mumo_mumo__ask_a_model`, so asking one model does not trip a permission prompt.
- `SKILL.md` now tells the agent to surface each round's `web_url`. `claim_map_url` still works and carries the same value.
- `server.json` 0.4.0: tool list includes `ask_a_model`.
- README tool list updated.

## 0.6.0 — 2026-09-08

Coordinated client release rendered from the mumo-mcp 0.6.0 baseline.

- `SKILL.md`: `share_session` documented in the tools table; `wait_for_round` taught in its one-id form (`session_id` alone resolves to the round in flight; `round_id` only for an earlier round); intro names the current model families and the typed cross-model reactions.
- `allowed-tools` gains `mcp__plugin_mumo_mumo__share_session` — sharing no longer trips a permission prompt mid-deliberation.
- `server.json` 0.3.0: tool list includes `share_session`.
- `references/operating-notes.md` re-synced with the baseline.
- README tool list and intro updated.

## 0.5.0 — 2026-07-04

Reaction-visibility model + per-round Takeaway.

- New "Reactions are in the ledger, responses are on the record" section: participants never see each other's reactions — each model weaves its own prior reactions into its next response, and the claim map is the moderator's privileged preview. Moderator snippets are the one path that puts ledger content directly in front of the panel.
- Pacing note in "When to continue": positions develop across rounds — a reaction gets woven into the next round's prose, which draws reactions of its own a round later.
- Takeaway: `takeaway: true` (create + append) generates `round_takeaway` (`bottom_line` + `items[]`), the per-round summary. New `references/takeaway.md` (replaces `references/recap.md`).

## 0.4.0 — 2026-06-19

Skill triggering + prompt-voice updates.

- Triggering: dropped the "contested" gate — the description now leads with pre-implementation review (esp. anything touching auth, security, tokens, payments, data exposure, or migrations), not "contested decisions only."
- `when_to_use` rewritten to match — review-before-implementation framing with the same high-stakes domains.
- Skip rule now keys on "no ambiguity over the correctness of your approach" (was "tasks where the user has already specified exactly what to build").
- Author-bias counter (When to use): if you authored the plan or code under review, that's a reason FOR a panel — the author is the worst-positioned reviewer of their own work.
- New "Prompt voice" section: write the prompt first-person as the operator, not "You are X" case-study framing.
- Surface `claim_map_url` after each round so the user can open the claim map directly.

## 0.3.1 — 2026-05-22

README update.

## 0.3.0 — 2026-05-22

New home and substantial skill content updates. The plugin moves to `mumo-chat/mumo-claude` and the bundled `SKILL.md` picks up the recap capabilities + long-kernel guidance that landed in the canonical mumo skill since 0.2.2.

- **Repo migration.** `plugin.json` and `marketplace.json` `repository` fields now point at `mumo-chat/mumo-claude`. Existing installs continue to work; new installs resolve against the new repo.
- **Recap capabilities** in `SKILL.md` — new opt-in `recap_round` (per-round LLM-curated summary, accepted on `create_deliberation` AND `append_round`) and `recap_session` (session-level synthesis, `append_round` only, cascade-backfills round recaps on prior rounds). New `references/recap.md` covers the mechanics, cost behavior, and cascade rule.
- **`recommended_client_action` 5-value branching table** in the basic loop — agents now branch on the structured 5-value enum (`proceed_with_complete_result` / `proceed_with_partial_result` / `poll_again` / `retry` / `abandon`) the server emits, rather than parsing prose.
- **New long-kernel sections** — `Verifying the call actually fired` (recover when an autonomous loop fabricates a tool-call result), `Recovery: lost session context` (when the agent loses session/round IDs mid-conversation), `Reading the claim map` (CORE / KEEP / EXPLORE / CHALLENGE / SHIFT semantics), `Deliberation is advisory` (decision belongs to agent + user, not the panel).
- **`After each round` restructured** as a workflow choice — recap vs prose synthesis path depending on whether `recap_round` was set on the call.
- **`references/` renamed from `reference/`** (plural) so the directory name matches the link targets in `SKILL.md` body.
- **`operating-notes.md`** picks up two new sections: `/progress` for diagnostic polling (ETag-based no-change semantics, per-model partial-round forensics) and `Platform meta in edge cases` (when model-comparative observations or budget context are problem context vs platform meta).

No runtime/API changes. The MCP server, seven tools, and `userConfig` API-key flow are identical to 0.2.2.

## 0.2.2 — 2026-05-05

Removed `agents/mumo-moderator.md`. The agent positioned itself as the moderator role, but moderation is exactly what should stay with the primary agent — it owns the conversational context, the user's intent, and the cross-round steering decisions. A subagent that ran a "complete brief" panel was a thin operational helper at best, and the framing risked the primary agent over-delegating.

- `agents/` directory removed.
- README updated to drop the moderator subagent line.

## 0.2.1 — 2026-05-04

Plugin architecture — mumo now installs and behaves like a native Claude Code capability.

- **API key via keychain**: `userConfig` with `sensitive: true` prompts for the key at install time and stores it in the system keychain. No more exporting the key in your shell.
- **No permission prompts**: `allowed-tools` in SKILL.md pre-approves all seven MCP tools. Deliberations run without interruption.
- **Moderator agent**: `agents/mumo-moderator.md` — a dedicated subagent with tool restrictions, high effort, and the mumo skill preloaded. Can run deliberations in an isolated context.
- **Auto-triggering**: `when_to_use` frontmatter gives Claude richer context for deciding when to reach for mumo without being asked.
- **Inline invocation**: `argument-hint` enables passing a question directly when invoking the skill.

## 0.2.0 — 2026-05-04

Architecture rewrite. SKILL.md becomes a lean kernel; detailed guidance moves to on-demand files.

- `skills/mumo/SKILL.md` — rewritten as a compact kernel: deliberation loop, snippet-as-attention doctrine, non-forwarding test, continuation/stop rules, playbook index, user-preferences section. Synthesis guidance deferred to reference.
- `skills/mumo/playbooks/` — four cognitive-shape playbooks: `contested-decision`, `design-review`, `uncertainty-expansion`, `red-team`. Loaded at most one per session when the shape clearly fits.
- `skills/mumo/reference/` — five reference docs: `claim-maps`, `snippets`, `model-selection`, `synthesis`, `operating-notes`. Loaded on demand for extended mechanics.
- `plugin.json` bumped to 0.2.0, homepage changed to `/install`.
- `server.json` simplified to tool list + description, bumped to 0.2.0.
- `wait_for_round` added to README tool list (was missing since 0.1.3).

## 0.1.3 — 2026-04-24

- Added `get_credit` as the sixth MCP tool — fetches the caller's wallet: effective balance, per-bucket breakdown (free / subscription / refill with reset timing + rollover cap + subscription status), autorefill state, and FIFO debit order. Mirrors the new `GET /api/credit` REST endpoint. README tool list and SKILL.md tool map updated to reflect the sixth tool.

## 0.1.2 — 2026-04-23

Skill content update, no runtime behavior change. Mirrors the MCP doc demotion shipping on mumo.chat.

- `skills/mumo/SKILL.md` — dropped the promoted "Modes" (autonomous) and "Surfacing to humans" (distill) sections. Both remain valid API inputs but aren't default-path on MCP, so agents no longer see them as suggested surfaces.
- Default workflow opener no longer passes `rounds: 1` — `single_shot` labeling was artificially constraining for agent loops where rounds unfold organically via `append_round`.
- Tool map renamed the `get_session` row from "Inspect state / poll autonomous" to "Read session state."

## 0.1.1 — 2026-04-22

Listing refresh. No runtime behavior change.

- `plugin.json` description rewritten to the value-prop hero: *"Multi-model responses + cross-model reactions. Want more rounds? Context carries automatically. Stop when you have what you need."* Same string in `server.json` to keep the description sources consistent.
- README gains a bolded hero matching the manifest and a "When to use" block before install.
- Model list now explicitly names all seven providers (Claude, GPT, Gemini, Grok, Qwen, GLM, Kimi) instead of "Claude, GPT, Gemini, Grok, Qwen, and more."

## 0.1.0 — 2026-04-21

Initial release.

- `.claude-plugin/plugin.json` manifest for Claude Code + Cowork distribution.
- `.mcp.json` wiring remote streamable-HTTP MCP server at `https://mumo.chat/api/mcp` with an API key from the environment as bearer auth.
- `server.json` metadata for MCP Registry (`registry.modelcontextprotocol.io`) submission.
- `skills/mumo/SKILL.md` — auto-triggering skill.
