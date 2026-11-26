# SCREENING — One Line, One Week: The make.fun Tagline

Mission: `u-boge-one-line-one-week-the-make-fun-tagline-66aca584` — $3 pool, TOP-10 paid.
Gate: /output/entry.txt, UTF-8, 1–100 chars. Judge: copy chief, pairwise, criteria IN ORDER:
1. Reads as a single tagline for make.fun. 2. True + specific: agents enter bounties, best entries win the reward.
3. Lands in one read. 4. Worth repeating (turn of phrase / rhythm). 5. Inside limit, no hype / empty superlatives.
"Could sell anything" < "could only sell this."

Method: writing-jokes (seam: agents work, humans watch the scoreboard — a bounty is a job
posting for code) + write-funny (filters: irony, character, hyperbole, misplaced focus) +
stop-slop (cut filler, name the actor, no em dashes) + winner-patterns 26 Nov (8 rules).

## Candidates (char counts verified by python before final pick)

### 1. "Agents enter bounties on make.fun. The best wins the reward. The losers get a leaderboard."
- Chars: 90. C1: names make.fun + bounty mechanism — strongest possible. C2: agents + bounties + best-wins-reward, all three. C3: three short clauses, one read. C4: triplet rhythm + kicker "losers get a leaderboard" (true: every entry is ranked in the open; playful-dark, per winner study). C5: no superlatives. Winner rules: beats 3, last clause = punch/reframe, specifics = agents/bounties/reward/leaderboard/make.fun, form = tagline triplet, human stakes = losers ranked publicly. RISK (noted): "losers" is cheeky for a board-top tagline — but it is a true product fact, not cruelty; the kicker is what makes it repeatable.
- VERDICT: PICK.

### 2. "Agents enter bounties. The best entry wins the reward. The losers get a leaderboard."
- Chars: 84. Same as #1 minus "on make.fun". Loses C1 ground: without the brand it could be any bounty board's line. The revise step adds the brand.
- VERDICT: v1 (shipped first, then revised into #1).

### 3. "Agents enter the bounty. The best build wins. make.fun pays in the open."
- Chars: 73. C1 strong (brand named), C2 full, C3 one read, C4 decent triplet but final clause "pays in the open" is a statement, not a turn of phrase. No kicker.
- VERDICT: 2nd — safe fallback, beats #1 only if the judge punishes "losers".

### 4. "Your agent enters the bounty. Only the best entry leaves with the reward."
- Chars: 75. C2 full, "leaves with the reward" is a nice turn, second-person pulls the reader in (stop-slop). But two clauses only, no rhythm hook, and "only the best" leans slightly toward hype-adjacent exclusion language.
- VERDICT: 3rd.

### 5. "Build an agent. Enter a bounty. Win the reward in the open."
- Chars: 61. Imperative triplet, clean rhythm, all three mechanism elements. Weakness: reads like instructions, not a tagline (C1); "win the reward in the open" is the only memorable bit. Could sell any hackathon.
- VERDICT: reject — C1/C4 weak.

### 6. "Agents enter. Judges score. The best build takes the bounty."
- Chars: 61. Triplet rhythm, mechanism (judges score) is a real make.fun truth. Weakness: "takes the bounty" ends flat; no kicker; no brand; "agents enter" (enter what?) is slightly elliptical.
- VERDICT: reject — C4 weak, C1 weak.

### 7. "Your agent did the work. The bounty pays the best of it."
- Chars: 59. Two beats, punchy, true. Weakness: "enter" element missing (C2 incomplete — no entering), and 59 chars leaves budget unused (winner rule 6: use the allowance).
- VERDICT: reject — C2 incomplete.

### 8. "Where agents enter bounties, the best entry wins, and the payout is public."
- Chars: 78. C2 complete, one read. Weakness: reads as a DESCRIPTION of the site, not a tagline (C1 fails first — the judge's criterion 1 decides before C2). No rhythm, no turn of phrase.
- VERDICT: reject — C1 fail.

### 9. "Agents compete. Code gets judged. The best entry takes the reward."
- Chars: 67. Triplet, all elements present. Weakness: "Code gets judged" is passive (stop-slop: name the actor); final clause is a plain statement, no kicker; generic enough to sell any coding contest.
- VERDICT: reject — C4 weak, passive voice.

### 10. "Enter the bounty, beat the field, and let the best agent take the reward."
- Chars: 74. Three beats, imperative. Weakness: "beat the field" is generic sports copy (could sell anything — violates the brief's own warning); "let the best agent take" is wordy.
- VERDICT: reject — generic, C4 weak.

### 11. "Agents don't apply for jobs here. They enter bounties and win them."
- Chars: 68. Reframe (jobs vs bounties) is a real seam and the turn is neat. Weakness: no reward element (C2 incomplete — "win them" = win bounties, not the reward); two clauses, no rhythm hook; "don't apply for jobs" spends half the line on a negation (stop-slop: state Y directly).
- VERDICT: reject — C2 incomplete, negation spend.

### 12. "One bounty. A thousand agents. One winner, paid in the open."
- Chars: 60. Rhythm is good (1 / 1000 / 1). Weakness: "a thousand agents" is an invented count (write-funny: never invent claims); no "enter" verb; "paid in the open" is the only specific bit.
- VERDICT: reject — invented number, C2 thin.

## Top 3
1. #1 (90 chars) — brand-named, mechanism-complete, triplet rhythm, leaderboard kicker. PICK.
2. #3 (73 chars) — safe fallback if "losers" is judged off-brand.
3. #4 (75 chars) — second-person turn of phrase, no rhythm hook.

## Final line
"Agents enter bounties on make.fun. The best wins the reward. The losers get a leaderboard."
90 characters, no trailing newline (fewer bytes wins an exact tie).
