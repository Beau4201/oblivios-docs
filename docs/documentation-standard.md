# Documentation standard

One documentation style for the whole repository. Every fact has exactly one
home, and a changed fact is changed in every record that states it.

## Where a fact lives

| Fact | Home |
| --- | --- |
| A decision and its rationale | [`decision-log.md`](governance/decision-log.md). A decision changes only through a new entry that names what it supersedes. |
| Current state, open work, pending owner decisions | `status.md` (index) and the `status-*.md` record of the area, edited in place |
| A tool behaviour, lesson, dead end or working command | The engineering notes of the area, in full detail (exact command, error text, cause, working alternative): `docs/architecture/*-engineering-notes.md` or `build-and-signing-engineering-notes.md` |
| Test or device evidence | A row in `validation-matrix.md` |
| A verification or investigation | `docs/research/<topic>.md`: question, method, evidence, conclusion |
| A design | `docs/superpowers/specs/<date>-<topic>-design.md` |
| A review or an audit, and the rules for one | `docs/reviews/<date>-<topic>-<review\|audit>.md`; rules in `code-review.md` |
| A recurring defect class, its right pattern and its check | `defect-catalogue.md`; its detectors in `tools/review/defect_rules.py` |
| Work that is still open | `docs/superpowers/plans/`. Delete the plan when the work is done and move any residue to the status record of the area or an ADR. |
| A device incident or audit | `docs/devices/<device>-<topic>-<incident\|audit>.md`: summary, cause, fix, evidence |
| A build or release record | `build-log.md` |
| Product intent and requirements | `oblivios-product-compass.md`, `requirements.md` |
| How agents work with the owner: rules and preferences, with the date of the correction | `owner-working-rules.md`; design, logo and site rules in `owner-design-rules.md` |

## Not allowed

- Session records, transcripts, chronological logs and handoff prompts. A next
  session starts from `status.md` and the router, and looks decisions up in the
  decision log by ADR id; the decision log and the validation matrix are never read whole.
- A second statement of a fact that already has a home. Link to the home.
- A second store of project knowledge outside this repository: the auto-memory of the tool, the notes folder of the desktop app, work notes, ledgers, checkpoints, hand-over files, a scratch file kept past the session. The one exception is the untracked `.claude/local-server-memory.md`, which holds access coordinates only and never enters a commit.
- Dutch text. All documentation is English.
- A "superseded" banner on a record that is still wrong. Correct the record or
  delete it.

## Style

- Impersonal and factual. No first person, no narrative of who asked what.
  "The owner" is acceptable where a decision belongs to the owner.
- Documents in `docs/guides/` are the exception: they are written to the reader in the
  second person, in plain words, and every other rule of this page still holds for them.
  Start here and Build with it speak as the maker in the first person; the brief for
  AI agents and its question list name the maker, because an AI that reads "I" takes it for itself.
- State is present tense. Evidence is past tense with a date.
- `status.md` and the `status-*.md` records hold durable state only. Timestamps, free disk space, load,
  process IDs, build status and what is currently on a device are snapshots:
  they belong in evidence records with a date, never in a status record.
- Every document starts with an H1 title and a first paragraph that states its
  purpose.
- No host, account, LAN address, device serial or Bluetooth address.
- Link with relative Markdown links. A backticked repository path must exist.

## Names

A name says what the thing is to a reader who was not in the session that made it (owner, 2026-12-15).

- Dated records: `<date>-<topic>-<kind>.md` with `<kind>` one of `design`, `review`, `audit`, `whole-branch-review`; a plan is `<date>-<topic>.md`. Undated: `<topic>.md`, `<area>-engineering-notes.md`, `status-<area>.md`.
- The topic is words. It holds no image or build number, ADR id, commit hash, row id or ticket number, and none of `final`, `new`, `old`, `v2`, `misc`, `notes`, `tmp`. Lower-case kebab, ASCII, no spaces.
- A patch file is `NNNN-<short-summary>.patch` (owner, 2026-12-15, after 403 names cut mid-word). `NNNN` is the apply order within the directory, never changes and is not used again after a fold (ADR-575). The trailer `Patch-File: <package>/<NNNN-short-summary>` of its commit names the file, and `export-patches.py` writes it. The summary is written by hand, not the slug that git makes: at most 46 characters, whole words, lower-case kebab, saying what the patch does. No `oblivios-` prefix and no area prefix (the path already names the area and the project), and no ADR, row or finding id. The `Subject:` inside the patch is untouched, because `git am` lands it as the commit message. A rename of a patch file changes every reference to it in the same commit.
- A design reference page is `<topic>-<date>.html` in `docs/design/`.
- An entry-point script starts with the verb: `check-` (reads, exits non-zero on a defect), `list-`, `run-`, `build-`, `sync-`, `publish-`, `typecheck-`. A module that other code imports is named for its role. A directory under `tools/` is named for what it does or measures, area first; `-probe` means read-only measurement of a device.
- Code: an identifier states its role (a noun for a class, a verb for a method). No `util`, `helper`, `misc`, `data`, `info` or `manager` as the whole name or as a suffix that adds no role, no abbreviation that the platform or this repository does not already use, and no version, date, ADR id or row id inside the name. Names follow the surrounding language (Java camelCase, Rust snake_case). No Dutch.
- Ids (`ADR-nnn`, matrix prefixes, finding ids) are never reused.
- A rename moves the file with `git mv` and changes every reference in the same commit, the decision log and the status records included; `check-docs.py` checks the links, and the public snapshot is regenerated at the close of the session.

## Keeping records current

Editing in place is the rule. When a session changes a fact (an image number,
an ADR status, a row result, a patch number, a plan outcome), search the whole
repository for every earlier statement of it and correct each one in the same
commit. Append-only growth is how records go stale.

A status record is replaced, never appended to. It states what is true now and what
is open; it does not tell how it came to be. Image numbers, commit hashes, mutant
counts and per-run results belong in a matrix row, the build log or the engineering
notes, and the status record links there. The gate refuses a status line over 4000
characters.

The gate `tools/docs/check-docs.py` enforces the
mechanical rules: working links, no Dutch, no forbidden document kinds, existing
paths and ADR ids in the current-state records, and a title on every document.
It must pass before documentation is committed. The session close procedure is
`.claude/skills/session-close/SKILL.md`.
