# Sugar Tens

A cozy, bunny-themed number puzzle built with plain HTML, CSS, and JavaScript.
Match equal numbers or pairs that add up to ten, clear rows, and beat your best score.

[Source on GitHub](https://github.com/ShadyPaw/SugarTens)

## Play locally

Open `index.html` in a modern browser. No install, build step, or server is required.
For a local server, run this from the repository folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## How to play

- Click or tap two equal numbers, or two numbers that add up to 10.
- Pairs must share a row, column, or diagonal, with only empty cells between them.
- A diagonal moves the same number of rows and columns. Paths cannot bend.
- The last remaining number in a row can also match the first in the next row.
- When no matches remain, **Add** copies the remaining numbers below, in order.
- Use **Hint** to reveal a match and **Undo** to take back a move.
- Clear the board or aim for a high score before matches and Adds run out.
  Some Challenge boards cannot be cleared.

Bunny’s seven-step playable tutorial opens on the first visit. Replay it from
**How to Play → Play tutorial**. Skip returns to the previous game; completing
it starts an Easy game. Practice points do not update personal bests.

### Difficulty

| Mode | Starting tiles | Adds |
| --- | ---: | ---: |
| Easy | 24 | 4 |
| Standard | 40 | 3 |
| Challenge | 56 | 2 |

All new games start with full rows of eight tiles.

### Scoring

| Action | Points |
| --- | ---: |
| Adjacent match | 1 |
| Match across gaps | 4 |
| Each cleared row | +10 |
| Clear the board | +150 |

### Keyboard and accessibility

Tab to controls and board tiles; use arrow keys to move between tiles and
Enter or Space to activate a focused button. The game includes status
announcements, visible focus states, and reduced-motion support.

## Data and network behavior

Best scores per difficulty and tutorial completion are stored in this browser’s
local storage. The current game is not saved across reloads. There are no
analytics, ads, accounts, remote score submissions, or external runtime libraries.
The numeral font is embedded and sound is generated locally. The source link
opens GitHub in a new tab.

## Project structure

- `index.html` — game, styles, rules, tutorial, embedded font, and sound.
- `CHANGES.md` — changes from the original source snapshot.
- `THIRD_PARTY_NOTICES.md` — embedded font attribution.
- `licenses/Fredoka-OFL-1.1.txt` — retained font license.

## Hosting

Serve this folder with any static host. For GitHub Pages, select the branch
containing these files and the repository root in **Settings → Pages**.
No build output or custom domain configuration is required.

## Source and licensing

Based on [ShadyPaw/SugarTens](https://github.com/ShadyPaw/SugarTens), revision
`3718f0d720a904cde3ade6b8a6a86cd9ce938f76`. See [CHANGES.md](CHANGES.md).

The source snapshot does not include a project-wide license. This update does
not assign one. The embedded Fredoka numeral font is separately licensed under
SIL Open Font License 1.1; see [third-party notices](THIRD_PARTY_NOTICES.md).
