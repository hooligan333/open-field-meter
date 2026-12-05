# meter

Meters other than 4/4: 1/4 to 16/4 and 1/8 to 16/8. You set the meter on a page of the pack's own, and it is kept with the tape. The metronome's accent, the count-in and the tape's bar lines, grid, snap and jumps follow it.

![meter's page at 7/8: the meter large, the accent line and seven squares for one bar](pictures/meter-7-8.png)

A photo of the unit's screen: the page at 7/8 with the click on eighth notes. The seven squares are the clicks of one bar, the first marked for the accent. The metronome is stopped.

## Open the page

`shift` + `help`

1. In any mode, hold `shift` and press `help`.
2. The page opens. Press the same keys again to close it.

The page shows the meter large, how often the accent comes (for example **accent every 3 beats**), a square for each click of the bar with the first one marked, and, while the metronome runs, the click being played (for example **beat 2 of 3**). The last line names the knobs. On the unit's tempo screen the meter is shown small at the top right.

## Set the meter

- `blue`: the top number, 1 to 16
- `ochre`: the bottom number, 4 (left) or 8 (right)

![meter's page at 3/4: three squares, the metronome stopped](pictures/meter-3-4.png)

A photo of the unit's screen: the page at 3/4, three clicks to a bar, the metronome stopped.

## Set the click of an x/8 meter

- `orange`: the click

1. Turn `orange` to the right: the click is on eighth notes. The pack starts this way.
2. Turn it to the left: the click is on quarter notes.

In an x/4 meter this knob does nothing.

> The unit's tempo stays in quarter notes: 6/8 at tempo 120 clicks 240 eighth notes a minute. If that is too busy, turn `orange` to the left.

## Go back to 4/4

press `grey`

Pressing `grey` sets the meter to 4/4. At 4/4 the metronome, the count-in, the grid, the snapping, the jumps and the winding are the unit's own.

## Hear the accent

1. Switch the unit's metronome on and play the tape.
2. The click and its accent follow the meter. The page shows which click of the bar is playing.

| Meter | The click | The accent |
| --- | --- | --- |
| x/4 | quarter notes | the first beat of each bar |
| x/8, on eighth notes | eighth notes | the first eighth note of each bar |
| x/8, on quarter notes, top number even | quarter notes | every half of the top number (6/8: every 3) |
| x/8, on quarter notes, top number odd | quarter notes | every two bars (7/8: every 7 clicks) |

> After you start the tape in the middle of a beat, the first click is the next quarter note.

## Count in

`shift` + `record`

1. In the unit's settings, switch **COUNT IN** on.
2. Press `shift` + `record`. The count-in starts by itself.
3. The count-in is one bar of the meter: 3 clicks in 3/4, 5 in 5/4, 7 eighth-note clicks in 7/8. The popup counts 1 to that number. With an x/8 meter on quarter notes it is as many clicks as the accent's period.
4. The tape then records until you press `stop`.

The accent is on the last click of the count-in, as the unit has it at 4/4.

> Do not press `play` during or after the count-in. It turns the take into plain play. That is the unit's own behaviour.

## The tape's grid

The tape's bar lines, grid lines, snap and jump keys go by the meter. The tape draws its grid, and the jump keys go by it, only while the tempo is not set to free. That is the unit's own rule.

1. Press `shift` + `stop` to step through the four grid settings, coarse to fine.
2. Bar lines have their own colour and always stand at the meter's bars: every third beat line in 3/4, every seventh eighth-note line in 7/8.

| Grid setting | 3/4 and 5/4 | 6/8 | 7/8 |
| --- | --- | --- | --- |
| 1 | a line a bar | a line a bar | a line a bar |
| 2 | a line a beat | a line every dotted quarter | a line every eighth note |
| 3 | a line a beat | a line a beat | a line every eighth note |
| 4 | a line every half beat | a line every eighth note | a line every eighth note |

> Where a setting's usual line does not fit the bar, the next finer one that does is drawn, so two settings can look alike in some meters.

## Jump, drop and wind

- Jump with the unit's `shift` + rewind and `shift` + forward keys: to the grid line before or after. At grid setting 1 that is a bar of the meter.
- A drop within about a tenth of a second of a grid line lands on the line. The lines are the meter's.
- Winding the tape by hand pauses at each bar of the meter.

## What is kept

The meter is kept with the tape. For an x/8 meter the click is kept too. Load another tape and you get that tape's meter. A new tape, or a tape from before the pack, is 4/4.

## Limits

- Bar 1 is always at the tape's start. That is the unit's own.
- With the tape running backwards the click is on quarter notes.
- No bar numbers on the tape. MIDI clock and song position carry no meter, so nothing there changes.
- A count-in that is running when the meter changes goes on as it began.
- Only OS 1.7.3 is supported. On any other firmware open-field leaves the pack out.
