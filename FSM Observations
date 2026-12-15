# Lab 9 – Formal Verification

## Invariants

### Safety invariants
- If a train is present, the alarm is on.
  - `(northbound_present ∨ southbound_present) → alarm_on`
- The arms are never down unless the alarm is on.
  - `arms_down → alarm_on`
- While a train is in the crossing, the arms are down.
  - `train_in_crossing → arms_down`
- The arms lower only after the alarm has been on for 10 seconds.
  - `arms_down → alarm_time ≥ 10`

### Environment assumptions
- An approach signal always comes before a depart signal on the same track.
  - `north_depart → northbound_present` and `south_depart → southbound_present`
- Only one train per track is near the crossing at a time.
  - `north_approach → ¬northbound_present` and `south_approach → ¬southbound_present`
- A train takes more than 10 seconds to reach the crossing after the approach sensor.
  - `time_approach_to_crossing > 10`
- Trains on each track only run in one direction.
  - `northbound_direction = north ∧ southbound_direction = south`
- The timer will always be reliable.
  - `elapsed → (alarm_on ∧ alarm_time ≥ 10)`

## Varying invariants

The [example FSM](https://github.com/uofu-embed/rtos/blob/main/labs/09.verification/example.pdf) has four states:

| example state | outputs | transitions |
|---------------|---------|-------------|
| idle | alarm off, arms up | `nb_approach or sb_approach` → ringing, arms up |
| ringing, arms up | alarm on, arms up | `elapsed` → ringing, arms down |
| ringing, arms down | alarm on, arms down | `nb_depart or sb_depart` → ringing, arms_up |
| ringing, arms_up | alarm on, arms up | `elapsed` → idle |

It treats both tracks the same and only remembers that *a* train is present. Any event not listed for a state is ignored, so a second train gets lost.

Counter-example 1 (overlapping trains):
1. `nb_approach` → ringing, arms up
2. `elapsed` → ringing, arms down
3. `sb_approach` → ignored, stays in ringing, arms down (the second train is forgotten)
4. `nb_depart` → ringing, arms_up: **arms up while the southbound train is still present**
5. `elapsed` → idle: **alarm off while the southbound train is still present**

Result: step 4 violates I18 once the southbound train reaches the crossing. Step 5 violates I16 `(northbound_present ∨ southbound_present) → alarm_on`. **Safety hazard.**

Counter-example 2 (train arrives while the arms are raising):
1. `nb_approach` → ringing, arms up
2. `elapsed` → ringing, arms down
3. `nb_depart` → ringing, arms_up
4. `sb_approach` → ignored, stays in ringing, arms_up
5. `elapsed` → idle: **alarm off and arms up with a southbound train approaching**

Result: violates I16, and I18 when the southbound train reaches the crossing. **Safety hazard.**

## Check your work

We ran both counter-examples against our FSM (the one drawn from our state table below).

Counter-example 1 on our FSM:
1. `north_approach` → S6 (alarm on, arms up)
2. `elapsed` → S14 (arms down)
3. `south_approach` → S15 (both trains tracked, arms down)
4. `north_depart` → S13 (arms stay down, southbound still present)
5. `south_depart` → S4 (arms up, alarm still on)
6. `elapsed` → S0 (alarm off, no trains)

Counter-example 2 on our FSM:
1. `north_approach` → S6
2. `elapsed` → S14
3. `north_depart` → S4 (arms up, alarm on)
4. `south_approach` → S5 (alarm stays on, train tracked)
5. `elapsed` → S13 (arms down before the train reaches the crossing)

Neither sequence reaches an unsafe state, so our FSM is **probably safe** for these inputs.

Fix for the example FSM: give it separate states for the number of trains present, so a second approach is not ignored.
- Add a "ringing, arms down, both trains" state. A second approach in "ringing, arms down" goes there, and a depart from it goes back to "ringing, arms down" instead of raising the arms.
- Add an approach transition from "ringing, arms up" (the second one) back to "ringing, arms up" (the first one), so a train arriving while the arms are raising lowers them again.

With these changes the example FSM ends up with the same structure as ours.

## Prove it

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
Finding a counter-example only proves a model is unsafe. To prove it is safe, every possible input has to be checked from every state the machine can be in. The state table does this: 
it lists all 16 combinations of the state bits and every event, so nothing is left out.

The proof is by induction:
1. **Base case:** the start state S0 does not break any safety invariant.
2. **Inductive step:** from every reachable state, every event either goes to a state that does not break a safety invariant, or breaks an environment assumption (I20–I24), meaning it 
can't happen.

If both hold, the machine can never reach an unsafe state. A model checker or SAT solver does the same search automatically, which matters once the state space gets too big to check by 
hand.

### Observations

**The transitions are safe.** Starting from state 0, the only states the machine can reach are {0, 4, 5, 6, 7, 13, 14, 15}:
- S0 → S5, S6
- S4 → S0, S5, S6
- S5 → S7, S13
- S6 → S7, S14
- S7 → S15
- S13 → S15, S4
- S14 → S15, S4
- S15 → S13, S14

No transition leaves this set, and none of these states actually breaks a safety invariant (I16–I19). Every other event in these rows is marked with an environment assumption (I20–I24), 
meaning it can't happen. So by the induction above, the machine never reaches a hazard, as long as the environment assumptions hold.

**The `safety_hazard` column has mistakes.** Some reachable states are marked as hazards when they are not, which contradicts the result above:
- **Row 0** is marked I16, but there is no train, so I16 holds. State 0 is the safe idle state.
- **Row 4** is marked I17, but the arms are up, so I17 holds. State 4 is the normal "departing" state: arms up, alarm still ringing for 10 seconds.
- **Rows 5, 6, 7** are marked I22, but I22 is an assumption about train timing, not something a state can violate. These are the normal warning states (alarm on, waiting 10 seconds).
- **Row 12** is marked I18, but no train is present, so I18 holds. State 12 is safe but never reached.
- **Rows 9, 10, 11** are marked I16 only, but they also violate I17 (arms down, alarm off).

**Some event cells use the wrong invariant.**
- Departs from row 0, `north_depart` in row 5 and `south_depart` in row 6 are marked I16. A depart with no train present on that track breaks I20 (approach before depart), not I16.
- Row 14 `elapsed` is blank, but rows 13 and 15 use I24. It should match: I24 or stay in S14.

**Hazard rows have no transitions.** Rows 1–3 and 8–11 are mostly blank. That's acceptable because the machine can never enter them, but the lab asks for a value in each cell.

**I18 and I19 can't be read from the table.** The four state bits don't include time or "train in crossing". They hold only because of the environment assumptions: the arms only go down 
on `elapsed` (I19, by I24), and a train can't reach the crossing in under 10 seconds (I18, by I22).

## Specification vs. implementation

![FSM drawn from the state table](fsm_full.png)

[FSM diagram (PDF)](lab9_fsm.pdf)

This FSM was drawn directly from our state table. Each state is labeled with its table number and its bits (arms_down, alarm_on, northbound_present, southbound_present). States that the 
table marked with a safety hazard show that invariant as "marked: I##".

- Blue arrows are `elapsed` (timer) transitions.
- Events marked with an environment assumption (I20–I24) in the table are left off the machine, since they can't happen.
- States 1, 2, 3, 8, 9, 10, 11 and 12 are left off because no transition leads into them, so they are not part of the machine.
- The dashed red loop on S14 is the `elapsed` cell we left blank in the table.

### What the drawing shows
- Only the eight reachable states have arrows, which matches the reachability list in the Observations.
- Five of the drawn states (S0, S4, S5, S6, S7) carry a "marked" hazard, but they are normal operating states. The mistake is in the `safety_hazard` column, not the transitions.
- The gap in S14's `elapsed` entry is easy to see in the drawing but easy to miss in the table.

### Is it equivalent to the previous FSMs?
- **Example FSM:** No. The example has four states and handles both tracks with the same transitions, so it can't tell when a second train is present. Several of our states collapse 
into one of its states:
  - S5 and S6 → "ringing, arms up"
  - S13 and S14 → "ringing, arms down"
  - S4 → "ringing, arms_up"
  - S7 and S15 have no match at all

  This is why both counter-examples break the example but not our FSM.
- **Prelab FSM:** Our state table was built from our prelab FSM, so for any sequence of events that follows the environment assumptions, the new FSM gives the same alarm and arm outputs 
as the prelab one. The difference is that the table forced every state and event to be written out. That exposed the mistakes in the `safety_hazard` column and the blank S14 `elapsed` cell, which were easy to miss in the drawing alone.
