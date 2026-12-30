<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="claude-plugins icon"></p>

<div align="center">

# Claude plugins

**Four small Claude Code plugins that make a session cheaper to run and easier to read.**

<p><a href="#install"><img src="https://img.shields.io/badge/install-%2Fplugin_marketplace_add-d97757-2b6cb0" alt="Install from the plugin marketplace"></a></p>

<p>
  <a href="#how-it-works">How it works</a> ·
  <a href="#plugins">Plugins</a> ·
  <a href="#install">Install</a> ·
  <a href="#what-youll-see">What you'll see</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#credits">Credits</a>
</p>

</div>

Built on [Claude Code](https://code.claude.com). Each plugin works alone. `model-router-slim` is forked from [claude-code-templates](https://github.com/davila7/claude-code-templates); `cache-tax-slim` is slimmed from cache-tax by Karan Bansal (MIT).

## How it works

1. Add the `gambeta-plugins` marketplace to Claude Code.
2. Install the plugins you want.
3. Reload. They hook into the session: routing each prompt, drawing limit bars and keeping the prompt cache warm.

## Plugins

| Plugin | What it does |
|---|---|
| [`model-router-slim`](#model-router-slim) | Picks the model and reasoning effort for every prompt with TypeSafe's Jev |
| [`usage-mode`](#usage-mode) | Shows the context window and the 5-hour and weekly limits as bars under the prompt |
| [`cache-tax-slim`](#cache-tax-slim) | Keeps the one-hour prompt cache warm, warns before a cold send, and draws a status band above the prompt |
| [`lunch-warm`](#lunch-warm) | Turns on `/keepwarm` until midnight Amsterdam once a day (needs `cache-tax-slim`) |

## Install

You need Claude Code 2.1.287 or newer. On an older version, start it with `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude`.

1. Add the marketplace:

   ```
   /plugin marketplace add GambetaClub/claude-plugins
   ```

2. Install the plugins you want:

   ```
   /plugin install model-router-slim@gambeta-plugins
   /plugin install usage-mode@gambeta-plugins
   /plugin install cache-tax-slim@gambeta-plugins
   /plugin install lunch-warm@gambeta-plugins
   ```

3. Run `/reload-plugins`.

Or all at once from a shell:

```sh
claude plugin marketplace add GambetaClub/claude-plugins
for p in model-router-slim usage-mode cache-tax-slim lunch-warm; do
  claude plugin install "$p@gambeta-plugins"
done
```

To update later: `/plugin marketplace update gambeta-plugins`, then `/reload-plugins`.

To run a plugin straight from a clone, point Claude Code at its folder:

```sh
git clone https://github.com/GambetaClub/claude-plugins
claude --plugin-dir ./claude-plugins/mods/usage-mode
```

## What you'll see

```
router on · sonnet 5.6 · medium     cache warm     main [-]      <- cache-tax-slim band
ctx ━━━━━━────  9% · 5h ━━──── 18% · week ━━━━━━━━ 80%          <- usage-mode
```

The band's `router on · …` label only appears with `model-router-slim` installed: it reads the state that mod publishes. Without it the band shows the cache and the branch.

## model-router-slim

Picks the model and reasoning effort for every prompt. It asks [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev), TypeSafe's small decision model, how hard the task is, then sends the turn to the model that fits.

Forked from `jev-model-router` in [claude-code-templates](https://github.com/davila7/claude-code-templates).

| Tier | Model | For |
|---|---|---|
| `fast` | Haiku 5.5 | Very easy scanning: list files, one search, read a file, fetch a page |
| `balanced` | Sonnet 5.6 | Scanning across files, browsing, summarizing, very easy edits |
| `deep` | Opus 5.6 | The rest: features, debugging, refactors, review, orchestration |
| `superDeep` | Fable 5.2 | Security, anything that could lose data, production migrations |

- It sets the effort for each prompt and each subagent: Haiku `low`, Sonnet and Opus `low` when easy and `medium` otherwise, Fable `medium`. Never `high`.
- It picks the main model on the first turn and keeps it until `/clear` or a compaction. Switching models mid-chat would throw away the prompt cache.
- Each subagent gets its own model. Subagents start fresh, so a different model costs nothing there.
- When a prompt has nothing to do with the current chat, the mod holds it back and suggests a new session, with a ready-to-paste `claude --model … '<prompt>'` command. Send the prompt again to run it in the current chat.
- A task that would change production, move money or destroy data gets `superDeep`.

`/model` and the model's own answer keep naming your session model, because the mod changes each request, not the setting. To see which model really answered:

```sh
jq -r 'select(.type=="assistant") | .message.model' ~/.claude/projects/<project>/<session>.jsonl | uniq -c
```

### Setup

Add this to `~/.claude/settings.json` (user settings, not project settings). The key is `<plugin>@<marketplace>`:

```json
{
  "pluginConfigs": {
    "model-router-slim@gambeta-plugins": {
      "options": { "typesafeApiKey": "…", "timeoutMs": 2000 }
    }
  }
}
```

With no key, the mod falls back to Claude Code's built-in classifier (Haiku). It works, but the classifier only sees the tier names, gives no confidence score, never moves you to a smaller model, and can't do the new-task check.

### Options

| Option | Default | What it does |
|---|---|---|
| `typesafeApiKey` / `gatewayApiKey` | none | Jev through TypeSafe (preferred, gives confidence) or the Vercel AI Gateway |
| `provider` | `auto` | `auto` picks TypeSafe when its key is set, then the Gateway, then the built-in classifier |
| `fastModel`, `balancedModel`, `deepModel`, `superDeepModel` | `haiku`, `sonnet`, `opus`, `fable` | Alias or full model id per tier |
| `routeMainModel` | `true` | Pick the main chat's model from its first prompt |
| `routeMainEffort` | `true` | Pick the main chat's effort |
| `routeSubagentModel` | `true` | Pick each subagent's model |
| `minUpgradeConfidence` / `minDowngradeConfidence` | `0.3` / `0.6` | How sure Jev must be to move up or down |
| `timeoutMs` | `800` | Wait limit per classification; `2000` avoids timeouts on the first call |
| `logDecisions` | `true` | Show the log lines below |
| `typesafeBaseUrl`, `typesafeModel`, `gatewayBaseUrl`, `gatewayModel` | empty | Override the backend endpoints and decision models |

With logging on you get lines like:

```
[Jev Model Router] jev: tier fast (0.99) · effort 0.0 → low (1.00) · risky 0.07 · 396ms
[Jev Model Router] main loop → claude-haiku-5-5, effort low: fast (confidence 0.99)
```

The mod adds no row under the prompt. It publishes whether it is on or off as `$.state` `model-router-slim.off`, and the model and effort it last sent as `model-router-slim.sent`, so another mod (like `cache-tax-slim`) can show them.

### Privacy

With a key set, your prompt goes to TypeSafe or Vercel, along with up to five earlier prompts (500 characters each) for the new-task check. For subagents it sends their prompt, description and type. With no key, nothing goes anywhere except Anthropic.

### Tests

```sh
cd mods/model-router-slim
claude plugin test .
node eval/eval.ts
```

`eval/eval.ts` checks the first-prompt pick and the no-switch rule: real Jev calls through the hook, plus an audit of your past sessions. It needs Node 22.6 or newer.

## usage-mode

Three bars next to the session mode under the prompt, refreshed after every turn and after a compaction:

- `ctx`: the context window, split by category (used, free and so on) in the engine's own colours.
- `5h`: the 5-hour rate limit. The label turns into the time left until it resets (`42m`, `3.1h`).
- `week`: the weekly limit, the same way. A spend limit shows as `spend` when your plan has one.

The percentage is green under 60%, yellow from 60%, and red and bold from 85%. There are no options and it makes no network calls: the numbers come from the session itself.

## cache-tax-slim

Anthropic's prompt cache lives one hour. Step away for longer and the next message re-reads and re-writes the whole conversation at full price. This mod keeps that from surprising you.

- **Keep warm.** `/keepwarm` sends a tiny ping before the cache expires, for 6 hours by default. `/keepwarm 90m` sets a window, `/keepwarm always` never stops, `/keepwarm off` stops, `/keepwarm status` shows where it is. Warming uses model requests and costs tokens: read the price it shows before you leave it on.
- **Cold-send guard.** When the cache has gone cold and the conversation is large, the first send is dropped once with the estimated rewrite price; send again to go ahead. `/cache-tax guard warn` only shows the price instead, `/cache-tax guard refuse` goes back to stopping once. Messages from the agent board always go through with the price shown, because nobody is there to send them again.
- **Status.** `/cache-tax` prints the cache state, the cold price and this session's cold writes.
- **Band above the prompt.** Shows the cache state (`cache warm`), the git worktree (`main`, or the worktree name), and the router's model and effort when `model-router-slim` is installed.

Slimmed from cache-tax by Karan Bansal, MIT: his `LICENSE` is kept in `mods/cache-tax-slim/`. Prices are list prices as of September 2026 and sit in `PRICES` in `hooks/register.ts`.

If the original hook form (`cache-tax@claude-code-hooks`) is also installed, a cold send is guarded twice. Uninstall one, or set `/cache-tax guard warn` here.

## lunch-warm

Once a day, the first session that opens arms `/keepwarm` until midnight Amsterdam time, so the cache stays warm through lunch and meetings. Needs `cache-tax-slim`, which owns `/keepwarm`.

## Privacy

- `model-router-slim` sends prompts to TypeSafe or Vercel when you set a key. Details in [its privacy section](#model-router-slim).
- `usage-mode` makes no network calls.
- `cache-tax-slim` warms the cache with model requests to your own session.

## Credits

- `jev-model-router` from [claude-code-templates](https://github.com/davila7/claude-code-templates).
- cache-tax by Karan Bansal, MIT: see [`mods/cache-tax-slim/LICENSE`](mods/cache-tax-slim/LICENSE).
- [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) by TypeSafe.

## Layout

```
.claude-plugin/marketplace.json   the marketplace (gambeta-plugins): lists the four plugins
mods/model-router-slim/           model-router-slim
mods/usage-mode/                  usage-mode
mods/cache-tax-slim/              cache-tax-slim
mods/lunch-warm/                  lunch-warm
```

MIT licensed, see [LICENSE](LICENSE).
