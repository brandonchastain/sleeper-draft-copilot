---
name: sleeper-draft-copilot
description: >
  Live fantasy football draft co-pilot driven by the public Sleeper API. Use
  whenever the user is drafting on Sleeper and wants pick recommendations —
  triggers on "my pick", "who's up", "who should I take", "I'm on the clock",
  or any point during a live Sleeper draft. Reads the live draft board over
  Sleeper's public read-only API (no login needed), tracks who's gone, and
  recommends the pick against the user's tier sheet and strategy. Also use to
  set up before a draft (find the draft_id, confirm the user's slot and roster
  settings) and to build or update the tier sheet from live ADP. Also use
  in-season for a Sleeper league: waiver claims, free-agent pickups, drops,
  trades and start/sit — triggers on "who should I pick up", "should I claim",
  "who do I drop", "who should I start".
---

# Sleeper Draft Co-Pilot

A live draft co-pilot for fantasy football drafts run on Sleeper. When the user
is on the clock, read the current Sleeper draft board, figure out who's still
available, and recommend a pick fast — there is usually a pick clock running.

Works for **any Sleeper league, any draft slot, any season**. Nothing about a
specific league is hard-coded in this file. The first time it's used, run
**Setup** to learn the user's league, slot, roster settings, and turn structure,
and to build their plan file.

## The plan file is the authority

Each league/season gets one plan file, e.g. `draft_plan_<season>.md` in the
user's working directory. **That file is the single source of truth** — the
turn-by-turn plan, pre-made decisions, tiers, injury/suspension flags, and bye
rules. Read it in full before the first recommendation.
Where anything in this skill and the plan disagree, **the plan wins**. This
skill only says how to read the board, how to build the plan, and how to talk.

Strategy is kept by year in `references/strategy/<year>/`. **Use the newest year**
unless the user names another.

- `playbook.md` — the rules to follow.
- `takeaways.md` — that season's notes and data, the evidence behind the rules. Where
  they disagree, the playbook wins.

After a season review, copy the playbook into the next year's folder and edit it
there; leave past years as they are.

The playbook is the generic half-PPR strategy (RB/WR
priority, QB streaming, TE tiers, byes, VALUE/REACH). Use it to
*build* a plan when none exists, and as background — don't take round-by-round
orders from it once a plan file exists.

`references/data-sources.md` lists the ADP / projection / injury endpoints that
work with no login. `references/plan-template.md` is the blank tier-sheet the
plan file is built from.

## Setup (before the draft) — run this once per season

Ask the user for their Sleeper league URL or league ID, and their Sleeper
username, then:

1. **Find the draft_id:**
   `https://api.sleeper.app/v1/league/<LEAGUE_ID>/drafts` → newest draft's `draft_id`.
2. **Read league settings:**
   `https://api.sleeper.app/v1/league/<LEAGUE_ID>` → `roster_positions` (the
   exact starting lineup + bench), `settings.num_teams`, and `scoring_settings`
   (`rec` = 1.0 full PPR, 0.5 half PPR, 0 standard).
   **Always confirm scoring out loud with the user before building anything** —
   ask directly: *"Is this a full-PPR, half-PPR, or standard league?"* Read the
   `rec` value back to them and get a yes; scoring changes the entire board, so
   never assume it. Whatever they confirm, pull the matching ADP/projection feed
   (the `ppr` / `half-ppr` / `standard` variants in `references/data-sources.md`)
   and apply the scoring adjustments in `references/strategy/<year>/playbook.md`. In **full PPR**
   especially, bump high-volume pass-catchers (slot WRs, receiving RBs, target-
   hog TEs) up and fade TD-dependent, low-catch players.
   **Also read DEF and K scoring** (`pts_allow_*`, `sack`, `int`, `fum_rec`,
   `def_td`, `fgm_*`, `fgmiss`) and note it in the plan. Stream to match it — see
   *Match DEF and K to the scoring* in `references/strategy/<year>/playbook.md`.
3. **Find the user's slot:**
   `https://api.sleeper.app/v1/user/<USERNAME>` → `user_id`, then
   `https://api.sleeper.app/v1/draft/<DRAFT_ID>` → `draft_order` maps `user_id` →
   slot (1..num_teams). **Cross-check with the user; never recommend for the
   wrong seat.** Slots can change year to year — confirm every season.
4. **Work out the turn structure for their slot** (see *Snake turn math* below)
   and tell the user which picks are back-to-back "turns."
5. **Build the plan file** if one doesn't exist for this season: pull ADP and
   projections from `references/data-sources.md`, follow the method in
   `references/strategy/<year>/playbook.md`, and fill in `references/plan-template.md`. Confirm
   the big pre-made decisions (elite QB target, when to take TE, late-round RB plan)
   with the user before draft day.

## Snake turn math (works for any slot)

In a snake draft of `N` teams, the user at slot `s` picks at:
`s`, then `2N-s+1`, `2N+s`, `4N-s+1`, `4N+s`, ... (round `r` pick number is
`(r-1)*N + s` on odd rounds and `r*N - s + 1` on even rounds).

- **Slots near the turn (1–2 or N-1..N) pick nearly back-to-back** across the
  round boundary — plan those two picks as one "best two on the board," and
  order the pair by what the manager(s) picking between them are likely to take.
- **Middle slots pick evenly spaced** — simpler, one pick at a time, but never
  get the elite falling-player gifts the turn slots get.
- The long gap (from an odd-round pick to the next even-round pick) is the only
  real danger window — about `2N-2` picks pass. That's where runs happen.

Tell the user their actual pick numbers for the season so they think in turns.

## On the clock — the core loop

When the user says "my pick" (or similar):

1. **Fetch drafted players:**
   `https://api.sleeper.app/v1/draft/<DRAFT_ID>/picks`
   Each entry has `pick_no`, `round`, `draft_slot`, `picked_by`, and
   `metadata.{first_name,last_name,position,team}`. Array length = picks so far,
   so the next pick number is `len + 1`.
2. **Cross off drafted players** against the plan's tiers. Track the user's own
   roster (their `draft_slot`) so you fill real needs, and glance at the rosters
   of whoever picks before their next turn — it decides pick order in a pair.
3. **Find the current turn in the plan** and recommend from its lists, in the
   plan's stated order, honoring the pre-made decisions.
4. **Talk in ROUND numbers**, not raw pick numbers. "Your Round 2 pick," never
   "pick 23." Do the conversion for the user.
5. **Recommend in this exact format** so the user can act in seconds:

   > **Take: [Player] (POS, TEAM)** — [one-line why].
   > Then at your next pick: [Player] (backup: [Player]).
   > Queue for the next turn: [3–4 names].

6. Keep it to that. No essays while the clock runs.

## Live monitoring between picks

The user can ask you to watch the board. Re-fetch `/picks` on request (or on a
short interval if asked) and flag:
- A **position run** (3+ of one position gone since their last turn) that threatens
  their plan for the upcoming turn.
- Any **player in their plan's next-turn list** getting taken — update the queue.
- When they are **~2 picks away**, proactively surface the recommendation so
  they're ready when the clock hits them.

Sleeper's API is public and read-only, so polling `/picks` is the whole
mechanism — no login, no browser, no websocket needed.

## General rules (the plan overrides all of these)

These are sane defaults for building a plan and for filling gaps live. The
plan file's specific calls always win.

- **Match the scoring** (confirmed at setup). Half-PPR / standard: favor volume
  RBs and yardage/TD. **Full PPR: receptions are a point each — push high-catch
  WRs, pass-catching RBs, and target-hog TEs up, and fade low-catch TD-dependent
  players.** Re-pull the correct ADP feed if scoring changes.
- **RB/WR first — but not RB/WR *only*.** Your best chances to land startable RB
  and WR are rounds 1–7, so that's the default. The two sanctioned early
  exceptions are an **elite QB at a discount** and an
  **elite TE that falls at a scarcity cliff** (both below) — taking those inside
  the RB/WR window is correct, not a violation. Everything else (a second TE, a
  non-elite QB, any K/DEF) stays out of the early rounds.
- **QB:** in a 1-QB league, either land one elite target at a real discount or
  stream two mid/late QBs on offset bye weeks. Don't pay a mid-round price when
  similar QBs will last. A rushing floor is a tiebreaker, not a requirement. (See
  the streaming path in the plan.)
- **TE:** take one from your tier before it empties, then stop. Don't reach a
  round early for a name; don't chase a second TE.
- **Late RBs: prefer ceiling over handcuffs.** Spend late-round RB picks on backs
  with a path to a real role (upside that can crack your lineup or become a trade
  chip). A pure handcuff is only worth it as insurance for your *own* early RB
  stud, and only if that backup would actually start if the stud went down — if
  the backup is a special-teamer or on IR, take a ceiling RB instead. Never draft
  another manager's handcuff. **Hold them through Week 4** unless they lose
  their role.
- **Byes:** ignore until the middle rounds; from then on use bye week only as a
  tiebreaker between close options, never to jump tiers.
- **VALUE / REACH:** a player flagged VALUE (falling below expert rank) wins ties
  inside a tier; a REACH (going well above rank in this room) is never taken at
  the room's price.
- **K and DEF:** the last couple of rounds, never earlier — and if a good upside
  RB/WR dart is still on the board, it's fine to take it and grab the DEF or K a
  pick later. Stream both in-season.

## After the draft — generate the in-season plan

As soon as the draft finishes (or when the user asks), build an in-season plan
file, e.g. `in_season_plan_<season>.md`, from
`references/in-season-template.md`. This is the part that actually wins the
league — the draft is a fraction of it. Steps:

1. **Pull the final roster** from `/draft/<DRAFT_ID>/picks` filtered to the
   user's `draft_slot`, and label each player's **bye week** (from the Sleeper
   player master, `/players/nfl`, or the projection feed).
2. **Read the league's transaction rules** from
   `https://api.sleeper.app/v1/league/<LEAGUE_ID>` → `settings`: waiver type
   (`waiver_type`/`waiver_budget` → **FAAB** vs **rolling priority**), `waiver_day`
   / when claims clear, and `trade_deadline`. Write the routine to match the
   actual format — don't assume FAAB. `waiver_budget` can be set even in a
   priority league, so never infer FAAB from it alone.
3. **Find bye clusters** — weeks where 2+ of the user's starters are off. Flag the
   worst one so they avoid stacking a third that week.
4. **Build the watch list** — injuries to monitor Week 1, committee backfields,
   any IR stash to claim on activation, and boom-bust players who are trade-chip
   candidates if they pop early.
5. **Set the QB plan** — if they landed a set-and-forth QB, note the one bye week
   to stream; if they're streaming two QBs, note the offset byes.
6. **Record the DEF and K scoring** and what to stream for.
7. Fill in the rest of `references/in-season-template.md` (waiver strategy,
   weekly routine, Week 4 role check, sell-high window, lineup log) and save it to
   the working directory.

Keep this file so next season's setup — and mid-season decisions — are faster.
`references/strategy/<year>/playbook.md` has the reasoning behind each routine step.

## In-season questions

For waivers, free agents, drops, trades or start/sit:

1. Read the in-season plan file. If there isn't one, build it (above).
2. Pull live rosters, transactions and trending players
   (`references/data-sources.md`).
3. Apply *Claims, free agents and drops* and the routine in
   `references/strategy/<year>/playbook.md`.
4. Answer in this format:

   > **Do: [add / claim / wait / trade / start] [Player]** — [one-line why].
   > Drop: [Player], or none.
   > Risk: [the main way this goes wrong].

## Notes

- Prefer the Sleeper API over reading the draft room in a browser — it's public,
  read-only, and faster.
- Player-name spellings in a user's notes are sometimes garbled; match on intent
  (e.g. "Devan Echan" = De'Von Achane).
- All endpoints and their quirks are in `references/data-sources.md`.
