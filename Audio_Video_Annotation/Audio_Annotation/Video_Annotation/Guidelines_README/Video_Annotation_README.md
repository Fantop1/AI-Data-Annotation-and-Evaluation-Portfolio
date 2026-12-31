# Video Action Annotation

A small portfolio project: time-stamped action annotation of 8 short video clips (about 1 min 51 s in total), recorded in Excel.

## Files

- `Video_Annotations.xlsx`
  - **Annotations:** the main sheet, with 27 labelled segments
  - **Video list:** file name, activity, scene and length of each clip
  - **Guidelines:** short version of the rules below

## The clips

| Video | Activity | Length (mm:ss) |
|---|---|---|
| Vid_001 | Walking outdoors | 00:16.96 |
| Vid_002 | Outdoor workout | 00:17.20 |
| Vid_003 | Cooking | 00:20.32 |
| Vid_004 | Typing | 00:09.88 |
| Vid_005 | Sweeping | 00:11.34 |
| Vid_006 | Washing up | 00:12.01 |
| Vid_007 | Mopping / wiping | 00:11.12 |
| Vid_008 | Café service | 00:12.08 |

## Columns

| Column | What goes in it |
|---|---|
| Video | Clip ID, e.g. `Vid_001` |
| Start / End | Time from the start of the clip, `mm:ss.00` |
| Duration | End minus Start (formula, don't type over it) |
| Subject | Who or what is doing the action |
| Action label | Short label from the list below |
| Object | What the action is done to or with (can be blank) |
| Description | One plain sentence or phrase about what is visible |
| Notes | Anything unclear or worth flagging |

## Annotation rules

1. Start a new row when the action changes.
2. Give each person their own rows. Their times may overlap.
3. Describe only what can be seen. Don't guess at intentions or anything off screen.
4. Repeated movements (typing, mopping, scrubbing) stay as one segment.
5. If something is unclear, say so in **Notes** instead of guessing.
6. Write labels in lowercase, with underscores between words (`step_over`).
7. Use the same label for the same kind of action across clips.

## Action labels

| Group | Labels |
|---|---|
| Movement | `walk`, `step_over`, `approach`, `leave` |
| Posture and exercise | `stand_wide`, `squat_down`, `hold_squat`, `stand_up`, `sit` |
| Handling objects | `pick_up`, `lift`, `lower`, `lift_and_drop`, `serve` |
| Tasks | `stir`, `type`, `sweep`, `wash`, `wipe` |
| Looking | `watch`, `look_at` |

## Editing

- Enter times in full, e.g. `00:13.50`.
- When adding a row, copy the Duration formula from the row above.
- Add any new label to the list above before using it.

## Limitations

- Segment boundaries are approximate. Check them against the video if you need frame-level accuracy.
- The clips have no usable sound, so only visual actions are labelled.
- In Vid_007 it isn't clear whether the surface being wiped is a wall or a floor.
