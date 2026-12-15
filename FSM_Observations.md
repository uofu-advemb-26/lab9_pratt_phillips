# Lab 9 - Formal Verification

## Invariants

### Safety invariants
- If a train is there, the alarm is on.
  - `(northbound_present ∨ southbound_present) → alarm_on`
- The arms are never down unless the alarm is on.
  - `arms_down → alarm_on`
- If a train is in the crossing, the arms are down.
  - `train_in_crossing → arms_down`
- The arms only go down after the alarm has been on for 10 seconds.
  - `arms_down → alarm_time ≥ 10`

### Environment assumptions
- You always get an approach before a depart on the same track.
  - `north_depart → northbound_present` and `south_depart → southbound_present`
- Only one train per track near the crossing at a time.
  - `north_approach → ¬northbound_present` and `south_approach → ¬southbound_present`
- A train takes more than 10 seconds to get from the approach sensor to the crossing.
  - `time_approach_to_crossing > 10`
- Trains on each track only go one direction.
  - `northbound_direction = north ∧ southbound_direction = south`
- The timer always works.
  - `elapsed → (alarm_on ∧ alarm_time ≥ 10)`

## Varying invariants

The [example FSM](https://github.com/uofu-embed/rtos/blob/main/labs/09.verification/example.pdf) only has four states:

| example state | outputs | transitions |
|---------------|---------|-------------|
| idle | alarm off, arms up | `nb_approach or sb_approach` → ringing, arms up |
| ringing, arms up | alarm on, arms up | `elapsed` → ringing, arms down |
| ringing, arms down | alarm on, arms down | `nb_depart or sb_depart` → ringing, arms_up |
| ringing, arms_up | alarm on, arms up | `elapsed` → idle |

It treats both tracks the same and only knows that *a* train is there. If an event isn't on an arrow it just gets ignored, so a second train basically disappears.

### Counter-example 1 (two trains at once)
1. `nb_approach` → ringing, arms up
2. `elapsed` → ringing, arms down
3. `sb_approach` → ignored, so it forgets about the second train
4. `nb_depart` → ringing, arms_up: arms go up with the southbound train still there
5. `elapsed` → idle: alarm turns off with the southbound train still there

Step 4 breaks I18 once the southbound train hits the crossing, and step 5 breaks I16. **Safety hazard.**

### Counter-example 2 (train shows up while the arms are going up)
1. `nb_approach` → ringing, arms up
2. `elapsed` → ringing, arms down
3. `nb_depart` → ringing, arms_up
4. `sb_approach` → ignored
5. `elapsed` → idle: alarm off and arms up with a train coming

Breaks I16, and I18 when the train gets to the crossing. **Safety hazard.**

## Check your work

We ran both counter-examples on our FSM (the same FSM we used to fill out the state table below).

Counter-example 1:
1. `north_approach` → S6 (alarm on, arms up)
2. `elapsed` → S14 (arms down)
3. `south_approach` → S15 (keeps track of both trains)
4. `north_depart` → S13 (arms stay down since the southbound train is still there)
5. `south_depart` → S4 (arms up, alarm still on)
6. `elapsed` → S0 (back to idle)

Counter-example 2:
1. `north_approach` → S6
2. `elapsed` → S14
3. `north_depart` → S4 (arms up, alarm on)
4. `south_approach` → S5 (alarm stays on and the new train is tracked)
5. `elapsed` → S13 (arms down before the train gets there)

Neither one gets to an unsafe state, so we'd call ours **probably safe**.

To fix the example FSM, it needs to keep track of how many trains are there so a second approach doesn't get ignored:
- Add a "ringing, arms down, both trains" state. A second approach goes there, and a depart from it goes back to "ringing, arms down" instead of raising the arms.
- Add an approach arrow from the second "ringing, arms up" back to the first one, so if a train shows up while the arms are going up they go back down.

With those changes it pretty much turns into our FSM.

## Prove it

We filled out this table from our FSM. Each row is one combination of the state bits, and each event column is where our FSM goes on that event (or the invariant it would break).

| number | arms_down | alarm_on | northbound_present | southbound_present | north_approach | south_approach | north_depart | south_depart | elapsed | safety_hazard |
|--------|-----------|----------|--------------------|--------------------|----------------|----------------|--------------|--------------|---------|---------------|
| 0      | 0         | 0        | 0                  | 0                  |  S6            |  S5            |  I16         |  I16         | I24     | I16           |
| 1      | 0         | 0        | 0                  | 1                  |                |                |              |              |         | I16           |
| 2      | 0         | 0        | 1                  | 0                  |                |                |              |              |         | I16           |
| 3      | 0         | 0        | 1                  | 1                  |                |                |              |              |         | I16           |
| 4      | 0         | 1        | 0                  | 0                  |  S6            |  S5            |  I20         |  I20         | S0      | I17           |
| 5      | 0         | 1        | 0                  | 1                  |  S7            |  I21           |  I16         |  I22         | S13     | I22           |
| 6      | 0         | 1        | 1                  | 0                  |  I21           |  S7            |  I22         |  I16         | S14     | I22           |
| 7      | 0         | 1        | 1                  | 1                  |  I21           |  I21           |  I22         |  I22         | S15     | I22           |
| 8      | 1         | 0        | 0                  | 0                  |                |                |              |              |         | I17           |
| 9      | 1         | 0        | 0                  | 1                  |                |  I21           |              |  I16         |         | I16           |
| 10     | 1         | 0        | 1                  | 0                  |  I21           |                |  I16         |              |         | I16           |
| 11     | 1         | 0        | 1                  | 1                  |                |                |  I16         |  I16         |         | I16           |
| 12     | 1         | 1        | 0                  | 0                  |                |                |              |              |         | I18           |
| 13     | 1         | 1        | 0                  | 1                  |  S15           |  I21           |  I20         |  S4          | I24     |               |
| 14     | 1         | 1        | 1                  | 0                  |  I21           |  S15           |  S4          |  I20         |         |               |
| 15     | 1         | 1        | 1                  | 1                  |  I21           |  I21           |  S13         |  S14         | I24     |               |

| number | invariant |
|--------|-----------|
| I16    | `(northbound_present ∨ southbound_present) → alarm_on` |
| I17    | `arms_down → alarm_on` |
| I18    | `train_in_crossing → arms_down` |
| I19    | `arms_down → alarm_time ≥ 10` |
| I20    | `north_depart → northbound_present` and `south_depart → southbound_present` |
| I21    | `north_approach → ¬northbound_present` and `south_approach → ¬southbound_present` |
| I22    | `time_approach_to_crossing > 10` |
| I23    | `northbound_direction = north ∧ southbound_direction = south` |
| I24    | `elapsed → (alarm_on ∧ alarm_time ≥ 10)` |

### How would you go about proving that your model is correct?
A counter-example only shows a model is broken. To show it's actually safe you have to check every input from every state it can be in, and that's what the state table is for. It lists all 16 combinations of the state bits and every event, so nothing gets skipped.

Then you can do it by induction:
1. The start state S0 doesn't break any safety invariant.
2. From every state you can reach, every event either goes to another safe state or breaks an environment assumption (I20-I24), which means it can't happen.

If both of those are true, the machine can never end up somewhere unsafe. A model checker or SAT solver basically does the same thing automatically, which helps a lot once there are too many states to check by hand.

### Observations

**Our transitions are safe.** Starting from S0, our FSM can only ever get to {0, 4, 5, 6, 7, 13, 14, 15}:
- S0 → S5, S6
- S4 → S0, S5, S6
- S5 → S7, S13
- S6 → S7, S14
- S7 → S15
- S13 → S15, S4
- S14 → S15, S4
- S15 → S13, S14

Nothing leaves that set, and none of those states break a safety invariant (I16-I19). Everything else in those rows is an environment assumption, so it can't happen. That means the machine can't reach a hazard, as long as the assumptions hold.

**The `safety_hazard` column has some mistakes.** A few states we can actually reach are marked as hazards when they're not:
- Row 0 is marked I16, but there's no train, so I16 is fine. It's just idle.
- Row 4 is marked I17, but the arms are up, so I17 is fine. This is the normal "train just left" state where the alarm keeps ringing for 10 seconds.
- Rows 5, 6, 7 are marked I22, but I22 is an assumption about train timing, not something a state can break. These are just the "alarm on, waiting 10 seconds" states.
- Row 12 is marked I18, but there's no train, so I18 is fine. It's safe, we just never get there.
- Rows 9, 10, 11 only say I16, but they also break I17 (arms down with the alarm off).

**Some cells use the wrong invariant.**
- The departs in row 0, `north_depart` in row 5 and `south_depart` in row 6 say I16. Getting a depart with no train on that track actually breaks I20 (approach before depart), not I16.
- Row 14 `elapsed` is blank, but rows 13 and 15 say I24. It should match.

**The hazard rows are mostly empty.** Rows 1-3 and 8-11 don't have transitions filled in. It doesn't really matter since our FSM never gets into them, but the lab asks for every cell.

**You can't check I18 and I19 from the table alone.** The state bits don't include time or "train in the crossing," so those two only hold because of the assumptions. The arms only go down on `elapsed` (I19, because of I24), and a train can't reach the crossing in under 10 seconds (I18, because of I22).

## Specification vs. implementation

[FSM diagram drawn from the state table](lab9_fsm.pdf)

We filled out the state table from our FSM, then redrew the FSM using only the table. Each state has its table number and its bits (arms_down, alarm_on, northbound_present, southbound_present). If the table marked a state as a hazard, it shows "marked: I##".

- Blue arrows are `elapsed` (timer) transitions.
- Anything marked as an environment assumption (I20-I24) is left off since it can't happen.
- States 1, 2, 3, 8, 9, 10, 11 and 12 are left off because nothing leads to them.
- The dashed red loop on S14 is the `elapsed` cell we left blank.

### What the drawing shows
- Only the eight states we can reach have arrows, which matches the list in the Observations.
- S0, S4, S5, S6 and S7 all have a "marked" hazard, but they're normal states. The mistake is in the `safety_hazard` column, not the transitions.
- The missing `elapsed` on S14 jumps out in the drawing, but it's easy to miss in the table.

### Is it equivalent to the previous FSMs?
- **Example FSM:** No. It only has four states and uses the same transitions for both tracks, so it can't tell when there's a second train. A bunch of our states get squished into one of its states:
  - S5 and S6 → "ringing, arms up"
  - S13 and S14 → "ringing, arms down"
  - S4 → "ringing, arms_up"
  - S7 and S15 don't have a match at all

  That's why both counter-examples break the example but not ours.
- **Our original FSM:** Yes. The table was filled out from our FSM, so the redrawn one has the same states and transitions and gives the same alarm and arm outputs for any events that follow the assumptions. The only difference is the blank S14 `elapsed` cell, which got missed when we filled out the table. Writing everything out in the table is also how we caught the mistakes in the `safety_hazard` column.
