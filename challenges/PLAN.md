# Piano challenges: the plan

Small games that bring note reading and playing back after a long break. Short rounds, no streaks, no reminders. Skipping is always fine.

## The long-run goal

Play one real song with both hands: КняZz, "Адель", in the style of [this piano cover](https://www.youtube.com/watch?v=cTHAmhOtUiU). It is pop accompaniment built on a few chords, so what it teaches opens many other songs.

## Milestones

1. **Read notes, no piano needed.** `tiny/index.html`, a single page for phone or laptop. Done, now being tried out.
2. **Read notes faster.** Same levels. The target is level 7: 9 of 10 right with under 30 seconds of thinking in total.
3. **Tap a rhythm.** Spacebar only, so it still needs no piano. Built from the Rhythm Tap game.
4. **Real keys.** Chords on the MIDI keyboard: 8 chords in 60 seconds, 2 misses at most. This one lives on the piano site, because the page in step 1 can't hear a MIDI keyboard.
5. **Chord shapes of the song.** One fixed shape per chord, often an inversion, learned by heart. The game always shows the chord's name and its lowest note next to the shape, so it is clear which chord it is and why the shape is easier. Finding inversions on the fly is not a goal here.
6. **Hands apart, then together.** First the left hand alone with a simple rhythm. Then the right hand alone with a simple melody. Then both, with something very easy.
7. **The song.** Slow and simplified first. The exact pattern of the cover (rhythm, melody, broken chords) gets worked out at this point, not before.

A new milestone starts when the player asks for it, not on a date.

## Levels in the first game

One miss is free on every level. A skipped note counts as a miss, but stopping early is saved as a skip, not as a fail. All levels are open from the start.

| Level | Name             | Clef   | Notes    | Questions | Pass |
| ----- | ---------------- | ------ | -------- | --------- | ---- |
| 1     | Five friends     | treble | C4 to G4 | 5         | 4    |
| 2     | The whole octave | treble | C4 to C5 | 8         | 7    |
| 3     | Upstairs         | treble | C4 to G5 | 10        | 9    |
| 4     | Hello, bass      | bass   | C3 to G3 | 5         | 4    |
| 5     | Left octave      | bass   | C3 to C4 | 8         | 7    |
| 6     | The basement     | bass   | G2 to C4 | 10        | 9    |
| 7     | Both at once     | both   | G2 to G5 | 10        | 9    |

## What we measure

- **How many right:** `right` of `asked`, per level.
- **How fast:** the median of `ms` over right answers. Time away from the page is not counted.
- **Which notes get mixed up:** wrong answers grouped by `clef`, `note` and `got`. For example, F4 answered as A three times.

Time to suggest the next level: two passes in a row on the same level. It is only a suggestion.

## How results are read

The page is hosted as a Claude artifact with a small database. Each try is one document in the collection `tries`, newest first when ordered by `-at`. Only the page's owner can read or write it.

| Field                            | Meaning                                                                |
| -------------------------------- | ---------------------------------------------------------------------- |
| `at`, `startedAt`, `day`         | end and start in UTC, and the player's local date                      |
| `level`, `levelId`, `levelTitle` | which level. If a level's notes change, give it a new `levelId`        |
| `result`                         | `pass`, `fail` or `skip` (stopped early)                               |
| `asked`, `planned`               | notes answered or skipped, and notes in a full round                   |
| `right`, `wrong`, `skippedNotes` | the counts                                                             |
| `thinkMs`, `medianMs`            | total and median thinking time                                         |
| `coffee`                         | true when level 7 is passed in under 30 seconds                        |
| `left`                           | true when the page was closed in the middle and not reopened           |
| `notes[]`                        | `n`, `clef`, `note`, `want`, `got` (null if skipped), `ok`, `ms`, `by` |

A finished try is stored on the device first and leaves it only after the database confirms the save. If the database is slow or missing, the try waits and is sent later.

## Working on the page

`tiny/index.html` is one file with no build step. It is not part of the site build. Opened outside Claude it still plays, but tries stay on the device. The clef and note shapes are outlines from the Bravura font (SIL Open Font License), taken from VexFlow.
