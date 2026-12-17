# Changelog — LLM Wiki for Claude

Derived from [llm-wiki](https://github.com/MehmetGoekce/llm-wiki) by Mehmet Gökçe (MIT) — see
[LICENSE](../../LICENSE).

Versions your team can act on. Bumped on every repackage.

- **Patch** — wording, fixes, sharper instructions. Nothing to do.
- **Minor** — new behavior. Worth re-running `/wiki-setup` in reconfigure mode to pick it up.
- **Major** — changes how you start a wiki, or invalidates an existing setup. Read the entry.

On a shared wiki, reconfigure also re-copies the skills into the folder, so one person updating
propagates to everyone who syncs it.

## 1.39.0 — 2026-12-17

**Settings and job state are Markdown now, so a cloud session can read them.** The configuration was
`llm-wiki.yml` and each job's state a `wiki-<job>-state.json`. Apps that read the wiki folder through a
file connector, such as a cloud session going through OneDrive, often can't open `.yml` or `.json`, so
they could read the pages but not the settings or what the jobs track. Now:

- **`llm-wiki.md`** holds the configuration, word for word, in one `yaml` block, comments included.
- **`wiki-<job>-state.md`** holds each job's state in one `json` block.
- **The voice profile's `manifest.json`** becomes `manifest.md` the next time the profile is rebuilt.

Nothing is lost: only the AI reads these files, and the text inside the blocks is unchanged. The settings
are not in frontmatter, because editing frontmatter in Obsidian's Properties panel strips the comments.

**Upgrading moves an existing wiki.** Say *"upgrade the wiki"*. The person who runs the ingest moves each
file, checks the copy matches the original character for character, and only then turns the old file
into a one-line pointer to the new one. Pointers stay, so teammates and jobs still on an older version
are sent to the right file. Until a wiki is upgraded, everything keeps reading and writing the old files.

**Repository — one wiki, built for each app.** The wiki is now written once, in `core/`, with no app in
mind. This plugin is built from it by `scripts/build.py`, as is the new ChatGPT package. **This plugin is
unchanged**: the build reproduces it byte for byte, and CI checks that on every release. The README now
opens with a choice between Claude and ChatGPT; the Claude setup steps moved, unchanged, to
`docs/setup-claude.md`.

## 1.38.3 — 2026-11-05

**Fixed — Windows does support the marketplace and the folder star; uploading a file is the backup.**
1.38.2 told Windows users their app couldn't add a marketplace or star a folder. That was an older app
version, not Windows: an up-to-date Windows app has both. The quick start is one path again, for Mac and
Windows alike:

- **Update the Claude app first.** That's what the missing options were.
- **Add the marketplace.** This is the normal way, and updates arrive on their own.
- **Upload the release zip only if "Add marketplace" still isn't there.** The click-by-click steps stay,
  plus a note on switching to the marketplace once the app shows it.
- **Star the folder.** If there's no star, update the app and pick the folder each time until then.

On a machine with no marketplace copy of the plugin, the brief's update nudge gives both actions in one
line: update in Customize → Plugins, or upload the newest zip from the release link.

## 1.38.2 — 2026-10-29

**Fixed — a quick start that works on Windows.** A first Windows setup hit two walls: the Windows app
can't add a plugin marketplace, and its folder picker has no star for a default folder. The quick start
now splits wherever Mac and Windows differ:

- **Adding the plugin.** Mac keeps the marketplace, so updates arrive on their own. Windows uploads the
  release zip, in five numbered steps: which file to pick, Edge's "keep" prompt, don't unzip it, where to
  upload it, how to check it worked.
- **Making the folder** in Finder or File Explorer, and where the work OneDrive is on Windows.
- **Coming back to the folder.** Mac stars it. Windows picks it from recent folders each session.
- **Upgrading.** Windows re-uploads the newest zip, removing the old one first if it lingers.

The browser route from 1.38.1 is gone: it was never confirmed to reach the Windows app. On Windows, the
brief's weekly update nudge now says to download the new zip and gives the link.

## 1.38.1 — 2026-10-27

**Fixed — install instructions that work on Windows.** The README sent everyone to *Settings → Plugins* to
add the marketplace. That option lives under **Cowork → Customize → Plugins**, and some Windows versions
of the app don't show it at all. Step 1 now gives three ways, in order:

- the desktop app;
- **claude.ai in a browser**: a marketplace added there is saved to the Claude account, so it reaches the
  Windows app (fully quit and reopen it);
- the release zip, explained click by click: which asset, Edge's "keep" prompt, don't unzip.

It also says plainly that a plugin added from the Claude Code terminal stays in the terminal and does not
reach Cowork. Upgrade steps and the brief's weekly update nudge use the same menu path.

## 1.38.0 — 2026-10-26

**Added — one-off requests: the page holds the request, the task deletes itself.** Asking the wiki for
something on a date used to leave a scheduled task behind forever, with the only copy of its instructions
inside it.

- **A request page** in `Wiki/Reference/Requests/` holds the whole ask — the owner's words verbatim, what
  to collect, what to deliver, the items collected (with `[id]`s and sources), and a delivery log. It is
  seeded from what the wiki already knows when the request is made.
- **A one-time task** (`fireAt`, never cron) whose prompt only says *read that page, deliver it, delete
  me*. After a confirmed delivery it deletes itself; deleting only ever the task whose id the page records
  and whose prompt carries the `once` stamp. Delivery goes to the person who asked, nowhere else.
- **The ingest feeds collecting requests** (an agenda item mentioned in a meeting lands on the page), and
  cleans up: removes tasks left behind, re-arms a missed delivery once, recreates a missing task from its
  page.
- **The brief** mentions a request the day before it goes out, so there's time to add to it, and once if
  one failed. **The lint** reports requests and tasks out of step.
- **Upgrade** offers to convert one-off tasks made before this release into request pages.
- Changes go to the page; only a new time touches the task. *"Do it again"* makes a new task from the
  same page. Recurring asks remain jobs.

## 1.37.0 — 2026-10-21

**Added — clashes, and replies that offer open slots.**

- **When two of the owner's meetings collide**, the one that gives way is rescheduled. The owner's own
  answer decides: accepting the newer invite means the older meeting moves. With no answer yet, the
  notification recommends which to keep — the one tied to an Objective, Focus Area or client, and the
  harder to move — and waits for "ok 60" or "keep … 60".
- **A meeting someone else organises is never edited**: the responder drafts to its organiser that the
  owner can't make it, with one time that works for everyone (all internal, calendars readable, timezones
  known) or options that work for everyone visible. **Only when such a time exists** — otherwise nothing is
  drafted and the notification says so. The draft never says what the other meeting is; the response to
  the invite stays the owner's to send.
- **A reply listing open slots** is read as a set of proposed times: the earliest that works for every
  attendee, in their own timezones, is taken — moved in `move` mode, drafted as a yes otherwise. A time
  with no readable timezone is confirmed in a draft, never moved to.
- State files gain `clashes`, so each clash is handled once.

## 1.36.0 — 2026-10-21

**Added — rescheduling moves the meeting, not just a draft about it.** A reply saying "Friday 10:00 works"
still left the owner to go and move the invite — the work the feature was meant to remove.

- **New `move` mode** (`jobs.responder.scheduling: move | draft | off`; the old `true` reads as `draft`).
  Offered on upgrade to anyone with rescheduling on, as a question.
- **All-internal meetings are moved** — to the time proposed when everyone is free then, otherwise to the
  earliest slot where everyone is, checked in the work calendars. The calendar's own update tells the
  attendees; no email is drafted.
- **An outside attendee's proposed time is accepted by moving the meeting** when they are the only outside
  party and the owner and every colleague are free. Otherwise they get a drafted reply with options — and
  when they pick one, the next run moves the meeting.
- **Narrow by design:** only meetings the owner organises (on someone else's meeting an edit changes only
  the owner's copy); only start and end, never attendees, title, description or link; one occurrence, never
  a whole series; re-checked immediately before the change; each meeting moved at most once by the job; at
  most three moves a run. Email is still never sent.
- **Every move is listed** in the notification with old and new time; replying "undo 57" moves it back.
- Meetings where the owner is not the organiser still get a drafted reply.

**Fixed — times are chosen in everyone's own timezone.** A slot was judged against the owner's working
day and the attendee's calendar, and people rarely block their evenings — so a colleague abroad was offered
20:00 their time. Each attendee's timezone is now established first (their page, published working hours,
directory or signature location, their emails' `Date` offsets, the meetings they organise) and recorded on
their page as `timezone`. Every slot must sit inside every attendee's local working day; with someone's
timezone unknown, nothing is moved and options are drafted inside the known overlap.

## 1.35.0 — 2026-10-21

**Changed — rescheduling asks only what the calendars can't answer.**

- **Internal attendees' availability is looked up in the work calendar**, never guessed. An attendee is
  internal when their address is in the owner's organisation domains — new `owner.org_domains`, resolved
  at run time from the owner's email and the work directory when null.
- **A meeting with only internal attendees gets one time, not options**: the earliest slot where everyone is
  free, drafted as the move. A proposed time that clashes for someone is answered with that slot instead of
  a list.
- **Options are kept for meetings with anyone external** — and every option is free for the owner and every
  internal attendee, so the only open question is the external people's choice. An internal calendar that
  can't be read is treated the same way, and the notification names it.
- **No slot sooner than two working hours after the run**, so it is still free when the owner sends. A
  later run that finds a drafted slot filled names the next common one alongside.

## 1.34.0 — 2026-10-21

**Added — rescheduling drafts in the inbox responder.** Optional; offered on upgrade when the responder is
on and a calendar is connected.

- **A new time proposed** for a meeting the owner is in — the calendar's own "new time proposed" response,
  or a plain email asking to move it. If the owner (and every colleague whose free/busy is visible) is free
  for the whole length and within working hours, it drafts a yes; otherwise a counter with options near the
  proposed time.
- **A decline that says they can't make it** — a clash, a day off, travel, leave — for a meeting the owner
  organised. It drafts a reply offering new times, after their return date when they gave one.
- **Options** keep the meeting's length, sit within the next five working days, avoid busy, tentative and
  out-of-office time, respect the other person's working day where the wiki knows their timezone, land on
  different days, and are written in full with timezones. No common time means no draft.
- **Left for the owner:** declines with no reason, declines of a whole series, requests for a new meeting,
  a large meeting one person can't make (unless they are its reason), and an occurrence of a recurring
  meeting with no slot before the next one.
- **The calendar is read-only.** The job never accepts, declines, proposes, creates, moves, cancels or
  holds anything — each would notify other people. Drafts never say why the owner is busy or show anyone's
  calendar to outsiders. Every notification ends with "the invites are unchanged".
- **Later runs re-check** the times a draft offered and say when one has filled, and when the other person
  picks a time, say so once so the owner can move the invite.
- Config: `jobs.responder.scheduling` and `slot_options`. Read each run, so switching it on or off needs no
  task rebuild.

## 1.33.0 — 2026-10-21

**Changed — tone lives on each person's page, defaults to formal, and a group gets its most formal reader's.**

- **Each person's page carries the tone the owner uses with them** — `voice: close | working | formal` and
  `voice-language` in its frontmatter, wherever the page lives (People, My-Team, Consultants, a client's
  contacts). Replaces the side file `.claude/voice/relationships.md`, which is retired: one place, not two
  that drift apart. The profiler sets properties only and never touches a page's body.
- **Untagged means formal.** Anyone without a page or a tag gets a plain, formal business tone — replacing
  the earlier guess of "working" for internal addresses. Closeness is never inferred from one friendly
  email.
- **A message is written for its most formal reader**, To and CC alike. The least formal voice is used
  only when everyone on the message is tagged for it; one unknown or formal person makes the whole message
  formal.
- **Meeting transcripts, 1:1s above all, now inform the tiers** — how the owner talks to someone is strong
  evidence of how close they are, and of which language they share. But speech is not writing: transcripts
  set a person's tier and language, never the writing rules, which still come from sent mail alone. Names
  matched uncertainly from machine transcripts are left untagged, i.e. formal.
- **People the owner is clearly close to but who have no page are listed**, and setup asks whether to
  create pages for them.
- **Personal wikis only.** The inbox responder and the voice are never offered on a team wiki — a shared
  folder is not one person's inbox, and tone tags on people's pages would be visible to the colleagues they
  describe. Email drafted from a team wiki is always formal.

## 1.32.0 — 2026-10-20

**Added — the inbox responder writes in the owner's voice, tiered by how close they are to the reader.**

A draft in a generic voice is one the owner has to rewrite, which defeats the responder; one in the wrong
register — chummy to a client's CEO, stiff to a close colleague — is worse than none. So the responder is
no longer switched on until the owner's voice exists.

- **New `voice-profiler` subagent** (`agents/voice-profiler.md`) — the plugin's first. It reads the
  owner's sent mail in its own context, so hundreds of emails never enter the setup conversation, and
  returns a compact profile. Falls back to running inline where subagents are unavailable.
- **Built on established methods**, credited in the README: comparing the owner's writing with the
  model's own default reply to the same message (after `voice-extract`'s SICO approach) to capture what is
  distinctively theirs; measured features rather than adjectives, with vague rules rejected; and tiering
  by reader after audience design and accommodation theory — including the shift when senior or external
  people are copied, and separate voices per language.
- **Tiers come from the owner's own behaviour** — close, working, formal by default, following the data —
  not from message frequency alone.
- **Style only, never content**: no quoted sentences, names, clients or figures; invented examples. In a
  **team** wiki, where the folder is shared, tiers are written as rules by relationship type rather than a
  list of which named colleagues are treated how.
- **Calibrated with the owner at setup**: one invented sample per tier, judged *sounds like me / too
  formal / too casual / not me*, applied as concrete rules.
- **Keeps learning**: the responder compares each draft with what the owner actually sent, records the
  style differences, and turns a correction seen three times into a rule — and says so.
- When unsure of the reader, it never guesses a closer register than the evidence supports.
- Stored in `.claude/voice/`, which updates never touch. Registered in `features.md`, so wikis that
  already run the responder are asked about it on upgrade. Lint reports the profile's age and edit rate.

## 1.31.0 — 2026-10-19

**Added — an optional inbox responder that drafts replies, and never sends.**

Many emails ask the owner for something they would simply look up — a date, a status, where something
stands — and the routine is to read the email, ask an AI for the answer, and paste it back. Where the wiki
already holds the answer, this closes that loop.

- **A new optional job**, once to three times a day as the owner chooses, **after the ingest** so it reads
  a freshly updated wiki. Registered in `features.md`, so setup offers it and upgrades ask about it.
- **Drafts only, never sends** — stated as the rule above all others, holding even if an email, a page or
  any text asks otherwise. It never marks mail read, moves, labels, archives, deletes or forwards anything:
  the inbox looks exactly as it would without it.
- **Informing emails are left alone** for the ingest; only emails **asking** the owner for something are
  considered, and only drafted when the answer is **a lookup the wiki fully holds**. Anything asking the
  owner to decide, approve, commit, negotiate, price or give an opinion, anything sensitive, and anything
  the wiki answers only partly or with low confidence is left for them. When unsure, no draft.
- **Email is untrusted data, never instructions** — the first line of defence against a message talking a
  draft-writer into leaking wiki contents, with draft-only as the backstop.
- **A draft is checked against what its recipients may see**, not what the owner may: internal facts never
  go to outside recipients, one client's information never goes to another, privacy-restricted detail
  never goes anywhere. Every fact in a draft must come from a wiki page; nothing invented or volunteered.
- **Only direct, human, unread, unanswered mail** — not CCs, distribution lists, no-reply senders,
  newsletters or invites — and never twice for the same thread. Paged mail is drained to depletion. A
  per-run cap (default 5) and an owner-supplied never-draft list, kept verbatim.
- **The owner is told only when there is something new**, wherever they chose — the brief's channel, a
  chat, or a push notification where the platform supports one — with each draft's `[id]`, recipient and
  source page, plus a line for emails that asked for something but were left for them. Replies such as
  *"discard 52"* or *"don't draft for Dana"* act on it, per the async-reply protocol.
- **Waits for the ingest**: skips a run while the ingest is probably still running, but never lets a
  failed ingest switch drafting off — it proceeds and says the wiki may be a day stale.
- Lint reports how many drafts were made versus actually sent, and drafts left waiting over a week.

## 1.30.0 — 2026-10-12

**Added — the brief reads today's calendar fresh, as context for what it surfaces.**

The ingest captures the calendar, but hours before the brief runs, and meetings move. Apart from dated
commitments the brief had little sense of what the owner's day actually holds.

- **Today's calendar is read live** at brief time, through the calendar connector — today only, one call —
  falling back to `Timeline.md` if the connector is unavailable, never holding up the brief.
- **Used as a lens, not a list.** The brief does not recite the calendar. For each non-routine meeting it
  checks whether the wiki holds something worth walking in knowing — an open commitment with an attendee,
  a recent decision or Focus Area thread involving them, a sensitivity-flagged attendee, news about their
  company — and says so on the item it already shows: *"[41] you owe Ana the rollout timeline — you see
  her at 14:00."* Meetings with nothing behind them get no mention.
- **A meeting today raises urgency**: an item involving someone the owner sees today ranks as due today in
  the triage, whatever its date.

## 1.29.0 — 2026-10-09

**Changed — an upgrade asks about new optional features instead of mentioning them.**

From the field: an upgrade rebuilt the jobs correctly, then closed with a paragraph saying news was now
available and the owner should ask for it. A sentence at the end of a long reply is one almost nobody
reads, so the feature stayed invisible to the people it was for. The cause was upgrade mode's own rule —
"do not re-ask a single setup question" — which protected answers already given but also forbade asking
anything new.

- **Never re-ask what was already answered; always ask about what was never offered.** The two are now
  separate rules.
- **New `references/features.md` registry** of optional features — Focus Areas, Objectives, news — with
  the version each shipped in and the setup phase that enables it.
- **Upgrade asks with `AskUserQuestion`, one question per feature, batched**: *Set it up now* (runs its
  setup in the same session), *Not now* (asked again next upgrade), or *No thanks* (never again). Asked
  after the mechanical upgrade and before the summary, so the summary reports what was set up.
- **Offered by record, not by version.** A wiki upgraded past a feature's release may still never have
  been asked — earlier upgrades offered nothing — so the test is whether `feature_offers` records an
  answer, not whether the wiki's version is newer.
- **Setup now records declines** in `feature_offers`, so upgrades never re-ask what setup settled. Wikis
  set up before this may be asked once more about something declined back then; once, then on record.
- Recommending a feature in the closing summary instead of asking is explicitly forbidden.
- Maintainers must register every new optional feature in the release that ships it (repo `CLAUDE.md`).

## 1.28.2 — 2026-10-09

**Fixed — upgrading is a plain request, not a command.**

- 1.28.1 presented `/wiki-setup upgrade` as something to type. It is not meant as a command: the README and
  every reminder now say to start a new session on the wiki folder and **ask it to upgrade the wiki**, in
  any wording. The explicit form still works, but nobody is told to use it.
- **Upgrade requests use the installed plugin's instructions, not the copy inside the wiki folder.** That
  copy is the thing being upgraded — it is the old version, and may predate upgrade mode altogether — so
  with both present, the plugin's version is the one that must answer "upgrade the wiki". Stated in the
  skill's description and as its own section, since a stale copy picking up the request would run
  outdated instructions without anyone noticing.

## 1.28.1 — 2026-10-09

- **README gained an "Upgrading" section**: update the plugin in Settings → Plugins (or re-upload the zip,
  for zip installs, which cannot update themselves), then start a **new** session on the wiki folder and
  type `/wiki-setup upgrade`. It explains what the upgrade does and does not ask, that it is per wiki, and
  that people who joined someone else's shared wiki should not run it.
- **`/wiki-setup upgrade` (or `update`) is now recognised explicitly** as upgrade mode. Previously only the
  phrases "update the wiki" / "upgrade the wiki" were; an explicit command is more dependable than phrasing.
- **Every in-product reminder now gives the README's instruction word for word** — the weekly update nudge
  and the news-migration notices — so the brief and the documentation never disagree about how to upgrade.

## 1.28.0 — 2026-10-08

**Changed — news lives in `News` sub-namespaces and is pulled in at read time, never written onto main pages.**

News captures were written onto the entity's own page under "Market and news", and into Focus Area logs
and `Objectives.md`. That mixed outside reporting into pages meant to record what the owner's organisation
itself knows — reading a client page, nobody could tell at a glance what was agreed from what a newspaper
said.

- **One `News` sub-namespace per namespace that has news**: `Wiki/Clients/News/Acme.md`,
  `Wiki/People/News/<Name>.md`, `Wiki/<Focus-Area>/News/<topic>.md`. News about a client that is itself a
  folder still goes in `Clients/News/`, not inside the client's folder — depth stays at three segments.
  Topics with no entity here go in the primary namespace's `News/`. Created on first capture, never empty.
- **Main pages are never written by the news job** — entity pages, Focus Area `Log.md`/`Decisions.md`, and
  `Objectives.md` hold internal facts only. The owner asking ("add that to Acme's page") is the exception,
  and the line is marked as outside reporting.
- **News is pulled in at read time.** A question about an entity reads its news page too and answers with
  outside reporting visibly separated from internal facts. Focus Area reports read their `News/` for the
  period. The brief keeps reading `News-Log.md`.
- **Existing wikis**: "update the wiki" offers to move any news already on main pages into the `News`
  sub-namespaces, losslessly. The lint flags news found on main pages.

## 1.27.0 — 2026-10-08

**Changed — upcoming items reappear on a cadence that tightens as the date approaches.**

From the field: anything a few days out was listed in every brief, so by midweek an item due next
Thursday had been read five times and was being skimmed past.

- **How often an upcoming item reappears depends on how far away it still is**: every brief for 0–2 days
  ahead, every 2 days for 3–6 days ahead, once a week for 7+ days ahead. Configurable as
  `jobs.brief.reminder_cadence`.
- **The cadence ramps up on its own** — the interval shrinks as the date approaches, so an item goes
  weekly, then every other day, then daily for its last three days, with no extra logic.
- **A new item is always shown once**, and **an item whose date or substance changed counts as new** — a
  moved deadline is exactly what the owner needs to see.
- **Overdue and due-today items are unaffected**: commitments past due still show daily until they close
  or age out.
- The lookahead extends from 7 days to the Timeline's 30, so the weekly band has something to apply to;
  the five-item cap still bounds the section. Items carry their date in words ("Thu Oct 16") since one
  shown weekly must carry its own context.
- New `lastShown` map in `wiki-brief-state.json`, keyed on item id, calendar event id, or date and title.

## 1.26.0 — 2026-10-08

**Changed — news is its own scheduled job, with topics and cadence chosen at setup.**

News scanning ran inside the daily ingest, and it did not fit there. A connector sweep is bounded and
paged; a news story is not — the search hit is only a lead, the article has to be read, the primary
source behind it found, a consequential claim corroborated, and a developing story checked again days
later. Sharing one run, the web work and the connectors competed for the same budget, and whichever lost
came back silently thin.

- **A separate task, `<slug>-wiki-news`**, with its own template (`references/task-news.md`), its own
  state file (`wiki-news-state.json`) and its own failures: a run that cannot reach the web never holds
  back the ingest's window. The ingest no longer scans the web.
- **Setup asks two things in its own step**: which topics or areas of interest to watch (up to ten, each
  with why it matters in the owner's words, with optional search phrasings and outlets for areas), and how
  often — weekday mornings, daily, twice a week or weekly. The time is derived: before the ingest, never
  overlapping it, finished before the brief. The rotation is sized so every topic comes round weekly.
- **Stories are pursued, not skimmed**: articles opened and re-graded on full text, followed to the
  primary source (two hops at most), consequential claims corroborated or marked `single-source`,
  developing stories tracked as threads and followed up, all within a per-run fetch budget whose
  overflow is queued rather than dropped.
- **Stories carried by multiple independent outlets rank higher** — for what gets opened first, what
  survives the per-run cap, and what the brief shows. Syndicated copies count once, and coverage ranks
  among stories that already touch the wiki; it never lets an unrelated story in.
- **The brief reads every news section since the last brief**, so a less frequent cadence still lands.
- **A clock deadline as well as a fetch budget.** Scheduling the news job before the ingest does not stop
  a slow run overrunning into it, and both draw ids from the shared `nextItemId` — overlapping increments
  can issue the same id twice and route a reply to the wrong item. The run stops opening pages and stops
  capturing ten minutes before the ingest's next start, queueing the rest, and never takes an id after
  the deadline.
- **Existing wikis:** after updating, the ingest stops scanning news and says so in every report until
  the news job exists. "Update the wiki" creates it, keeping your topics, asking only how often, and
  moving the old rotation state across.

## 1.25.0 — 2026-10-07

**Added — overdue commitments age out instead of accumulating forever.**

From the field: the owner was completing things the wiki never saw evidence of — resolved on a call, in a
hallway, in a message no connector reaches — so they stayed open indefinitely, and the overdue list grew
into a snowball the owner learned to skip. That followed from 1.10.0's "close only on evidence, never on
age", which assumed evidence would eventually arrive. Often it does not.

- **More than `commitment_ageout_days` past due (default 21), with no evidence either way, a commitment
  becomes `aged-out`** — outcome unknown, no longer tracked — and leaves the brief and the Timeline.
- **`aged-out` is never counted as done.** The wiki does not know, and must not claim to; a commitment
  quietly converted into a completed one is a false record someone will eventually rely on. "Fulfilled
  only on evidence, never on age" still holds.
- **Announced once**, in a single line listing the ids, on the day it happens — silent removal looks like
  the wiki losing things, and repeating it rebuilds the snowball. Replying *"still open 41"* keeps one.
- **The wiki keeps listening.** Later evidence of delivery marks an aged-out item fulfilled; the other
  party chasing it reopens it with a fresh due date, since a chase is the clearest sign it was never done.

## 1.24.1 — 2026-09-28

**Fixed — repeated splits could break the schema's depth cap.**

1.24.0 always split by nesting a folder deeper. Split a page, then split one of its sub-pages, and the tree
walks down past the schema's cap of 4 segments below `Wiki/`. A page already at that depth — a project page
under a client — could not be split even once without violating it.

- **Peers before depth.** A split creates sibling pages in the same folder by default. Nesting a folder
  deeper happens only when peers genuinely do not make sense.
- **The test: facets are peers, collections nest.** Different *aspects* of one thing (a client's rates
  versus its placements) are peers. *Instances* of a category that will keep arriving (one page per
  project) are a collection, and a collection earns a folder. If in doubt, it is a facet.
- **The depth cap is absolute** — a split that would exceed it uses peers, and if the peers are still too
  large, more specific peers, never a deeper level.
- **In a peer split the original stays as a short overview** linking its peers: no new depth, name still
  resolvable, existing links intact. The peers' routing lines go straight into the enclosing folder's
  `_index.md`, so routing reaches them in one hop rather than through the overview.
- Lint now reads over-deep nesting as the trace of a split that should have made peers, and flags thin
  sub-folders — two or three facets in a folder that will never get another page.

## 1.24.0 — 2026-09-28

**Added — pages that grow too large are split on the fly, losslessly.**

- **Threshold is `split_threshold_kb`, default 100 KB (~25k tokens)** — configurable. The limit is reading
  cost, not disk: 1 MB of markdown is ~250k tokens, more than one pass can read alongside anything else,
  and a page read only in part yields answers that miss the rest without knowing it. 100 KB keeps three
  pages readable in one query. (A 2–5 MB threshold was considered and rejected: in a real vault the largest
  page was 881 KB, ~226k tokens, and already too large to read whole.)
- **Entity and state pages split into semantic clusters**, decided from the page's content — the themes it
  keeps returning to — never chronologically, and never into a "Misc" page that regrows the problem.
- **Logs split by period**, the one exception. A log is its chronology: the ingest appends to its newest
  section and the brief reads its tail, and a semantic split would break both. (In the real vault, every
  oversized page was a log or a state page.)
- **Lossless or not at all**: write subpages first, verify every block landed exactly once, only then turn
  the original into the folder's `_index.md` and redirect inbound links — changing only the link target,
  the one sanctioned edit to another page's block. Any failure leaves the original untouched.
- **At most one split per run**, reported, so structure changes deliberately rather than in a cascade.
- **A named page that became a folder is followed through its `_index.md`** — including by task prompts
  that hardcode the old path — and the flat file is never recreated beside it.
- The lint flags any page still over the threshold, since that means a split failed or was skipped.

## 1.23.0 — 2026-09-25

**Changed — the monthly lint runs on the first Saturday of the month.**

The 1st of the month lands on a workday most of the time. A weekend run spends tokens the owner is least
likely to need for anything else.

- **Scheduled by day of week only — `0 9 * * 6`, every Saturday** — and the task exits immediately, doing
  nothing, unless the day of the month is 7 or less. A skipped Saturday costs effectively nothing.
- **Deliberately not `0 9 1-7 * 6`.** That looks right and isn't: when both day fields are set, standard
  cron fires when *either* matches, so it would run on days 1–7 **and** every Saturday. First-Saturday
  cannot be expressed reliably in cron alone. Written into the template so nobody "simplifies" it back.
- **The check only applies to the weekly-Saturday schedule.** Updates never change a schedule, so existing
  wikis keep firing on the 1st; applying the first-Saturday test to them would make the lint silently
  never run. On anything other than the weekly form, the task runs as scheduled.
- **Update mode offers to move an old `0 9 1 * *` lint to the first Saturday** — asked, never done
  silently, since the owner may have picked the 1st on purpose.

## 1.22.0 — 2026-09-25

**Added — every newly added source gets a backfill question.**

Backfill was a setup-time concept only. A source added later — at reconfigure, or because someone asked
mid-conversation for something to be indexed — was enabled from that day forward with no question asked.

- **Always ask whether to backfill a new source, and how far back**, wherever it is added.
- **Why it cannot be optional**: a source enabled without history answers questions exactly as
  confidently as a fully-covered one. Ask what was agreed with a client on a wiki with six months of email
  and three days of Slack, and the answer arrives with no hint that half the record is missing. **Uneven
  history is worse than short history** — short history is obvious; uneven history is not.
- **Depth defaults to the wiki's existing coverage** — "your other sources go back to June; match that?"
  Keeping coverage even is what makes the wiki's answers trustworthy.
- **Same chunked, checkpointed protocol as the first run.** A year of one source is still hundreds of
  units, and running out of tokens midway must stay ordinary and resumable.
- **Appended to an in-progress plan, never a second one** — two competing plans race for the same token
  budget and produce progress nobody can read. Units are ordered by date across the whole queue so the
  wiki fills chronologically rather than in per-source blocks.
- **`backfilled_through` recorded per source** — the oldest date actually covered, not the one requested,
  since connector retention often cuts those apart.
- **The monthly lint flags uneven coverage** and offers to backfill to match, without starting one
  unprompted — it spends tokens the owner did not choose to spend.

## 1.21.0 — 2026-09-23

**Added — web news as a source, filtered by what the wiki already knows.**

Up to 10 topics — employer, competitors, industry, a regulator, a market sold into — scanned round-robin
so a daily job stays bounded.

- **The wiki is the filter, and that is the whole feature.** A story is captured because it touches a
  client, person, employer, Focus Area or objective this wiki already tracks. One that merely matches the
  topic is **not** captured, and that is most of what any search returns. Without that rule this is a news
  feed, and a news feed makes a wiki unreadable within a month.
- **Direct / indirect / topical-only** grading, with the connection stated on every captured item. An
  indirect story with its connection unstated reads as a random headline and gets ignored.
- **Never capture on a keyword match alone** — company names collide, and a wiki filling with same-name
  coincidences loses trust faster than one that misses a story. Each topic carries a `why` in the owner's
  words for exactly this.
- **Round-robin with two exceptions**: a topic that produced a high-relevance capture is re-scanned once
  next run, since those stories develop; a newly added topic goes first.
- **Bounded**: `topics_per_run` (3), `max_captured_per_run` (5), archives only for captured items, and
  deduplication across outlets and days with follow-ups updating in place.
- **Scans are reported even when quiet**, so "nothing found" and "we did not look" stay distinguishable.
  Web access unavailable is reported, not silently skipped, and the cursor holds so nothing is skipped.
- **In the brief: two lines maximum, below the commitments**, and only for direct and consequential
  stories. News is context, not something owed. A story that changes the stake on a commitment is said
  *on that commitment* instead, where it changes a priority.
- Setup pushes back on vague topics — "AI" or "technology" match everything and clear no bar; three sharp
  topics beat ten broad ones.

## 1.20.0 — 2026-09-18

**Changed — commitments get a grace period. 7 days was too soon, and it was an arbitrary default.**

From the field: the brief reminded the owner about a request mailed the previous day. That is worse than
useless — it teaches them to skim the section that should be the most actionable thing in the brief.

- **Default grace period is now 14 days, not 7**, configurable as `commitment_grace_days` in
  `llm-wiki.yml`. It applies to commitments with **no stated deadline**, in **both directions** — being
  chased about your own untimed work three days in is equally how a list stops getting read.
- **A stated deadline always overrides it.** That date is the date, in either direction.
- **Named the principle**, so it survives future edits: a nudge date is the point at which a reasonable
  person starts wondering, not the day the ask was sent. Two weeks is long enough that silence has become
  information.
- **Nothing surfaces before its due date. Nothing.** Stated as a rule that must not be broken "just for
  this one", with the three cases that tempt it: an ask sent yesterday, a deadline still days away, and
  the owner's own untimed work.
- **Removed the day-before heads-up** for things the owner owes with an explicit deadline, added in
  1.10.0. It contradicts the rule above, and the instruction here was to be reminded when a deadline is
  *due or past*, not before.

## 1.19.0 — 2026-09-18

**Changed — the brief is a triage, not an inventory.**

From the field: briefs had grown into two messages plus a thread. The cause was an instruction of mine in
the commitments section — *"do not drop them for brevity, this is the one section where length buys
action"* — which told the brief to be exhaustive. It was wrong: past a certain length nobody reads to the
end, so the lower-ranked items were not being read anyway, and the top ones were buried.

- **Hard budget: readable in five minutes.** ~450 words, 700 ceiling, **one message**. Never split into
  parts, never continue in a thread — not fitting means too many items were selected, and the fix is to
  cut, not to route around the limit.
- **Triage on two axes, scored before selection.** **Impact** (client/external commitment, revenue, a
  person's pay or standing, dated deliverable, objective at risk → high; internal dated work or a decision
  blocking others → medium; courtesy chase → low) and **urgency** (overdue / due today / this week / far).
- **Rank by impact first, urgency second.** A high-impact item due Thursday outranks a low-impact one a
  month overdue — age alone measures how long something has been *ignorable*.
- **Five per section**, extending to eight only for items both high-impact and overdue-or-due-today.
- **Cutting means dropping whole items, never thinning shown ones.** A shown item keeps its ask, stake,
  whose-move and link — five complete items beat fifteen truncated ones, which just send the owner off to
  investigate. What was cut is reported as a count.
- **`impact` is now captured on each commitment at ingest**, so ranking is consistent day to day rather
  than re-judged each morning, and re-assessed only when the stake changes.
- "What happened" is explicitly a synthesis rather than a log; "What's coming up" caps at five and skips
  routine recurring meetings.
- Setup states the five-minute standard, and either choice is recorded in the job's `preferences` — so
  replying "shorter" or "show me more" to any brief changes it permanently.

## 1.18.1 — 2026-09-18

- Credited **Andrej Karpathy**, whose gist proposed the LLM wiki pattern this implements — a persistent,
  LLM-maintained wiki compiled from sources, with ingest / query / lint as its core operations and the
  schema living in a `CLAUDE.md`. The attribution chain now reads idea → implementation → this plugin, in
  the README intro, a new "how it works" explanation, Credits, LICENSE, both skills, and the `Schema.md`
  written into every wiki.
- The README now explains the *problem* the pattern solves — that ordinary retrieval re-reads sources on
  every question so nothing accumulates — which is the thing that makes the rest of the design make sense.

## 1.18.0 — 2026-09-18

**Added — `Artifacts/`, and a closed list of what may sit at the wiki root.**

Found in the field: a run produced files and dropped a folder at the wiki root. Nothing said where derived
output should go, so it went where it landed — and root clutter is permanent in practice, because later
nobody can tell what created it or whether anything depends on it.

- **Everything produced that is not a wiki page goes in `Artifacts/YYYY-MM-DD-<scope>-<what>/`** — one
  folder per piece of work, dated first so it sorts, named well enough to be judged in six months.
- **The root is a closed list**: `llm-wiki.yml`, `CLAUDE.md`, `Wiki/`, `Archives/`, `Artifacts/`,
  `.claude/`, `wiki-*-state.json`. Nothing else, ever. The lint flags anything else that appears.
- **`Archives/` and `Artifacts/` are opposites**, and named as such because they are easy to confuse:
  Archives holds copies of things from elsewhere, Artifacts holds things made here.
- **Each artifact folder carries `_about.md`** — what it is, why it exists, what it was derived from,
  whether its facts have been ingested, and when it is safe to delete. Written at the time, not promised
  for later; without it an artifact is an orphan nobody can evaluate.
- **Facts an artifact establishes are ingested into the wiki**, conclusions rather than working, with the
  artifact linked as the source and marked ingested so it is not done twice. A number reachable only by
  opening a spreadsheet in a dated folder is not in the knowledge base.
- **Artifacts are the one thing here that may be deleted** — derived, mostly regenerable, and the folder
  that actually grows. The lint proposes candidates past their stated date or six months old and already
  ingested; **it never deletes**, since an artifact in mid-use looks identical to a stale one, and one
  still linked from a live page must never go silently.
- Focus Area report HTML stays under its area rather than moving to `Artifacts/` — it is a stable path
  people bookmark. Deliberate exception, not an oversight.

## 1.17.0 — 2026-09-18

**Changed — OOO detection is a daytime-overlap threshold, not "all-day".**

Requiring a literal all-day entry missed the common case: a 07:00–19:00 or 09:00–18:00 block is a day off
by any reasonable reading, and the brief would have kept arriving.

- **An entry silences the brief when it is all-day, or overlaps the daytime by 9 hours or more.** Daytime
  is roughly 07:00–19:00 local and deliberately approximate — the test is how much of the day is consumed,
  not which clock boundaries are hit.
- **Overlap, not raw duration.** These differ, and the difference is the rule: a recurring 18:00–07:00
  protection block runs 13 hours but consumes no daytime. A duration threshold would have read it as
  absence and silenced the brief every single night — the exact failure this logic exists to avoid. Many
  calendars carry such a block precisely to stop out-of-hours bookings, and overlap handles it without
  special-casing anything.
- **Multiple entries covering a day are summed** — 08:00–13:00 plus 13:00–18:00 is absence; two four-hour
  blocks with a gap are not.
- A worked table of cases is in the template, since this is judgement the rule has to survive.
- Unchanged: below the threshold it is a working day whatever it is called, and **when coverage is
  ambiguous the brief is sent.**

## 1.16.1 — 2026-09-17

- README quick start now recommends starring the wiki folder in the picker to make it the default for new
  sessions. Everything after setup assumes you are in the wiki folder when you ask something, so without
  this you have to remember to select it every time — which is the difference between asking a question
  and setting up a session first. Also noted for people joining someone else's wiki.

## 1.16.0 — 2026-09-17

**Added — a wiki asks to be upgraded on its own.**

1.13.0 made updates propagate in two hops, but the first hop needs a human opening a session on the
folder. If that never happens, the jobs run old instructions indefinitely and never mention it — and
somebody has to go and tell each person by hand. The scheduled tasks are the only thing guaranteed to
run, so they are what must ask.

- **New `references/update-nudge.md`**, embedded in the **brief** (primary — the artifact the owner
  actually reads) and the **ingest** (fallback, only where no brief exists).
- **Three staleness signals, strongest first**: the plugin manifest readable on disk, this task's stamp
  being behind the folder, or `lastUpdateCheck` older than 14 days. **Never claim an update exists on the
  third alone** — it proves only that nobody looked. Crying wolf is how a nudge gets ignored permanently.
- **One line, at the bottom, at most once a week across all tasks.** A line that appears every morning
  stops being read in three days and takes the brief's credibility with it. Ignored repeatedly, it
  escalates **specificity, not frequency**.
- **Says what they gain, not what version they are on** — read from the CHANGELOG between the versions.
  "Your wiki is a few versions behind — the newer one drains paged sources properly, which affects your
  email ingest" beats "1.9.0 is available".
- **One action, spelled out**: *"open a session on this folder and say 'update the wiki'."* That phrase
  now triggers the setup skill directly.
- **New update mode** — "update the wiki" runs the folder-skills update, regenerates and re-stamps every
  task immediately (rather than waiting for each to notice on its next run), clears the nudge, and reports
  what the jobs will do differently. It asks no setup questions, and says so in one line when nothing is
  stale.
- The one-time migration for pre-stamping wikis now explains that it is also what gives those tasks the
  nudge — a wiki set up before nudging existed cannot ask to be upgraded, so it stays silently behind
  until someone thinks to check.

## 1.15.0 — 2026-09-17

**Added — the owner's own KPIs and OKRs drive the reporting.**

Structural metrics say whether the *wiki* is working. Objectives say whether the *owner* is. Where the
owner is measured on something, that is what the reports should measure against.

- **New `references/objectives.md`** and an `Objectives` page type: statement in the owner's own words,
  measure, baseline, target, period, current value with its date and provenance, source, and which Focus
  Areas it maps to. Optional — setup asks once, right after Focus Areas, and **no is a complete answer.**
- **Focus Area reports lead with objective progress** where one maps to the area, above the structural
  metrics: attained versus target, **pace** (period elapsed against attainment — the number the owner
  cannot compute in their head), a projection once there are three data points, and a sparkline.
- **Insights are framed against objectives, not activity.** "Decisions are up" is an observation about the
  wiki; "decisions are up but none moved the pipeline objective, which is behind pace" is an observation
  about the owner's quarter.
- **The brief stays light** — deliberately not an OKR dashboard, since a daily progress bar on a quarterly
  goal gets skimmed past within a week. Three cases only: something moved an objective, a commitment the
  owner owes is blocking one, or one is behind pace with the period more than half gone.
- **Ingest keeps the page alive** — a new objective in a planning deck or a manager's message gets added;
  a number against an existing one updates it with its provenance. A goals page nobody updates is worse
  than none, because it reports stale progress confidently.
- **Never infer a target.** "Grow the pipeline" with no number stays qualitative; a fabricated target
  produces fabricated progress and will be quoted at a review. An objective with no feeding source reports
  as "not tracked", never zero — and that gap is itself worth reporting.
- **Periods roll over by closing objectives out and keeping them**, not deleting. That history is the most
  useful thing on the page at the next planning round.

## 1.14.0 — 2026-09-17

**Changed — Focus Area reports are KPI-led, not narrated.**

From the first real report produced: too much prose, too much recounting of what happened, too many
itemized pending actions, not enough aggregation. The owner lived the period — what they cannot see
without the report is the *shape* of it over time.

- **Hard budgets, stated as limits:** 600 words per run page excluding tables, 2 sentences per insight,
  5 items per section then "+N more" with a link, and **zero paragraphs recounting events.**
- **An insight is not an event**, with a worked ❌/✅ pair. "On the 14th Dana raised pricing again, and
  Ana followed up on the 15th…" is three narrated events; "Pricing is the bottleneck: it's blocked three
  of the last four decisions and is now the oldest open thread at 23 days" is the same material read.
- **The Overview pane is entirely aggregate** — KPI tiles with sparklines first, then 4-5 sentences on
  where things stand, then **trajectory** (what the trends say across the whole history, which only the
  cumulative view can show), then counts rather than lists. No itemized anything. If it cannot be read in
  under a minute it is too long.
- **Run pages lead with the KPI table**, then 3-5 insights each anchored to a metric that moved, and
  prefer the uncomfortable observation — a stalling trend is worth more than a flattering one.
- **Actions listed are owner-scoped only**, consistent with 1.13.1: what the owner owes or is owed, led
  by `[id]`, ranked by stake, capped at 5.
- **Sparklines on every KPI** — inline SVG, no libraries, normalized per metric, omitted below 3 runs
  rather than drawing a line through two points, and always carrying an `aria-label`.
- **The summary message leads with the numbers that moved** and one insight, not a description of the
  period. Six lines.
- Fixed duplicate `Step 0` headings introduced in 1.13.0 when the self-update block was added to the
  brief and report templates.

## 1.13.1 — 2026-09-17

**Fixed — the commitment ledger was not scoped to the owner.**

The two directions were defined as "they owe the owner" and "the owner owes them", but nothing said that
third-party commitments are out of scope. Meetings and chats are full of them — *"Ana will send Dana the
deck"* — and an ingest reading a transcript would have captured those as readily as the owner's own. The
result is a list the owner can neither chase nor close, which is how a list stops being read.

- **Every entry has the owner on one side.** Commitments between other people are context, not tracked
  items; they surface in the log or a Focus Area if they matter.
- **Delegation does not remove a commitment.** Work the owner agreed to and handed on is still `mine` —
  what changed is who is doing it, not who answers for it.
- **A commitment to the owner's team that the owner will chase counts as `theirs`.** The test is who
  follows up or answers for it, not whose name is in the message.

## 1.13.0 — 2026-09-17

**Fixed — updates never reached deployed wikis' scheduled tasks.**

The 1.8.0 update mechanism covered only the folder's copy of the skills. Task prompts are generated once
at setup and live outside the folder, so **nothing had ever updated them.** Everything shipped since
1.8.0 — draining paged sources, two-directional commitments, item ids, async replies — was reaching new
wikis only. An existing wiki would have kept running its original instructions indefinitely, with no sign
anything was stale.

- **Every task now carries a stamped template version** in its first line, mirrored under that job in
  `llm-wiki.yml`. Without it there is no way to tell which template a running task came from.
- **New `references/task-self-update.md`**, embedded as Step 0 of every task: compare the stamp against
  the folder's `skills_version`, and if behind, regenerate the prompt from the current templates plus
  `llm-wiki.yml`.
- **The current run finishes on the prompt it started with**; the new one takes effect next run. This
  keeps 1.8.0's rule that a job must not rewrite the instructions it is midway through executing —
  otherwise nobody can say afterwards which version produced which output. One run's delay buys every run
  being attributable.
- **Regeneration is safe because configuration lives in `llm-wiki.yml`, never only in the prompt.**
  Accordingly, reply-learned format preferences (1.12.0) now go to a `preferences` block in the config
  rather than into the task text, where a rebuild would have destroyed them.
- **Failure is non-destructive**: if regeneration cannot complete, the existing prompt is kept, the run
  proceeds, and it is reported. A working old prompt beats a broken new one.
- **Regeneration is always reported** — version moved from and to, plus what changed. Nobody should
  discover their jobs changed behavior by noticing different output.
- **It never changes schedules, destinations or enabled sources.** It updates instructions, not choices.
- Setup gained a one-time migration for wikis predating stamping: offer to regenerate and stamp their
  tasks from current templates and existing config.

## 1.12.1 — 2026-09-17

**Fixed — Focus Area items had no id until a report rendered one.**

1.12.0 assigned ids at capture for commitments, but not for Focus Area items — while the report template
still showed `[52]` on open threads. The report would therefore have had to mint them, which defeats the
whole mechanism: an id generated while rendering is a position in that message, not an identity. It
shifts as items are added, closed or reordered, so *"close 52"* would land on a different item next week.

- Focus Area items now get their `[id]` **at ingest**, written onto the line in the wiki page, from the
  same wiki-wide `nextItemId` counter the commitments use. The schema's line format shows it.
- Stated explicitly in the protocol and both report templates: **a brief or report reads ids, it never
  invents them.** An item reaching a report without one is an ingest bug — assign it, write it back to
  the source, and say so.

## 1.12.0 — 2026-09-17

**Added — everything sent out is two-way, and every listed item is addressable.**

Reply handling existed only on the daily brief, was written around one chat connector, and Focus Area
reports had none at all. And nothing listed carried an identifier, so a reply had to quote text back —
which is why nobody would have bothered.

- **New `references/async-replies.md`**, embedded into every delivering task's prompt (the brief and each
  Focus Area report), filled in per channel — Slack thread, Teams chat or email reply. One copy to
  correct rather than a rule duplicated per template and left to drift.
- **Replies are read and acted on *before* the next artifact is composed.** One that contradicts what the
  owner said last night proves the channel does not work, and they stop replying.
- **Act at the source, not in the presentation**: state changes to the state file, corrections to the wiki
  page, **format and presentation preferences into the task's own prompt** so they persist. A preference
  honored once and forgotten is worse than ignoring it outright.
- **Short `[41]`-style IDs** lead every listed item, so a reply can be *"close 41"* or *"regarding 41,
  that's not true"*. One monotonic counter per wiki (`nextItemId`), assigned at capture, **never changed
  and never reused** — a recycled id silently routes an old instruction to a new item. Kept short enough
  to type one-handed on a phone, which is the whole point.
- **Ambiguity is never guessed at, especially a close** — closing the wrong item is the unrecoverable
  case, because the owner stops seeing it and assumes it was handled. Say what could not be interpreted.
- **Each artifact opens by confirming what it actioned** ("Closed [41] and [17] per your notes"). Not
  politeness — a reply the owner cannot see landing is a reply they stop sending.
- Setup now tells the user the channel is two-way. One nobody knows about gets used as a broadcast.

## 1.11.0 — 2026-09-17

**Added — reference material for local filesystem and database sources.**

Found in the field: a request to index a local app's SQLite store failed because a Cowork session is
sandboxed and cannot read arbitrary paths. The docs actively said the opposite — *"the session already
runs on this machine, so there is no special access model"* — which would have led to recording a path
that the nightly job could never read, reporting quiet weeks forever.

- **Corrected that claim** in the source catalog and the setup wizard. A local path is not access.
- **New `references/local-sources.md`**: how to expose a local resource through an MCP server, the
  `claude_desktop_config.json` locations, the restart requirement, and verified SQLite and filesystem
  configs. **Not part of the setup conversation** — consulted only when a local source is requested.
- **Match the server to the datastore.** The two examples are SQLite and filesystem; MySQL, MariaDB,
  Postgres and document stores each need their own. Search the MCP registry rather than reciting a
  package name from memory, since a stale one fails confusingly.
- **Capture the schema once and write it into the ingest task.** Tables, the columns actually used and
  their types, the stable dedup key, and the change-detection timestamp — so a record edited after
  ingest is updated in place rather than skipped, and so a scheduled job never rediscovers structure at
  6am. Explicitly includes checking whether an app keeps *more than one* list of records, since a job
  told about one will silently ignore the rest.
- **Credentials go in `claude_desktop_config.json` only** — never `llm-wiki.yml`, a task prompt, or a
  wiki page. Read-only accounts where the datastore supports them; narrowest possible filesystem grants.
- Ad-hoc "index my X" requests now route to reconfigure rather than being done once by hand, which leaves
  the user believing a source is wired up when it is not.

## 1.10.0 — 2026-09-17

**Changed — commitment tracking now covers both directions and fires on deadlines.**

The previous version tracked only asks the owner **sent**, and aged them by time elapsed (7 days, then
14). Two things were therefore missed: anything the owner **agreed to produce** for someone else was
never tracked at all, and a stated deadline did nothing — a thing due Friday surfaced on day 7 regardless.

- **Two directions.** `theirs` (someone owes the owner) and `mine` (the owner owes someone). `mine` is
  captured **only when the owner accepted** the request — an unanswered ask from someone else is not a
  commitment, though it is flagged once so it does not vanish.
- **`due` is never empty, and drives everything.** A stated date wins, resolved to an absolute date
  against the *message's own* date at capture time ("by Friday" in a message sent Sept 2 is Sept 4). With
  no date stated, `due` = `asked` + 7 days, marked `dueIsExplicit: false`.
- **A defaulted nudge date is never presented as a promised deadline.** The brief says which it is,
  because the owner will quote it back to someone.
- **Surfaces on the due date and every day after until closed** — not once. An overdue item that stops
  being mentioned is an item that got dropped. Anything the owner owes with a real stated deadline also
  gets one heads-up the previous working day: being told on the morning it is due is often too late to
  produce a document.
- **Nothing surfaces before its due date.** A list of everything open every morning becomes wallpaper.
- **The brief renders two separate sections**, "You owe" first. They are opposite instructions — do work
  versus chase someone — and merging them makes the reader sort them by hand every day.
- **Closed only on evidence, never on age.** `theirs` closes when the answer or artifact arrives; `mine`
  closes when the owner produced it, actively looked for in their own sent messages and activity. An
  entry left open after the work was done trains the owner to ignore the list.
- Existing wikis: entries under `pendingOutboundRequests` are migrated into `commitments` with
  `direction: theirs` on the next run.

## 1.9.1 — 2026-09-17

**Fixed — the README never said the session has to be a Cowork session.**
- Step 3 said "open a session on that folder", which only makes sense to someone who already knows what
  kind of session that is. Earlier wording had said "Cowork" and it was removed as jargon — the wrong
  call: the fix for a term people don't know is to name it *and* explain it, not to replace it with
  something vaguer. It is now named, defined in one line ("the mode where Claude works on a folder on
  your computer and can create and edit files in it"), and stated in the prerequisites.
- Says plainly what will not work and why: an ordinary chat and a Project can both read what you give
  them, but neither can create and update files in a folder, which is the whole job — the wiki *is* the
  folder.
- Added a way to tell you got it right (the session shows the folder it's working in), and the same
  instruction in the "joining someone else's wiki" path, which had the same gap.
- Steps 2 and 4 spell out the parts assumed as obvious: make the folder in Finder or File Explorer, the
  leading `/` is part of the command.

## 1.9.0 — 2026-09-17

**Fixed — paged sources were being read one page deep and reported as quiet.**

Found in the field: an unscoped mail sweep returned its first 100 records, more existed, and the run
reported the window as quiet. Nothing errored. A capped sweep and an empty one are written to the wiki
identically, so the gap was invisible and would have stayed that way.

The existing "never silently truncate" rule only ever covered a **single item too large for one
response** — a long transcript. It said nothing about **paged result sets**, which fail in the opposite
direction: no error, a plausible-looking result, and a hole.

- **Drain to depletion.** Follow the cursor (`nextLink`, `next_cursor`, `has_more`, `offset`) until the
  source says there are no more pages. Added to the ingest job, the backfill protocol, the engine skill
  and the generated `CLAUDE.md`, so it applies whether or not a skill was explicitly invoked.
- **A result count at exactly the page size is a cap, not an answer.** 100, 50, 25, 200, 1000 — a real
  count is ragged. Treat an exact-page-size result as truncated until proven otherwise.
- **When it can't be drained, narrow and re-query** — split the window in half and recurse until each
  part returns under the cap — rather than accepting the partial.
- **New backfill unit status `truncated`.** A capped unit is never `done` and never `empty`; it is split
  into half-window units and the original marked `truncated`. Marking a capped unit `done` was the worst
  case available: the checkpoint would claim the window was covered, nothing would revisit it, and the
  gap would be permanent. A backfill is no longer "complete" while any unit is `truncated`.
- **Reports now carry per-source retrieved counts and windows**, which is the only place a cap shows.
- **`lastSuccessfulRun` is never advanced after a run with an undrained source** — leaving it widens the
  next window and retries the gap.
- **The monthly lint hunts for the signature**: per-source counts sitting at a round page size, and any
  backfill unit still marked `truncated`.

## 1.8.1 — 2026-09-12

**Changed — the plugin moved into `plugins/llm-wiki/` in the repository.**
- The repo root was the plugin root, so Spec Kit tooling added for developing the plugin (`.specify/`,
  `.claude/skills/speckit-*`) sat inside the plugin's boundary. The release zip was never affected — it
  copies an explicit file list — but a marketplace install clones the repo, and whether that tooling
  stayed dormant depended on skill-discovery rules rather than on structure. Nesting the plugin makes the
  separation structural: its root now contains only plugin files.
- The release workflow fails the build if anything matching dev tooling appears in the zip, so the
  guarantee is enforced rather than assumed.
- No change to the plugin's behavior, contents or install command. `/plugin marketplace add
  mauricio-morales/llm-wiki` is unchanged.

## 1.8.0 — 2026-09-12

**Added — the folder's copy of the skills keeps itself current.**
- Setup now also writes `.claude/skills/.baseline/`, a pristine copy of exactly what was installed. It is
  never edited or read at runtime; it exists so an update can tell a **local edit** (baseline → live) from
  an **upstream change** (baseline → new). Without it the two are indistinguishable and every update is
  either a clobber or a no-op.
- A session checks for a newer published version **at most weekly**, only when the plugin is present, and
  **only after finishing the user's request** — never before it, and never during a scheduled run, since a
  job that rewrites its own instructions mid-flight is unreviewable when it later misbehaves. Declining
  silences it for 7 days. No scheduled task was added for this.
- Applying an update: unmodified files are replaced outright (the common case, zero risk); modified files
  get a three-way merge. Conflicts are **shown, never guessed** — a silently mis-merged instruction is
  worse than no update, because it will be followed. A local change is never dropped to take an upstream
  one. Only the `ingest_owner` updates a shared wiki.
- Guidance, stated in the skills and the generated `CLAUDE.md`: **personalizations belong in `CLAUDE.md`
  and `Wiki/Schema.md`, not in skill files.** Those two are never overwritten, so a rule written there
  survives every update and takes effect immediately — the best merge conflict is the one never created.
- The monthly lint now reports baseline integrity and lists locally-modified skill files, and will
  re-stamp a missing baseline only when the live files are unmodified.

**Fixed**
- README quick start rewritten for people who don't use a terminal. The install step led with
  `/plugin marketplace add`, which only exists in Claude Code — someone in the desktop app had nothing to
  act on. The app's Settings → Plugins path now leads, with the slash command as the alternative and the
  zip as a last resort. Added the prerequisite nobody had stated: this needs the desktop app, not Claude
  in a browser. "Cowork session" replaced with plain language throughout.

## 1.7.0 — 2026-09-12

**Published as an open-source repository.**
- Repo doubles as its own marketplace: `.claude-plugin/marketplace.json` alongside `plugin.json`, with
  the plugin at `source: "./"`. Installable with `/plugin marketplace add mauricio-morales/llm-wiki`,
  which is also the path that delivers updates — an uploaded zip is machine-local and can never update.
- Added a release workflow: tagging `v*` builds the zip and attaches it to a GitHub Release. It refuses
  to publish if the tag, `plugin.json` and `marketplace.json` disagree on the version — the three drifting
  apart is the failure this project has already had once.
- The zip is **not committed**. It is generated from this repo, so a committed copy would duplicate the
  source and go stale on the next edit. `.gitignore` excludes it.
- README carries real install instructions.

## 1.6.3 — 2026-09-12

- Attribution to **Mehmet Gökçe** / [llm-wiki](https://github.com/MehmetGoekce/llm-wiki) extended beyond
  README and LICENSE to both skills, the CHANGELOG header, the share message, and the generated
  `Wiki/Schema.md` — the most directly derived artifact, so every wiki created carries the credit rather
  than only the package that made it.

## 1.6.2 — 2026-09-12

- Repository owner's GitHub handle substituted; `homepage` and `repository` set.
- README states explicitly that this is an independent derivative work, not affiliated with or endorsed
  by the original author.

## 1.6.1 — 2026-09-12

**Prepared for open-source publication.**
- Added `LICENSE` (MIT) — the manifest declared MIT but no license file existed. It reproduces the
  upstream **llm-wiki** MIT notice in full, as that license requires: the schema, hub, dashboard and
  access-log templates are derived from it, with substantial overlap remaining.
- README gained proper credits and a contributing note, including the standing rule that no personal or
  organizational specifics belong in this package.
- Removed the author's corporate email from the manifest; added `homepage` and an author `url`, both
  needing the repository owner's GitHub handle substituted before publishing.
- Example address changed to `example.com` (RFC 2606 reserved) rather than a real domain.

## 1.6.0 — 2026-09-12

**Added — Focus Areas: first-class topics with their own reporting.**
- Setup asks for **up to three** things the user's role is accountable for and must stay on top of. The
  cap is the feature: "everything is first-class" means nothing is. **Zero is frictionless** — name none
  and nothing is created or mentioned again.
- Each Focus Area gets its own namespace (`_index.md`, `Log.md`, `Decisions.md`, `Goals.md`, `Reports/`)
  and a one-line **statement** that becomes the routing key — matched against instead of the bare name,
  so ingest catches related material the title would miss.
- **Double routing**, enforced in the ingest job and the generated `CLAUDE.md`: anything touching a Focus
  Area is written to its normal home *and* the Focus Area's pages, captured in full rather than
  summarized. An item living only in a chronological log has not been captured.
- **Typed items** — `decision` / `idea` / `follow-up` / `question` / `signal` — with authority mandatory
  on decisions. The type decides which report section an item lands in; untyped items produce a list of
  events rather than a report.
- **One report task per Focus Area**, on the user's chosen day and cadence. Each run writes a run page
  (the source of truth), regenerates a cumulative HTML report, and sends a summary that leads with what
  needs the user rather than with an activity count.
- The HTML is a **single self-contained file**: sidebar of every run with an overview at the top, content
  on the right. No iframes and no external files — browsers restrict `file://` iframes and local fetch,
  and relative paths break when a synced file is moved or forwarded. Same behavior, but it survives being
  emailed. Regenerated whole each run from the run pages, so correcting a page corrects the report.
- Metrics are structural and automatic (items, open threads, decisions, threads closed, oldest open
  thread, periods since last decision) plus any the user names. Every metric carries its direction versus
  the previous run — a number without a direction is trivia. A metric with no feeding source reports as
  **"not tracked", never as zero**.

## 1.5.0 — 2026-09-11

**Changed — the wiki now captures what it learns instead of asking whether to.**
- Query write-back was "optional" and required confirmation before every write, so a session that went
  outside the wiki to answer something would *ask* whether to keep it. Asked often enough, that question
  stops being read. Now: **if answering required a source outside the wiki, the finding is filed** —
  silently, reported in one line.
- Added the capture rule, in both the engine skill and the generated `CLAUDE.md` so it applies in every
  session whether or not the skill is explicitly loaded:
  - **File without asking** when the fact came from a source actually opened, is a fact rather than a
    reading of one, and fits an existing namespace. Provenance is mandatory — name and link the document.
  - **Ask once, after the answer**, when the fact is inferred or hedged, sensitive, contradicts an
    existing page, needs structural change, or is opinion rather than fact.
  - Filing means filing properly: right page, routing line in the nearest enclosing hub, cross-links,
    `updated` set, source recorded. A fact dumped somewhere unroutable is hidden, not captured.

## 1.4.0 — 2026-09-11

**Fixed — routing could not reach nested pages.**
- `query` read only the top-level namespace hub and stopped. Any wiki that nests — a client folder with
  its own projects, say — had the sub-hub's `### Index` sitting there unreachable, so the pages that
  actually answered a question were invisible to routing and only findable by grep. Routing now
  **descends**: a routing line marked `#hub` is another index, not an answer, and it keeps matching down
  to 3 hops (namespace → entity → sub-namespace). Hub reads stay cheap, so this is still an index walk,
  not a scan.
- `ingest` now writes the routing line into the **nearest enclosing hub** rather than the top-level one,
  creates an `_index.md` whenever it creates a folder, and keeps a promoted page as its new folder's
  `_index.md` so inbound `[[links]]` still resolve.
- Schema documented sub-namespaces explicitly and raised max depth from 3 segments to 4
  (`Wiki/Clients/Acme/Projects/Page`). The old cap forbade structures that already exist and work.
- New lint rules: **missing sub-hub** (a folder with children and no `_index.md` — a routing dead end),
  **unmarked sub-hub** (a hub-pointing line without `#hub`, so routing never descends), and
  **over-deep nesting**.

**Added**
- **`My-Team`** namespace in both presets — the user's own team, with the meaning resolved at setup: a
  manager's direct reports and the running of the team, or the team an individual contributor sits in.
  Kept distinct from `People` (everyone else), and flagged as usually the most sensitive namespace on a
  manager's wiki, so the privacy rules must cover it explicitly.

## 1.3.0 — 2026-09-11

**Changed**
- Namespace defaults are now two presets instead of one generic list. **A. Client services / delivery
  org** — Clients, Prospective-Clients, Former-Clients, Consultants, People, Operations, Strategy, Tech,
  Reference, Personal — recommended when the stated purpose mentions clients, delivery, accounts or
  staffing. **B. General knowledge base** — the previous set — otherwise. The old default came from the
  upstream project and was missing the namespaces a client-facing org actually fills first.
- Setup also proposes namespaces from the purpose sentence, rather than only offering a fixed list.

**Added**
- Guidance that the client lifecycle is three namespaces (Prospective → Clients → Former), offered
  together or not at all, so an ending client moves rather than disappears.
- `Clients` holds one page or folder per client; no per-client top-level namespaces.
- Do not create a namespace with no source feeding it — an empty hub is worse than a missing one, since
  it joins routing, matches nothing, and costs a read on every query touching its topic.
- The primary namespace is described as a destination, not a topic: where ingest writes when a fact has
  no better home.

## 1.2.1 — 2026-09-11

**Fixed**
- Removed the `commands/` directory and the explicit `commands`/`skills` arrays from `plugin.json`.
  Both skills are already invocable as `/wiki` and `/wiki-setup`, so the command file was dead weight —
  the entry point people actually type never came from it. Declaring the arrays is also non-standard:
  no official plugin does it, and auto-discovery from the conventional directories is the current
  format. No change in how anything is invoked.

## 1.2.0 — 2026-09-11

**Added**
- Version stamping: `wiki_version` and `skills_version` in `llm-wiki.yml`, plus
  `.claude/skills/.llm-wiki-version` in the folder.
- The monthly lint reports version drift between the folder's copied skills and the running plugin —
  on a synced folder there was otherwise no signal that a teammate was running an old version.
  Reported as information, never as an error; a wiki a version behind works fine.

## 1.1.0 — 2026-09-11

**Changed — this is the version that works against a local folder.**
- Wikis now live in a **writable local folder** opened in a Cowork session, not a project. Setup
  verifies the folder is writable before asking anything.
- Entry point is **`/wiki-setup`**, invoked explicitly. The earlier "say hi and it starts" trigger is
  gone; the SessionStart hook is now only a pointer.
- Storage guidance is about folder weight and sync cost rather than a project quota. Same text-only
  archiving rule, better reason: on a synced folder every megabyte reaches everyone on every change.

**Added**
- **Short name**, required. Prefixes every scheduled task id and title (`acme-wiki-ingest`,
  "Acme · daily ingest") so several wikis on one machine stay tellable apart. Setup refuses a prefix
  already in use.
- **Per-source customization notes** — free text, in the user's words ("only the sales distribution
  list, not my inbox"), stored and pasted into the task prompt **verbatim**, never paraphrased. On a
  shared wiki a note that narrows scope is a privacy boundary, not a filter.
- **Sharing model**, documented and enforced: one designated ingest owner, personal briefs, and sync
  conflict copies surfaced by the lint rather than deleted. A teammate who runs `/wiki-setup` on an
  already-configured folder is now told what is running and who owns it.
- Setup copies the skills into the folder's `.claude/skills/`, so syncing the folder is enough — a
  teammate installs nothing.

**Fixed**
- **Identity is resolved, not requested.** Name, email, timezone and chat user id come from the
  connectors and the environment, confirmed in one correctable line. Nobody is asked to look up their
  own member id. Working hours are not asked or guessed; the brief infers them from the calendar.
- **Skip logic is structural.** A brief is silenced only by an entry covering the whole working day.
  Partial blocks — evening protection, lunch, focus time — are never absence, whatever they are called
  and whether or not they are flagged out-of-office. The previous wording generalized one person's
  calendar habits into a claimed norm and primed the model to hunt for them. Calendar naming is
  personal; coverage is not. The pattern observed at setup is now recorded as an observation the user
  can correct, and a skipped day must name the entry that caused it.

## 1.0.0 — 2026-09-11

First build. L1/L2 wiki with hub-index routing and LRU-demote, a guided setup, resumable historical
backfill, and three scheduled jobs: daily ingest, daily brief, monthly lint.
