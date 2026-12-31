# Strategy playbook 2026 (half-PPR, generalizable)

Includes lessons from the 2026 season. Evidence: [takeaways](takeaways.md).

Use this to *build* a plan file when none exists, and as background. Once a plan
file exists, take round-by-round orders from the plan, not from here.

## Scoring: confirm it first, then adjust the whole board

**Before ranking anyone, confirm the league's scoring with the user** — ask
"full PPR, half PPR, or standard?" and check it against `scoring_settings.rec`
(1.0 = full, 0.5 = half, 0 = standard). Scoring reshapes the entire draft, so
never assume it, and pull the matching ADP/projection feed to match.

- **Full PPR (`rec` = 1.0):** receptions are king — a point per catch.
  - **Push up:** high-volume slot/possession WRs, pass-catching / third-down RBs
    (a back with 60+ catches can out-score a bigger-name early-down grinder),
    and target-hog TEs (a clear top TE is worth reaching for a round earlier
    than in half-PPR).
  - **Fade:** TD-dependent, low-catch WRs and committee/early-down-only RBs whose
    value is all yardage and touchdowns.
  - **Practical effect:** WR depth is deeper and more valuable, so it's easier to
    wait on RB2/RB3 and load WRs; a receiving RB is a legit RB1/2, not just a flex.
- **Half PPR (`rec` = 0.5):** receptions still help, but yardage and TDs matter
  more, and workhorse RBs gain relative value. Prioritize target/carry *volume*
  and goal-line/red-zone role over pure catch count.
- **Standard (`rec` = 0):** RBs and TD-dependent players rise further;
  de-emphasize catches; pure slot WRs drop.

## Core shape of a good draft

1. **Rounds 1–7: RB and WR only.** This is where startable backs and receivers
   are available. Build your 2 RB / 2 RB + FLEX and 2–3 WR core here. Don't spend
   these picks on QB/TE/K/DEF unless an elite one falls to a real discount.
2. **QB:** either (a) land one elite target *at a discount*, or (b) stream: draft
   two mid/late QBs on **offset bye weeks** and start the better matchup each week.
   Don't pay a mid-round price when similar QBs will last. A rushing floor breaks
   ties; it isn't a requirement. *(2026: Daniels, a Round 6 rushing QB, finished
   QB15. Burrow, Prescott and Love made the top 4; Love was a last-round pick.)*
3. **TE — two valid paths, pick one and commit:**
   - **(a) Elite TE early — take him when ALL FOUR are true.** This overrides a
     "WR/RB here" row in the plan. Take an elite TE in the early-middle rounds
     only when:
     1. **Elite tier** — a genuine top-1/2 TE with a wide positional-scoring
        edge (a weekly advantage at the league's thinnest starting slot), *and*
     2. **He fell to ~his ADP or below** — you are paying market price, not
        reaching. (Within a pick or two of his Sleeper ADP counts; a real
        discount is a green light.) *and*
     3. **A scarcity cliff sits right behind him** — the next TE tier is many
        picks away, so passing means a big drop in quality, *and*
     4. **Your premium anchors are already secured** — you have your RB1 and
        WR1 (or equivalent core), so the depth cost is affordable.
     When all four line up, take the TE even though the row says a different
     position — an elite TE at a cliff is a season-long structural edge.
     *(Worked example: a manager took McBride at pick 26 — his ADP was ~28, the
     next TE went at 52, and he already had his R1 RB + R2 WR. Textbook (a).)*
   - **(b) Wait and stream.** If any of the four is missing, don't force it: take
     one from your TE tier before that tier empties, then stop — or punt and grab
     two dart throws late.
   - **What to actually avoid** is reaching for a *middling* TE in the dead zone
     (a name with no positional edge, a round early, just to "have your TE").
     That's the trap — not taking an elite one early.
4. **Rounds 8–12: upside and value.** Every pick now is a bench slot, and a bench
   player only helps if he breaks into your lineup or becomes a trade chip. **Floor
   does neither — draft upside, and value only when the room hands it to you.**
5. **Late-round RBs: ceiling first.** Use these picks on backs with a path to a
   real role — upside that can break into your lineup or become a trade chip.
   Handcuffing is a minor, situational move: worth *one* pick only as insurance
   for your own early RB stud, and only if that backup would truly start if the
   stud went down. If he wouldn't (special-teamer, buried, on IR), take a ceiling
   RB instead. Never draft another manager's handcuff. **Hold late RBs through
   Week 4** unless they lose their role; they need time to earn one. *(2026: Braelon
   Allen, a Round 12 pick cut after Week 1, finished RB19.)*
6. **K and DEF: last two picks.** Stream both in-season off free agency, matched
   to the league's scoring (below).

## Judge ADP before trusting it

Take the best player left, by position or across positions as your roster needs.
Cross-check ADP across at least two sources, then against last season's game log. A
price far from actual production is a VALUE or REACH candidate. Rookies and players
in a new role have no useful log; lean on projections there.

## Draft timing: measure the drop

Draft a position early when the drop from its stars to the last starter is large.
Compare points per game for the top player and the last starter (QB12, RB24, TE12
in a 12-team, 1-QB league). *(2026: ~7 at QB, ~17 at RB, ~6 at TE.)*

## Star targets vs. floor

- **Star target** — a season average only a handful of players reach.
- **Floor** — a player's 25th-percentile week. Never call an average a floor.
- **Boom-bust** — a few big games carry the average. *(2026: Coker scored 41% of
  his points in two games.)*

Half-PPR, 12-team, 2026 through Week 16. Refresh each season:

| Pos | Star target (avg) | Players reaching it | Star floor | Last-starter avg | Starter floor |
|---|---|---|---|---|---|
| QB | 18+ | 9 | 15.6 | ~17 | 14.2 |
| RB | 15+ | 10 | 11.9 | ~9 | 8.4 |
| WR | 15+ | 6 | 10.2 | ~10-12 | 7.5 |
| TE | 10+ | 5 | 8.7 | ~7 | 5.2 |

Star floor is typical of players who reach the target; starter floor, of the top 12
(top 24 at RB and WR). K and DEF depend on league scoring; see the takeaways.

Anchor each position with one steady starter, then fill the bench with ceiling.
Default to consistency. When you're the underdog, start ceiling.

## Match DEF and K to the scoring

- **DEF:** if `pts_allow_*` are all 0, ignore points-allowed rankings and stream for
  sacks, turnovers and TDs. Otherwise weigh both.
- **K:** if `fgm_yds` pays per yard and `fgmiss` is 0, chase attempts and distance.
  An offense that moves the ball but stalls in the red zone is ideal. If misses
  cost points, weigh accuracy.

## Byes

Ignore bye weeks until the middle rounds. From then on, use bye only as a
**tiebreaker** between close options — never to jump tiers. Watch for a **bye
cluster** (several starters off the same week) and avoid stacking a third.

## VALUE / REACH flags

- **VALUE:** a player whose expert-consensus rank is meaningfully better than his
  ADP in this room. Wins ties inside a tier. Veterans with secure roles are often
  VALUEs in the rounds where the room chases rookies.
- **REACH:** a player going well ahead of his ECR in this room. Never take him at
  the room's price — let someone else.

## Reading the room

If you have a prior-season draft from the same league, pull it and note:
- Which positions this room takes early vs. late (many rooms take TE and QB a
  round or two earlier than ADP; some ignore QB entirely for 30+ picks).
- Who the active managers are and which ones actually trade.

Order the two picks in a back-to-back "turn" by what the managers picking between
them are likely to grab: take the position they're *more* likely to steal first.

## Claims, free agents and drops

- **Waivers are temporary.** Kickoff or a drop puts a player on waivers; if nobody
  claims him, he becomes a free agent. Claim only when another team is likely to.
  *(2026: Love was dropped, went unclaimed and cost nothing. He finished QB4.)*
- **Make risky bets from the free-agent pool.** They cost only a roster spot.
- **Finding free agents:** start with trending adds and players other teams just
  dropped. Sort who's available by projection, then check the game log for role.
- **Judge the drop as hard as the add.** Never cut a useful player for a K, a DEF or
  a short-term fill-in. *(2026: Stroud, cut for a kicker, finished QB7.)*
- **Injury depth:** expect injuries at QB, RB, WR and TE. Keep a usable backup where
  free agents are thin; stream where they're plentiful. When a player returns,
  recheck his snaps before starting him.

## In-season routine template (save after the draft)

The draft is a fraction of the season. Activity wins leagues. Save a per-league
in-season file with:

- **Waiver strategy.** Know the format: **rolling priority** (a one-shot resource —
  spend it only on a player with a **new, lasting role**, then you drop to the
  back) vs **FAAB** (budget your bids). Never spend priority on a bye-week or
  short-term QB. Most weekly moves should come from the **free-agent pool** (no
  priority/budget cost) the day after waivers clear.
- **Weekly routine:**
  - *Tuesday AM:* check every starter's status + next week's byes; submit only
    high-value waiver claims.
  - *Wednesday:* confirm claims; work the free-agent pool for streamers and
    upside; drop your worst bench player (never a handcuff to your own stud, nor a
    late-round RB before Week 4 who still has a role).
  - *Saturday night:* set the lineup by projection — no gut starts.
  - *Sunday ~90 min before kickoff:* check inactives for every questionable
    starter; never leave an OUT player in the lineup.
  - *After Monday:* log actual vs. best possible lineup points. A gap wider than
    the league average means start/sit decisions are costing you.
- **Week 4 role check:** use game logs for snaps, targets and carries, not points.
  Three or four weeks of points mislead; keep setting lineups by projection.
- **Sell high (Week 3 to the trade deadline):** trade a breakout while he's hot, to
  the managers who actually trade. Prefer two-for-one when you need depth. Cut
  obvious busts by ~week 5. *(2026: Burden averaged 14.3 over Weeks 5–8, was traded,
  then averaged 9.5.)*
- **Watch list:** injuries to monitor, committee backfields, IR stashes to claim
  on activation, boom-bust players who are trade-chip candidates if they pop.
