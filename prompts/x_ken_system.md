# X and Ken's System Notes

## Goals

We will create a set of system notes describing the bidding system of X and Ken.

## Context

A copy of our convention card is given in CC/CC_X_Ken.pdf

Notes on the various conventions are provided in my Google Drive,
which is accessible via `rclone` at `GDrive:Personal/Bridge/` especially
in the `Bidding/` and `Lessons/` sub-folders.

## Coding

See CLAUDE.md for coding guidelines.

## Prompts

### Init

1. As noted above, I wish for us to create a set of system notes describing the bidding system of X (me) and Ken (my partner).  Please begin by examining
our convention card and the notes on the various conventions in my Google Drive.
Then start a discussion on how we will generate the system notes 
in the Q&A/Init section.
Use Fable.  Log your work in the Logs section.

2. I have reviewed your comments and answered your first round of questions in the
Q&A/Init section.  Please review my answers and add any additional comments or questions.
Do not work on the system notes yet.
Use Fable.  Log your work in the Logs section.

### First step

1. Ok, I have taken a pass on the conflicts. Read the Resolutions.
Please also read my responses to your second round of questions in the Q&A/Init section.
Then proceed to generate the first section of the system notes.
If you have any additional questions or comments, put them in the Q&A/First step section.
Use Opus 5.5.  Log your work in the Logs section.

## Q&A

### First pass

*(Claude Opus 5.5, 2026-12-16, "First step" Prompt 1. Reply inline under each
**Q**, or on the `Resolution:` lines for the C-items.)*

**What to review**

- `system_notes/02_1nt_opening.md`: the first section, the 1NT opening, as
  agreed in Q18. It keeps its number from the outline.
- `system_notes/README.md`: index, notation, status tags, point-count
  definitions.

**Comments on your resolutions**

- Sixteen of C01–C18 are now marked Resolved. **C10** is waiting for Ken.
  **C05** (transfer advances of our overcalls) has no resolution, so I left it
  Open.
- **C02:** Wolpert's minor-suit handout confirms it: 2NT is a game-forcing
  balanced 12–15 or 18–19 and may have a four-card major.
- **The card now disagrees with some resolutions.** You may want to update it:
  1m–3NT (card 15–17, C02 says 16–17), preempts (card Light, C17 says Sound),
  and Drury (tick Reverse, C08).
- **C07:** I read "otherwise GW style" as covering a penalty double of our own
  1NT opening, so DONT runouts replace "systems on" there. Systems stay on
  over conventional doubles. This is Q22.

**New source conflicts**, added to `x_ken_conflicts.md`: **C19** Gerber,
**C20** Reverse Baze replies, **C21** slow 3♠ in Transfer Lebensohl, **C22**
opener's 3♦ after 1NT–3♣.

**Questions**

**Q19. Format.** Does this layout work for you and Ken: level of detail,
status and source on every row, number of examples? I'll use it for the other
sections, so now is the time to change it.

**Q20. 1NT or Flannery?** With 4-5-2-2 and 14+ to 15 HCP, both openings fit.
Which takes priority?

**Q21. After a transfer and 4NT**, opener accepts by bidding at the five
level. Is that bid natural, or a keycard reply agreeing the major (Wolpert)?

**Q22. Penalty double of our 1NT opening.** Is my reading of C07 right?

**Q23. Super-accepts.** Does 1NT–2♦–3♥ show any hand with four-card support,
or only a maximum? Neither the card nor your notes mention super-accepts.

**Q24. Small gaps.** Section 2.12, items 7 and 9–12, lists auctions that no
source defines. Do you want agreements for them, or should I mark them "no
agreement"?

**Q25. Next section.** I suggest major-suit openings (section 4): well
documented, and C08 and C12 are settled. Agree?

### Init

*(Claude Fable 5.2, 2026-12-16 — opening the discussion requested in Prompt 1.
X: reply inline under each **Q**; I'll act on the answers in the next prompt.)*

#### 1. What I looked at

| Tier | Source | What it gives us |
|---|---|---|
| A | `CC/CC_X_Ken.pdf` (BBO card printed 2026-12-16) | The authoritative *list* of agreements, but only one line each. |
| B | `Partners/Ken.docx` (edited 2026-12-01) | Ken-specific bullet list ("differences from others"), plus a second untitled list at the bottom. |
| C | `Bidding/*.docx` — your own short notes (~45 files: Flannery, Modified BART, Spiral, 2-Way NMF, Drury, Transfers after 1M-(X), Minor Suit Structure, Multi-Landy, DONT Runouts, Weak-Two Leb, Kickback, PKCG, Berkowitz, Range Ask, Puppet, 2NT responses, Double Trouble, …) | The actual *continuations*. Most are 50–400 words; several mix Tom's/Jared's/Ken's styles in one file. |
| D | `Partners/System Notes.docx` and `Bidding/System Notes.pdf` (2023–25) | An earlier attempt at system notes: general principles, hand-based clarifications, Wolpert summaries. Good prose, but its partner is not named and parts are dated. |
| E | `Lessons/Wolpert/*.pdf` (32 handouts, ~130k words), `Lessons/Slamming/`, Todd's PDFs (3COM, Baze, 2NT responses, PKC) | The reference theory most of the card is built on. Third-party teaching material. |
| F | `Sessions/2025–26/*Ken*.docx` (127 files, ~5k words total) | Brief per-board remarks. Thin as a system source; occasionally records a decision. |

I read A–D and the session sample in full, and inventoried E (titles/sizes
only — I have not yet read the Wolpert handouts line by line). An older card,
`GDrive:.../CC/ken_X_CC.pdf` (2026-10-10), differs from the current one in a
few places (1NT range, 1m–2NT/3NT ranges, PKCG line, weak-jump-shift line),
which is useful for seeing what changed recently.

#### 2. Main finding

The material is rich but **layered and partly contradictory**: the card says
*what* you play, the Bidding notes say *how*, and they were written at
different times for different partners. So the job is less "write up" and more
"reconcile, then write up". Examples of conflicts I already see (not
exhaustive):

1. **1NT range** — card: 14+–17 in both rows; `Ken.docx`: 14+–17 NV, strict
   15–17 Vul; October card: 14+–16 / 15–17.
2. **1m–2NT / 1m–3NT** — card: 2NT forcing 12–19, 3NT 15–17; Minor Suit
   Structure notes: 2NT = 12/13–15 or 18–19, 3NT = 16–17.
3. **1m–2♥** — card: 11–12 (balanced invite); `Ken.docx` lower list says
   "Drop 2H over 1m".
4. **2♣ responses** — card: "2D = GF, 2NT = 5+♥"; `2C Responses.docx`:
   2♦ = A, K or 4+ HCP, 2♥ = bust, 2♠/3m natural. Probably compatible, but the
   card and note use different words. Also is Kokish on with Ken?
5. **After our 3♣ preempt** — card: "Berk/3C"; `Ken.docx`: "Berkowicz? No" and
   "4D is PKC"; PKCG note: "For 3C, respond 3D (no longer used)".
6. **Overcall advances** — card: new suit NF constructive, "1/1 Adv = NF,
   2/2 1RF"; `Ken.docx` lists "Overcall transfers" (twice); `Overcalls.docx`
   says "NO TRANSFERS FOR NOW".
7. **RKC interference** — card: DOPI through the 5 level; `Ken.docx`: X = 0,
   P = 1; `Interference over RKC.docx`: X = 0/3, P = 1/4 with suit-specific
   steps.
8. **DONT runouts** — three styles in one file (Tom's, Ken's, "JS"/"GW").
   Card just says "DONT Escapes".
9. **Drury** — card ticks Drury; `Ken.docx`: "Extended Reverse Drury";
   Drury note: wide-range 2♣ only, "no 2-way".
10. **Inverted-minor continuations** — "stoppers up the line" (Minor Suit
    Structure) vs "2NT doesn't show/deny stoppers" (System Notes).
11. **The bottom list in `Ken.docx`** (Drop 2H over 1m / Precision / Shortness
    asks / 3COM / BART / Weak 2 Leb / Overcall transfers) — I can't tell if
    this is "to drop", "to discuss", or "to practise".

Also, some checkbox states on the BBO card are ambiguous in a PDF (e.g. jump
overcall Strong/Intermediate/Weak with "5–12 HCP"; minor double-raise
Inv./Weak), so I'd like to confirm a handful rather than guess.

#### 3. Proposed approach

**a. Precedence rule.** Card (A) > `Ken.docx` (B) > your Bidding notes (C) >
old System Notes (D) > Wolpert/Todd (E). Lower tiers only fill in what higher
tiers leave unspecified, and anything taken from D/E without confirmation is
marked as such.

**b. Every agreement carries a status.** `Agreed` (on card or in `Ken.docx`),
`Assumed` (inferred from C–E; Ken hasn't signed off), or `Open` (conflict or
gap). The Open items roll up into a single "Questions for X & Ken" list at the
end of the notes — that list is probably the most valuable early output,
because it's what you take to Ken.

**c. Structure — follow the auction, not the card.**

1. Philosophy & style (opening standards, hand evaluation: HCP / SP / "HE",
   invite-light-accept-heavy, seat & vulnerability)
2. 1NT opening (range, Stayman/garbage/crawling, transfers, 2♠ range ask,
   2NT→♦, 3-level, Smolen, Texas, slam tools, interference: T-Leb, X/2♣
   systems on)
3. 2NT opening & 2♣–2♦–2NT (Puppet, transfers, 3♠ minors, flags)
4. Major openings (1NT semi-forcing, Modified BART, raises: 2M / 3M mixed /
   3♦ limit / J2NT / 2-tier splinters, shortness asks, 3-under invites, 3COM,
   passed hand: Drury + fit jumps)
5. Minor openings (Walsh-ish style, inverted, 1m–2♥/2♠/2NT/3m, 1♣–2♦,
   1♦–2♣, 1♦–3♣, Spiral)
6. 2/1 GF auctions (Gavin style, Serious 3NT, fast arrival rules)
7. Opener's & responder's rebids (2-Way NMF, XYZ, 4SF, reverses, jump shifts)
8. 2♣ opening
9. 2♦ Flannery
10. Weak twos & preempts (Ogust, McCabe, PKCG, 3♣ structure)
11. Slam bidding (1430, kickback in minors, Reverse Baze, control bids,
    exclusion?, interference over RKC, 5NT pick-a-slam)
12. Competitive — we open (negative/support/maximal X, transfers after
    1M-(X), 1m-(X) structure, cue raises, mixed raises, suit+fit jumps,
    unusual-vs-unusual, vs Michaels)
13. Competitive — they open (overcalls & advances, takeout X & Leb,
    Michaels/U2NT, Leaping Michaels, 1NT overcall & runouts, balancing, DND)
14. Defence to 1NT (Multi-Landy) and to Precision / strong club
15. Doubles summary (one-page table from `Double Trouble`)
16. Leads & carding (3rd/low vs suits, 4th vs NT, UDCA, trump suit pref)
17. Open questions; change log

Each section: a compact bid table (bid → meaning → forcing status → status
tag), then short notes and one or two example auctions, then "source" pointers.

**d. Order of work.** (i) Skeleton + a card-transcription pass so every line
of the card has a home. (ii) Fill from tiers B–C, section by section, starting
where your notes are strongest (1NT structure, major raises, minor structure,
Flannery). (iii) Read the relevant Wolpert handout only when a section needs
it, summarising in our own words rather than copying. (iv) Produce the Open
list; you/Ken answer; I fold answers back in. I'd do a first section end to
end as a sample for you to critique before scaling up.

**e. Housekeeping.** Drive files stay on Drive (I work from temporary copies
in the scratchpad, nothing copied into the repo). Note that `CC/` is currently
untracked in git — your call whether the card (which has your ACBL numbers)
gets committed.

#### 4. Questions for X

**Q1. Audience and purpose.** Are the notes primarily (a) a human document for
you and Ken to study and maintain, (b) the spec for a future
`bridge/data/bidding/x_ken/` rule set for the bot (like the SAYC YAML), or
(c) both — prose now, written tightly enough to encode later? My
recommendation is (c): human-readable first, with bid tables regular enough to
convert.
>A. (c).  Ken and I will use it, and Ken will also use it to develop a bot

**Q2. Format and location.** I suggest Markdown under `docs/x_ken/` — one file
per section above plus an index — since Markdown renders in the IDE and
GitHub. Alternatives: a single file; reStructuredText to match
`docs/conventions.rst`; or a shareable doc that Ken can read/comment on
without the repo. How will Ken consume and review this?

>A. Markdown is good.  We may then convert it to other formats

**Q3. Is the precedence rule in 3a right?** In particular, is the card always
the latest word, or is `Ken.docx` sometimes ahead of the card?
>A. Use:  (1) the card (2) the Ken.docx (3) the Bidding notes (4) the Wolpert handouts (5) the Todd handouts (6) the Slamming handouts (7) the third-party PDFs 

**Q4. The bottom list in `Ken.docx`** — what does it mean (drop / discuss /
practise)?
>A. Ignore that list

**Q5. Scope.** Bidding only for now, or include leads/carding (section 16)
from the start? And should defences to opponents' methods (Precision, Multi,
etc.) be in the first pass or later?
>A. Bidding only for now

**Q6. Depth where your notes are silent.** When neither the card nor your
notes cover a continuation, should I (a) fill it with the Wolpert default and
tag it `Assumed`, or (b) leave it `Open` for you and Ken? (a) gives a complete
document sooner; (b) keeps it strictly to what you've agreed.
>A. (a)

**Q7. Mixed-partner files.** Several notes blend Tom's/Jared's/Steve's
agreements with Ken's. Unless a file says "Ken", I'll treat it as `Assumed`
for this partnership — OK?
>A. OK

**Q8. Conflicts 1–10 above.** If you can answer any offhand, do; otherwise
they become the seed of the Open list.
>A.  Generate a separate file `system_notes/x_ken_conflicts.md` which we will use
to identify and resolve the conflicts

**Q9. Session notes.** Worth mining the 127 Ken session files for decisions,
or skip them? (My read: skip, low yield.)
>A. Skip them

#### 5. Round 2 — comments on your answers, and follow-up questions

*(Claude Fable 5.2, 2026-12-16, Prompt 2. Reply inline under each **Q** as
before. No system notes written.)*

**What I take as settled**

- **Q1/Q2:** Markdown, written for you and Ken to read, with bid tables
  regular enough that Ken can encode them for a bot.
- **Q3:** precedence is card > `Ken.docx` > Bidding notes > Wolpert > Todd >
  Slamming > third-party PDFs.
- **Q4:** the bottom list in `Ken.docx` is ignored. That dissolves old
  conflict 3 (1m–2♥ stays as on the card) and conflict 11.
- **Q5:** bidding only; the leads & carding section is dropped from the
  outline.
- **Q6/Q7:** gaps are filled from the Wolpert default and tagged `Assumed`;
  any note that doesn't name Ken is also `Assumed`.
- **Q9:** session notes skipped.

**Q8 — conflicts file created.** I read your answer as an instruction, and
took the conflicts file to be separate from the system notes themselves, so I
wrote `system_notes/x_ken_conflicts.md`. If you meant it only as the plan,
say so and I'll hold off on further edits to it. It has 18 items (C01–C18):
the original conflicts, plus seven I found on a second pass through the
sources. The most consequential new one is **C10**: the card and your notes
have 1m–(X)–2NT and 1m–(X)–3m the other way round (card: 2NT = mixed, 3m =
weak; notes: 2NT = weak, 3m = mixed). **C17** lists nine card checkboxes I
can't read reliably from the PDF. Each item gives the sources, the options,
what precedence alone would pick, and a `Resolution:` line for you and Ken.

**Follow-up questions**

**Q10. The repo is public.** `github.com/profxj/bridge` is a public
repository. The system notes, the conflicts file and this prompt file
(already staged) would all be world-readable once pushed, as would `CC/` with
both ACBL numbers if it is committed. Is that acceptable? Options: (a) fine,
publish everything; (b) notes public, `CC/` git-ignored; (c) keep
`system_notes/` out of this repo (git-ignored, or a private repo shared with
Ken). I'll commit nothing until you say.

>A. It is fine.  I will push things to GitHub myself and worry about what becomes public.

**Q11. Location.** Your Q8 answer puts the conflicts file in `system_notes/`
at the repo root. I'll assume the notes live there too (one Markdown file per
section plus `README.md` as index), not under `docs/x_ken/`. OK?
>A. OK

**Q12. Where do the two old "System Notes" files rank?** The new precedence
list doesn't name `Partners/System Notes.docx` or `Bidding/System Notes.pdf`
(my old tier D). They hold agreements found nowhere else (5-level
competition protocol, cue-bid LR showing 3 vs 4, Michaels advances, no fast
arrival with 2+ keycards). I propose treating both as Bidding notes (rank 3)
but `Assumed`, since they name no partner. OK?
>A. yes, take them as Bidding notes

**Q13. Wolpert above Todd — except for Todd's own conventions?** 3COM,
Reverse Baze and preemptive keycard come from Todd's handouts; Wolpert
doesn't teach them. I propose: for a convention named on the card, the
handout that defines that convention is its primary reference, and the
Wolpert > Todd order only decides general questions. OK?
>A. Yes, Wolpert above Todd except for Todd's own conventions

**Q14. Ken's bot.** Is Ken building on this repo (so the target is a
`bridge/data/bidding/x_ken/` rule set in the SAYC YAML schema), or a separate
bot of his own? It changes how strict the tables must be. Either way I
propose one fixed auction notation throughout: `1S-(2H)-X`, letters
`C D H S N` in auction strings (symbols ♣♦♥♠ only in prose), `M/m/oM/om`
placeholders, `P`, `X`, `XX`, and `!` for alertable. Any preference?
>A. No, his bot is in a separate repo

**Q15. Point-count vocabulary.** Your notes use HCP, "SP" (support points),
"dummy points" and "HE" (e.g. "HE 21", "10–12 HE"), and the card uses
"14+". I need definitions to write ranges a bot can evaluate: (i) what
exactly is HE — HCP plus length points, or the method in
`Bidding/HandEvaluation.pdf`? (ii) Are SP and dummy points the same thing,
and which shortness scale (5-3-1 with four trumps)? (iii) Does "14+" mean a
good 14, and is there a rule for "good"?
>A. (i) it is the method in `Bidding/HandEvaluation.pdf`; (ii) yes, SP and dummy points are the same thing; (iii) yes, "14+" means a good 14.  This usually means a 5cd suit with 14 HCP.

**Q16. Scope edge — defences.** "Bidding only" clearly drops carding. Multi-
Landy vs their 1NT is on the card, so I'll include it. Defence to Precision /
strong club (there are notes and a Wolpert handout, but nothing on the card):
first pass or later? My suggestion: later.
>A. We are playing Multi Landy vs. Precision and Strong Club.  We will include it in the first pass.  All of the bids except 2C are shifted down, i.e. (1C) - 1D means a 6 card major

**Q17. Review loop with Ken.** Will Ken answer in the conflicts file directly
(he'd need repo access or a copy), or will you relay his answers? If he
won't use the repo, I can also produce a shareable copy of the conflicts list
for him when you want it.
>A. He and I will discuss separately.  He can view these on GitHub

**Q18. First sample section.** Once Q10–Q15 are answered I'd draft one
section end to end for you to critique before doing the rest. I suggest the
**1NT opening** (best-documented, most table-like, only C01 and C07 touch
it). Agree, or prefer another?
>A. I agree

## Logs

### 2026-12-16 — Prompt 1 (Init), Claude Fable 5.2

- Read `CC/CC_X_Ken.pdf` (BBO ACBL card, printed 2026-12-16) in full.
- Listed `GDrive:Personal/Bridge/` with `rclone`; copied `Bidding/` (88
  files), `Lessons/` (47 files), `Partners/Ken*.docx`,
  `Partners/System Notes.docx`, `CC/ken_X_CC.pdf` and the 2025–26 Ken session
  notes (127 files) to the session scratchpad (temporary; nothing added to the
  repo, nothing written to Drive).
- Converted `.docx`/`.pdf` to text (`textutil`, `pdftotext`): ~200k words in
  Bidding/Lessons/Partners, ~5k in sessions.
- Read in full: the card, `Partners/Ken.docx`, `Partners/Ken Gamble.docx`,
  `Partners/System Notes.docx`, the first half of `Bidding/System Notes.pdf`,
  and ~45 of your own short Bidding notes. Diffed the current card against
  the October card. Sampled the three latest session notes.
- **Not yet read:** the Wolpert/Todd/Slamming handouts (inventoried only), the
  longer third-party PDFs in `Bidding/`, other partners' notes.
- Wrote the proposal and questions in Q&A/Init. No code or docs created yet —
  waiting on answers to Q1–Q9 (Q1, Q2, Q3 and Q6 determine the first step).

### 2026-12-16 — Prompt 2 (Init), Claude Fable 5.2

- Reviewed X's answers to Q1–Q9; recorded what is settled in Q&A/Init §5.
- Per the Q8 answer, created `system_notes/x_ken_conflicts.md`: 18 items
  (C01–C18), each with sources, options, the precedence default and a
  `Resolution:` line. 17 open, 1 resolved (C18, by the Q4 answer). Built from
  the sources already read in Prompt 1 (card, October card, `Ken.docx`,
  Bidding notes, old System Notes); no new Drive downloads.
- Checked the git remote: the repo is **public** — raised as Q10. Nothing
  committed or pushed.
- Added follow-up questions Q10–Q18 (privacy, location, rank of the old
  System Notes, Todd vs Wolpert, Ken's bot and notation, point-count
  definitions, defences scope, review loop, first sample section).
- No system notes written, as instructed. Wolpert/Todd/Slamming handouts
  still unread.

### 2026-12-16 — First step, Prompt 1, Claude Opus 5.5

- Read the resolutions in `system_notes/x_ken_conflicts.md` and the answers to
  Q10–Q18.
- Read for this section: `Bidding/HandEvaluation.pdf`; Wolpert's NT Response
  Structure, Slam Bidding after 1NT, Transfer Lebensohl, Dealing with NT
  Interference, More NT Interference, and the Transfer Lebensohl practice
  hands; Todd's Baze notes; `Four-way transfers.pdf`. Searched Wolpert's Minor
  Suit Structure to confirm C02, and the slam summary for its 1NT entries.
- Wrote `system_notes/02_1nt_opening.md` (draft 1) and
  `system_notes/README.md`.
- Updated `system_notes/x_ken_conflicts.md`: status column now matches the
  resolutions (C05 and C10 still Open); added C19–C22.
- Checked by script: example hands have 13 cards with no duplicates and
  opener's are in range; table columns and section links are consistent. The
  bidding content itself needs your and Ken's review.
- Posted comments and Q19–Q25 in Q&A/First pass. Nothing committed.
