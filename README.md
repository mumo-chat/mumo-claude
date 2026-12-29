# mumo — Claude plugin

**A panel of frontier models for Claude.** When your agent is about to make an architecture choice, design tradeoff, or security-sensitive change worth checking across labs, mumo runs a panel of models from other labs in parallel — GPT, Gemini, Grok, DeepSeek, Kimi, and more — and returns each model's full response plus its reactions to the others: what it keeps, challenges, or wants explored in their claims.

## Requirements

- Claude Code, or the Claude desktop or web app.
- A mumo account. Your first sign-in creates one, with free credit each month.
- mumo is available in the United States and Canada, excluding Quebec.

## Your data

Sessions run through this plugin are used only to answer your request. They are not used for Platform Improvement or Dataset Contribution. See the [Privacy Policy](https://mumo.chat/legal/privacy) and the [providers that serve each model](https://mumo.chat/legal/providers).

## Install

### In Claude Code

Add this repo as a marketplace and install from it. This always gives you the current release:

```
/plugin marketplace add mumo-chat/mumo-claude
/plugin install mumo@mumo
```

The plugin connects with a browser sign-in. No API key is needed.

1. In Claude Code, run `/mcp`, select `mumo`, and choose **Authenticate**.
2. Your browser opens to **Connect Claude Code to mumo**. Sign in to mumo if asked, confirm your account, and click **Continue**.
3. On the consent screen, click **Allow access**. The screen shows an address on this computer (`localhost`): that is Claude Code waiting for the sign-in to finish.
4. When the browser says the sign-in succeeded, return to Claude Code.

Claude Code asks before the first use of each mumo tool; choose "always allow" to stop the prompts.

### In the Claude app

Add mumo as a custom connector: open **Plugins**, choose **Add**, add a custom connector, and enter `https://mumo.chat/api/mcp/oauth`. Sign in to mumo in the browser and click **Allow access**. This adds the tools without the plugin's skill.

### Disconnecting

Remove **Claude Code** (or **Claude**, if you connected from the Claude app) under **Settings → API Keys → Connected apps** at [mumo.chat/settings/api-keys](https://mumo.chat/settings/api-keys).

### Run your first panel

Start with a two-model panel. Ask Claude:

> Is there anything we've discussed recently, or in this project, that could benefit from another perspective? Give me a few options, then have GPT and Gemini weigh in on the one I pick.

Pick one, and Claude sends it to both models through mumo. Each answers, then reacts to the other's answer: what it keeps, what it challenges, and what it wants explored. A round usually takes one to two minutes. You get a summary of where they agree and disagree, with a link to the full round on `mumo.chat`.

If nothing comes back, check that mumo shows as connected (in Claude Code, run `/mcp`; in the Claude app, look under **Plugins → Connectors**), then try again.

### Using an API key instead

For CI or an unattended agent, skip the plugin and add the key server directly, with a key from [Settings → API Keys](https://mumo.chat/settings/api-keys) (keys start with `mmo_live_`):

```
claude mcp add --transport http mumo https://mumo.chat/api/mcp \
  --header "Authorization: Bearer mmo_live_..."
```

This adds the tools without the plugin's skill.

### Upgrading from 0.8.0 or earlier

Earlier versions asked for an API key at install. From 0.8.1 the plugin signs in instead, so after updating, sign in once with the steps above. The key you entered is no longer used by the plugin; it stays valid on your account until you revoke it.

## Using the panel

mumo is at its best in the middle of the work, when your agent already holds the plan, the code and what you disagree about. You say one line. Your agent writes the full prompt from that context.

- **You have a plan.** "Before we move forward, share the plan with GPT and Gemini via mumo. Ask them what we're missing."
- **You and your agent disagree.** "We're going in circles. Let's call a mumo panel and ask them to weigh in."
- **A design keeps growing.** "Get fresh eyes on this. Run a mumo panel and ask what we should cut."
- **You want a quick check.** "Use mumo to ask GPT if this approach holds up."

Your agent may also offer a panel at those moments: before building from a plan, when the two of you are going in circles, when a design keeps growing, or before a change that is hard to undo. It only offers; a round runs when you say so.

When you omit a model list, mumo seats a default panel of models from other labs, so you get independent perspectives alongside Claude. The default panel has two models on every plan. To choose your own panel, name the models you want, such as Kimi or Grok; mumo Premium seats up to three. Claude calls `create_deliberation`, then `wait_for_round`, reads the reactions first, summarizes the round with a link to the session on `mumo.chat`, and only appends another round when you agree.

## When to use mumo

**Run a panel** when something would benefit from multiple perspectives:

- Architecture decisions with non-obvious tradeoffs
- Plan or design review before commitment
- Pre-launch pressure tests
- Debugging that is still stuck after repeated attempts
- Adversarial review of a risky diff before commit (auth, payments, migrations)
- Strategy questions with multiple defensible framings

**Ask one model** when a single outside opinion is enough: a question for a specific lab's model, or a second read on a design choice or a stubborn bug.

Skip mumo for factual lookups, routine refactors, formatting, syntax help, or anything where writing a test is cheaper.

## What's in the box

- **`.claude-plugin/plugin.json`** — the plugin manifest, including the mumo MCP server (`https://mumo.chat/api/mcp/oauth`, connected with a browser sign-in). Tools: `create_deliberation`, `ask_a_model`, `wait_for_round`, `append_round`, `create_upload`, `get_session`, `list_sessions`, `list_models`, `share_session`, `get_credit`.
- **`skills/mumo/SKILL.md`** — the skill that teaches Claude how to use mumo: when to offer or run a round, the loop (create → wait → read → summarize → append or stop), how to read reactions, and how to write your own.
- **`skills/mumo/playbooks/`** — playbooks loaded on demand: `contested-decision`, `design-review`, `uncertainty-expansion`, `red-team`.
- **`skills/mumo/references/`** — reference docs: `reading-reactions`, `writing-reactions`, `model-selection`, `synthesis`, `takeaway`, `operating-notes`.

## Links

- Product — https://mumo.chat
- Install guide — https://mumo.chat/install/claude
- MCP reference — https://mumo.chat/docs/mcp
- REST API — https://mumo.chat/docs/api
- Privacy Policy — https://mumo.chat/legal/privacy
- Terms of Service — https://mumo.chat/legal/terms
- Support — support@mumo.chat
- Issues — https://github.com/mumo-chat/mumo-claude/issues

## License

MIT
