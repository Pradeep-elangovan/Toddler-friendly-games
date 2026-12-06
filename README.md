# Toddler Friendly Games

Offline-first React + Vite + TypeScript app with nine playable games (Easy: Pattern Match, Tile Match, Fruit Sort, Counting; Medium: Memory Match, Clock Time, Missing Letter, Number Match): **Pattern Match**, **Tile Match**, **Fruit Sort**, **Counting**, **Memory Match**, **Clock Time**, **Missing Letter** and **Number Match**.

## Screens

- **Difficulty page** (the first screen): four big cards, **Easy**, **Medium**, **Hard** and **Impossible**. Easy, Medium and Hard are open; Impossible is marked "Coming soon" and just wiggles when tapped. The colour switch and sound switch live here too.
- **Easy Games**: Pattern Match, Tile Match, Fruit Sort and Counting. **Medium Games**: Memory Match, Clock Time, Missing Letter and Number Match. **Hard Games**: Spot the Difference and Triple Tiles. Each is a list of big cards, one per game. Top left is a back button to the difficulty page; top right are the colour switch and the sound switch. Leaving a game (hold the home button) returns here.
- **Colour / black-and-white** switch: black-and-white turns the whole app grey (including confetti), which is handy for calmer play or for practising telling icons apart by shape only.
- **Sound on / off** switch.
- Both choices are remembered on the device (in the browser's local storage only; nothing is sent anywhere).

To move or add a game, change the `difficulty` field of its entry in `cards` in `src/gameData.ts` (`difficulties` holds the four cards on the first page).

## Pattern Match

There are 10 levels. Every level shows **one reference icon** at the top, then a set of options:

| Level | Options shown | Match the reference | Wrong |
| ----- | ------------- | ------------------- | ----- |
| 1     | 2             | 1                   | 1     |
| 2     | 3             | 2                   | 1     |
| 3     | 4             | 3                   | 1     |
| ...   | ...           | ...                 | ...   |
| 10    | 11            | 10                  | 1     |

The child taps every option that matches the reference. The reference icon is random each level, and the wrong icon is always a different one.

**Mistakes end the run.** If the child taps the one that doesn't match, that tile turns red with a cross and a soft sad sound plays. Then an "Oops!" screen shows the level they reached, with a big Home button. Playing again from Home starts back at level 1. (Tile Match is gentler: wrong pairs just wobble and the child tries again.)

## Tile Match

A mahjong-style board of icon tiles. Tap one tile, then another tile with the **same icon**, and both disappear. Clear the whole board to finish the level. There are 5 levels. The first three keep the same 4 x 4 board and get harder only because the icons are harder to tell apart; levels 4 and 5 then add more tiles as well:

| Level | Board | Tiles | Different icons | What makes it harder |
| ----- | ----- | ----- | --------------- | -------------------- |
| 1     | 4 x 4 | 16    | 4               | Only very different icons, lots of repeats |
| 2     | 4 x 4 | 16    | 8               | More icons to look through |
| 3     | 4 x 4 | 16    | 6               | Look-alikes: four yellow faces and two faces-in-stars that differ only in small details |
| 4     | 5 x 5 | 24    | 12              | Bigger board (the centre cell is left empty so the tiles still pair up); look-alikes mixed with ordinary icons, each icon only twice |
| 5     | 6 x 6 | 36    | 18              | The biggest board; almost every icon in the game, including the look-alike faces (smile, sleepy, surprised, wink, cool, laughing, crying) and both stars, each exactly twice |

A wrong pair just wobbles and both tiles go back, so there is no penalty. To change the board size or the icon pools, edit `tileLevels` in `src/gameData.ts` (an odd `size` automatically leaves the centre cell empty).

## Fruit Sort

Drag and drop fruit into the matching bucket. Fruit start jumbled on a table; each bucket shows the fruit it takes.

| Level | Fruit | Buckets |
| --- | --- | --- |
| 1 | 6 | 2 |
| 2 | 12 | 3 |
| 3 | 18 | 3 |
| 4 | 24 | 4 |
| 5 | 30 | 5 |

Only the number of fruit and buckets grows. A fruit can be dropped into the wrong bucket, but the bucket can't digest it: it shakes, makes a yucky sound, puffs, and throws the fruit out in a random direction onto the table, never into its pile. A fruit dropped on nothing slides back. After 8 idle seconds a fruit and its bucket gently hint.

## Counting

Level N (1 to 9) shows N of the same item in a tidy grid and asks "How many?". Pick the right number out of three (always between 1 and 9). Nothing else changes between levels. A wrong pick ends the run, like Pattern Match: the number turns red, a sad sound plays and the "Oops" screen shows the level reached; playing again from Home starts at level 1. After 9 idle seconds the right number pulses. Tapping an item makes it bounce.

## Memory Match

Like Tile Match, but every card starts face down. Flip one card, then a second (never more than two are open). Two the same disappear; two different flip back after a moment so the child can try to remember where they were. Mistakes never end the run.

| Level | Cards | Pairs |
| --- | --- | --- |
| 1 | 6 | 3 |
| 2 | 8 | 4 |
| 3 | 12 | 6 |
| 4 | 16 | 8 |
| 5 | 20 | 10 |

## Clock Time

Reading, setting and copying the hands of a clock, using only the numbers 1 to 12 (no minutes to convert). The short hand is thick and red, the long hand is thin and blue, and the hand being asked about is drawn on top while the other fades. Every level asks two questions: the short hand first, then the long hand.

| Level | What the child does |
| --- | --- |
| 1 | Both hands on different numbers: choose the number each one points at (3 options) |
| 2 | Both hands on the same number |
| 3 | The short hand sits between two numbers (choose the closer one); the long hand is on a number |
| 4 | Both hands sit between numbers (choose the closer one each time) |
| 5 | Move the hands to the asked number (12, 3, 6 or 9): touch the clock or drag |
| 6 | The same, with the other numbers (1, 2, 4, 5, 7, 8, 10, 11) |
| 7 | Show the time it is right now: the child looks at a real clock (there is no clock to copy on screen) and moves the short hand, then the long hand, to show it. The time comes from the device, rounded to the nearest 5 minutes; if the short hand is exactly half way between two numbers, either one counts, and the time from 3 minutes ago is accepted too |

On levels 1 to 4 a wrong answer ends the run, like Pattern Match and Counting: the "Oops" screen shows the level reached and playing again starts at level 1. Levels 5 to 7 never fail: moving hands is hard for little fingers, so a wrong placement wobbles, the hand springs back and the right number pulses until the child gets it. On levels 1 to 4 the same three numbers are shown for both questions: the two answers plus one extra. Once the child picks the short hand's number it is used up (greyed out and disabled), and the long hand is answered from what is left. (Level 2 has the same answer for both hands, so that number stays available.) When a hand sits between two numbers, its other neighbour is used as the extra number where possible.

## Missing Letter

A run of letters in alphabet order with the **last** letter missing ("G H I ?"), so the child asks "what comes next?" instead of reading on past a gap in the middle. The child drags the missing letter, out of three, into the gap at the end. Ten levels: capitals first, then the same five in small letters.

Where the run starts is **random every time**, so the answer is different every round (any letter can come up). The levels differ only in how many letters are shown before the gap:

| Levels | Letters shown before the gap |
| --- | --- |
| 1 / 6 | 2 |
| 2 / 7 | 3 |
| 3 / 8 | 4 |
| 4 / 9 | 5 |
| 5 / 10 | 6 |

The two wrong options are random letters (same case) that are not already shown. The right letter fits and its neighbours lean in and hug it (with a little heart). A wrong letter doesn't fit: the neighbours squeeze together and push it out of the gap, it is flung away in a random direction, and then the run ends: the "Oops" screen shows the level reached and playing again starts at level 1, so trying letter after letter does not pay. Dropping a letter anywhere but the gap just slides it back.

## Number Match (Medium)

Piles of little animals, fruit and vegetables are on the left (each pile a different kind of thing and a different count) and the numbers are on the right, in an order where no number sits level with its own pile. The child drags each number onto the pile with that many things. A right match snaps the number onto its pile and turns it green. Dropping a number on the wrong pile ends the run (the "Oops" screen, then level 1 again), so guessing does not pay; dropping it anywhere else slides it back.

- Level 1: 2 pairs (counts 1 to 5). Level 2: 5 pairs (1 to 7). Level 3: 7 pairs (1 to 9).
- Level 4: a single die on each row (faces 1 to 6), matched with numbers.
- Level 5: hands showing fingers, matched with numbers, in two parts: one hand (1 to 5 fingers), then two hands (6 to 10).
- Level 6: piles matched with piles of a *different* kind of thing (same amount). Level 7: piles matched with piles of the *same* kind of thing.
- On levels 6 and 7 the right-hand tiles are piles, not numbers; drag a pile onto the left pile with the same amount.

Three lives (hearts under the level dots): a wrong match shakes and costs a life; the third ends the run and the child starts again from level 1. Lives are kept across levels.

## Spot the Difference (Hard)

Two cartoon pictures of the same little story, one above the other, like a magazine puzzle; the lower one has a few changes. Tapping a change in either picture draws a red circle round it in **both** pictures. Tapping anywhere else does nothing at all, nothing can fail, and there is no clock. After 25 quiet seconds one of the missing differences pulses gently. Made for older kids as well as little ones: the later levels are properly hard.

| Level | Story | Differences | What changes |
| --- | --- | --- | --- |
| 1 | Picnic in the Park | 5 | something missing or extra, a very different colour, a small detail (apples on the tree, stripes or dots) |
| 2 | Farm Morning | 6 | + a clearly bigger or smaller thing |
| 3 | Day at the Beach | 7 | + something turned around; smaller changes |
| 4 | Space Trip | 8 | the same kinds of change, subtler (similar colours, small size changes) |
| 5 | Fairy-tale Town | 10 | the busiest scene (26 things) and the subtlest changes |

Which things change is random every time, and each scene is randomly mirrored, so replays differ. A thing is never simply moved a little; the changes are missing, extra, colour, size, turned around, or a different detail (a window, the number of apples, a flag...). The differences are always spaced well apart, so their circles never run together. All the pictures are drawn in code (`spotArt.tsx`, about 45 little drawings), so they work offline and stay sharp at any size.

## Screen time limit

The first page has a **Screen time** strip with 15, 30 and 45 minute buttons (optional; with no timer the games are unlimited). The timer counts down only while the app is open and visible, and is remembered on the device (`tfg.screentime`), so closing the app does not reset it. A "1 minute left" note appears near the end.

When time is up the app returns to the first page and a full-screen lock covers everything. A grown-up must answer a small sum (like 47 + 38) on the keypad (a computer keyboard works too). A wrong answer gives a new sum; three wrong answers rest the keypad for 30 seconds. A right answer lets them pick 15, 30 or 45 minutes to unlock. While a timer runs, **Change** also asks for the sum before it allows a new time or "No limit".

This is a gentle limit for a shared family device, not a security lock: clearing the browser's site data resets it.

## Triple Tiles (Hard)

Tiles are stacked on top of each other. A tile with nothing on top is bright and can be tapped; a covered tile is shown dimmed underneath, so the pile can still be read. A tapped tile flies into the tray, which holds **7 tiles** and keeps the same pictures together. When the tray holds **three of a kind** they pop out together, and taps are never blocked while that animation plays (the three leave the tray at once; copies play the pop-out, and tiles flying into the tray ignore touches so they cannot catch a tap meant for the board). Clear the board and the tray to win the level. If the tray fills up with no match, the run ends (the "Oops" screen, then level 1 again).

Every level is guaranteed clearable: the pictures are dealt along an order in which the tiles could really be picked (always a free tile), three tiles at a time. Difficulty comes from the arrangement, and the number of different pictures:

1. A flat little heap, 9 tiles, 3 pictures. 2. Two layers, 12 tiles, 4 pictures. 3. Wider, two layers, 18 tiles. 4. Three layers, 27 tiles, 5 pictures. 5. Wider, three layers, 36 tiles. 6. Four layers, 39 tiles, 6 pictures. 7. Tangled: 45 tiles scattered over five layers at random, so a tile can be partly covered by two or three others.

## Map (Hard)

Teaches Straight, Left, Right and Back, the way a child reads a map. The marker is a blue navigation arrow seen from above on a road map and the buttons are always **the cheetah's own** directions (not compass points). A command turns the cheetah, then it walks to the next bend, junction, dead end or the place to reach.

- Every level is step by step: tap a button and the cheetah moves at once; fast taps are queued, never lost. Routes get longer each level (1, 2, 6, 7, 9, 13, 15 moves).
- Level 4 starts facing a dead end (first command: Back). Level 5: shop, then park. Level 6: shop, park, then home. Level 7: shop, park, school, then back home.
- Going the wrong way is a real bump: the cheetah hits the grass, stars and "Ouch!", then returns to the start. There is no game over.
- Maps are mirrored at random. After 25 s idle the next button pulses. Code: `mapLogic.ts` (maps, simulate, breadth-first solver), `mapArt.tsx`, `MapGame.tsx`.

## Toddler-friendly details

- Big, colourful icons and large tap targets; almost no reading needed.
- Gentle feedback: a rising happy sound for each correct tap, stars fill up as matches are found, and a soft falling "aww" (never a buzzer) when a Pattern Match run ends.
- If a child pauses for a few seconds, a match softly pulses as a hint.
- Progress dots at the top instead of text; confetti and a cheer after each level.
- The Home button inside a game must be **held** for a moment, so little fingers can't leave by accident.
- Respects "reduce motion". Sounds are generated in the browser (Web Audio), so there are no audio files to download.

## Run locally

1. `npm install`
2. `npm run dev`
3. Open the local URL shown (usually <http://localhost:5173>)

## Build and preview

1. `npm run build`
2. `npm run preview`
3. Visit the preview URL. After the first online load, the app is cached and works offline on reload.

## Notes

- Game progress is kept in memory only: refreshing the page goes back to the home screen and level 1. Only the colour and sound switches are remembered.
- Offline: `public/sw.js` registers only in production builds. Pages are fetched network-first (new deploys show up straight away) and fall back to the cache when offline. Built assets are cached as they are fetched. Bump `CACHE_NAME` in `sw.js` if the caching strategy changes.
- No analytics, accounts, payments, or external tracking.

## Code map

- `src/gameData.ts`: Pattern Match levels (`makeRound`), Tile Match levels (`tileLevels`, `makeTiles`), home cards
- `src/icons.tsx`: the colourful SVG icons (11 main icons plus the look-alike faces and star used by Tile Match levels 3 to 5)
- `src/ui.tsx`: shared buttons and glyphs (hold-to-exit button, colour and sound icons) and the saved on/off settings
- `src/sound.ts`: sound effects
- `src/App.tsx`: home, Pattern Match, finish screen, and the colour / sound switches
- `src/TileGame.tsx`: the Tile Match game
- `src/SpotGame.tsx`, `src/spotLogic.ts`, `src/spotArt.tsx`: the Spot the Difference game, its five story scenes and how the changes are chosen, and the little drawings the scenes are built from
- `src/SeriesGame.tsx`, `src/seriesLogic.ts`: the Missing Letter game and its levels
- `src/ClockGame.tsx`, `src/clockLogic.ts`: the Clock Time game and its levels
- `src/MemoryGame.tsx`, `src/memoryLogic.ts`: the Memory Match game and its levels
- `src/CountGame.tsx`, `src/countLogic.ts`: the Counting game and its levels
- `src/SortGame.tsx`, `src/sortLogic.ts`, `src/bucketArt.tsx`: the Fruit Sort game, its pure logic (levels, layout, throw) and the bucket art
- `src/styles.css`: styling and animations
- `screenTimeLogic.ts` (timer, sums, tests) and `ScreenTime.tsx` (panel, grown-up keypad, lock screen): screen time limit.
- `src/MatchGame.tsx`, `src/matchLogic.ts`: the Number Match game and its levels (`critterNames` in `gameData.ts` are its extra animal and vegetable icons).
- `src/TripleGame.tsx`, `src/tripleLogic.ts`: the Triple Tiles game, its layouts and the dealing of pictures.

## Screen time: daily reset

When the timer runs out the app locks. 20 hours after that moment the lock lifts by itself and a fresh 15 minute timer starts (checked while the app is open and when it comes back to the front). The lock screen says roughly how many hours are left. The grown-up math unlock still works at any time. Setting the phone clock back adds no time; setting it forward can unlock early (the app is offline, so there is no server to check).
