# Grimegeist: The Filthy Crown 👑👻

**A mischievous, endless maze-cleaning arcade game.**

Lord Grime is the dirtiest ghost in the kingdom, yet he thinks his mess is a royal masterpiece. Guide the Palace Sweeper through his haunted halls, clear every dusty tile, dodge the ghosts, and use detergent to turn the tables.

## Play

**[Play Grimegeist](https://talhabarnar.github.io/grimegeist/)**

You can also download `index.html` and open it directly in a modern browser. The game is self-contained: no installation, account, server, network connection, or asset downloads required for offline play.

| Controls | Action |
| --- | --- |
| Arrow keys / WASD | Move |
| P / Escape | Pause / resume |
| Touch directions or swipe | Move on touch screens |
| Full screen | Expand the arcade view |

## Features

- Endless, freshly seeded procedural mazes and a five-hall palace campaign.
- Five room styles, four board sizes, and three game speeds.
- Lord Grime's mischievous taunts and finite mud-spreading tricks.
- Detergent power mode, clean streaks, scoring and local records.
- Persistent player level, XP, upgrade points and workshop upgrades: motor, detergent tank, shield and XP magnet.
- Fifteen original, selectable stereo sound effects and a game volume control.
- High-resolution Canvas rendering, distinct room textures, and responsive controls.

Player progression, records, and sound preferences are stored locally in the browser. No personal data is uploaded by the game itself. Progress is separate between the local file and the hosted origin.

## Development

Open `index.html` to play or modify the source. HTML, CSS, JavaScript, Canvas and Web Audio are bundled in one file. No dependencies are required.

Run the automated checks with Node.js:

```sh
node tests/game.test.cjs
```

The checks cover procedural connectivity and variation, selectable board sizes, movement, collision, power-ups, sound generation, persistent progression, the workshop, high-level stage advancement, and drawing calls with simulated browser interfaces. Manual browser playtesting complements the automated checks.

## Version

V12 — procedural generation, endless stages, persistent XP and the upgrade workshop.

## License

Released under the [MIT License](LICENSE).
