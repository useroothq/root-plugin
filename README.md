# Root - Win more deals inside your terminal

**Give Claude, Codex, and any agent one source of truth about your deals, accounts, and activities.**

Root unifies your team's conversations, meetings, and signals into one source of truth your
agents read and act from. Connect Claude, Codex, and any agent so they know every account you sell
to and can do the work around it.

In Claude Code, this repo installs as a plugin with the RevOps skills on top: build the ICP from real
deals, review the pipeline from the evidence, forecast from what buyers said, find why deals are won or
lost, keep the CRM clean and coach reps from their calls. In Codex, Cursor or any other MCP client, you
connect the same tools directly.

**Claude Code**

```bash
/plugin marketplace add useroothq/root-plugin
/plugin install root@root
/root:login
```

**Claude (claude.ai and the desktop app):** in **Customize → Plugins**, find **Root** and install
it, then sign in. The same skills run in chat.

**Codex, Cursor and other agents:** see [Use it with any agent](#use-it-with-any-agent).

## What you can ask

Once you are signed in, you talk to Claude Code the way you would talk to a sharp sales ops person.
You never have to name a skill, because the plugin routes the request to the right one.

- *"Review my pipeline."* reads every open deal against the evidence and says which ones are real.
- *"What will we close this quarter?"* gives the expected number with its range, and the deals that
  carry it.
- *"Why are we losing deals?"* reads what buyers actually said across calls and email.
- *"Which deals are going quiet?"* lists the deals nobody has touched, with what to do about each.
- *"Build our ICP from the deals we won."* writes the ICP from real closed deals into the GTM Brain.
- *"Clean up the CRM."* finds the records that are wrong or missing, and how to fix them.

## Get started in Claude Code

**1. Install the plugin.**

```bash
/plugin marketplace add useroothq/root-plugin
/plugin install root@root
```

**2. Sign in** with your browser. If you are new, this creates your workspace.

```bash
/root:login
```

**3. Set up your workspace in the app.** If you are new, open **Get started** at
[app.useroothq.com](https://app.useroothq.com/?getstarted=1) to connect your CRM, email and meeting
notes and start the backfill. After that, ask for the job you need, like *"review my pipeline"*.

To check it worked, ask *"who am I on Root?"*. Step-by-step help and troubleshooting are in
[INSTALL.md](./INSTALL.md).

## Use it with any agent

Codex, Cursor, Claude Desktop and any other MCP client connect to the same tools and read the
same accounts as Claude Code. First sign in once from your terminal, which creates your workspace if
you are new and saves your key to `~/.root/config.json`:

```bash
npx -y @useroothq/cli login
```

Then add the Root MCP server to your agent. It reads your key from that file, so there is nothing to
paste into the config.

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.root]
command = "npx"
args = ["-y", "@useroothq/mcp"]
env = { ROOT_SURFACE = "plugin" }
```

**Cursor** (`.cursor/mcp.json`), **Claude Desktop** and other clients that use the `mcpServers` JSON
shape

```json
{
  "mcpServers": {
    "root": {
      "command": "npx",
      "args": ["-y", "@useroothq/mcp"],
      "env": { "ROOT_SURFACE": "plugin" }
    }
  }
}
```

**Clients that connect over HTTP** can use the hosted server at `https://mcp.useroothq.com/mcp`
with the header `Authorization: Bearer <your Root API key>`. You can create a key at
[app.useroothq.com/connect/api-keys](https://app.useroothq.com/connect/api-keys).

Running `npx -y @useroothq/cli init` in a project does the sign-in and writes a `.mcp.json` there for
you. The skills and hooks below are built for Claude Code. They are plain markdown, so in any other
agent you can open a skill in `plugins/root/skills/` and give it to your agent as instructions.

## Skills

The plugin ships the RevOps skills, the same ones Root serves to any agent
([useroothq/revops-skills](https://github.com/useroothq/revops-skills)). Each one opens with what it
needs (a CRM, calls, email, the GTM Brain) and checks that first. Each runs when you describe the job,
and you can also call it directly as `/root:<skill>`.

| Skill | What it does |
|---|---|
| `build-icp` | Build the Ideal Customer Profile (ICP) from real data, the won, lost and churned deals, the accounts behind them and what was said on their calls, then put it in the GTM Brain as the ICP every score is measured against, with its segments and personas, and write the evidence as four short documents in your own host. |
| `classify-and-score-accounts` | Score accounts and people against the workspace's ICP and sort them into tiers, or classify them with a decision model of the person's own (a segment, a motion, a priority, "worth a founder call"), each with the reason. |
| `coach-reps-from-calls` | Coach each rep from their own recorded calls over a period, usually the past week. |
| `create-skill` | Create new skills, change and improve existing ones, and test that they work. |
| `forecast` | Forecast the quarter from what buyers said, not from the stage a rep set: Commit, Best case and Pipeline, each deal placed by the evidence, the deals that decide the quarter, and what moved since last week. |
| `gtm-audit` | Run the full GTM audit: every area of the revenue system scored red, yellow or green, a ranked roadmap with effort and owner and one fix per area in full, and a one-page readout drawn as a leadership deck, an interactive view or a written summary. |
| `keep-the-crm-clean` | Scan the open deals and accounts for stale or missing fields, then propose each fix as old value to new value with the quote from a call or email that proves it. |
| `objections` | Help a team see and answer what buyers push back on, from what was actually said on calls and in emails. |
| `pipeline-review` | Review the open pipeline from the evidence: what moved, what slipped, what is at risk and the five deals to work this week, each with the buyer's words or a link behind it. |
| `premeeting-brief` | Prepare a rep for a meeting from what memory holds about the account: who is attending and what each cares about, where the deal stands, what is still open from earlier conversations, the questions worth asking, and the objections they will likely raise with the answer that worked. |
| `quiet-deals` | Find the open deals where the buyer has gone quiet (no reply or meeting in 14 days by default), each with the last real conversation, the buyer's last words and one suggested next step, in a Quiet deals table you write in your own host. |
| `win-loss` | Find the real reason each deal was won or lost, from what was said on calls, in emails and in meeting notes, instead of the CRM dropdown a rep picked on the way out. |

The skills folder is generated from Root's source, so please open issues here but expect the change to
land in Root.

## Where your data lives

- **Root reads your revenue tools.** You connect the CRM, email, calendar and note-taker in the Root
  app; Root matches people across them and keeps each account's record current.
- **The work runs in your agent.** The skills run in Claude Code on your own tokens. Root serves the
  context and the numbers (computed in code), and your agent writes the result where you work: a file,
  an artifact or a canvas.
- **No CRM connected to Root?** Some skills read your CRM through your agent's own connector instead.
  Records and dates only, never notes, emails or transcripts.

## What runs on your machine

The Claude Code plugin installs two things, and neither of them edits your files.

- **The Root MCP server**, hosted at `https://mcp.useroothq.com/mcp`, which gives the agent its Root tools. Nothing runs locally for it.
- **A session-start hook** that tells the agent to use Root for revenue work. It reads one file in
  the plugin and makes no network calls.

Nothing on your machine holds a key: the plugin signs in through the browser.

## Repo layout

```
.claude-plugin/marketplace.json      # makes this repo a plugin marketplace
plugins/root/
  .claude-plugin/plugin.json         # the plugin manifest and MCP server config
  commands/login.md                  # /root:login
  hooks/                             # session-start routing
  skills/<name>/SKILL.md             # one folder per skill, generated from Root
```

## Help

Docs are at [docs.useroothq.com](https://docs.useroothq.com/mcp/introduction), and the product is
at [useroothq.com](https://useroothq.com). If something breaks, open an issue on this repo.

## License

The skills, prompts, hooks and config in this repo are MIT licensed, so you can read, change and
fork them. They call the hosted Root service, which is proprietary and needs an account.
