# Staying current — updating the folder's copy of the skills

## The problem

Setup copies the skills into `<wiki folder>/{{@dot_dir}}/skills/` so the folder works on its own: sync it and
a teammate needs nothing installed. The cost is a fork. From that moment the folder's copy can drift two
ways at once — the published plugin moves forward, and the local copy gets personalized — and a naive
"just overwrite it" destroys the second while a naive "leave it alone" throws away the first.

## Keep personalizations out of the skill files

**The best fix is to not create the conflict.** The folder already has two files that are yours, that
setup never overwrites, and that every session reads:

- **`{{@instructions_file}}`** — how this wiki should behave. Standing instructions, house rules, exceptions.
- **`Wiki/Schema.md`** — conventions, page types, privacy rules, the namespace list.

**Anything specific to this wiki belongs in one of those, not in `{{@dot_dir}}/skills/`.** A rule written into
`{{@instructions_file}}` survives every update untouched and takes effect immediately; the same rule written into
`SKILL.md` is a merge conflict waiting to happen. When a user asks to change how the wiki behaves, change
`{{@instructions_file}}` — reach for the skill files only when the change genuinely belongs to the engine rather than
to this wiki.

Say this out loud when someone proposes editing a skill file directly. It is the difference between a
wiki that updates cleanly for years and one that is stranded on whatever version it was personalized on.

## Two things get updated, not one

This file covers the folder's copy of the **skills**. The **scheduled tasks** are separate: their prompts
were generated once from the templates and live outside the folder, so updating the skills does not touch
them.

They close that gap themselves. Every task carries a stamped template version and, at Step 0 of each run,
regenerates its own prompt when it notices the folder's skills have moved ahead — see
`task-self-update.md`. So the full chain is: plugin updated → folder skills updated here → each task
rebuilds itself on its next run.

**Updating the folder skills is therefore what unblocks everything.** A wiki whose skills are left stale
has stale jobs too, and neither will say so unless asked.

## The baseline

Setup writes the skills twice:

```
{{@dot_dir}}/skills/wiki/SKILL.md            the live copy — what actually runs
{{@dot_dir}}/skills/.baseline/wiki/SKILL.md  a pristine copy of exactly what was installed
{{@dot_dir}}/skills/.llm-wiki-version        the version both came from
```

The baseline is never edited and never read at runtime. It exists so that an update can tell **local
edits** (baseline → live) apart from **upstream changes** (baseline → new version). Without it, the two
are indistinguishable and no safe merge is possible. It costs a few hundred KB of markdown.

## When to check

**No scheduled task.** The check rides along with normal work, throttled so it is nearly free:

- Only in a session where **the llm-wiki plugin is actually present** — that is the only place a newer
  version can be read from. A teammate who has the folder but no plugin gets updates through folder sync
  instead, and should never be prompted about this.
- At most **once every 7 days**. `lastUpdateCheck` in `llm-wiki.md` records the last one.
- **Never at the start of a task.** Check after the user's actual request is finished, so an update notice
  never delays or derails what they asked for.
- **Never during a scheduled job.** An unattended run must not change the code it is running. Ingest,
  brief and lint skip this entirely.

The check itself is one file read: compare `skills_version` in `llm-wiki.md` against the running
plugin's `plugin.json`. Same version, or the folder is newer — do nothing, silently, and update
`lastUpdateCheck`.

<!-- @if chatgpt -->
## Updating the plugin itself, on a personal ChatGPT account

On a company account the plugin updates through the workspace marketplace: an admin syncs it, the owner
updates it under **Plugins**. On a personal account there is no admin, so when the owner asks to
**update the LLM Wiki plugin**, do it for them:

- **If the `codex` command is available**, run `codex plugin marketplace upgrade` and report the version
  the plugin now has.
- **If it was installed by hand**, under `~/.codex/plugins/llm-wiki` (`%USERPROFILE%\.codex\plugins\llm-wiki`
  on Windows): replace that folder with the `plugins/llm-wiki-chatgpt` folder from
  https://github.com/mauricio-morales/llm-wiki/archive/refs/heads/main.zip. Leave the marketplace file
  alone; it already points there.

Change nothing else on the computer. Then tell them to restart the ChatGPT app, and to start a new
session on the wiki folder and ask it to upgrade the wiki, which is the folder update below.

<!-- @endif -->
## Applying an update

**Only the `ingest_owner` applies updates to a shared wiki.** Anyone else who notices one says so and
leaves it; two people merging the same shared folder from different plugin versions is how a synced
folder ends up in conflict.

For each skill file, compare the live copy against the baseline:

**Unmodified locally** — the common case, and the easy one. Replace the file outright with the new
version, refresh the baseline, bump `skills_version`. No merge, no risk, nothing to ask about.

**Modified locally** — a real three-way merge:

1. Compute upstream's changes (baseline → new) and local changes (baseline → live).
2. Apply upstream changes that don't touch locally-modified sections. These land silently.
3. Where both changed the same section, **stop and show the user both versions** — do not guess. Prose
   merges cannot be resolved by heuristics the way code sometimes can, and a silently mis-merged
   instruction is worse than no update: it will be followed.
4. **Never drop a local change to take an upstream one.** If a conflict cannot be resolved, keep the local
   version, report that the file stayed behind, and say exactly which upstream change was not applied.
5. **Offer to relocate the personalization.** A local edit that is really a house rule belongs in
   `{{@instructions_file}}`, where it stops conflicting forever. Moving it is usually the right resolution, and it
   permanently retires that conflict.

Then update `skills_version`, `wiki_version`, `.llm-wiki-version` and the baseline together — all four, or
the next check reasons from stale information.

## Moving to Markdown

Wikis set up before the configuration became Markdown keep it in `llm-wiki.yml`, and each job's state in
`wiki-<job>-state.json`. Apps that read the folder through a file connector (OneDrive, SharePoint, Google
Drive), cloud sessions among them, often cannot open either; they can open Markdown. The move puts each
file's text, unchanged, inside one fenced block of a `.md` file. Nothing about the wiki changes except the
name of the file its settings and state are kept in.

**Who and when:** the `ingest_owner`, in update mode (step 1b) or a reconfigure. Never during a scheduled
run, and not while a job may be running: if a job was due in the last hour and its state file has not
changed since, leave the move to the end of the session or to the next upgrade. A job still on the old
prompt that finishes after its file moved writes into the pointer.

For each of `llm-wiki.yml`, `wiki-ingest-state.json`, `wiki-brief-state.json`, `wiki-news-state.json`,
`wiki-responder-state.json` and `wiki-backfill-state.json` that exists and still holds data:

1. **Write the `.md` file.** Same name with `.md`. A heading, a short note, then the old file's whole text
   inside one fenced block, `yaml` for the configuration and `json` for state. Copy the text as it is:
   do not reformat, reorder, re-serialize or drop comments. For `llm-wiki.md`, the heading and note are
   the ones in `templates/llm-wiki.md`; for state, `# <Job> state` and one line saying which job writes
   it and that its data is the block below.
2. **Check it.** Read the new file back and compare its block with the old file, character for
   character. If they differ in any way, delete the new file, leave the old one exactly as it was, report
   it, and do not try again in this run.
3. **Only then turn the old file into a pointer**, replacing its contents. For `llm-wiki.yml`:

   ```yaml
   # This file is retired. The LLM Wiki configuration is now in llm-wiki.md, in this folder, in that
   # file's yaml block. Read and change it there. Nothing reads this file any more; never write here.
   moved_to: llm-wiki.md
   ```

   For a state file, on one line:

   ```json
   {"moved_to": "wiki-ingest-state.md", "note": "This file is retired. This job's state is now in wiki-ingest-state.md, in this folder, in that file's json block. Read and change it there; never write here."}
   ```

   Pointers stay. Jobs and teammates still on an older version read the old name and need to be sent on.

Then, in `{{@instructions_file}}`'s LLM Wiki section and in `Wiki/Schema.md`, change these file names to
the new ones: the names only, not a word more. That is the one change an update makes to those files;
say so in the report. The scheduled tasks pick up the new names when they are regenerated (step 2).

If a pointer is later found holding data again, a job on an older version wrote to it after the move. Its
contents are newer than the `.md` file's for whatever it covers. Tell the owner and offer to fold them in
(for the ingest state: the later `lastSuccessfulRun`, the higher `nextItemId`, commitments merged by id),
then restore the pointer. Never discard it silently.

## What to say

Keep it to a line or two, after the work is done:

> Your wiki skills are on 1.6.0; 1.8.0 is available. It adds X and Y. Update? (Your two local changes to
> the ingest rules are preserved.)

One line, one question, and it does not come back for another 7 days if declined. **Never present this
before the user's actual request**, and never as a blocking prompt.

If an update was applied, say what changed in a sentence and note that **it takes effect in the next
session** — the current one is already running the old text.

## Never

- **Never update during a scheduled run.** A job that rewrites its own instructions mid-flight is
  unreviewable and unattributable when it misbehaves.
- **Never overwrite a locally-modified file** without showing the conflict.
- **Never touch `{{@instructions_file}}`, `Wiki/`, `{{@dot_dir}}/voice/`, or anything else outside `{{@dot_dir}}/skills/`** as
  part of an update, apart from the move to Markdown above and the file names it changes. Those are the user's, permanently — the voice profile above all, since it holds their
  calibration and every correction learned from their edits.
- **Never downgrade.** If the folder is newer than the plugin, the folder wins — say so, so nobody
  "fixes" it backwards.
