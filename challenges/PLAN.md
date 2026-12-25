# Piano challenges: the plan

Small games and small steps that lead back to playing real songs after a long break. Chords come first. Note reading is a small side game, and slow is fine. Short rounds, no streaks, no reminders. Skipping is always fine.

## The long-run goal

Play one real song with both hands: КняZz, "Адель", in the style of [this piano cover](https://www.youtube.com/watch?v=cTHAmhOtUiU). It is pop accompaniment built on six chords, so what it teaches opens many other songs. An easy version comes long before the cover.

## Why chords first

Chords give a full sound from the first day, and a song you like is easier to come back to. We found no study that compares chords first with notes first for adults, so this is a sensible bet and not a proven fact.

Two things keep the bet honest:

- **A little reading stays.** Chords alone don't give the melody. Slow reading is enough to check a note.
- **Both hands meet early.** In lab tests, practising one hand helped two-hand playing only a little. So one hand alone is for finding the keys. Then the hands go together, very slowly, two chords at a time.

## Milestones

1. **Read notes, no piano needed.** `tiny/index.html`, a page for phone or laptop. Done. Play it any time. It never blocks the steps below.
2. **Tap with two hands, no piano needed.** `two-hands/index.html`, a page for phone or laptop. Done, see below.
3. **First song, chords only.** Left hand: one low note. Right hand: the chord. Both press at the same moment, once per bar. Start with one loop of four chords.
4. **"Адель", easy version.** The same two jobs, in A minor, with the six shapes below. First one press per bar. Then the left hand holds its note while the right hand repeats the chord on every beat.
5. **Add the melody.** The left hand keeps one low note per bar. The right hand plays the chorus melody instead of chords.
6. **Move the left hand.** Low note, fifth, octave, fifth. Right hand back to simple chords. This is the first step that needs really independent hands.
7. **The cover.** B♭ minor, in the order from [`adel/README.md`](../adel/README.md). The interlude goes late, because its right hand plays against the beat.

A new milestone starts when the player asks for it, not on a date. Milestones 1 and 2 can run in any order. Each step has to sound like music, not like an exercise. If it doesn't, make it smaller.

An optional warm-up for milestone 3 is the Random chord game on the piano site: 8 chords in 60 seconds, 2 misses at most.

## The six chords of "Адель"

[This chord sheet](https://akkords.pro/songs/knyazz/adel/) uses Am, F, C, Dm, G and E. Only E needs a black key. The right-hand shapes below stay close together, so the hand hardly moves. Learn them by heart. Finding inversions on the fly is not a goal. Games always show the chord's name next to the shape, so it is clear which chord it is.

| Chord | Left hand | Right hand, low to high | Shape          |
| ----- | --------- | ----------------------- | -------------- |
| Am    | A         | A C E                   | plain          |
| F     | F         | A C F                   | starts from A  |
| C     | C         | G C E                   | starts from G  |
| Dm    | D         | A D F                   | starts from A  |
| G     | G         | G B D                   | plain          |
| E     | E         | G♯ B E                  | starts from G♯ |

- **Verse:** F Am C Dm, twice. Then G Dm F C and G Dm F E.
- **Chorus:** Am F Dm E C Dm E, twice. In the cover, Am and F last two bars each, and C and Dm share one bar.
- **Chorus melody:** in A minor, the transcribed cover melody uses only five keys next to each other: B C D E F. One finger per key, and the hand doesn't move.

**From A minor to the cover.** B♭ minor is everything moved one key to the right. The ear already knows the song, but the hands have to learn new shapes with black keys. Many MIDI keyboards have a transpose button. Set to +1, the easy white-key shapes sound in the cover's key.

## Songs on the way

| Song                           | Chords on the page                                                                                        | Why this one                                                                           |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| The Beatles, "Let It Be"       | [C major](https://blog.pianote.com/how-to-play-let-it-be-piano/): C G Am F, then C G F C                  | Slow, a piano song, and four chords that "Адель" needs too                             |
| Кино, "Звезда по имени Солнце" | [Am C Dm G](https://mychords.net/ru/kino/1090-kino-zvezda-po-imeni-solnce.html)                           | One loop, all white keys                                                               |
| Король и Шут, "Кукла колдуна"  | [D minor](https://mychords.net/en/kish/277452-korol-i-shut-kukla-kolduna.html): Dm F Gm A, chorus Dm Gm A | Moved down by 5 half steps, as the page suggests, it becomes Am C Dm E, chorus Am Dm E |

Any other song works too, as long as the player likes it and it has about four chords.

## The second game: tap with two hands

The hardest part is the hands, not the chords, and this part needs no piano. The page gives the notes and the player gives the hands. Blocks with chord names fall in two lanes. The left key plays the next low note of "Адель" and the right key plays the next chord, so good tapping already sounds like the song.

- **Laptop:** F for the left hand, J for the right. **Phone:** left and right half of the screen.
- **When to tap:** when the block fills the white frame. A line between two blocks means both hands together. Four clicks count in, and a soft click marks every beat.
- **Stopping is fine.** Two bars with no taps pause the song. So does a tab that loses focus. After a pause the song goes back to the start of a bar, and the taps of that bar are forgotten.

| Level | Name          | Left hand     | Right hand        | Part   | Beats per minute |
| ----- | ------------- | ------------- | ----------------- | ------ | ---------------- |
| 1     | Twins         | once per bar  | once per bar      | verse  | 66               |
| 2     | Lazy left     | once per bar  | every beat        | verse  | 69               |
| 3     | Left wakes up | beats 1 and 3 | every beat        | chorus | 69               |
| 4     | Ping-pong     | every beat    | between the beats | chorus | 60               |

All levels are open from the start. A round is eight bars and one last Am that brings it home. The verse is a short one: its first line, then its last line. The speed button gives ×0.8, ×1 and ×1.25. A pass is 70% on time in each hand.

It trains timing between the hands. It does not teach the fingers where the keys are, so it prepares for milestone 3 and doesn't replace it.

### How timing is judged

- **On time** is 110 ms before or after the beat. Tried with simulated players at 60, 90, 110, 130 and 150 ms. At 60 a rusty but honest player almost always failed, and at 90 still about one time in four on level 1. At 130 and 150 a round with one hand always 100 ms late passed about half the time or more. These are simulations, so check the number against real tries.
- **Delays of the device don't count.** The beat is placed where the browser says the sound leaves the speaker, and taps use the browser's own time stamp. If both hands are still late (or early) by the same amount, that shared part is taken out, up to 250 ms. This also hides a player who is late with both hands, and that is on purpose: the game is about the difference between the hands. `lagMs` keeps the number.
- **Level 4** has almost no moments where the hands meet. There the left hand is the zero, and the right hand is measured against it.
- A tap farther than 500 ms from its moment is an extra tap. On fast patterns the limit is 45% of the gap between taps. Extra taps still make a sound and cost nothing.
- Repeats of a held key are ignored.

## Small changes for the note game

- Teach three home notes: C in the middle, G on the line inside the treble clef's curl, F on the line between the bass clef's dots. Read other notes from the nearest one. This saves long counting downward.
- Offer FACE and "All Cows Eat Grass" as hints, not as the main way.
- Bring slow notes back more often.
- No key signatures yet.

## Levels in the first game

One miss is free on every level. A skipped note counts as a miss, but stopping early is saved as a skip, not as a fail. All levels are open from the start. Level 7 in under 30 seconds of thinking is a bonus, not a gate.

| Level | Name             | Clef   | Notes    | Questions | Pass |
| ----- | ---------------- | ------ | -------- | --------- | ---- |
| 1     | Five friends     | treble | C4 to G4 | 5         | 4    |
| 2     | The whole octave | treble | C4 to C5 | 8         | 7    |
| 3     | Upstairs         | treble | C4 to G5 | 10        | 9    |
| 4     | Hello, bass      | bass   | C3 to G3 | 5         | 4    |
| 5     | Left octave      | bass   | C3 to C4 | 8         | 7    |
| 6     | The basement     | bass   | G2 to C4 | 10        | 9    |
| 7     | Both at once     | both   | G2 to G5 | 10        | 9    |

## What we measure in the first game

- **How many right:** `right` of `asked`, per level.
- **How fast:** the median of `ms` over right answers. Time away from the page is not counted.
- **Which notes get mixed up:** wrong answers grouped by `clef`, `note` and `got`. For example, F4 answered as A three times.

Time to suggest the next level: two passes in a row on the same level. It is only a suggestion.

## How results are read: first game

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

## How results are read: second game

It has its own page and its own database, with the same rules and the same way of saving. Each try is one document in the collection `tries`, newest first when ordered by `-at`. All times are in ms. Minus is early, plus is late.

| Field                             | Meaning                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| `at`, `startedAt`, `day`          | end and start in UTC, and the player's local date                                             |
| `level`, `levelId`, `levelTitle`  | which level. If a level's pattern changes, give it a new `levelId`                            |
| `part`, `speed`, `bpm`            | verse or chorus, `slow`, `normal` or `fast`, and the real tempo                               |
| `result`                          | `pass`, `fail` or `skip` (stopped early)                                                      |
| `planned`, `asked`                | taps in a full round for both hands, and taps that came up                                    |
| `left`, `right`                   | per hand: `asked`, `onTime`, `early`, `late`, `missed`, `extra`, and the three numbers below  |
| `left.medianMs`, `right.medianMs` | how early or late this hand usually is                                                        |
| `left.spreadMs`, `right.spreadMs` | how much it jumps around that. Small is steady                                                |
| `left.driftMs`, `right.driftMs`   | second half of the round minus the first half. Plus means the hand slows down                 |
| `together`                        | `pairs` where both hands met, `medianMs` (plus: right is later), `apartMs` (size of the gap)  |
| `lagMs`, `lagFrom`                | the shared delay that was taken out, and where it came from: this try, an earlier one, none   |
| `windowMs`                        | the on-time window that was used                                                              |
| `clock`, `soundLateMs`, `soundOn` | how the page timed the sound, the sound delay the browser reported, and sound on or off       |
| `by`, `width`                     | `key`, `touch` or `mouse`, and the page width                                                 |
| `pauses[]`                        | `why` (`button`, `quiet`, `focus`, `stall`, `sound`, `reload`) and the `bar` to go on from    |
| `extras[]`                        | extra taps: `hand`, `bar`, `beat`                                                             |
| `taps[]`                          | `hand` (L or R), `bar`, `beat`, `chord`, `grade`, `ms` (judged), `raw` (before `lagMs`), `by` |
| `closed`                          | true when the page was closed in the middle and not reopened                                  |

Which hand drifts, and by how much: compare `left.medianMs` with `right.medianMs`, and read `together.apartMs`. That gap doesn't depend on the device at all. Under 40 ms sounds like one hit.

## Working on the pages

`tiny/index.html` and `two-hands/index.html` are one file each, with no build step. They are not part of the site build. Opened outside Claude they still play, but tries stay on the device. In the second game the piano sound is made in the page, with no audio files. In the first game the clef and note shapes are outlines from the Bravura font (SIL Open Font License), taken from VexFlow.
