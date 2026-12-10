This page is for anyone reading or changing the code. For how to play, start at [Home](Home).

The site is plain HTML, CSS and JavaScript modules. There is no build step and no server code: GitHub Pages serves the files as they are, and every game runs in the players' browsers.

## The big picture

- **The host's browser is the server.** `common/net.js`, shared by every game, connects the players' tabs directly to each other (WebRTC, through PeerJS). The tab that created the room holds the whole game. Players send it their actions; it applies each one with the game's `rules.act()` and sends every player only what `rules.viewFor()` gives for them. A big message (the whole game, handed to a new host, or a long view) goes in parts and is put back together at the other end, because PeerJS won't send one of 16,300 bytes or more.
- **`viewFor` keeps the secrets.** Anything it returns, that player's browser can read, so a team's words, a hand of cards or a face-down discard must never reach someone who shouldn't see it. Each game has a test that plays random games and checks this after every step.
- **Who's who.** Each tab has a secret token that only it and the host know. Everyone else only ever sees a separate public id, so nobody can connect as someone else.
- **Saving.** The host saves the game in its browser as it goes, so a reload opens the room again. Each game's `normalizeState()` accepts games saved by older versions.
- **Handing over.** A host who leaves sends the whole game to another player, who becomes the host under the same room code. The game's `shiftClock()` moves its times onto the new host's clock.
- **Clocks and the bot.** A game with a timer sets a deadline, and `net.js` calls the game's `expire()` when it passes. Outrank's practice bot runs the same way: its moves are scheduled as deadlines, and it decides from what its own seat can see.
- **One version per room.** Every tab in a room must run the same code. `BUILD` in `common/version.js` goes out with each connection, and a tab on different code reloads or waits. Bump it whenever `common/net.js`, `common/night.js`, `common/scoreboard.js` or a game's `js/rules.js` changes; the pull-request check insists.
- **Drawing the screen.** Each game's `render()` redraws its screen from the latest view. `common/dom.js` keeps focus, typed text, open dropdowns, button presses and animations steady across those redraws.
- **Views are checked.** A host could be running changed code, so each page cleans every view it receives against the game's list of fields (`VIEW_SHAPE`) and escapes anything a player typed.

The long comment at the top of `common/net.js` describes every message between the host and the players.

## What each file does

| Path | What it does |
| --- | --- |
| `index.html` | The Game Night home page, listing the games, with a card to get back into a room this browser was in during the last 12 hours, or forget it, a box to join with just a room code, a summary of tonight's games to copy for the group chat, your record against each person you've played (head to head), and this browser's past games (`common/home.js`) |
| `common/home.js` | Fills in the home page's cards from what this browser remembers: the rooms to rejoin (and forget), joining with just a code, tonight's summary to copy or share, head to head, and the past games with their export. They're filled in again when Back brings the page back. A box under head to head joins two names into one person, and undoes it. |
| `sw.js` | The site's service worker, beside `index.html` so every game is in its scope. It's there only so phones can show notifications on your turn (they show them through a worker or not at all), and a tap on one brings back the game's page. It has no fetch handler, so it never hands back old files |
| `manifest.webmanifest`, `images/icon-*.png` | What a phone needs to add the site to its home screen and open it like an app |
| `common/net.js` | Connections, shared by every game: the host's browser runs the game and sends each player their own view. Also hands the game to another player when the host leaves. Each tab has a secret token that only it and the host know; everyone else only ever sees a separate public id, so nobody can connect as someone else. A room's clocks stand still while its host's page is closed |
| `common/version.js` | The site's build number. Every tab in a room must run the same code, so a page that's out of date reloads itself, or asks the host to reload. Bump it whenever `common/net.js`, `common/night.js`, `common/scoreboard.js` or a game's `js/rules.js` changes; the pull-request check insists |
| `common/scoreboard.js` | Keeps one scoreboard row per person: someone who comes back as a new player takes over the row under their name |
| `common/setup.js` | Starts a game's page and does what every game does the same way: the landing form and symbol picker, rejoining, the invite, leaving, handing the game over, removing a player, taking the room to another game (with the heads-up before it moves, and tonight's standings going along), changing your symbol during a game, quick reactions, checking the connection when a phone wakes up, the sound switch, and between games the dock: the vote for what's next, tonight's standings, and the switch for notifications on your turn. It also tells the host when the page goes out of sight, for the mark by that player's name. |
| `common/games.js` | The list of games, with each one's page, connection prefix and storage keys, the host's "Play something else" buttons with the room's votes for what's next under them, and which room to reopen when the room comes back to a game, and who this tab was in it. The host's Pick for us button takes the room to the game with the most votes. |
| `common/profile.js` | The symbols players can pick, and the one this browser remembers |
| `common/records.js` | This browser's past games: noting each one (and later who won and its highlight), the tallies on the home page (practice games apart), the CSV export, the summary of tonight's games, your record against each person (head to head), and passing each result on as it's noted, so the host's page can add it to tonight's standings. Two names can be joined into one person for head to head and past games. |
| `common/night.js` | Tonight's standings, the one table the whole room shares: the host's page keeps it with the game, adds each finished game (practice games aside), and works the rows out from the games it counted, so two tables of the same night can be merged without losing a game or counting one twice. Also checks a table that came from another page. It also keeps a table for each game, how many of the other team's words each Crosstalk player named, the best pair (the two who won most often on the same side) and the names the host joined into one person. |
| `common/picture.js` | The picture of tonight's standings: laid out in Node, so it can be tested, then drawn on a canvas and shared or saved |
| `common/probe.js` | Finds which game a room code belongs to, for the home page, by asking the connection service whether each game's room is open |
| `common/awake.js` | Keeps the host's screen on while others are playing |
| `common/overlays.js` | What's drawn over a game rather than in it, so the game's redraws leave it alone: the heads-up before the room moves, reactions floating up, the symbol picker, the dock at the foot of the screen between games (what next, tonight's standings, notifications), and the standings it opens. The standings window shows a table for each game and the best pair, gives the host a way to join two names into one person, and can share them as a picture. |
| `common/page.js` | Screen pieces every game shares: toasts (a tap, their ×, or Escape closes one), room codes pasted as invite links, the Rejoin button, two-click confirms (a double click doesn't confirm), the waiting room's invite box (copy, share, QR code), the pulsing "waiting on someone" signal, and the winners' confetti |
| `common/dom.js` | Screen helpers: `esc()` for player text, keeps keyboard focus and typing across redraws, lets one-off animations finish across redraws (`fresh()`), tells screen readers what changed and reads out new chat messages, cleans up views from the host before they're drawn, and holds a redraw while a button is being pressed, so the click isn't lost |
| `common/attention.js` | The tab's title, which says what's happening in the game ("Your turn · Outrank"), and flashes when the game needs someone whose tab is in the background, with a notification for a player who switched them on. Both stop once the moment has passed |
| `common/notify.js` | Notifications on your turn: the switch (the browser asks for permission only then), registering the service worker phones need, showing one while the page is out of sight, and taking them away |
| `common/looking.js` | The mark by a player whose page is out of sight: what goes in each view, and how it's drawn in the player list |
| `common/chat.js` | Finds the chat messages that are new since the last view, for sound cues and screen readers, and draws the quick reactions |
| `common/qr.js`, `common/vendor/qrcodegen.js` | QR codes for invite links, drawn as SVG. The encoding is Project Nayuki's QR Code generator (MIT License), compiled from TypeScript and kept as it came, apart from an export line; its header says which version. ESLint skips `common/vendor/` |
| `common/storage.js` | Saved state in the browser, with a key prefix per game (`<game>/js/keys.js`), and who each tab was in each room it has been in, so two tabs of one browser stay two players |
| `common/sound.js` | Sound effects, made with Web Audio (no audio files) |
| `common/base.css` | The shared look: colors, fonts, buttons, header, chat and reactions, player lists, symbols, and what's drawn over a game (the heads-up, the dock between games, the standings and the symbol picker) |
| `<game>/index.html` | A game's landing page |
| `images/` | The site icon and the pictures chat apps show when someone pastes a link. The pages point at the pictures with full addresses on txm3278.github.io, so a copy hosted elsewhere needs to change those |
| `<game>/js/rules.js` | The game's rules, as pure functions: `act()` applies a player's action, `viewFor()` builds what one player may see |
| `<game>/js/ui.js` | Draws the game screen from a view |
| `<game>/js/main.js` | Starts the game and handles clicks and forms |
| `crosstalk/js/words.js` | Crosstalk's word packs, each with its difficulty |
| `outrank/js/daily.js` | Outrank's daily deal in this browser: each day's result kept by date (first try only, a year at most), the runs of days played and won for the first page, and a friend's copied result read back so it can go beside yours |
| `crosstalk/js/card.js` | The picture of a finished Crosstalk game to share in a group chat: where everything goes on it (worked out without the page, so the tests can check it), then drawn on a canvas and shared, or saved where the device can't share it |
| `whereabouts/js/places.js` | Whereabouts' place packs: the places in each pack and the roles at each place |
| `whereabouts/js/notes.js` | A player's own marks on the list of places (ruled out, maybe): kept in that tab only, in sessionStorage by room, game, round dealt and player, never sent to anyone |
| `<game>/test/rules.test.js` | Tests for the rules |
| `<game>/test/ui.test.js` | Tests that draw the game's screens in Node, with a stand-in for the page (`common/testing/dom-stub.js`) |
| `outrank/test/daily.test.js` | Tests for the daily deal in this browser: what's kept and what junk is left out, the runs, and reading a friend's copied result, odd and broken ones included |
| `crosstalk/test/card.test.js` | Tests for the picture of a finished game: what it shows, and that every line of text fits its space |
| `<game>/test/random-games.test.js` | Plays seeded random games, nonsense actions included, and checks every view after every step: nobody is sent a secret, every field is one the screen knows how to clean, and every screen draws |
| `common/test/net.test.js` | Tests for the connections, with a stand-in for PeerJS (`common/testing/fake-peer.js`) |
| `common/test/site.test.js` | Tests for the site-wide pieces: symbols, past games and their export, tonight's summary, head to head, the "Play something else" buttons, finding a room's game, and keeping the screen on |
| `common/test/votes.test.js` | Tests for the vote for what's next, over the stand-in for PeerJS: the count and each player's own vote, the limit on votes, hand-offs and reloads, and the host's box |
| `common/test/night.test.js` | Tests for tonight's standings: counting, checking and merging tables, and the table going round the room over the stand-in for PeerJS (a reload, a hand-off, carried to the next room) |
| `common/test/notify.test.js` | Tests for notifications on your turn: asking, showing them only while the page is out of sight, waiting for a worker that isn't running yet, taking them away, and the service worker itself, run in a stand-in for its world |
| `common/test/standings.test.js` | Tests for tonight's standings game by game, Crosstalk's naming tally, the standings window, and the picture's layout |
| `common/test/looking.test.js` | Tests for who's looking: pages telling the host, the limits, offline and reloads, and each game's player list |
| `common/test/overlays.test.js` | Tests for the heads-up, floating reactions, the symbol picker, the dock and toasts, on a stand-in for the page (`common/testing/fake-dom.js`) |
| `common/test/setup.test.js` | Tests for a game's page as `common/setup.js` runs it (the first page, invite links, the heads-up and staying behind, reactions, and between games the dock: the vote, tonight's standings going from room to room, and the switch for notifications) and for when `common/dom.js` redraws and where focus goes, on a stand-in for the page (`common/testing/fake-dom.js`) |
| `common/test/shared.test.js` | Tests for the QR codes (each is scanned with the jsQR reader and must read back as its link), new chat messages, and the rooms offered for rejoining |
| `common/types.d.ts`, `<game>/js/types.d.ts`, `types/` | Types for the type check: what a game's rules must provide, the messages between host and players, each game's views, and the parts of PeerJS the site uses. The browser never loads them |
| `eslint.config.js`, `tsconfig.json` | Settings for ESLint and the type check |
| `.github/workflows/check.yml` | Runs the tests, ESLint and the type check on every pull request, and checks the build number was bumped |
| `.github/pull_request_template.md` | A checklist for changes: the build number, new state and view fields, rules text, phone widths |

## Keeping these pages current

These pages describe what the site does. A change that players would notice, or that changes how the code fits together, should update the page it belongs on in the same piece of work: the game's page for its rules and features, [In every game](In-both-games) or [Playing together](Playing-together) for shared ones, and this page for files.
