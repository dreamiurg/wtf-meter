# WTF meter

[![CI](https://github.com/dreamiurg/wtf-meter/actions/workflows/ci.yml/badge.svg)](https://github.com/dreamiurg/wtf-meter/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![GOOD SESSION vs BAD SESSION: two doors labeled CLAUDE CODE, the bad one surrounded by WTF, KURWA!, SCHEISSE, DUDE WTF, WHY DID YOU DELETE THE TESTS](docs/hero.jpg)

In 2008 Thom Holwerda drew the definitive code quality metric for [OSNews](https://www.osnews.com/story/19557/Fools): two doors marked CODE REVIEW, and the only number that matters is how many WTFs per minute come out from behind them. Robert C. Martin opened *Clean Code* with it.

The code review is a chat with Claude now, and the WTFs are typed. So this is a Claude Code mod that counts them, live, per message: in English, German, Polish, Russian and Ukrainian.

<img src="docs/meter.jpg" alt="A vintage panel meter labeled WTF / MSG, needle slammed into MELTDOWN, with kurwa, wtf and Scheiße floating above it" width="420" align="right">

**What you get**

- Every message where you swore gets stamped: `[WTF +3 · бля]`
- A strip above the prompt tracks the heat, one bar per message
- The status line keeps score: `🔴 Meltdown · 9 WTFs ▲`
- A toast pops when the session changes level
- `/wtf` prints the tally
- Or switch to [swear jar mode](#swear-jar-mode) and let the team see who is paying in
- Or [Bluey mode](#bluey-mode): each stronger swear gets a child-friendly swap, so you can practice before the kids hear it

Works in the Claude Code terminal and the Code tab of the Claude desktop app. Nothing leaves your machine unless you turn on Slack posting, and even then your words don't.

<br clear="right">

## See it

**In the Claude desktop app** (mockup of the Code tab: Claude's windows can't be screen-captured, so this is drawn from the mod's real output):

<img src="docs/screenshots/desk-meter.png" alt="Desktop mockup: each sweary message carries a colored pill like +3 · kurwa, a Meltdown strip with bars sits above the prompt, and the status bar reads 🔴 Meltdown · 5 WTFs ▲" width="760">

**In the terminal** (real session, captured from `claude` and rendered as-is):

<img src="docs/screenshots/meter-term.png" alt="Terminal: each sweary prompt is stamped [WTF +3 · kurwa], the strip above the prompt reads Meltdown with bars and avg 3.00 · rising, and the status line reads 🔴 Meltdown · 5 WTFs ▲" width="760">

## The four stages of a Claude Code session

![CALM, GRUMBLING (dammit), HEATED (WTF?!), MELTDOWN (KURWA!)](docs/levels.jpg)

The level is the average score of your last 4 messages, so one truly bad message can skip a stage.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Calm
  Calm --> Grumbling: avg ≥ 0.6
  Grumbling --> Heated: avg ≥ 1.5
  Heated --> Meltdown: avg ≥ 2.5
  Meltdown --> Heated: avg < 2.5
  Heated --> Grumbling: avg < 1.5
  Grumbling --> Calm: avg < 0.6
```

## Swear jar mode

Inspired by Bud Light's "Swear Jar" ad: the office jar that paid for beer, until everyone started swearing on purpose. Switch `mode` to `jar` and every swear drops coins in, 25¢ per point (`damn` 25¢, `wtf` 50¢, `kurwa` 75¢). The jar never empties and carries over between sessions. Every $20 is a beer run.

<img src="docs/screenshots/desk-jar.png" alt="Desktop mockup in jar mode: messages carry coin pills like 🪙 +$0.75 · kurwa, and the strip shows 🫙 $3.00, a progress bar, $17.00 to a beer run, and a Skip Slack post button" width="760">

<details><summary>Jar mode in the terminal (real session)</summary>

<img src="docs/screenshots/jar-term.png" alt="Terminal jar mode: prompts stamped [jar 🪙 +$1.50 · fucking], strip reads 🫙 $3.75 with a block progress bar and $16.25 to a beer run" width="760">

</details>

### Post to a team Slack channel

If Slack is connected in Claude (the Slack connector or the Slack plugin), the jar can post to a team channel as you:

<img src="docs/screenshots/slack.png" alt="Mockup of a #swear-jar Slack channel: four teammates' posts like +$2.50 in the swear jar, fighting a flaky test, and one that fills a jar and calls a beer run" width="620">

**Your words never reach Slack.** A post is built only from the amount and one topic picked from a fixed list (`a flaky test`, `a deploy`, `CI`, `a merge conflict`, `the AI itself`, …; see [`hooks/jar.ts`](hooks/jar.ts)). A small model picks the topic, and any answer that is not exactly on the list becomes `something`. File names, project names, numbers and your actual message can't get into a post, whatever the model says.

Not every swear posts. Coins drop on each one, but a post is queued only when the session gets **Heated** (roughly two strong swears in your last four messages), and it covers the whole blow-up since you were last calm: the total and up to two topics. After that, nothing new posts until you've calmed down and blown up again.

A queued post shows as a small `↗ queued · 2 min` chip in the jar strip. Press it to see the exact line that will post, with **Post now** and **Skip**. `/wtf skip` also cancels. Skipped coins stay in your jar.

Setup: create the channel, then set two plugin options (`/config` in the terminal, or `~/.claude/settings.json`):

```json
"pluginConfigs": {
  "wtf-meter@wtf-meter": {
    "options": { "mode": "jar", "slackChannel": "swear-jar" }
  }
}
```

Two accounts on one machine (say, personal and work)? Add `"jarOnlyFor": "@company.com"` to keep the jar on the work account and the meter everywhere else, and `"slackOnlyFor": "@company.com"` so only the work account posts. The desktop app tells the mod who is signed in; in the terminal, set `WTF_METER_ACCOUNT_EMAIL` in that account's settings `env`. An account the mod can't identify never posts.

`slackChannel` takes the channel name, optionally followed by its ID (`"swear-jar C0123ABCD"`, the ID from the channel's "Copy link"). Add the ID if the name matches more than one channel. Messages always show the name. No Slack connected: the jar stays local and a toast says so.

## Bluey mode

For cleaning up your language before the kids pick it up. Set `mode` to `bluey`, and each sweary message is drawn as its child-friendly version: you typed `wtf, run the tests`, the chat shows **biscuits**, run the tests, with `you typed: wtf` underneath. In the terminal your message stays as typed, with one line added under it: `[bluey · wtf → biscuits!]`.

| Swear | English | Deutsch | Polski | Українська | Русский |
| --- | --- | --- | --- | --- | --- |
| medium (`wtf`, `verdammt`, `сука`) | biscuits! | Potzblitz! | – | отакої! | ёлки-палки! |
| strong (the f-word, `kurwa`, `Scheiße`, mat) | boogerbeans! | ach du dickes Ei! | o kurka wodna! | ой лишенько! | ёшкин кот! |
| a whole message scoring 6+ | boogerbeans on toast! | ach du grüne Neune! | o matko i córko! | матінко рідна! | батюшки мои! |

Mild words (`damn`, `kurde`, `блин`) stay as they are: they're what parents already say instead. Russian and Ukrainian share the mat roots, so a message reads as Russian only when it has ы, э, ъ or ё.

From your first swap on, the strip counts your clean streak instead of a heat level (status line: `🍪 Clean for 5 · 1 swap`): messages since your last swap, your best run this session, and the last few messages as dots. Break a streak of 5 or more and you get a toast. Bluey mode never posts to Slack.

```json
"pluginConfigs": {
  "wtf-meter@wtf-meter": { "options": { "mode": "bluey" } }
}
```

## Install

Needs a Claude Code build with function-hook mods (early access; built against 2.1.293).

```
/plugin marketplace add dreamiurg/wtf-meter
/plugin install wtf-meter@wtf-meter
```

Or from a shell:

```bash
claude plugin marketplace add dreamiurg/wtf-meter
claude plugin install wtf-meter@wtf-meter
```

Start a new session after installing.

**Get new versions automatically:** `/plugin` → **Marketplaces** → **wtf-meter** → **Enable auto-update**. Claude Code then checks for updates shortly after each session starts. Without it, update by hand with `claude plugin marketplace update wtf-meter && claude plugin update wtf-meter@wtf-meter`.

## Scoring

Every word in [`hooks/lexicon.ts`](hooks/lexicon.ts) has a weight: 1 mild (`damn`, `kurde`, `блин`), 2 medium (`wtf`, `verdammt`, `сука`), 3 strong (the f-word, `kurwa`, `Scheiße`, the Russian and Ukrainian mat roots). Censored spellings that dictation tools produce (`f***`, `п***ц`) count too.

Russian and Ukrainian share most of the mat roots, so they share patterns. Each pattern needs a non-letter before it, because JavaScript's `\b` does not see Cyrillic. That keeps `hello`, `class`, `fickle`, `mister`, `корабля`, `Херсон` and `блины` clean. Known miss: `Ебург`.

Only what you type counts. Background task notifications, scheduled prompts and messages from other agents are skipped.

## Privacy

Meter scores live in the session's own state and go away with it; the jar total is kept in the plugin's local store. The stamps and Bluey swaps change only how your message is drawn: Claude still reads exactly what you typed. Slack posting is off until you set a channel, and a post never contains your words (see [swear jar mode](#swear-jar-mode)). Picking the topic is one small model call through your own Claude Code session.

## Develop

```bash
claude plugin validate .
claude plugin test .
pre-commit install   # blocks secrets and personal data (emails, home paths) on commit
```

Run a session with `claude --plugin-dir .` to load your working copy; saving a file reloads it. Disable the installed copy first (`/plugin disable wtf-meter@wtf-meter`), or every message counts twice. `tsc -p .` works after the first load, which lays the API types into `.claude-plugin/types/`.

Releases are automatic: once CI passes on `main`, any `feat:` or `fix:` commits ship as a new version (Release Please bumps `plugin.json`, tags, and writes the changelog).

## Credits

- Bluey mode's English swaps come from *Bluey* ("Biscuits! Boogerbeans on toast!"), by way of a friend who swears like that now. Not affiliated with the show.
- The idea: Thom Holwerda's [WTFs/minute](https://www.osnews.com/story/19557/Fools) cartoon, OSNews, 2008. The drawings here are new homages generated with an image model, not copies; the prompts are in [docs/image-prompts.md](docs/image-prompts.md).

## License

MIT

---

Made by [@dreamiurg](https://dreamiurg.net) in Seattle. If this saved you some time, you can [buy me a coffee](https://buymeacoffee.com/dreamiurg) or [sponsor me on GitHub](https://github.com/sponsors/dreamiurg).
