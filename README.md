# handoff

**When a chat hits its limit, keep the work going: one command writes a handoff document that any AI can pick up from.**

`handoff` is an [Agent Skill](https://agentskills.io/). Type `/handoff` and it turns the conversation into one structured Markdown document: the goal, where things stand, what was decided and why, what was already tried and ruled out, and the exact next step. Paste that into a new chat, in the same AI or a different one (Claude, ChatGPT, Gemini and others), and the new chat continues instead of starting over.

Created by [evertrustai](https://github.com/evertrustai).

## Quick install

Copy this prompt into your AI:

```text
Install the "handoff" Agent Skill from https://github.com/evertrustai/handoff
Skill file: https://raw.githubusercontent.com/evertrustai/handoff/main/SKILL.md
Use SKILL.md exactly as written. If you can add skills here, install it and tell me where it went. If you can't, follow it in this chat whenever I type /handoff. If you can't open the link, tell me and I'll paste the file.
```

Coding agents that can write files, such as Claude Code or Codex, install it themselves. Chat apps either draft the skill for you to approve or use it in that chat only. To install it permanently in [Claude](#claude-apps), [ChatGPT](#chatgpt) or [Gemini](#gemini), follow the steps for your app below.

## Usage

Run it before you run out of messages. Type `/handoff`, or just say it:

| You type | You get |
|---|---|
| `/handoff` | A handoff of the whole conversation |
| `/handoff security engagement` | The same, using the security profile: scope, findings, evidence status, tested vs. untested |
| `/handoff only the API refactor` | Only that task; the other tasks are named under "Not carried over" |
| "I'm about to hit my limit" | Same as `/handoff` |
| "Write a handoff so I can continue in Gemini" | Same as `/handoff` |

Domain hints: `software`, `security engagement`, `research`, `writing`, `data`. Without one, it picks the closest profile and names it in the document, so you can run it again with a different hint. In ChatGPT you can also call it with `@handoff`.

If a conversation gets very long, the skill offers a handoff once, in one sentence, rather than writing one you didn't ask for.

### Continue in a new chat

1. Copy the Markdown block from the reply, or download the `handoff-<topic>-<date>.md` file.
2. Open a new chat in any AI. That AI doesn't need the skill installed.
3. Paste the document as your first message, or upload the file and write "Continue from this handoff."
4. Attach any files listed under "Attach with this document".

The document starts with instructions for the new AI: treat the decisions and ruled-out approaches as settled, restate the goal and the next step, flag anything that looks inconsistent, then carry on.

## What a handoff contains

| Section | What it holds |
|---|---|
| Resume instructions | How the new AI should use the document, written in your voice |
| Handoff info | Date, source, domain profile, coverage, files to attach, what was redacted |
| Objective | The outcome you're working toward |
| Current state | Facts, not activity: files and paths, versions, commands, exact errors, each with how far it got |
| Decisions made and why | Your constraints in your own words; each decision with its reason and who made it |
| Tried and ruled out | Each dead end with its exact result, why it was dropped, and what would justify revisiting it |
| Open questions / blockers | What is unresolved, unconfirmed, or waiting on someone |
| Next step | One action that can start without asking anything |
| Not carried over | Everything left out, why, and where it can still be found |
| Appendix | Verbatim material that exists only in the chat, such as an unsaved draft or script |

When a chat covers several tasks, each gets its own section, with a table at the top that marks which one to resume first.

## How it works

Most handoff prompts and chat-transfer tools compress the transcript, and compression drops what the next chat needs most: why each decision was made, what already failed, and the precise state of the work. The new AI then reopens settled questions and suggests the fix you already rejected. `handoff` is built to keep those:

- **Reads the whole conversation** from the first message, so early constraints and corrections aren't lost behind the latest turns.
- **Keeps only the final state**: the latest version of each file or draft, with reversed decisions recorded as reversals.
- **Records who decided**: an AI suggestion you never accepted stays an open question, not a decision.
- **Copies exactly**: code, paths, commands, versions and error messages character for character, and your decisions in your own words.
- **Invents nothing**: unknowns stay "unknown", a missing reason is "reason not stated", and unconfirmed claims are tagged `[unverified]`.
- **Says how far each thing got**: `proposed (not agreed)`, `agreed (not started)`, `in progress`, `done (not verified)`, `verified`.
- **Redacts secrets** such as API keys, tokens, cookies and passwords as `[REDACTED: ...]` placeholders, and lists them so you know what to re-supply.
- **Never cuts silently**: anything left out is listed under "Not carried over".
- **Stays portable**: plain Markdown with no platform-specific markup, given inline for one-click copying and, where the app can create files, as a `.md` file too.

What "current state" covers depends on the kind of work:

| Profile | Current state also covers |
|---|---|
| General (default) | What was produced, facts established, where things live, what you still need to supply |
| Software | Repo and branch, exact versions, files touched, commands and test results, the current error verbatim |
| Security engagement | Rules of engagement, test accounts by label, findings with evidence status and demonstrated impact, what is tested and untested |
| Research | Questions and criteria, sources, exact searches and what they found, findings tied to their sources |
| Writing | Audience and limits, style decisions with your feedback, the latest draft in full, rejected angles |
| Data / ML | Datasets, processing steps, exact results with their settings, experiments tried |

### A summary vs. a handoff

A typical summary:

> We worked on the CORS errors, tried a few fixes, and decided to use a proxy. Next we'll keep testing.

The same conversation as handoff entries:

```markdown
## Decisions made and why

- **C1.** "I don't control the backend, it's another team's service." (user). Server-side CORS changes are off the table.
- **D1. Route API calls through the Vite dev proxy** (`server.proxy['/api']` → `http://localhost:8080` in `vite.config.ts`). Why: C1 rules out fixing CORS on the server. Instead of: asking the backend team for headers. Basis: "Let's just proxy it for now." (user). Status: done (not verified).

## Tried and ruled out

- **R1. `fetch(url, { mode: 'no-cors' })`.** Result: opaque response (`response.type === "opaque"`, `status` 0, body unreadable). Ruled out because: the dashboard needs the JSON body. Revisit only if: never.

## Next step

Run `npm run dev`, open `/dashboard`, and confirm in the Network tab that `GET /api/metrics` returns 200 with a JSON body.
```

The summary has no file, no value, no reason, no dead end and no next step, so a new AI given only the summary would likely suggest `no-cors` again.

## Install

The skill is one plain-text file, [`SKILL.md`](SKILL.md), with no scripts and nothing to run. Uploading the file keeps it exactly as written; when an app builds a skill from a chat instead, it rewrites the text and may change it.

### Claude Code

macOS / Linux:

```bash
git clone https://github.com/evertrustai/handoff ~/.claude/skills/handoff
```

Windows (PowerShell):

```powershell
git clone https://github.com/evertrustai/handoff "$HOME\.claude\skills\handoff"
```

Start a new session and type `/handoff`. To update later, run `git pull` in that folder.

### Claude apps

1. Turn on code execution, which skills need: Settings > Capabilities > "Code execution and file creation" ("Create and edit files" in newer versions). On Team and Enterprise plans, an admin turns it on.
2. Make `handoff.zip`: a folder named exactly `handoff` with `SKILL.md` inside, compressed. Claude requires the folder name to match the skill's name, so GitHub's "Download ZIP" (which unpacks to `handoff-main`) won't work as is. Each command below saves `handoff.zip` in your Downloads folder.

   Windows (PowerShell):

   ```powershell
   cd "$HOME\Downloads"; New-Item -ItemType Directory -Force handoff | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/evertrustai/handoff/main/SKILL.md -UseBasicParsing -OutFile handoff\SKILL.md; Compress-Archive -Path handoff -DestinationPath handoff.zip -Force
   ```

   macOS / Linux:

   ```bash
   cd ~/Downloads && mkdir -p handoff && curl -fsSL -o handoff/SKILL.md https://raw.githubusercontent.com/evertrustai/handoff/main/SKILL.md && zip -r handoff.zip handoff
   ```

   Or by hand: download `SKILL.md` from this repo, put it in a new folder named `handoff`, and compress that folder to a ZIP.

3. Go to Customize > Skills ([claude.ai/customize/skills](https://claude.ai/customize/skills)), click "+", then "+ Create skill" > "Upload a skill", and choose `handoff.zip`. Make sure the skill is toggled on.

Anthropic's guide: [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### ChatGPT

OpenAI lists Skills for eligible ChatGPT Business, Enterprise, Healthcare and Edu users.

1. In the sidebar, select Plugins, then the Skills tab.
2. Select Add > Upload from your computer, and upload the skill (the `handoff.zip` built in the Claude steps above). If the upload is refused, select Add > Create with chat instead, paste the quick install prompt, and install the skill when ChatGPT offers.
3. Uploaded skills are scanned before use. Call it with `@handoff`, or ask for a handoff and ChatGPT uses it automatically.

On other plans, paste the quick install prompt into the chat you want to hand off.

OpenAI's guide: [Skills in ChatGPT](https://help.openai.com/articles/20001066-skills-in-chatgpt).

### Gemini

Google lists Skills in the Gemini web app, Mac app and mobile app, for users 18 and over.

1. In the sidebar, click Customize (under More if you don't see it), then Skills at the top.
2. Click Create > Upload, and choose the `handoff` folder or `handoff.zip` from the Claude steps above. `SKILL.md` must sit directly inside the folder.
3. Call it by typing `/handoff`, or let Gemini use it automatically while the skill is turned on.

Google's guide: [Create & manage skills for Gemini Apps](https://support.google.com/gemini?p=pn_skills).

### Other AI tools

Tools that support the open [Agent Skills](https://agentskills.io/) format load skills from a skills folder. Put this repo's `SKILL.md` in a folder named `handoff` there (your tool's docs give the location), or paste the quick install prompt and let the agent do it.

### No skill support

Paste the quick install prompt into the chat you want to hand off, then type `/handoff`. If the AI can't open links, paste the contents of `SKILL.md` instead. The chat you continue in never needs the skill: the handoff carries its own instructions.

## Limits

- It writes the document; it doesn't move it. It can't read other apps, call other AI services, or open a new chat for you. You paste or upload the document yourself.
- It can only hand off what the AI can still see. If the app has already trimmed or summarized the start of a long chat, the Coverage line says so. Run it before you hit the limit, not after.
- It records the work and doesn't redirect it: problems it spots go under Open questions, not into a new plan.
- Read the document before you paste it, especially anything tagged `[inferred]` or `[unverified]`.

## Credits

Created by [evertrustai](https://github.com/evertrustai).
