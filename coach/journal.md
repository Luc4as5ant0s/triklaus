# Coach journal

Check-ins, newest at the bottom: what Lucas reported, what the data said, what we did. Plan changes are also logged in `plan/decisions.md`.

## 2026-11-04 · Coach set-up

**Lucas:** wants a coach he can talk to from his phone. Everything should land in triklaus, workouts should go straight to Zwift and Garmin, and over time the coaching should explain his strengths, weaknesses and how he adapts.

**Data:** intervals.icu connected (Garmin workouts upload on, Zwift workouts upload on). Its activity and wellness history is still empty, so the import is pending. Tomorrow: 3 × 10 × 30/30 in Zwift (345 / 160 W). Friday: LT1 ride.

**Did:** first athlete model in `coach/athlete.md`; `scripts/coach-data.mjs` briefing; this journal.

## 2026-11-05 · 30/30s done, feels great, wants a VO2 run tomorrow

**Lucas:** did the 3 × 10 × 30/30 on Zwift today and feels really good. Asked whether a VO2 run tomorrow is reasonable.

**Data:**
- **Today:** 64′ indoor, 245 W NP, avg HR 151, so completed.
- **Easy runs drifting:** since 28 Oct, 5 of 10 runs averaged 159–165 bpm, at or above the estimated LT1 (~162). Garmin HR Z1–2 share was 37% (wk of 26 Oct) and 45% (this week).
- **No swims** since Florianópolis (18 Oct).
- **Tests not done:** no 5′ bike test or 20′ TT on record, and the mile is unclear (31 Oct: 74′ run, avg HR 165).
- **Recovery:** sleep 5h58 last night (score 67), RHR 43 vs 41 on the previous two days, HRV 92 (no baseline yet). intervals.icu still has no activity history.

**Did:**
- Yes to a VO2 run tomorrow (Fri 6 Nov), as controlled hills: 5 × 3′ uphill at RPE 8–9, stopping at 3 reps if his legs are flat. Conditions: ≥ 7 h sleep tonight and a normal-feeling warm-up.
- Friday's LT1 ride removed from Zwift; hills pushed to Garmin.
- Weekend stays: Saturday long ride and Sunday long run, both genuinely easy (run HR < ~155).
- **To raise next:** pull easy runs back under LT1, restart swimming, schedule the 5′ / 20′ / mile tests.

## 2026-11-06 · Track 10 × 200 instead of hills

**Lucas:** went to a track instead of hills and did 10 × 200 m on / 200 m off. Asked whether he overdid it.

**Data (intervals.icu laps):**
- **Warm-up:** 6 km at 5:25–5:40/km, HR 130–154. Properly easy.
- **Reps (9 clean 200 m splits):** 35–38 s each (≈ 2:56–3:05/km), with no fade.
- **HR:** rep average climbed 155 → 189; peaks of 199–200 from rep 4 on. The 200 m jogs (70–80 s) stayed at 173–187 bpm.
- **Logged:** RPE 8, feel "good". Cool-down 3.5 km at HR 160.
- **Recovery:** 8h33 sleep (score 84), HRV 98 (92 the day before), resting HR 44 (41 → 43 → 44 over three days).

**Read:**
- **Not overdone in volume:** ~5–6 min of fast running, perfectly even, felt good.
- **The pace was the issue:** ~3:00/km is roughly 800–1500 m race pace, well above VO2max pace. So it was a glycolytic session, the kind this block avoids (it pushes VLamax the wrong way), with VO2 time only because the short jogs kept HR at 175–200.
- **Back-to-back:** coming the day after the 30/30s, that's two hard days in a row. The fast track running is new load for calves and Achilles.

**Did:**
- Weekend is easy only: Sat 3h ride at 140–185 W with no brick run; Sun long run cut to 80′ at HR ≤ ~155, plus an easy swim. Both pushed to Garmin.
- Next week tests the profile instead of guessing: Tue 5′ bike all-out (Zwift), Thu 1-mile TT on the track; 20′ TT the week after.
- **For future VO2 runs:** reps at ~vVO2 pace (3′ reps around mile-to-3k effort, or 200s at ~42–44 s), not 35–36 s.

## 2026-11-10 · Planning the week's hard sessions

**Lucas:** after the 10 × 200 he did a long run Saturday, a long ride plus a run Sunday, an easy run Monday, and rides today. Asked which days should be VO2 (ride today? run tomorrow? ride Thursday?).

**Data:**
- **Sat:** run 1h54, HR 155, feel 4/5 ("poor"). Prescribed was an 80′ run on Sunday.
- **Sun:** ride 4h28, NP 196 W (above the ~185 W cap), EF 1.33, **aerobic decoupling 16.2%**; plus a 50′ run at HR 136.
- **Mon:** run 1h13, HR 140.
- **Today:** resting HR 39 (the lowest this month), HRV 95 (range 92–100), sleep 7h47 (score 93). Recovered. intervals.icu's fitness/fatigue numbers are meaningless until the history is imported.

**Did (this week's hard days):**
- **Tue:** 5′ bike test (Zwift). This is today's VO2 ride.
- **Wed:** no VO2 run: easy run + 6 strides, plus a swim. A hard Wednesday would spoil Thursday's test and repeat last week's back-to-back pattern.
- **Thu:** 1-mile TT. This is the week's VO2 run.
- **Fri:** 30/15s 3 × 11 at 345 / 160 W, only if Friday morning's resting HR and HRV are normal and his legs are OK; otherwise a 90′ LT1 ride. The 30/15 targets get re-anchored once Tuesday's 5′ result is in.
- **Weekend:** easy, with rides ≤ ~185 W and fuelling 60–90 g/h.
- **Asked Lucas:** fuelling and heat on Sunday's 4h28, to explain the decoupling.

## 2026-11-10 · No formal tests; choppy months ahead

**Lucas:** not in the mood for testing. The coming months will be choppy: travel where he'll only run, some really big volume weeks, little structure. He'd test only if it really matters.

**Read:** it doesn't matter now. The block's direction (ceiling: VO2 plus easy volume) wouldn't change with the result. Training data already re-estimates the profile (best 5′/20′ power; the 200s showed run speed). VO2 work runs fine on capped targets plus RPE.

**Did:**
- Tests removed from Garmin/Zwift.
- Week rebuilt: Tue 30/15s 3 × 11 (345 / 160 W); Wed easy + strides; Thu 6 × 800 at 3:30–3:40/km (never faster; 2′ jog); Fri LT1 ride 90′ at 170–185 W; weekend easy.
- The February retest is now optional: only if it changes the marathon block.
- Preference and travel context added to the athlete model.
- **Asked Lucas:** travel dates and big-volume weeks, so the plan can carry run-only weeks.

## 2026-11-11 · Missed Tuesday's ride: VO2 ride today, tough run tomorrow

**Lucas:** couldn't ride on Tuesday. Today: VO2 ride plus an easy run. Tomorrow: the hard run.

**Did:** 30/15s 3 × 11 moved Tue → Wed in Zwift. Thursday's 6 × 800 (cap 3:30/km) and Friday's LT1 ride are unchanged. That makes Wed → Thu back-to-back hard days (bike then run), the same pattern he absorbed on 5–6 Nov. Friday stays steady and the weekend stays easy.

## 2026-11-11 · Extra easy hour on the VO2 ride

**Lucas:** asked whether it makes sense to make the rides longer, e.g. another easy hour.

**Did:** yes. Today's Zwift workout is now 30/15s 3 × 11 + 60′ at 150–175 W + 5′ cool-down (110′). Rules: truly easy, fuelled at 60–90 g/h, quality first. It also works on long-ride durability (8 Nov decoupling 16%). Friday's LT1 ride can be extended the same way if time allows.

## 2026-11-11 · 30/15s failed after ~6 reps

**Lucas:** "total failure" on the 30/15s: couldn't hold the power even after 6 reps. Taking today easy, then seeing tomorrow whether there's anything for the run.

**Data:** the Zwift ride isn't in intervals.icu (Zwift activity sync is off), so there are no power numbers. HRV 89, the week's low (7-d mean 95). Resting HR 40, sleep 8h49 (score 80). Previous 6 days: 30/30s, track 200s at ~3:00/km, 1h54 run, 4h28 ride + 50′ run, 1h13 run; Tuesday missed.

**Read:**
- **Coach's error:** 345 W carried over from the 30/30s with half the recovery, and from a 5′ best that was likely outdoors.
- **Fatigue:** the load since 5 Nov is real, and the HRV dip fits.
- **Possible Zwift scaling** if Zwift FTP ≠ 280 W. Asked Lucas.

**Did:**
- Today easy.
- Thu 800s re-pushed with go/no-go: in the warm-up, heavy legs or HR 10+ bpm above normal means strides and home; stop at 4 reps if RPE > 8; never faster than 3:30/km.
- The 30/15 "on" zone is now ~97–103% of 5′ (≈ 310–330 W), start low.
- **Asked:** the watts Zwift showed, fuelling before the session, and why Tuesday was missed.

## 2026-11-16 · State of play and a loose week

**Lucas:** asked where his training stands and for a loose plan for this week.

**Data (9–15 Nov):**
- **Volume:** ~12.4 h recorded (6.1 h run, 6.3 h ride, no swim) + the Zwift ride on Wed, which isn't in intervals.icu. The week before was ~8.5 h + Zwift. Both are below the 15.6 h/wk Jul–Sep normal.
- **Key sessions:**
  - Wed 30/15s failed after ~6 reps.
  - Thu: no 800s (60′ easy, HR 138–157). He took the go/no-go.
  - Fri: LT1 ride not done; 68′ easy run instead.
- **Easy-run drift:** Wed's 83′ run reached 162–169 bpm in the second half. Thu/Fri stayed mostly ≤ 155.
- **Sat 14:** unplanned 85′ fartlek, 17 km. Three blocks at 4:02 / 4:17 / 3:53, then 4:20 / 4:30 / 3:58, then 5:00, with HR 176–196 (max 200). RPE 5.
- **Sun 15:**
  - 200 km in 6h15, NP 196 W, avg 166 W, HR 155, RPE 8, feel "good".
  - Surges (99″ at 354 W, 47″ at 507 W). The last 76 km were at 153 W but HR 158.
  - **Decoupling 11.3%**, vs 16.2% on 8 Nov's 4h28.
- **Recovery:**
  - Fri: HRV **72** after 3h38 sleep (score 36). RHR 45–46 on Fri/Sat.
  - Sun: HRV back to 98.
  - Today's wellness isn't in yet.
  - intervals fitness/fatigue are still meaningless (the history import is pending).

**Read:**
- Volume is a bit under his normal. Intensity is mostly self-chosen (fartlek, group-ride surges, track 200s) and mostly running.
- The block's real target, bike 5′ power, has had one successful session.
- Recovery handled one bad night fine.
- Long-ride durability looks better: lower decoupling on a longer ride, though fuelling and surges are unknown.

**Did:**
- Week of 16 Nov written as a loose override (~15 h):
  - Mon swim + strength.
  - Tue easy run + strides, optional spin.
  - Wed 30/15s 3 × 11 @ 310–320 W (+45′ easy), easy run.
  - Thu easy run + swim.
  - Fri 800s only if Sunday is easy.
  - Sat 105′ long run + swim.
  - Sun 4h30 ≤ 185 W.
- Next week (23 Nov) is the block's recovery week.
- Nothing pushed to Garmin/Zwift yet.

**Asked:**
- Is Sunday's ride a group ride?
- Fuelling on the 6h15.
- Why no swimming (pool access? motivation?).
- Travel dates.

## 2026-12-15 · Threshold bike tomorrow?

**Lucas:** proposed a threshold bike on Wed 16 Dec: 3 × 12′ at 245–255 W.

**Data (16 Nov – 14 Dec):**
- **Volume:** ~9.7 / 5.7 / 5.5 / 10.3 h a week (travel weeks were run-only). That's well under the 15.6 h/wk normal and the 15–18 h plan. Four outdoor rides in four weeks. No bike quality since the failed 30/15s on 11 Nov. The 8 Dec sub-threshold 3×15 and the 10 Dec 30/15s were missed. Zwift rides may still not sync, so check.
- **Sat 12 Dec:** 04:43 group ride, 2h09 at NP 214 W with surges to HR 196, then 45′ at 4:17/km (HR 173, IF 0.90), on **3h28 sleep**. The 26′ "3×8′ sweet spot" file averaged 168 W, so it wasn't done.
- **Recovery is down on low load:**
  - RHR 51–53 on 9–14 Dec vs 39–45 in early Nov.
  - HRV 53 / 59 on 11–12 Dec. 7-d mean 75 vs ~95 in early Nov.
  - Sleep under 6h on roughly half the nights since 16 Nov.
  - The only good stretch was 6–7 Dec (HRV 93/100, RHR 43–44).
- intervals fitness/fatigue are still not trustworthy (the history import is pending).

**Read:**
- Bike quality is overdue, and a controlled sub-threshold session costs less than the 30/15s, so it's the better fit for this state.
- ~~LT2 ≈ 250 W … 245–255 W straddles it.~~ **Correction (Lucas):** Saturday's 04:43 ride had a best 5′ of **343 W** (HR avg 187, max 200), 12′ 295 W and 20′ 256 W. The coach had read intervals.icu's auto-detected intervals instead of the power curve. LT2 is now ≈ 265–270 W, so 245–255 W is ~91–95% of it: sub-threshold, inside Deckard's "within 10% under".
- The depressed markers on ~6–10 h/wk point to sleep, stress or heat (or illness), not training load.

**Did:**
- Agreed: **3 × 12′ @ 245–255 W** as Lucas proposed (4′ pedalled at ~150 W between reps). The first answer said 235–245 W, from the stale 250 W estimate.
- **Go/no-go on waking:**
  - Go if RHR ≤ ~48, HRV ≥ ~65 and sleep ≥ 6h.
  - Otherwise ride 75–90′ at 150–175 W.
  - In rep 1, RPE > 7 means drop 10 W.
- Replaces this week's 30/15s. Pushed to Zwift and Garmin as "Subthreshold 3x12'" for Wed 16 Dec (intervals id 169024330, 78′: warm-up, 3 × 12′ subthreshold with 4′ easy spin, cool-down).

**Asked:**
- What's behind the short nights and high RHR (work, heat, feeling ill)?
- Did any Zwift rides fail to sync?

## 2026-12-17 · VO2 ride after two threshold days?

**Lucas:** did a threshold bike Tue and a threshold run Wed. Asked whether today should be a VO2 ride.

**Data:**
- **Tue bike:** not in intervals.icu. Zwift rides still don't sync, so the session can't be read.
- **Wed treadmill (49′):** 10 × 3′ with 1′ easy. HR rose steadily across the set into threshold range. An evening easy run followed.
- **Last bike VO2:** the 30/15s on 11 Nov, which faded. The 10 Dec 30/15s weren't done. Saturday's 343 W best 5′ came from a group ride, not a structured session.

**Read:**
- VO2 is the one system the "raise the ceiling" block is built around, and it's the one that hasn't had structured work. Doing it this week is right.
- With threshold Tue and Wed, three quality days in a row push the week's intensity share up. The rest of the week should be easy volume: long ride and long run under LT1, the durability side the bike is missing.

**Did:** recommended 30/15s today (3 sets, ons at the hard end of a 5′ effort, never a sprint; offs pedalled easy), then easy volume through the weekend. Nothing pushed yet.

**Open:** turn on Zwift → intervals.icu activity sync; the bike quality sessions are invisible without it.
