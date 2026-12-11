# Proposal: declare whose words the review may change — `Authorship:`

**Status:** draft for the maintainer's review, 2026-12-11. Not adopted; nothing here changes the
process, the skill or a gate until it is.

## The problem

The process assumes the reviewer's side may repair the document. That is true of the case it was
built for: an AI agent drafts, a supervising agent runs the eleven roles, applies the fixes, and
re-reviews the repaired artifact **blind** for up to three rounds. The repair loop is what makes
the blind rounds possible.

It is not true when the document is **a person's own writing**: a manuscript, a grant, a thesis
chapter, a brief. Run the process on one today and it does one of two things, neither declared:

- **It rewrites the author's prose.** Each finding carries a *suggested fix*, and in practice a
  suggested fix is often replacement wording. Applied, or merely offered as tracked text, it puts
  the reviewer's sentences in the author's document. An author who reads specific replacement
  wording can reasonably wonder whether the tool is doing the writing. The question has
  consequences: journals, funders and universities now ask authors to disclose AI-written text.
- **Or it truncates silently,** as retrospective mode once did. The reviewer may not repair, so
  rounds 2 and 3 never happen, and the record does not say why.

`Mode:` answers a different question: *can the artifact change at all?* This proposal adds the
missing one: **who may change it, and in what way.**

## The proposal

### 1. A second declaration in the run record

```
Authorship: agent      # an AI agent wrote it; the review may rewrite
Authorship: author     # a person wrote it; the review suggests, never rewrites
Authorship: assisted   # a person wrote it; a named human expert may propose wording on request
```

It is a controlled token, like `Mode:` and `Execution:`, followed by prose the gate never reads.
It is independent of `Mode:`. A published paper is `Mode: retrospective` and `Authorship: author`.
An agent's draft is `Mode: standard` and `Authorship: agent`.

### 2. The skill asks before every run, with no default

At call-up, beside the question it already asks about the reader, the skill asks:

> *Who wrote this document, and what may the review change?*
> **agent:** rewrite freely, three blind rounds.
> **author:** suggestions only; the author makes every change.
> **assisted:** suggestions, plus wording from a named expert where the author asks for it.

Nothing is spawned until it is answered. **There is no default, on purpose.** A default of
`agent` rewrites strangers' prose. A default of `author` quietly disables the repair loop on
the documents the process was built for. Either one, unasked, is the silent failure this file
exists to prevent.

### 3. What each value changes

| | `agent` | `author` | `assisted` |
|---|---|---|---|
| The finding's *suggested fix* | May be replacement text | **What a fix must achieve, never replacement prose.** "The sentence gives n = 212; the methods table gives n = 221. Make them agree, or say why they differ," not the rewritten sentence | As `author`. Proposed wording comes only from the named expert, only on request, and is labeled as theirs |
| Who repairs | The supervising agent | **The author only** | The author, with the expert's help if asked |
| Rounds 2 and 3 | Run blind on the agent's repair | Run blind **on the author's revision, when one arrives**. Until then the record says `round 1 of 3; awaiting the author's revision`, a pause, not a truncation | As `author` |
| Copyedits | Applied | **Only if the human also answered yes to the copyedit question (below)** | Same |
| The record states | — | That no wording was written for the author | Which proposals came from the expert |

### 4. One follow-up question, asked only for `author` and `assisted`

> *May the review mark mechanical copyedits as tracked changes?* (typos, reference formatting,
> unit and number spacing, house style) **yes / no**

Recorded as `Copyedits: tracked` or `Copyedits: none`. The line is drawn here because authors
value these: a manuscript sent back for formatting costs a revision cycle. They also aren't
"writing" in the sense that concerns an author. **A copyedit that changes meaning is not a
copyedit.** It becomes a finding.

### 5. Gate support

`murderboard_roster.sh check --require-authorship` fails a record with no `Authorship:` line,
on the same opt-in terms as `--require-mode`. Two consistency checks come with it:
- `Authorship: author` together with any finding whose fix column holds quoted replacement text
  longer than a short phrase is reported as a **warning, not a failure**. Telling a quoted
  source passage from proposed prose by pattern would guess wrong in both directions. ⚠ This is
  the weakest part of the proposal, so it is a warning.
- `Authorship: author` with round 2 or 3 recorded but no author's revision named is a **failure**:
  the reviewer repaired the document itself.

## Where each piece goes

- **The rule** (the three values, what each permits, the finding's fix column) goes in
  `doc_review_process.md`, beside *When the artifact can no longer change*, because it governs
  *what* the review does.
- **The question** goes in `skills/murderboard/SKILL.md`, beside the reader question, because it
  is a step that must not depend on being remembered.
- **The check** goes in `murderboard_roster.sh`, behind `--require-authorship`.
- **The role agents** need no new checklists. `murderboard_agents.py` compiles the fix-column
  rule into every role along with the rest of the finding format, so each reviewer is told which
  kind of fix it may write.

## The admission test

*Does a stranger reviewing a document need this?* Yes, and more than the maintainer does. The
maintainer's own runs are mostly `agent`. A stranger pointing the process at a colleague's
manuscript, a student's chapter or a client's brief is in `author` the first time, and today
nothing tells them the process will put its words in someone else's document.

## Open questions for the maintainer

1. **Name of the line.** `Authorship:` says who wrote the document. `Edits:` would say what the
   review may do. This draft prefers `Authorship:`, because the second follows from the first.
2. **Is `assisted` the process's business?** It describes a human service around the process
   more than the process itself. The alternative: ship `agent` and `author` only, and let a
   consumer who adds a human expert record that in prose.
3. **Retrospective plus author.** Is "point it forward" enough there, or should the record also
   say that the author was sent suggestions only?
4. **Existing records.** An undeclared `Authorship:` reports as **undeclared** and exits 0, as
   `Mode:` does, so existing reports keep passing.
