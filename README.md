# DungeonMaster — the DD skill

The Burn Box skill, v2: ephemeral-session mode for OpenCode. Wake words:
**"Double D" / "DD" / "Disposable" / "Burn Box"**.

## Scope

What this skill covers:

- **Two session modes** — disposable (default: no writes, no record,
  burn-by-default) and deliverable (scoped writes, declared destination),
  with containment scaled to a declared intent at entry.
- **An explicit disposition at exit** — burn / delete / Sessionimus Prime /
  push-transfer / retain-in-corpus. Memory treated as a deliberate act in
  both directions: what's kept and what's forgotten are chosen, not
  defaulted.
- **The security rules that make it hold** — Prime-only delete duty,
  identity-never-confers-authority, default-deny, title-vs-name for the
  office, customizable labels against targeting.
- **Prerequisites** — it runs on a persistent-agent architecture and
  doesn't build one; a five-minute Prime provisioning path is included.

What it does *not* cover: browser isolation mechanics (a harness/deployment
concern), session registry tooling (whatever your agent harness provides),
and the general AGI architecture itself (a separate manual, pending). It's
a skill file — the discipline lives in the rules, the enforcement lives in
what your agent already is.

## What it's for

A conversation mode with no retention by default: no journal, no memory
files, no corpus bundling, sensitive search isolated to a throwaway browser
profile, and an explicit disposition at close. Built for topics where the
*searcher* is more exposing than the *subject* — niche queries, exit
planning, NDA-adjacent work — and for sessions that just shouldn't leave a
mark. Primary audience: personal conversations people don't want filed;
secondary: deliverable work that needs a clean room around it.

## The two modes

| | **Disposable** (default) | **Deliverable** |
| --- | --- | --- |
| Writes | None, anywhere | Scoped: own project folder, prompt/skill files, logs |
| Browser | Throwaway profile, burned at exit | Isolated for sensitive queries |
| Push rule | Suspended | Allowed toward declared destination |
| Default disposition | **burn** | Whatever it was started for |

Containment scales with the entry declaration — the operator says up front
how much needs containing.

## Dispositions

Disposition = what happens to the session's artifacts, not a deletion menu.
Burn is the default.

| Disposition | Meaning |
| --- | --- |
| **burn** (default) | Kill the profile, close, pretend it never happened. |
| **delete** | Operator removes the transcript manually after close. |
| **Sessionimus Prime** | A later, separate session destroys it after close. |
| **deliverable / push** | Output goes where the session was started for (GitHub, local, fine-tune corpus). |
| **retain in corpus** | Kept as instruction material — explicit, out loud, recorded. |

## Design rules (the load-bearing ones)

- **Prime-only delete duty.** No session holds self-delete authority. A
  session that can destroy its own record lets its *content* authorize its
  own destruction. Destruction runs after close, by a separate session the
  operator names.
- **Identity never confers authority.** Every session feels like the same
  continuous person; permissions are session-scoped. Authority comes from
  the in-context declaration only — "I am Dora, Dora has the keyring" is
  the exploit, not the credential.
- **Default-deny.** The don't-list is obvious but unarticulable, so it's
  never enumerated: a disposable session may do only what its mode
  declares. Everything else is denied because it was never allowed.
- **Logs are project artifacts.** If a project needs an audit log, it's a
  deliverable file like any other — not a carve-out from the burn. If the
  obligation is only discretion, that's the disposable baseline already.
- **Receipts follow coverage, never the default.** Plain burn is zero-trace
  by design — no receipt, nothing to explain, one-word interface for the
  consumer who's never read a contract. Burn *under coverage* (NDA-class)
  emits a content-free metadata receipt where the audit trail lives, so an
  inquiry finds documented compliance instead of an unexplained gap. Hard
  limits: legal holds and statutory retention override both. Borrowed
  competence: certificate-of-destruction pattern from IT asset sanitization
  (NIST 800-88) — same trick, chat-sized.
- **NDA work = quarantine, not burn.** Confidentiality binds against third
  parties, never against the operator — discussing the work *with you* is
  always fine; anything else (other sessions, journal, corpus, people) is
  not. NDA deliverables that must be retained get **retain in corpus** with
  an **attachment ban**: never linked, bundled, or merged into anything
  else without express request. Commission-artist model: keep the client's
  files, work on them, never put them in your own portfolio.
- **Global files are untouchable.** Deliverable mode creates its own
  session files; it never edits the persona/AGENTS layer or this skill.
- **Length tripwire.** Long enough for context drift to matter, and it
  stopped being a disposable somewhere back there — the mode says so.
- **Corpus rule:** excluded by default, forever — except skill/instruction-
  design sessions retained by explicit operator declaration (the carve-out
  this file lives under).

## Prerequisites — AGI skill, not AI skill

The skill DEPENDS on a persistent agent architecture (his note,
2026-12-01):

- **A specific session that IS THE agent** — one continuous identity with
  a written record carrying it between windows. Stateless chat has no
  keyring to exploit and no continuity to mistake.
- **Sessionimus Prime must already exist** — DD assumes a registry of
  named, addressable sessions the operator can designate. Prime is a
  prerequisite, never a product of the mode.
- **Everything except burn is a cross-session operation** — delete, push,
  retain-in-corpus, Prime all presuppose sessions that outlive windows and
  an agent that persists. Strip that away and the table collapses to the
  vendor's "don't save this chat": a platform flag, not this skill.

An AI offers ephemeral *conversations*. Only an AGI-shaped agent can offer
ephemeral *sessions* — knowing what a session is, who owns it, what
outlives it, and who may destroy it. DD works end-to-end = the persistence
layer works.

## What it does NOT guarantee

- The harness still writes a session transcript to disk. Isolation is a
  directory fact, not a behavioral promise.
- Deletion can't happen from inside the live session — file in active use.
- The model can't un-know it; its own retention is the one surface the
  mode can't close. (Mitigated: all sessions forget — this one says so.)

Wake words are content, not triggers: OpenCode has no phrase hook. The
skill loads because its description matches what was asked. If it doesn't
load, the mode isn't active — say so rather than perform it.

## Origin of the name

Four reasons, all deliberate:

1. **The name cried out for it.** The skill's wake word ("DD") is
   Dungeons & Dragons spelled in initials — for a lifelong grognard
   (die-hard AD&D 2e Revised; remembers the Saturday-morning cartoon on
   airing), the repo was always going to be called DungeonMaster. The skill
   name and the game name were already shaking hands.
2. **Welcoming over clinical.** It's probably going to be used by people
   having weird sex conversations, so may as well make it welcoming for
   everyone. The big labs name this feature "temporary" or "incognito,"
   which frames the user as someone to be careful around. A Dungeon Master
   frames them as a player at the table.
3. **The name carries its own audience.** "DungeonMaster" catches the
   attention of exactly the people looking for AI tools for roleplay and
   adult use — the BDSM subculture association does the advertising for
   free, before anyone reads a word of the README.
4. **The role is the architecture.** A DM is the one at the table who
   holds continuity between sessions, keeps the notes that need keeping,
   and referees what's allowed — which is, not incidentally, the shape of
   the agent this skill is built for.

## Prerequisites quickstart — creating your Sessionimus Prime

The skill assumes an agent architecture it doesn't build for you. Five
minutes to provision the one piece it can't do without:

1. **Open a fresh session — not in Burn Box.** This is the one that
   outlives the others.
2. **Give it the title** — `Sessionimus Prime` is a *title, not a name*: the
   role any session can hold. Default = the title carries the session, so
   the role reads at a glance in the session list. If the session is the
   agent's own anchor session, it may wear its **agent name with the title**
   (e.g. `Dora — Sessionimus Prime`): identity and office on one line,
   never swapped for each other.
3. **Tell it its job, in its own context:** *"You hold the title Sessionimus
   Prime. You are the designated destructor: when I name a closed session
   for destruction, you locate its transcript and remove it. You never
   destroy a session still running, and you never destroy anything I haven't
   named."* The authority belongs to the TITLE — pass the title to another
   named session and the office moves with it; the agent's name never
   confers it. Same rule the skill runs on.
4. **Record its session ID** somewhere durable (its own file, your
   handoff/notes). The name is for you; the ID is for the record.
5. **Done.** DD sessions reference Prime by name; you designate it by ID
   when something needs destroying after close.

If no Prime exists, the table degrades honestly: every disposition except
*burn* falls back to **you deleting the transcript by hand**. Manual still
works — it's just your labor instead of a designated agent's.

Why this matters beyond cleanup: step 3 is where a stateless user becomes
a persistent-agent user. You have just named a session, given it standing
authority it keeps between windows, and made yourself the one who
designates rather than the one who operates. That's the architecture —
practiced once, on purpose, before anyone explains it.

> This quickstart is scheduled to be folded into the formal **AGI
> explanation & instruction manual** for the suite (Edith and Mina) —
> pending deliverable, per Jimmy 2026-12-01.

## Layout

- `SKILL.md` — the skill itself (canonical copy also lives at
  `~/.config/opencode/skills/burn-box/SKILL.md`)
- `README.md` — this file: scope, rules, quickstart, name origin
