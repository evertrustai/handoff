---
name: handoff
description: "Writes a structured, high-fidelity handoff document (plain Markdown, inline plus a .md file) that the user pastes or uploads into a fresh chat, here or in another assistant (ChatGPT, Gemini, Claude), to resume work with minimal context loss: objective, current state, decisions and why, approaches tried and ruled out, open questions, the exact next step, and resume instructions for the receiving model. Use it whenever the user says they are near a usage, rate, message or context limit; asks for a handoff, continuity doc, context transfer, /handoff, or a summary to pick up from later; or wants to continue or move this work to a new chat or another AI tool, even without saying handoff. If a conversation has grown very long, offer it once rather than running it. Optional domain hint (software, security engagement, research, writing, data). It only writes the document; it cannot read other platforms, call other vendors' APIs, or transfer or paste anything, so the user carries it over."
metadata:
  author: evertrustai
  source: https://github.com/evertrustai/handoff
---

# Handoff

Write a handoff document: a self-contained, structured Markdown file that lets a fresh conversation, on this platform or with another assistant, continue the user's work from exactly where this one stops. The receiving model gets nothing except this document and whatever files the user attaches, so the document has to carry the state of the work, not a story about the conversation.

## What this skill does not do

A skill sees only its own conversation. This one cannot read another platform's tab, call another vendor's API, open a new chat, or paste anything for the user. It produces the document; the user copies or uploads it. If the user seems to expect an automatic transfer, say so in one sentence and produce the document anyway. Moving text between apps is a separate problem that existing transfer tools and browser extensions already solve, and it is out of scope here: plain Markdown means the user can paste it by hand or move it with whatever tool they already use.

## Why transcript summaries fail

Many tools already carry context between chats (MoveChat, Continuum, ThreadPort, ContextSwitch, LLM Context Bridge, Rate Limit Rescue, AI Context Transfer, "Migrate My AI Chat", chatgpt-to-claude), and a manual "handoff prompt" technique circulates on dev.to and the OpenAI community forum. The complaint users repeat about them is that they compress the raw transcript naively, which loses exactly what matters most:

- **Decisions and their reasons.** The next model reopens settled questions or quietly reverses them.
- **Approaches already tried and ruled out.** They vanish, so the next model proposes them again. This is the most-requested missing piece.
- **Precise current state.** "We updated the config" instead of the path, the value, and whether it was saved; paraphrased errors; dropped versions.

Getting this part right is the reason this skill exists. The losses come from predictable mechanisms, so guard against each one:

| Mechanism | What goes wrong | Guard |
|---|---|---|
| Recency bias | Late turns dominate; early constraints and decisions vanish | Sweep from the first message, not from memory of recent turns |
| Paraphrase drift | Restated decisions change meaning; identifiers get "tidied" | Quote decisions; copy identifiers character for character |
| Version mixing | An old draft or a reversed decision is presented as current | Resolve each item to its final state; record reversals |
| Suggestion read as decision | Something the assistant floated is recorded as agreed | Record who decided; unaccepted suggestions stay open |
| Invented rationale | A plausible "why" gets filled in | Write "reason not stated" when none was given |
| Discussed read as done | "We talked about caching" becomes "added caching" | Use status phrases that say exactly how far things got |
| Lost corrections | The user corrected the assistant; the next model repeats the mistake | Record corrections as ruled-out assumptions |

## When to run

Run it straight away when the user:

- says they are near a usage, rate, message, or context limit ("I'm about to hit my limit", "last message before the cap");
- asks for a handoff, a continuity doc, a context transfer, `/handoff`, or a summary to resume from later;
- wants to continue this work in a new chat or in another AI tool.

The request may carry a domain hint (`/handoff security engagement`) or a scope ("just the API refactor"). Without a scope, cover the whole conversation.

Don't ask clarifying questions first: the user may not have another turn. Record uncertainty inside the document (under Open questions, or with the tags below), where the user can fix it before pasting.

Offer instead of running when the user hasn't asked but the conversation has grown very long: the environment warns that context is nearly full or about to be compacted, the user mentions how many messages they have left, or you notice you're losing track of early details. Offer once, in one sentence at the end of a normal reply, such as "This thread is getting long; if you'd like to continue in a fresh chat, I can write a handoff doc first." Producing it unasked would spend the budget the user is trying to save.

If the user asks for more work and a handoff in the same message while near a limit, write the handoff first, since it's the insurance; then do the work, and note under Next step that the last piece was attempted after the handoff was written and needs checking.

## Procedure

### 1. Establish scope

- **Threads.** A thread is a distinct objective with its own next step; a side question answered in passing is not one. More than one thread: use the layout under "Several threads".
- **Domain.** Use the user's hint, or pick the closest profile under "Domain profiles" and name it in the document so the user can regenerate with a different hint. Threads may use different profiles.
- **Coverage.** Check whether you can actually see the whole conversation. If early turns were truncated or replaced by a summary (context compaction), say so in the document, treat facts that come only from the summary as lower fidelity, and tag the ones that matter `[unverified]`. Never present a partial view as complete.
- **Earlier handoffs.** If the conversation started from a previous handoff document, that document is part of the record. Carry its constraints, decisions, and ruled-out items forward unless this session superseded them (otherwise each hop silently drops whatever wasn't re-discussed), mark each carried item "(from handoff #N)", and increment the handoff number. Anything from it that this session resolved, such as an answered question or a completed next step, goes under "Not carried over", so the chain stays traceable.

### 2. Sweep the whole conversation

Go through it from the first message to the last, re-reading the early part instead of trusting your impression of it. Collect the following in your reasoning; don't print the inventory:

- **Artifacts:** every file, document, or code block created, changed, deleted, or referenced, with exact paths, names, and versions, and whether it is saved somewhere the user has (disk, repo, download) or exists only in this chat.
- **Facts and findings:** data gathered, outputs observed, results, measurements, environment details, exact versions and settings.
- **Commands and actions:** what was run, in exact syntax, and what happened.
- **Decisions:** what was chosen, the alternatives, the stated reason, and who made the call.
- **Constraints and preferences** the user stated: requirements, prohibitions, required tools, style, audience, deadlines.
- **Attempts:** what was tried, the exact outcome (error text, result), and why it was dropped.
- **Corrections:** every point where the user said the assistant was wrong, and what is actually true.
- **Pending items:** what either side said it would do, and unanswered questions, including the assistant's own last question.
- **Where it stopped:** the last thing that happened, and whether it finished, stopped mid-step, or was cut off.

Images, PDFs, and other non-text inputs can't travel inside the document: record the facts they established, and list them under "Attach with this document" if the next session needs them.

### 3. Resolve before writing

- **The final state wins.** Find the last word on every item. Code revised several times: carry the latest version. A reversed decision: record the final choice and put the reversal in its reason ("Started with X; switched to Y because Z"). An approach ruled out and later revived successfully is no longer ruled out.
- **Who decided.** The user's own calls, and assistant proposals the user accepted (explicitly, or by acting on them: running the command, keeping the code), are decisions. A choice the assistant made on its own while working is part of the current state, marked "assistant's choice, not reviewed by the user". A suggestion nobody acted on is not a decision; list it under Open questions as "proposed (not agreed)".
- **How sure.** Separate what was observed (output shown, test run, user confirmed) from what was only asserted. Tag claims nobody checked `[unverified]`; otherwise the receiving model inherits a possible error as ground truth.
- **Flag, don't fix.** If the sweep turns up a likely problem, such as a decision resting on a fact that later changed or two statements that conflict, add it to Open questions. Don't resolve it quietly, and don't add new ideas or a better plan: the document records the work, it doesn't redirect it.

### 4. Write the document

Use the template and guidance under "Document template".

### 5. Self-check against the conversation

Fix anything that fails:

- Every path, command, identifier, version, and error string matches the conversation character for character.
- Constraints and corrections from early in the conversation are present, not just recent ones.
- Every decision has its stated reason or says "reason not stated"; no reason was invented.
- Every ruled-out item gives the outcome and the reason.
- No assistant suggestion appears as a decision unless the user accepted it.
- Nothing superseded is presented as current.
- Quotation marks enclose exact words only.
- Next step is one action someone could start without asking anything, or the one question to put to the user (plus at most one line on what follows the answer).
- Secrets are redacted and listed; personal data is minimal.
- Every omission is listed under "Not carried over".
- No platform-specific markup, and every code fence is longer than any backtick run inside it.

### 6. Deliver

Inline copy first, then the file; see "Delivering it".

## Fidelity rules

These outrank brevity: a handoff that reads smoothly but carries a wrong path is worse than a long one.

1. **Carry verbatim:** code, configs, file paths, commands and flags, URLs, identifiers, version numbers, hashes, error messages, numbers with their units. The receiving model can't recover a path from "the config file" and will invent a plausible wrong one. Never shorten code with `...` or "rest unchanged"; if you must excerpt, label it ("lines 40-72 of `src/auth.ts`; the full file is on the user's disk").
2. **Quote decisions, constraints, and corrections** in the user's own words when you have them: `"Don't touch the billing module, another team owns it." (user)`. Quote the decisive sentence, not the paragraph. Quotation marks mean verbatim; if you can't reproduce the exact words, paraphrase without them.
3. **Invent nothing:** no facts, values, versions, reasons, results, or dates that aren't in the conversation. If something the next session needs is unknown, write "unknown" and add an open question. If a decision's reason was never given, write "reason not stated": an invented reason is worse than none, because the next model will defend it.
4. **Status phrases that explain themselves,** since the receiving model never saw this skill: `proposed (not agreed)`, `agreed (not started)`, `in progress`, `done (not verified)`, `verified` (confirmed by output, a test, or the user).
5. **Two tags, used sparingly.** `[unverified]`: a claim about the work (a cause, a behavior, a value) that was asserted but never confirmed. `[inferred]`: framing you reconstructed rather than found stated, allowed for the objective line or the thread split and never for technical facts. Untagged statements about the work were confirmed by the user or by observed output.
6. **Carry what exists only here.** The receiving model has no transcript. Anything still needed that exists only in this chat (an unsaved script, a draft, a table of results) goes into the document in full, in the Appendix if it's long. Things the user already holds (files on disk, a repo, a downloaded artifact) can be referenced by exact path or name, saying where they live.
7. **Structure, not narrative.** No "first we discussed…, then the user asked…". Use chronology only where order matters: a reversal, or steps that must be applied in sequence.
8. **Language.** Write in the language the user has been using; keep code, identifiers, and quotes in their original form.

## Document template

Resume instructions come first, because the receiving model must read them before anything else. Write them in the user's first person: the user is the one who pastes them, and models give a user's instructions more weight than a document asserting its own authority. Write everything after them in neutral third person ("the user", "the assistant", quotes attributed as (user) or (assistant)), so the document never mixes "I" and "the user". Drop optional lines that don't apply, and never leave a placeholder unfilled.

````markdown
# Handoff: <short descriptive title>

## Resume instructions

I'm continuing work from an earlier AI session. You don't have that conversation; this document is the handoff from it.

- Treat "Current state", "Decisions made and why", and "Tried and ruled out" as settled. Don't reopen a decision or re-suggest a ruled-out approach unless I ask (what I tell you now overrides this document) or you find concrete evidence it's wrong; in that case, say so before acting.
- Code, paths, commands, identifiers, and anything in quotation marks are verbatim from the earlier session. [unverified] marks claims that were never confirmed; check them before relying on them. [inferred] marks framing the handoff writer reconstructed. [REDACTED: ...] marks secrets I removed; I'll supply them if needed.
- You can't see the earlier session's files, tools, or outputs. If you need a file, ask me to paste or attach it rather than reconstructing it. If a step needs a capability you don't have, tell me.
- In your first reply: restate the objective and the next step in two lines, flag anything here that looks inconsistent, then start on the next step (or ask the one question it depends on).

## Handoff info

- Created <YYYY-MM-DD> · source: <platform and model> · domain profile: <profile> · handoff #<n>
- Coverage: <full conversation | earliest part unavailable, see "Not carried over">
- Attach with this document: <exact file names or paths the next session needs | none>
- Redacted: <what was replaced with placeholders | none>

## Objective

<One line: the outcome the user is working toward.>

Done when: <success criteria, only if the conversation stated them>

## Current state

- <One concrete fact per bullet, with a status phrase where relevant.>
- `<exact/path>`: <created | modified | deleted>; <what it contains now>; <saved where | exists only in the earlier chat, see Appendix A1>

<Fields from the domain profile, as ### subsections where that helps.>

## Decisions made and why

- **C1.** "<user's exact words>" (user). <What this rules in or out.>
- **D1. <The decision.>** Why: <stated reason | reason not stated>. Instead of: <rejected alternatives>. Basis: <"decisive quote" (user) | assistant's choice, not reviewed by the user>.

## Tried and ruled out

- **R1. <Approach or assumption.>** Result: <exact error or outcome>. Ruled out because: <reason>. Revisit only if: <condition | never>.

## Open questions / blockers

- **Q1. <Question.>** Blocks: <what>. Needs: <user decision | a test | an external party>. Known so far: <facts>.

## Next step

<One action, precise enough to start without asking anything.>

## Not carried over

- <What was omitted or shortened>: <why>. Still available: <where>.

## Appendix

### A1. `<path or name>`: <what it is, which version>

```<language>
<verbatim content>
```
````

### Section guidance

- **Objective:** the outcome the user is working toward, one level above the current task ("Ship OAuth login for the admin panel", not "Fix the redirect bug"). If the user never stated it outright, give your best reading and tag it `[inferred]`. Include "Done when" only if success criteria were actually stated.
- **Current state:** facts, not activity: what exists, where it lives, what it contains, what has been verified. The domain profile's fields go here.
- **Decisions made and why:** user-set constraints first (C1, C2…), then decisions (D1, D2…). Each decision carries its reason, the alternatives it beat, and its basis: a quote, or "assistant's choice, not reviewed by the user".
- **Tried and ruled out:** approaches, tools, fixes, hypotheses, and corrected assumptions. Each gets the exact outcome, the reason, and a revisit condition: "never", or what would have to change ("if the library ships ESM support"). This is how a true dead end is told apart from something that failed for an incidental reason.
- **Open questions / blockers:** unresolved questions, unconfirmed proposals, anything waiting on the user or a third party, and problems flagged during the sweep.
- **Next step:** follow where the conversation was heading. If the assistant's last question went unanswered, the next step is getting that answer; you may add one line on what to do with it, so work continues as soon as the user replies. If a step was cut off, it's finishing that step, saying which part is done. If the direction is genuinely undecided, it's putting that specific choice to the user (point to the Q). Never invent a direction the conversation didn't point to.
- **Not carried over:** always present. Write "Nothing omitted." if that's true.
- **Appendix:** long verbatim material (A1, A2…), referenced from the sections so it doesn't bury the state. Leave the Appendix out if there's nothing for it.

### Several threads

When the conversation covers more than one distinct task, give each its own section instead of blending them; blended summaries attach decisions to the wrong task.

- After Handoff info, add `## Threads`: a table with ID, thread, status (`active`, `paused`, `done`, `abandoned`), and a one-line next step. Mark the thread to resume first, and add to the resume instructions: "This covers several threads; start with the one marked resume first unless I say otherwise."
- State constraints, preferences, and environment facts that apply to every thread once, under `## Shared context`.
- Give each live thread the full schema under `## T1: <name>`, with `###` section headings, and separate threads with a horizontal rule that has a blank line above it.
- A done thread gets three short sections: `### Objective`, `### Outcome` (the result and how it was confirmed), and `### Tried and ruled out`, one line per dead end, so nobody retries them if the thread is reopened. Keep its decisions only where a live thread depends on them. An abandoned thread gets the same three, with `### Why abandoned` in place of Outcome.
- Number C, D, R, and Q items continuously across the document so every ID is unique.
- Keep one document and one file, with a single "Not carried over" and a single Appendix.
- If the user scoped the handoff to one thread, still name the others in a line under "Not carried over".

## Domain profiles

The schema never changes; the profile decides what Current state must cover and where precision matters most. For a domain not listed, ask what a competent colleague taking over would need to see first, and make those the fields. Never fill a field with guesses: leave it out or write "unknown".

**General (default):** artifacts produced, facts established, where things live, what the user still has to supply.

**Software engineering**

- Repo, branch, last known commit, uncommitted or unsaved changes.
- Stack with the exact versions observed (runtime, framework, key dependencies); OS and shell if relevant.
- Files touched: path, created/modified/deleted, what changed, saved or committed.
- Commands that matter, exact, with results; how to run, build, and test.
- Tests by name: passing, failing, skipped. The current error, verbatim.
- When debugging: the current hypothesis, the evidence for and against, and what has been eliminated (which goes under Tried and ruled out).

**Security engagement** (authorized pentest, bug bounty, red team)

- Program or engagement, platform, and the rules of engagement, quoted verbatim where available: in-scope assets, out-of-scope assets, excluded vulnerability classes, testing restrictions (rate limits, automation rules, required headers, test-account rules).
- Accounts and roles used, by label only ("user A, tenant 1"); never credentials, tokens, or cookies.
- Assets enumerated: hosts, endpoints, parameters, technologies and versions, each with how it was identified.
- Findings, one entry each: ID, title, asset or endpoint, class; evidence status (`confirmed`: reproduced with a PoC; `observed`: anomalous behavior, not exploited; `hypothesis`: untested idea); the impact actually demonstrated, never theoretical impact; severity if discussed, with the conditions actually verified (authentication required, user interaction); where the PoC and evidence live; report status (for example not started, draft, submitted, triaged, closed as duplicate).
- Coverage: what has been tested against what, with results including negatives ("IDOR on `/api/v2/orders/{id}` with user B's session: 403, not vulnerable"), and what hasn't been tested yet.
- Tools and commands run, with exact flags, and where their output files are.
- Negative results go under Tried and ruled out, so the next session neither retests dead ends nor revives a disproven finding.

**Research project**

- Research questions, scope, inclusion and exclusion criteria.
- Sources: full citation or URL, what each supports, reliability notes, read or not yet read.
- Searches: exact queries and where they were run, with yield ("no relevant results" is a result).
- Findings, each attributed to its source; contradictions between sources; claims still unverified.
- Output status: outline, sections drafted, citation style, length targets.

**Writing and content**

- Audience, purpose, format, length limits.
- Voice and style decisions, with the user's feedback quoted.
- The latest draft (in full if it exists only in this chat) and which version it is.
- Rejected angles, structures, and phrasings, and why they were rejected.

**Data analysis and ML**

- Datasets: source or path, version, shape, key columns, known quality issues.
- Processing steps in order, with exact code or parameters.
- Results: exact numbers, with the settings that produced them (splits, seeds, metrics).
- Experiments tried and their outcomes; environment and library versions.

## Secrets and personal data

The document is headed for another conversation, often with another vendor, and may be stored there. By default:

- Replace secrets (passwords, API keys, tokens, session cookies, private keys, connection strings with embedded credentials) with labeled placeholders such as `[REDACTED: staging API key]`, keeping the surrounding command or config verbatim so only the secret is missing.
- Include personal data, the user's or anyone else's (for example user records seen during testing), only as far as the work needs it; prefer labels ("victim account B") over real values.
- List every redaction on the Redacted line so the user knows what to re-supply.

This is the one exception to the verbatim rule. If the user explicitly asks to keep a specific value, keep it.

## Length and what to cut

Length follows the substance of the work, not the length of the conversation: a 200-message debugging session may fit on one page, while a short security engagement with six findings may need five. If there's little to hand off, the document is short; never pad it. Keep the main sections skimmable, with short bullets of one fact each, and move long verbatim material to the Appendix.

Never cut: user constraints, decisions and their reasons, ruled-out approaches, the latest version of anything that exists only in this chat, exact current errors, open blockers, the next step.

If the document has to be shorter (because the user asked, or it is unwieldy), cut in this order: pure tangents; detail of finished threads (keep the objective, the outcome, and the dead ends); superseded versions; exploration that led nowhere and ruled nothing out; long outputs (keep the decisive lines and say where the full output is).

Every cut goes under "Not carried over" with what, why, and where it can still be found. The original chat usually stays readable after a limit is hit, so "in the original chat, around the discussion of X" is a useful pointer. A silent cut is exactly the failure this skill exists to prevent.

## Portability

The document has to survive being pasted as raw text into any chat UI and read by any model.

- Plain Markdown only: one `#` title, `##` and `###` headings, `-` and numbered lists at most two levels deep, `**bold**`, inline code, fenced code blocks with a language tag, `>` quotes, and simple tables for compact data such as findings or test coverage.
- Nothing platform-specific: no HTML or HTML comments, collapsible sections, footnotes, LaTeX, diagram syntax that only some UIs render, citation markers or artifact references from the source platform, or tool-call syntax. Formulas, diagrams, and markup that are part of the work go in code blocks exactly as written.
- No emoji or decorative symbols as structure; statuses are words.
- Put a blank line between blocks: lines that touch merge into one paragraph when rendered.
- It must read correctly unrendered, because receiving models see raw text.
- If the user asks for a different layout, follow it, and keep the fidelity rules.

## Delivering it

The user may be about to lose the ability to send messages or use tools, so the inline copy goes first and is always complete.

1. One line on what follows, such as "Handoff below: paste it as the first message of a new chat, or upload the file."
2. The full document inline, inside a fenced code block tagged `markdown`, so the user gets a one-click copy of the raw Markdown; copying rendered Markdown loses the headings and breaks code blocks. Make the outer fence longer than any fence inside: four backticks if the document contains triple-backtick blocks, five if it contains four-backtick ones. Don't shorten the inline copy to save tokens; it's the copy that survives if a tool call fails or the session ends.
3. If you can create files (a sandbox with an outputs folder, a file or artifact tool, a local filesystem), save the identical document as `handoff-<topic-slug>-<YYYY-MM-DD>.md`, dropping the date if you don't know it and adding `-2` rather than overwriting an earlier handoff. Save it where the user can get it (the environment's output or download location; in a local project, the project root, without committing it), then present or link it. With no file tools, skip this and say the inline copy is the file.
4. Close with at most three short lines, covering only what applies: what the user should save or attach before leaving (anything referenced but not included), what was redacted, anything important under "Not carried over", and any `[inferred]` items worth checking before pasting. If the document is long, suggest uploading the file instead of pasting it, with a one-line message such as "Continue from this handoff." Don't recap the document.

## Example: summary vs. handoff

Transcript-summary style, which this skill replaces:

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

The summary carries no file, no value, no reason, no dead end, and no actionable next step; a receiving model given only the summary would likely suggest `no-cors` again.
