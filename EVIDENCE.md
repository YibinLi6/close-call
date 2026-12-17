# Evidence

What the simulations show about the scan in Close Call, including where it is weak. Every number below comes from one simulation script, run with fixed seeds so that every run gives the same numbers; nothing is edited by hand. The app's "How it works" page uses the same numbers. Sections 4 to 6 are the exception: they come from three tests on real New York City data, each planned in writing before it ran: crashes in section 4, crash places with planted hazards in section 5, and complaints about building sites in section 6. Section 7 lists what we searched for before calling it new.

## Assumptions

- A simulated yard of 320 m × 200 m with 15 busy spots of different sizes. The main gate gets 17 % of all reports, in a tight spot about 5 m across.
- About 1.8 reports a day on average: Poisson counts with 2.2 a day on weekdays and 35 % of that at weekends.
- Reporting is uneven in space but steady in time: where a report lands does not depend on the day. That is the "nothing has changed" situation in which a detector should stay quiet.
- The scan uses the app's default settings: 100 days of history, windows of 1 to 30 days, circles up to 20 m, at least 4 reports, 999 shuffles with early stopping after 10. Every detector checks once a day, after 100 days of history.
- A new hazard adds Poisson reports around one random spot (spread 3 m) from its first day on, in a fresh yard. 40 hazards for each size, followed for 30 days. All detectors see the very same reports.

## 1. Against fair baselines, at no more false alarms than the scan

A detector that fires more often finds more, so no baseline may raise more false alarms than the scan. On the 21,900 quiet days of section 2 the scan at its default level alarmed on 0.57 days a year. Each baseline was set to alarm on no more days than that, on the same days:

- **Counting rule, tuned:** "11 or more reports within 10 m of one report in 14 days" (the smallest count that is quiet enough).
- **Control chart per zone,** what a careful safety team might build: 20 fixed rectangular zones of 64 m × 50 m; each day, each zone's reports in the last 14 days against its own pace over the 86 days before, Poisson upper tail; alarm when a zone's p value is below 0.0000292. Hazards near a zone border are split between zones, as on a real site.

"Found" means an alarm at the hazard within 30 days (for the scan a ring within 10 m of it, for the rule a firing report within 10 m, for the chart an alarm in a zone within 5 m). "Area to search" is what somebody has to walk through to find the cause: the ring plus 3 m of slack for the scan, a 10 m circle for the rule, the whole zone for the chart.

| Hazard | Detector | False-alarm days a year | Found within 30 days | Median days, of those found | Middle half, of those found | Median area to search |
|---|---|---|---|---|---|---|
| 0.5 a day | Close Call scan, alert about once a year | 0.57 | 73 % | 9.0 | 7.0–16.0 | 189 m² |
| 0.5 a day | rule "11 within 10 m in 14 days" | 0.37 | 28 % | 17.0 | 13.0–23.5 | 314 m² |
| 0.5 a day | control chart per zone (20 zones, 14-day count) | 0.53 | 53 % | 13.0 | 10.0–16.0 | 3,200 m² |
| 1 a day | Close Call scan, alert about once a year | 0.57 | 100 % | 4.0 | 3.0–7.0 | 213 m² |
| 1 a day | rule "11 within 10 m in 14 days" | 0.37 | 100 % | 10.0 | 9.0–13.0 | 314 m² |
| 1 a day | control chart per zone (20 zones, 14-day count) | 0.53 | 100 % | 8.0 | 6.0–10.0 | 3,200 m² |
| 2 a day | Close Call scan, alert about once a year | 0.57 | 100 % | 2.0 | 1.0–2.0 | 188 m² |
| 2 a day | rule "11 within 10 m in 14 days" | 0.37 | 100 % | 6.0 | 5.0–7.0 | 314 m² |
| 2 a day | control chart per zone (20 zones, 14-day count) | 0.53 | 100 % | 3.0 | 2.0–6.0 | 3,200 m² |

How to read it: no baseline was allowed more false alarms than the scan. The counting rule ends up quieter, because its count moves in whole reports and one report fewer would alarm more often than the scan. The table says which finds more hazards, how fast, and how precisely it points. Where a baseline does better on a row, that is what came out.

Zone borders: 38 of the 120 hazards lay within 6 m of a zone border. The chart found 82 % of those and 85 % of the others; the scan, which has no zones, found 92 % and 90 %.

## 2. False alarms in a yard where nothing changes

60 simulated site-years in which nothing changes. The app scans 20 seconds after each new report and once a day: about 3 looks a day here, with each report timed between 07:00 and 17:00, the same-moment rule applied and the daily check at night. There are two ways to count what chance alone did with those looks. Counted as a person sees them, as separate alarms (a ring that stays up for several days is one alarm), the default level raised **0.57 alarms a year**, within its setting, "About once a year". The stricter count is the days on which a chance ring stands at the alert level: 1.05 days a year (95 % interval 0.63 to 1.57), or 0.82 if the daily check runs in working hours. The table counts both ways with one check a day, the case on which the three methods are compared: 21,900 checks, and at the default level 0.57 days and 0.28 separate alarms a year. An alarm day is a day on which the top ring reaches the alert level. Several alarm days in a row count as one alarm in the last column.

| Alert level | p at most | Promised alarm days a year | Promised with 999 shuffles | Alarm days a year (95 % interval) | Separate alarms a year |
|---|---|---|---|---|---|
| About three times a year | 1 in 100 | 3.65 | 3.65 (p at most 0.01) | 2.68 (1.97–3.48) | 1.47 |
| About once a year (default) | 1 in 365 | 1.00 | 0.73 (p at most 0.002) | 0.57 (0.22–1.07) | 0.28 |
| About once in three years | 1 in 1,000 | 0.37 | 0.37 (p at most 0.001) | 0.25 (0.03–0.58) | 0.12 |

Each level's p value makes the stricter promise, about alarm days: with one check a day, chance alone should reach p ≤ 1/365 on about one day a year. With 999 shuffles a p value is a multiple of 1/1,000, so a level between two steps of that grid really means the step below it: "p at most 1 in 365" (0.0027) means p at most 0.002, at most about 0.73 alarm days a year rather than 1.00. 1 in 100 and 1 in 1,000 lie on the grid and keep their promises. The fourth column gives each promise on the grid, and each level is measured against that. The fifth column is what the simulation gives. "About once a year (default)": 0.57 (0.22–1.07) against 0.73, in line with its promise. "About three times a year": 2.68 (1.97–3.48) against 3.65, below its promise: the scan errs on the quiet side. A likely reason is ties: days are whole numbers, many shuffles produce the same best cylinder, and ties count against the real data. The cost is a little less sensitivity than the level would allow. "About once in three years": 0.25 (0.03–0.58) against 0.37, in line with its promise. The intervals come from resampling whole site-years, because alarm days come in runs and are not independent. Rings often stay up for a few days, so the number of separate alarms is lower than the number of alarm days.

With the app's looks the other levels raised 2.20 alarms a year ("About three times a year") and 0.33 ("About once in three years"), no more than their settings say, on 4.73 days (3.67 to 5.87) and 0.65 days (0.30 to 1.10) a year with a chance ring standing. The p values promise days only for one check a day; more looks a day mean more such days, at every level. The looks found 32 of the 40 hazards of 0.5 a day within 30 days, against 29 with one check a day, and half of all 40 within 13 days, against 14. Holding back a ring that appears between daily checks until it stands at the next one would give 0.60 alarm days a year at the default level; that is not in the app.

## 3. A simple counting rule, untuned

We chose the rule "3 or more reports within 10 m in 14 days" as an example of counting reports by hand. It fired on **83 %** of the same quiet days, and on 85 % of those days it fired at the main gate. Nothing changed in these yards, so every one of those days is a false alarm. Below, the same hazards as in section 1, for comparison with that untuned rule.

| Hazard | Detector | False-alarm days a year | Found within 30 days | Median days, of those found | Middle half, of those found | Median area to search |
|---|---|---|---|---|---|---|
| 0.5 a day | Close Call scan, alert about once a year | 0.57 | 73 % | 9.0 | 7.0–16.0 | 189 m² |
| 0.5 a day | rule "3 within 10 m in 14 days" | 301.78 | 100 % | 6.0 | 3.0–8.0 | 314 m² |
| 1 a day | Close Call scan, alert about once a year | 0.57 | 100 % | 4.0 | 3.0–7.0 | 213 m² |
| 1 a day | rule "3 within 10 m in 14 days" | 301.78 | 100 % | 3.0 | 2.0–4.0 | 314 m² |
| 2 a day | Close Call scan, alert about once a year | 0.57 | 100 % | 2.0 | 1.0–2.0 | 188 m² |
| 2 a day | rule "3 within 10 m in 14 days" | 301.78 | 100 % | 1.0 | 1.0–2.0 | 314 m² |

The untuned rule is fast because it is almost always firing; in a real yard nobody could tell its new alarm from the usual ones. In 0 of 120 hazard runs the scan raised an alarm somewhere else before it found the hazard.

## 4. Real data: New York City crashes

In short: on real crash reports the scan raised no more rings than with the dates shuffled, so the planned test found no bunching beyond chance, and it was a weak test. With the dates shuffled and one check a day, real places and real daily counts kept the false-alarm rate in line with the promise. Evidence that the scan finds changes still rests on planted hazards: in the simulated yard above, and on these real places in section 5.

We ran the engine unchanged, at its default settings, on police-reported crashes in Midtown Manhattan. The method, the control and what counts as success were fixed in a written analysis plan before any scan ran; the plan lists at its end what changed after that. Unlike sections 1 to 3, these numbers come from the real-data analysis, not from the simulations.

**Data.** "Motor Vehicle Collisions - Crashes" (NYPD, NYC Open Data, data set h9gi-nx95), version of 15 December 2026, 15:20 GMT. The study area is Midtown between 5th and 8th Avenues and 34th and 47th Streets, boundary streets included (0.97 km²). It had 563 crashes in 2024, 1.54 a day: about as many reports a day as the simulated yard, over 15 times its area. They are spread thinly: the yard's main gate gets 17 % of its reports, Midtown's busiest point got 2 %. Crashes are placed at an intersection or an address, so many share one exact point: the 563 sit on 307 points (267 when points under 1 m apart count as one). The biggest stack held 13 crashes (8th Avenue and West 42nd Street). Under 1 % of the 2024 rows that name an intersection of the area have no coordinates and could not be used (about 5 to 7 % in 2021 to 2023).

**Method.** Like the app's daily check: one scan as of each day of 2024, each looking back 100 days (the first to 24 September 2023), with the default scan settings, the default alert level (p ≤ 1/365), and crashes within 10 m and 30 minutes of each other counted once. After each scan the rings are matched to the hotspots already found, as the app does each night, with nobody acting on them. A ring counts when the nightly scan raises it as new. **Control:** the same runs with the crash dates shuffled among the crashes. Each crash keeps its place and its time of day, and every day keeps its number of crashes; only the pairing of place and date is broken. The primary analysis has 100 shuffles. Secondary analyses use the same settings with 20 shuffles each, as planned: other years, Downtown Brooklyn (a circle of the same area around Atlantic and Flatbush Avenues), and circles up to 50 m.

| Analysis | Crashes a day | Rings raised | Rings with shuffled dates, mean (range) | Alarm days | Alarm days with shuffled dates, mean (95 % interval) | More rings than chance? / Promise kept? |
|---|---|---|---|---|---|---|
| **Midtown 2024, primary** | 1.54 | **0** | 0.28 (0–2), 100 shuffles | 0 | 0.75 (0.44–1.11) | **Failure / pass** |
| Midtown 2021 | 1.43 | 0 | 0.15 (0–1) | 0 | 0.55 (0–1.35) | failure / pass |
| Midtown 2022 | 1.51 | 0 | 0.35 (0–2) | 0 | 1.15 (0.15–2.65) | failure / inconclusive |
| Midtown 2023 | 1.61 | 1 | 0.30 (0–1) | 1 | 1.10 (0.25–2.20) | inconclusive / inconclusive |
| Midtown 2025 | 1.58 | 2 | 0.10 (0–1) | 2 | 0.20 (0–0.55) | inconclusive / pass |
| Midtown 2021–2025 together | 1.53 | 3 in 5 years | 1.10 in 5 years (0–4) | 3 in 5 years | 0.71 a year (0.39–1.07) | inconclusive / pass |
| Downtown Brooklyn 2024 | 1.27 | 0 | 0.10 (0–1) | 0 | 0.20 (0–0.55) | failure / pass |
| Midtown 2024, circles up to 50 m | 1.54 | 1 | 0.30 (0–1) | 2 | 0.55 (0.15–1.00) | inconclusive / pass |

All rows but the primary use 20 shuffles. "Together" adds up shuffle 1 of each year, shuffle 2 of each year and so on to 20, as planned, so its mean is not the sum of the rows above, where 2024 has 100. Each year is replayed on its own.

The plan's tests: "more rings than chance" succeeds when there are at least 3 rings and p = (1 + shuffles with at least as many) / (shuffles + 1) is at most 0.05. It fails when the real count is no higher than the median shuffle, and is inconclusive otherwise. Midtown 2025 had p = 0.048 but only 2 rings; the five years together had 3 rings and p = 0.095. "Promise kept" passes when the shuffles average at most 1 alarm day a year, the default level's "about once a year". It fails when the whole 95 % interval lies above 1, and is inconclusive otherwise. With 999 shuffles the level means at most 0.73 a year, the value section 2 measures against.

Twenty shuffles are too few for a reliable interval, so after a statistics review we ran 80 more for each secondary analysis (not planned; the verdicts above stay as planned). With 100 each, shuffled dates gave 0.17 to 0.31 rings and 0.36 to 0.85 alarm days a year. Midtown 2022 and 2023 would then also pass the promise, and the five years together had p = 0.079 (3 rings against 1.15). All 600 shuffled years at 20 m together gave 0.59 alarm days a year (95 % interval 0.47 to 0.73).

An independent recomputation with separate code, written from the plan, gave every planned number again (exactly, with the same seeds). It also found that the secondary rings are partly luck of the seed: with 49,999 shuffles only the 50 m ring is clearly past the alert line (p about 0.0002), and over seeds the five Midtown years would give about 1.4 rings on average, not 3.

- **Primary test: failure.** In 2024 the scan raised no ring in Midtown; with shuffled dates it raised 0.28 a year. So the scan found no bunching of real crashes at one spot over 1 to 30 days beyond chance. The test was weak. It could succeed only with 3 or more rings in the year: if real bursts had added one ring a year, it would have succeeded about one time in seven. No ring in a year still fits an average of up to 3 a year (95 % upper bound). Most days there was nothing to test: a ring needs at least 4 crashes at one spot within 30 days, and on 327 of the 366 days no circle held that many above its usual share. The lowest p value of the year was 0.025.
- **False-alarm promise: kept, as expected.** On the same real places, with their stacking and uneven days, shuffled dates and one check a day gave 0.32 separate alarms a year (each run of alarm days counts once; a ring that drops below the line and comes back makes two, so this is a little above the 0.28 new rings above), on 0.75 alarm days (95 % interval 0.44 to 1.11) against 0.73 on the grid: in line with the promise, like the simulated yard of section 2 (0.28 separate alarms on 0.57 days with one check a day). 74 of the 100 shuffled years had no ring at alert level. Shuffled dates are exactly the case the scan's p value is built for, so this shows that real places and uneven days do not break its arithmetic. It does not test harmless changes that shuffling removes, such as a season at one corner or months of roadworks. On the real dates the scan raised 3 alarm days in five Midtown years: even if every one was false, 0.6 a year.
- **Secondary analyses.** Over five Midtown years the scan raised 3 rings, against 1.1 on average with shuffled dates (p = 0.095). That may be more than chance, but not clearly. Brooklyn raised none (0.10 with shuffled dates), and circles up to 50 m raised one in Midtown 2024 (0.30): nothing clearer.
- **How fast.** The primary analysis raised no ring, so it has no delay to report. The four rings of the secondary analyses alerted on day 6, 8, 10 and 14 of their windows (median 9). The window start is the scan's own estimate, not a known start as in section 1, so these days do not compare with section 1. The replay sees late reports on their crash date, so a live scan would have been slower.
- **The fix check with no fix.** For each of the four rings we marked a fix on its alert day, although nothing was fixed, and ran the app's own 30, 60 and 90-day checks. All four read "Holding" by day 60; three already did at day 30, the fourth said "Too early to tell". Yet the spots were not quieter than before: in the 90 days after the alert they had 0, 2, 2 and 3 crashes, against none in the 85 to 94 days before each burst. They read Holding because the check compares with the pace of the burst (26 to 60 crashes in 90 days at that pace), and a burst picked for being high overstates the usual pace. Four rings are few, but on this data a "Holding" check on its own is weak evidence that a fix worked. The app says so on every Holding check. It also asks a person whether the fix is still in place, which confirms the fix, not that it worked.

The rings, with what public pages say about each place and time:

| Analysis | Place | Window starts | Alert | Crashes in window (expected) | Same spot, before | p | Documented change at that place and time |
|---|---|---|---|---|---|---|---|
| Midtown 2023 | West 42nd Street between 6th Avenue and Broadway (addresses, circle of 14 m radius) | 2 Oct 2023 | 11 Oct 2023 | 4 (0.5) | 0 in 89 days | 0.002 | None found. We do not know why. |
| Midtown 2025 | 7th Avenue & West 37th Street (one point) | 30 Apr 2025 | 13 May 2025 | 4 (0.7) | 0 in 85 days | 0.001 | Not at that time. NYC DOT installed a wider protected bike lane on 7th Avenue from West 42nd to 34th Street in 2024 ([press release, 5 March 2025](https://www.nyc.gov/html/dot/html/pr2025/safer-across-manhattan-aves.shtml)), months before this window. We do not know why. |
| Midtown 2025 | 6th Avenue & West 44th Street (one point) | 10 Dec 2025 | 17 Dec 2025 | 4 (0.4) | 0 in 92 days | 0.001 | None found. We do not know why. |
| Midtown 2024, 50 m | 7th Avenue at West 43rd and 44th Streets, Times Square (circle of 40 m radius) | 2 Feb 2024 | 7 Feb 2024 | 4 (0.2) | 0 in 94 days | 0.001 | None found. We do not know why. |

Each ring stayed up for one or two days. None came from a moved point (below): none of the four had a crash within 30 m in the 90 days before its window.

**What this cannot show.**

- **Crashes, not near misses.** These are police-reported collisions on public streets, which must be reported when someone is hurt or killed or damage reaches $1,000. They are not near misses, and city traffic is not work in a yard.
- **No ground truth.** Nobody knows which corners changed, so a ring is not proof of danger and no ring is not proof that nothing changed.
- **Harmless changes.** Shuffling dates removes everything that ties a place to a time, harmless changes included: a season at one corner, an event, months of roadworks. So the false-alarm check cannot say how often such changes raise rings; here they would count as real rings.
- **Late reports.** Rows carry no "entered on" date. The replay counts every crash on its crash date, including crashes entered later, so a live scan would have alerted later than shown.
- **Moved points.** In autumn 2024 the stored points of many intersections moved by less than 1 m (54 pairs of points, never in use at the same time). A ring at a new point could look like a burst; none of the four rings came from this.
- **Stacked points.** Many crashes share one exact point. For a ring at one point the app would say "all within 3 m", more exact than these data are; we name rings by intersection. The 50 m circles let nearby addresses join and raised one ring, nothing clearer; the edge of the area cuts them on the boundary streets.
- **Few reports per spot.** The busiest point had 13 crashes in 2024, about one a month. A change at one corner must be large to show within 30 days.
- **Missing coordinates.** Rows without coordinates cannot be placed. We could estimate their share only for rows that name an intersection, not for rows with an address.
- **Small numbers.** One primary year with no ring. The secondary analyses are not corrected for testing several.
- **Same moment.** Crashes that the real data count once as one moment (1 to 5 per analysis) mostly land on different days when shuffled, so the control has a few more reports. This is too few to matter here.
- **The data can change.** The publisher calls it preliminary, so a later pull can differ.
- **Privacy.** We publish rings and counts only, never rows.

Source: NYC Open Data, "Motor Vehicle Collisions - Crashes" (NYPD), data set h9gi-nx95, version of 15 December 2026, pulled 15 December 2026. Changes: we kept ten columns and the rows with coordinates inside the two study areas; we took the date part of `crash_date` as the day, projected coordinates to UTM zone 18N metres, and counted crashes within 10 m and 30 minutes of each other once.

## 5. Planted hazards on real New York City crash places

In short: among real crash places in Midtown Manhattan, with the dates shuffled, the scan found a planted hazard of one extra report a day in all 500 trials, after a median of 4 days, against 5 for a counting rule and 6 for a control chart held to no more false alarms. With nothing planted and one check a day it raised 0.34 separate false alarms a year, on 0.705 days (95 % interval 0.455 to 0.990), in line with its promise. The hazards are planted, not real.

Nobody knows which corners changed in section 4, so here we planted changes with a known place and start. The background is section 4's Midtown crashes, each year from 2021 to 2025 with its dates shuffled: real places, stacking and uneven days, without real bunching. Each hazard added 0.5, 1 or 2 reports a day, about 3 m around a random real crash place, for 30 days from a random day; 500 of each size. The scan ran once a day, like the app's daily check. The baselines of section 1 saw the same reports, tuned again on 200 shuffled years to raise no more false-alarm days than the scan. The plan was written before the run, and a second, independent implementation of it gave every number again.

| Hazard | Detector | False-alarm days a year | Found within 30 days | Median days, of those found | Middle half, of those found | Median area to search |
|---|---|---|---|---|---|---|
| 0.5 a day | Close Call scan, alert about once a year | 0.705 | 95 % | 8.0 | 6.0–12.0 | 167 m² |
| 0.5 a day | rule "5 within 10 m in 14 days" | 0.280 | 99 % | 9.0 | 7.0–13.0 | 314 m² |
| 0.5 a day | control chart per zone (64 m × 50 m, 14-day count) | 0.685 | 86 % | 11.0 | 8.0–14.0 | 3,200 m² |
| 1 a day | Close Call scan, alert about once a year | 0.705 | 100 % | 4.0 | 3.0–6.0 | 162 m² |
| 1 a day | rule "5 within 10 m in 14 days" | 0.280 | 100 % | 5.0 | 4.0–6.0 | 314 m² |
| 1 a day | control chart per zone (64 m × 50 m, 14-day count) | 0.685 | 100 % | 6.0 | 4.0–8.0 | 3,200 m² |
| 2 a day | Close Call scan, alert about once a year | 0.705 | 100 % | 2.0 | 2.0–3.0 | 174 m² |
| 2 a day | rule "5 within 10 m in 14 days" | 0.280 | 100 % | 3.0 | 2.0–4.0 | 314 m² |
| 2 a day | control chart per zone (64 m × 50 m, 14-day count) | 0.685 | 100 % | 3.0 | 2.0–5.0 | 3,200 m² |

- **The lead is in the first week.** At one report a day the scan had found 75 % of the hazards by day 5, the rule 62 % and the chart 43 %; by day 10 the rule had caught up (97 % each). Hazard by hazard, the scan alerted sooner than either baseline far more often than later, at every size (sign tests, p < 10⁻¹¹).
- **Where the scan was weaker.** At half a report a day the rule found more hazards (99 % against 95 %): 22 that the scan missed, against 3 the other way, mostly at spots that already had a few crashes nearby. The rule counts reports, so a spot's usual crashes help it; the scan compares each spot with its own past. In section 1's yard the rule needed 11 reports to stay quiet beside the busy gate; here 5 were enough.
- **The counting rule ran stricter.** At 5 reports it raised 0.280 false-alarm days a year; at 4 it would raise 4.1, about six times the scan's. A stricter rule is slower. The chart matched the scan closely (0.685).
- **Planted, not real.** The hazards keep a steady pace from day 1; real ones may start slowly or come and go. Shuffling also removes harmless changes, such as roadworks, that raise rings in real use. These are city streets, not a work site.

## 6. Real complaints about New York building sites

We tested whether the unchanged engine's rings mark real trouble, on 2,806 public complaints about unsafe building sites (falling debris, unsafe scaffolds, missing fences) to New York City's Department of Buildings (NYC Open Data), in five community districts scanned daily through 2025. Two things held. The scan raised 20 rings where shuffled dates gave 0.4 on average, and on real complaints it kept its false-alarm promise: 0.11 separate alarms a year per district, on 0.26 days. Two did not. Inspectors found violations at ring complaints about as often as at other complaints of their kind and district. Within 30 days, new violations, stop work orders or accidents at a ring's building were no more frequent than at buildings with as many recent complaints, and plain counting (the building with most recent complaints) picked the same building in 15 of 20 cases.

| Question | Fixed beforehand | Result |
|---|---|---|
| More rings than with shuffled dates? | Success: at least 3 rings and p ≤ 0.05 against 100 shuffles; failure: no more than the median shuffle | 20 rings against 0.4 on average (at most 3), p = 0.01: success |
| False alarms within the promise? | Pass: shuffled years average at most 1 alarm day a year; fail: the whole 95 % interval above 1 | 0.11 separate alarms a year, on 0.26 days (95 % interval 0.14 to 0.42): pass |
| Main question: did inspectors confirm ring complaints more often? | Success: confirmed over expected for the same kind and district, the whole 95 % interval above 1; failure: at most 1 | 15 against 14.2 expected, 1.06 (0.65 to 1.51): inconclusive |
| Did new trouble follow at the ring's building within 30 days more often? | The same, against buildings with as many recent complaints | 5 against 5.7 expected, 0.87 (0.30 to 1.54): failure |
| Was a permit issued nearby just before, more often than by chance? | Success: p ≤ 0.05 against 1,000 shuffles of the permit dates; failure: no more than their median | 6 of 20 rings, against 18 % with shuffled dates, p = 0.13: inconclusive |

The plan was fixed before the data were opened, and a second program, written independently, gave the same numbers. These are complaints from the public about building sites, not near misses from the people who work there, and a ring says that something changed at a place, not that the place is dangerous.

## 7. What we searched for before calling it new

Searched on 16 December 2026. A product page does not show everything a product can do, so this says what we read, not that nobody has it.

- **Atlassian Marketplace, cloud apps.** 23 searches, such as "near miss", "site plan", "floor plan", "workplace safety", "hazard" and "heat map", and the names and taglines of the 720 apps they returned. Several apps put work items on a geographic map (Maps, Locations and Territories; GeoData; Google Maps for Jira; OpenStreetMap for Jira; IssueMap; Maps Cloud). One has a floor plan, for booking desks. None is for near misses, and none mentions work items on a plan of one's own site.
- **Safety software outside Jira.** Eleven product pages of nine makers, the closest we found. Three makers have heat maps, and one flags camera events in a zone above its own 90-day average. No page mentions a test of whether a bunch could be chance, or a list of the jobs finished near it.
- **The scan inside a workplace.** PubMed gave 17 papers for a scan statistic together with near misses, workplaces, occupational injuries, construction sites, factories, shipyards, warehouses or patient safety. None is about near misses or accidents inside a workplace; two are about infections inside hospitals. The "Accidents" section of [SaTScan's own list of papers](https://www.satscan.org/references.html) has seven, all about counties, regions or coasts.

## What this does not show

- **Weak hazards take longer.** At 0.5 extra reports a day the scan found 73 % of hazards within 30 days, after a median of 9.0 days. Weaker hazards than that were not simulated. Choosing "about three times a year" alarms sooner at the price of more false alarms.
- **Hazards next to busy spots are harder.** The scan compares each spot with its own past, so a few extra reports in the gate's traffic stand out less than in a quiet corner. Only 6 of the 120 random hazards fell within 20 m of the gate (1 of them not found by the scan in 30 days), too few to measure this here. Section 5 measures it on real places: at half a report a day the scan found 90 % of the hazards at spots that already had 2 or more crashes within 20 m in the 100 days before, against 98 % elsewhere.
- **Small numbers.** 60 site-years and 40 hazards per size give wide intervals, in particular for the rarest alert level and for small differences between detectors.
- **The baselines are tuned on the same quiet years** that measure their false alarms, which flatters them slightly; the scan's level is set in advance. They are also simple on purpose: one 14-day window, and for the chart fixed zones of 3,200 m² with a Poisson tail on each zone's own past. A chart with several window lengths or smaller zones might do better; we did not try one.
- **Medians count only the hazards a detector found within 30 days.** A detector that finds fewer can look faster; read the "Found" column first. Over all 40 hazards of 0.5 a day, half were found within 14 days by the scan, within 21 days by the chart and not within 30 days by the tuned rule.
- **No head counts, as long as shares stay steady.** The scan needs no counts of people or hours because it compares each spot with its own past. That holds while each spot's share of the work and of the reporting stays steady; a crew moved to a new job, or several reports of one event, can also make a ring. In the app, reports within 10 m and 30 minutes of each other count once; the simulated reports in the runs with one check a day have no time of day, so those runs do not use that rule; the run in section 2 that scans after every report does.
- **Steady reporting is an assumption.** If people start reporting more at one spot without a hazard (a new poster, a keen supervisor), the scan sees a change there, because that is a change. The "What else could explain it" checks (different people, leave one person out, site pace) are there for that.
- **A ring says that something changed at a place, not that the place is dangerous.** On real complaints about building sites (section 6), inspectors found violations at ring complaints about as often as at other complaints, and later trouble at a ring's building was no more frequent than at equally busy buildings. Those were complaints from the public, not near misses from the people who work there.
- **One promise per site.** A company with ten sites should expect up to about ten false alarms a year across them at the default level: with every scan the app makes, section 2 counts 0.57 separate alarms a year per site, and 1.05 days a year with a chance ring standing.
- **The yard is simulated.** These figures show how the methods behave under known conditions; they are not a promise about a particular site. Section 5 repeats the comparison on real crash places, with planted hazards.

## Shuffles and the smallest p value

With 999 shuffles the smallest p value a check can show is 1/1,000 = 0.001. It means that no shuffle scored as high as the real data. The Monte Carlo test is exact at its own grid: where nothing changed, a check shows p = 0.001 at most once in 1,000 daily checks, which is what the app says ("at most about once in 1,000 checks"). It does not say that the ring's p value with endless shuffles would be below 0.001. The "about once in three years" level (p ≤ 1/1,000) can therefore only be reached by a ring that beats every shuffle.

Early stopping (after 10 shuffles that score at least as high, Besag and Clifford's sequential p value) keeps p values valid and makes quiet days cheap: the scan ran 62.8 shuffles per check on average, and all 999 on 2 % of checks. Every check that came near an alert level ran all 999, because a check only stops early when its p value is at least 10/999, which is already above the loosest alert level (1/100).

## Speed

On average one daily check of about 179 reports took 4.2 ms in this run (including early stopping on quiet days).
