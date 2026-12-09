# Flask & Flame

A screen-reader-first water-sort alchemy game. You're an alchemist sorting potions between flasks — pour a potion onto the same potion or into an empty flask, and complete each flask with four layers of one potion. No timers, no drag-and-drop, no ads. Just flasks, a flame, and the satisfying pour of a finished brew.

## Play

The game is a single self-contained HTML file. No build step, no account. Your progress saves automatically in your browser and restores when you come back.

**[Play Flask & Flame](https://flask-flame.lanie.work)**

You can also open `index.html` directly in any browser.

## Features

- **Screen-reader first.** Every potion is named in text, never color-only. All state changes announce through ARIA live regions. Works with NVDA, JAWS, VoiceOver, and Orca.
- **The game holds the board for you.** A text board view lists every flask and its contents top to bottom, always available, so you never have to hold the whole board in your head.
- **Help is the design, not a cheat.** Pour preview says what a pour would uncover and bury. Pour finder lists every valid destination. Count display shows how many of each potion are visible versus needed to finish. Hints explain why, not just what to do. Dead-end warnings, a stuck detector, and unlimited undo.
- **Story mode.** The 16 campaign levels tell the story of The Inheritor: an apprentice who inherits four alchemy shops from an old mentor, Master Maren, and finds their notes. Dailies and endless mode keep going after the story ends.
- **Daily puzzles and endless mode.** Two new puzzles every day — the Morning Brew and the Evening Distillation — plus an endless mode that serves fresh brews.
- **Stars and titles.** Every puzzle has a par, the fewest moves. Match par for three stars, finish close for two. Stars earn alchemist titles, from New Brewer to Keeper of the Flame.
- **Soft sounds.** A gentle pour, a breaking wax seal, a quiet tinkle when a flask completes. Volume control and a mute; sounds are never the only way information is presented.
- **Watch the solver.** After you finish a puzzle, watch the solver's best solution play out move by move, to learn from it.
- **Automatic save.** Progress, stars, and streaks persist in your browser and restore on reload.
- **Free, no ads.** The game is free, with no ads and no paywall, because it is for the disabled community.

## How to play

1. Choose a flask to pour from.
2. Choose a flask to pour into — the same potion, or an empty flask.
3. One pour moves the whole top run of the same potion.
4. Complete a flask with four layers of one potion. Finished flasks lock in.
5. Watch out for crystallized layers (fixed at the bottom, can't be poured), clouded layers (hidden until uncovered), and wax-sealed flasks (sealed until a named flask is completed).
6. Stuck? Ask for a hint, check the pour finder, or undo.

## Status

Version 1.0. The full game is complete — 16 story levels across four shops, two daily puzzles, endless mode, star rewards, solver help, and sounds.

## Support

Flask & Flame is free, with no ads and no paywall. If you'd like to support it: [Ko-Fi](https://ko-fi.com/rarebird15), [GitHub Sponsors](https://github.com/sponsors/RareBird15), [GoFundMe](https://gofund.me/ed28eefa0).

## License

MIT. See LICENSE.
