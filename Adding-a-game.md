A new game lives in its own folder next to `crosstalk/` and `outrank/`, and reuses everything in `common/`. Read [How the site works](How-the-site-works) first.

## Steps

1. Make a folder for it, with an `index.html` that loads `../common/base.css` and the PeerJS script.
2. Write `js/rules.js` with `newGame`, `addPlayer`, `act`, `viewFor`, `normalizeState`, `MAX_PLAYERS` and `STATE_VERSION`. `act` must handle `{ type: 'handoff', id }` so the host can pass the game on. Optionally add `shiftClock` (moves timestamps after a hand-off), `removable` (which players can be dropped when they leave, or when they're offline and the room is full) and `expire` (for a game clock). `GameModule` in `common/types.d.ts` lists all of it. Outrank's rules are a good example to follow.
   Keep `rules.js` pure: no page, network or storage. ESLint enforces it, because the host and the tests run the same rules.
3. In `js/main.js`, call `startPage({ game: rules, idPrefix: '<game>-v1-', keys: keysFor('<xx>-'), ... })` from `common/setup.js`, with prefixes of its own, then handle the game's own buttons. Add the game to `GAMES` in `common/games.js`, so the home page can offer its rooms and find them by code, and the other games can take a room to it. When a game ends, pass a summary to `noteResult()` from `common/records.js` for the home page's past games.
4. In `js/ui.js`, pass player text through `esc()`, and clean views from the host before drawing them: list every field of the view in a `VIEW_SHAPE` for `coerceView` (see Outrank's `cleanView`). Put `inviteBox()` from `common/page.js` in the waiting room, and for the host, `moveRoomBox()` from `common/games.js` there and after a game. Draw names with `markHtml()` from `common/profile.js` before them (and `myMarkButton()` for the player's own, once on the page, so they can change it), and `reactionsBar()` from `common/chat.js` above the chat box. Number chat messages (`n`), so new ones are still told apart after a hand-off.
5. Add tests next to it, including a random-game test like Outrank's, which checks nobody is sent a secret and that `VIEW_SHAPE` covers every field. Add a card for the game on the home page.

## Joining in with the shared features

The vote for what's next, the night's standings, head to head and turn notifications work in every game without extra code, as long as the game:

- calls its waiting room phase `lobby` and its finished-game phase `over`, with views that have `room`, `me`, `host`, `phase` and `players[id].name`;
- calls `noteResult()` on every page when a game ends, the host's included, with `players`, `winners`, `practice` (for games against a bot) and a `key` that stays the same for the same finished game;
- calls `getAttention()` from `common/attention.js` at the moments a player is needed.

A game played in teams or pairs also goes in `SIDE_GAMES` in `common/night.js`, so its winners count towards the best pair tonight.

Whereabouts, the newest game, is a complete example of all of this.

## Checks a new game needs

- **The build number check:** `.github/workflows/check.yml` lists the files that need a new `BUILD` when they change. Add the new game's `js/rules.js` to that list.
- **The game list:** add it to `GAMES` in `common/games.js` (step 3), and a card for it on the home page, `index.html` (step 5).
- **This wiki:** a page for the game, linked from [Home](Home) and the sidebar.
- **Original:** the game's name, words, art and rules text should be the site's own.
