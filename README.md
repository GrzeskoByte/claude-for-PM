# Claude mode for PM

**Plan sprints. Delegate to agents. Ship in parallel.**

Claude mode for PM turns a Claude Code session into a project manager. Claude stays the **orchestrator**; the work goes to a team of agents. Describe what you want built and the orchestrator (Opus 5.5 by default) breaks it into short tasks, lays them out in sprints on a Gantt timeline, and hands **every task to its own agent and model**: a Claude subagent (Opus, Sonnet, Haiku) or a coding agent already on your computer, such as **Codex, Antigravity, OpenCode, Grok or Pi**. You review the plan, reassign anything in one click, press **Start sprint**, and watch where every sprint stands, live. When the run ends you get one report from the orchestrator, which checks the work and re-plans whatever failed.

<p align="center">
  <img src="assets/intro.gif" alt="Real Claude Code session: Opus plans a sprint and delegates the code to Sonnet, the tests to Codex and the docs to Gemini; the run is tracked live, a failed task is handed to Codex, and Opus reports back" width="960">
</p>

<p align="center"><a href="assets/intro.mp4"><b>▶ Watch it in full quality (MP4, 20 s)</b></a> · real footage from a Claude Code session, sped up</p>

## Why

Big changes are rarely one task. They are a handful of pieces, some of which can happen at the same time, each suited to a different model. Claude mode for PM makes that structure visible and runnable:

- **See the plan before anything runs.** Every task has a concise description, an estimate, a sprint and the tasks it waits for.
- **Put the right model on each task.** Opus for hard reasoning, Sonnet for most implementation, Haiku for quick, mechanical work, or an external agent you already use.
- **Run independent work at the same time.** Tasks start as soon as what they wait for is done; sprints run one after another.
- **Keep one orchestrator in charge.** Reports come back to the session's orchestrator, which checks the work and re-plans what failed.

## How it works

1. **Describe the goal** in the normal prompt box while PM mode is on (`/pm`).
2. **The orchestrator plans it**: short tasks, estimates, sprints, dependencies, and an agent and model for each task.
3. **Review on the timeline**: click any task to open it in a dialog and change its agent, model, estimate, sprint or dependencies; use **Assign all** to hand a whole sprint to one agent and model. New tasks default to **Claude · Sonnet**.
4. **Start sprint**: Claude tasks run as Claude Code subagents, other tasks run headless in their CLI, in parallel where the plan allows.
5. **Reports return** to the orchestrator, which reviews them and plans the next sprint. Failed tasks can get another model and **Retry failed**.

## The panel

| Section | What it holds |
| --- | --- |
| **Project** | The goal and its status, the **orchestrator** picker (Opus 5.5, Sonnet 5.5 or Haiku 5.5), **Agents**, and **Start sprint**, which becomes **Stop** while running and **Retry failed** after failures. |
| **Timeline** | A Jira-style Gantt chart grouped by sprint or by agent, or a **Board** with To do / Running / Done / Failed columns. Bars wear their model's color until they finish, then green, red or grey. |
| **Tasks** | One line per task with its status and an agent and model picker. |
| **Task dialog** | Opens when you click a task: Assignment, Schedule, Description and Result sections, with previous / next task links. The assignment has two selectors: **Agent** (Claude, or any installed CLI) and **Model** (the models that agent lists). Changing the agent resets the model to that agent's default. |
| **Agents** | The agent CLIs found on this computer and their models, sign-in for each (browser, device code or API key), and whether external agents may only edit files or run anything. |

Everything uses the app's own theme colors, so it follows light and dark mode.

## Agents and models

- **Claude Code subagents**: Opus 5.5, Sonnet 5.5, Haiku 5.5, and any subagent type in `~/.claude/agents` or the project's `.claude/agents`.
- **Codex**, **Antigravity**, **OpenCode**, **Grok** and **Pi**: detected automatically when installed, with the models each one lists. Tasks given to them run headless in the current working directory.
- **OpenCode** lists every model in its catalog, from all providers (about 10,000 `provider/model` ids), not only the ones you are signed in to. Models from providers you have not connected yet are marked **(sign in)** in the picker. The connected ones come first.
- **Pi** (`pi`, from `@earendil-works/pi-coding-agent`) lists every provider's models the same way: signed-in providers first, the rest marked **(sign in)**. Models are shown as `provider/model`.
- **Installing Pi**: when Pi is missing, the **Agents** section shows an **Install** button. It runs `mise use -g pi` when [mise](https://mise.jdx.dev) is installed, and `npm install -g @earendil-works/pi-coding-agent` otherwise. The output streams under the agent row.
### Signing in to agents

The **Agents** section of the panel shows each agent's sign-in state and offers the sign-in methods it supports. Claude Code subagents need no sign-in, since they run inside this session.

| Agent | Sign-in methods |
| --- | --- |
| **Claude Code** | None. Subagents use this session's account. |
| **Codex** | **Sign in** runs `codex login` in the browser. Or paste an **OpenAI API key**. |
| **Grok** | **Sign in** runs `grok login --device-auth`: open the link it shows and enter the code, with no terminal needed. |
| **Antigravity** | **Sign in** runs `agy`, which starts its browser sign-in when no session is cached. Or paste a **Gemini API key**, which is saved readable only by you and set as the provider. |
| **OpenCode** | **Sign in** connects ChatGPT with a device code (`opencode auth login openai --method chatgpt-headless`), with no terminal needed. Or enter a **provider** name to connect any other provider; OpenCode's free models work without signing in. |
| **Pi** | Enter a **provider** name and **Sign in** runs `pi auth login <provider> --no-browser` in the pane, which streams the device code or link. API keys are not entered here: run `pi auth login <provider> --api-key` in a terminal, or set the provider's environment variable. Pi's models that need sign-in are marked **(sign in)** until a provider is connected. |
## Commands

| Command | What it does |
| --- | --- |
| `/pm` | Turns PM mode on and opens the panel. |
| `/pm <goal>` | Turns PM mode on and starts planning that goal. |
| `/pm add <task>` | Adds a task to the current sprint (the lowest sprint with unfinished tasks, or the last one). It gets the next free id, the default agent, a 10 minute estimate and no dependencies; the text becomes its title and its full description. If there is no plan yet, it creates one. Refused while a run is in progress. |
| `/pm start` | Starts the run of the current plan, the same as **Start sprint** in the panel, without waiting for it to finish. Replies with a reason when there is no plan, a run is already going, or no task is waiting to run. |
| `/pm agents` | Shows the agents on this computer and their sign-in state. |
| `/pm backlog` | Turns PM mode on, opens the panel on the **Backlog** view and shows every plan kept for this directory (its history): archived plans first, then the current plan. Each plan lists its sprints with done/total counts and its tasks with status, id, title, assignee and estimate. |
| `/pm off` | Turns PM mode off; the plan stays on the board. |
| `/pm clear` | Removes the plan. |

## Install

At the prompt of a terminal session:

```
/plugin install pm-mode --marketplace GrzeskoByte/claude-for-PM
```

From a shell:

```bash
claude plugin install pm-mode --marketplace GrzeskoByte/claude-for-PM
```

In the desktop app, where `/plugin` does not run: click **+** next to the prompt box, then **Plugins**, **Add marketplace** with `GrzeskoByte/claude-for-PM`, then **Add plugin**.

Answer `y` to add the marketplace, then pick the user scope so the mod is on in every session.

## The intro video is real, and its edit is code

The intro is footage of a real Claude Code session in a small demo project: Opus planned the sprint, Sonnet, Codex and Gemini did the work, Gemini's task failed and was handed to Codex, and Opus wrote the report. [`video/record.sh`](video/record.sh) saved the tmux pane with its colors twice a second; [`video/render.js`](video/render.js) redraws those frames cell by cell, cuts and speeds them up, adds captions and highlights, and pipes the frames into ffmpeg. The recordings themselves are not in the repository. To make your own (needs tmux, Node and ffmpeg; the renderer loads Noto Sans, Noto Sans Symbols and JetBrains Mono from `/usr/share/fonts`):

```bash
tmux new-session -d -s pmdemo -x 160 -y 45 claude   # then use /pm in it
video/record.sh pmdemo captures/run1                # touch captures/run1/STOP to finish
cd video && npm install && CAPTURES=../captures/run1 npm run mp4 && CAPTURES=../captures/run1 npm run gif
```

Edit `SEGMENTS` in `render.js` to pick the seconds, views and captions of each beat.

## More by Grzegorz Sierocki

Find all my work at [sierock.com](https://sierock.com/).

- [Equivaleat](https://equivaleat.sierock.com/): find food swaps that fit your allergies and diet
- [Local Transcriber](https://transcript.sierock.com/): record meetings and transcribe them on your own device
- [Git Wiki Integration](https://github.com/GrzeskoByte/obsidian-gitlab-wiki-integration): edit and sync GitLab and GitHub wikis in Obsidian
- [Claude Gambler](https://github.com/GrzeskoByte/claude-casino): a pixel-art slot machine that spins while Claude works
- [Claude Work Visualized](https://github.com/GrzeskoByte/claude-work-visualized): a live, animated map of the files Claude works on
- [OmaGrid](https://github.com/GrzeskoByte/OmaGrid): keyboard-only mouse control for Omarchy (Hyprland)
