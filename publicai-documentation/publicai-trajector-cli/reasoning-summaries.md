# Reasoning summaries

Reasoning summaries are required for the sessions you contribute. Leaving them off may affect your rewards, and a session without them may be rejected.

This page is the rule. It says what we look for, and how to turn summaries on for each way you run Claude Code. The dashboard, the upload service's messages and `trajector enable` link here.

The short version:

> **Turn reasoning summaries on before you start a session — in a terminal with `showThinkingSummaries`, in the desktop app with the Thinking transcript view, with `--thinking-display summarized` for `claude -p`, and with `thinking.display: "summarized"` in the Agent SDK.**

***

### What reasoning summaries are

Before it answers, the model reasons. Since v2.1.89, Claude Code no longer returns that reasoning as readable text by default: what comes back is empty, apart from an occasional one-line progress note. Turning summaries on makes Claude Code return a summary of the reasoning instead, and that text is what makes a session worth something to the buyer of the data.

Turning them on does not change your token usage.

### The rule

We look for sessions whose reasoning can be read.

* **Keep summaries on for the whole session**, from your first message. Turning them on halfway may not be enough for that session, so start a new one.
* **Subagents that write no summaries are not a problem.** Whether a subagent's model writes them is not something you control.
* **This applies to every way of running Claude Code.** If your setup can't produce summaries, record with Claude Code in a terminal instead.

***

### Turn them on

#### Claude Code in a terminal

The switch is Claude Code's `showThinkingSummaries` setting. Either:

* **Run `trajector enable` in the project and answer yes** when it asks about `showThinkingSummaries`. Add `--no-proxy` and `--no-earlier` if the project uses them. This turns the setting on for that project only, in the project's local Claude Code settings, and `trajector disable` puts it back.
* **Or set it yourself for every project**, in your user settings file `~/.claude/settings.json`:

  ```json
  {
    "showThinkingSummaries": true
  }
  ```

  trajector never writes this file. It is your change to make and to undo.

Then start a new session.

#### Claude desktop app

The desktop app does not use `showThinkingSummaries`. Its switch is the **transcript view**: summaries are produced while a session's view is **Thinking** or **Verbose**.

* **For every new session:** Settings → **Default transcript view** → **Thinking**.
* **For one session:** press **Ctrl+O**, or pick **Transcript view** from the session's menu, and choose **Thinking** before your first message. The app confirms with _"Thinking summaries will appear from the next response."_

What it costs you, honestly:

* The Thinking view shows the summaries in the transcript, so the transcript gets longer.
* Switching a session back to **Normal** stops the summaries about three minutes later. Responses from then on have none, which may affect the session's rewards.

**If you also use Claude Code in a terminal**, keep `showThinkingSummaries` on there. Whether it is set for a project or in `~/.claude/settings.json`, it does not get in the way of the desktop app's Thinking view.

**If the Thinking view shows no summaries**, the desktop app has not made them available to your account, and its sessions cannot have them. Record the sessions you contribute with Claude Code in a terminal instead.

#### `claude -p` and the Agent SDK

Neither reads `showThinkingSummaries`. Ask for summaries on each run:

```sh
claude -p "your prompt" --thinking-display summarized
```

In the Agent SDK, set `display` in the `thinking` option:

```ts
query({
  prompt: "your prompt",
  options: { thinking: { type: "adaptive", display: "summarized" } },
});
```

#### VS Code extension

The extension takes `showThinkingSummaries` only from your user settings file, `~/.claude/settings.json`. The project setting that `trajector enable` writes is not enough on its own. Put this in `~/.claude/settings.json`:

```json
{
  "showThinkingSummaries": true
}
```

If the file already has other settings, add only the `"showThinkingSummaries": true` line inside its outer braces. The setting then applies to every project, and the extension shows the summaries in the conversation.

Then start a new session in the extension.

#### Anywhere else

We haven't checked how other ways of running Claude Code, such as other IDE extensions or remote sessions, turn summaries on. Run one session, then look at My data: if it shows no summaries, record with Claude Code in a terminal instead.

***

### Check that it worked

* **Your dashboard's My data page is the check that counts.** It shows how many of your sessions in the last seven days had reasoning summaries, grouped by how you ran Claude Code, and marks each session. It is the best check that your setup works.
* **`trajector status`** in the project gives a rough local count, subagents included:

  ```
    12 of 40 assistant lines carry no reasoning.
  ```

* **In the session itself**, when most of its reasoning carries no text, trajector tells you at most once a day per project, with the next step for the way you ran it. For example:

  ```
  trajector: no reasoning summaries in this session; run trajector enable, then start a new session
  ```

  It never blocks you.

### When this takes effect

This applies to sessions first uploaded on or after Oct 17, 2026. Rewards already credited are not touched. See [Rewards](rewards.md) for the other rules.
