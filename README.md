# The Clockmaker's Locked Hour

An original, self-contained browser escape room. You are locked in a
clockmaker's tower at midnight; solve five linked puzzles, restore the
great clock to the hour it stopped, and turn the brass key to escape.

## How to play

Open `game/index.html` in any modern desktop browser — no server, build step,
or internet connection needed. Everything (HTML, CSS, JavaScript, and
inline SVG artwork) lives in that single file.

- Move between rooms with the tabs at the top. Locked rooms open when you
  solve the previous room.
- **Examine** objects to collect clues; they are saved in the clue journal.
- Items you earn appear in your inventory and are used automatically where
  they belong (lens → telescope, gear → clock, key → door).
- Each room has a **Hint** button. Hints are unlimited and only counted,
  never punished.
- A timer runs from the moment you press *Begin the escape*; your time and
  hint count are shown on the escape screen.

## The five puzzles

1. **The Study — book-order cipher.** A desk poem names four images;
   press the four coloured books in the poem's order to open the drawer
   and take the brass key.
2. **The Alchemy Nook — recipe sequence.** Follow the recipe card and add
   three flasks to the cauldron in the correct order (a wrong flask
   empties the pot) to create the crystal lens.
3. **The Observatory — star-pattern levers.** Fit the lens, read the
   bright/dark star pattern through the telescope, set the five levers to
   match, and pull the master lever.
4. **The Belfry — bell memory.** Listen to (and watch) a five-note tune
   played on four bells, then ring it back in the same order to win the
   clock gear. The plaque here reveals the stopped hour.
5. **The Great Clock — restore the hour.** Install the gear, set the
   hands to the time the bells fell silent, and turn the brass key.

## Notes

- No external assets, fonts, libraries, or network calls.
- Bell tones use the Web Audio API; if audio is unavailable, the bells
  still flash visually so the puzzle remains solvable.
- Keyboard accessible: all controls are real buttons with visible focus
  outlines and aria labels; status messages use an aria-live region.

## License

MIT — see `LICENSE`.

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/linyuanyuan523-afk/clockmakers-locked-hour/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/linyuanyuan523-afk/clockmakers-locked-hour/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
