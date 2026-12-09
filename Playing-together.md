Every game on Game Night works the same way: one person makes a room, everyone else joins it, and each person plays on their own screen. There are no accounts and nothing is stored on a server.

## Making and joining a room

- **Make a room:** open a game's page, enter a name and click **Create a room**. You're the host.
- **Invite people:** the waiting room has the room's 5-letter code, a link to copy or share, and a QR code to scan.
- **Join a room:** open the link, or open the game's page and enter the code. Pasting a whole invite link (or a message with one in it) into the code box puts just the code there.
- **Join with just a code:** the home page takes a room code on its own, or a pasted invite link, and works out which game it's for. An invite link opened in a tab already on a game's first page fills the code in.
- **Get back in:** for 12 hours, the home page offers a **Rejoin** button for a room this browser was in, with a way to forget it. Someone who comes back under the same name keeps their place on the scoreboard.

## The host

Players connect directly to each other in the browser (via PeerJS). Whoever creates a room keeps their tab open: their browser runs the game, and it asks before closing while others are playing.

- **Leaving:** if the host needs to go, **Leave** passes the game to another player's browser, and everyone carries on within a second or two. The host can also hand the game to someone on purpose.
- **If the host's tab closes:** the game is saved in their browser. The others are told so, and rejoin where they left off when the host opens the room again.
- **If the host reloads:** the room opens again as it was, and any turn clock stands still while the room is closed.
- **Screen on:** the host's screen stays on while others are playing, on browsers that allow it, since a phone that locks would stop the game for everyone.

## Connections

Direct connections work on most home and phone networks. Some office and school networks block them, and there's no relay server to fall back on yet (PeerJS's free ones have shut down), so on those networks try a phone hotspot. The page says so if its first try to reach the host times out, and **Cancel** stops trying while keeping the room to rejoin.

When a phone wakes up or gets its network back, the page checks its connection straight away and reconnects within a few seconds if it needs to.

## On a phone

- **Install it:** add the site to your home screen and it opens like an app, full screen.
- **Layouts:** both games are laid out for narrow screens. Crosstalk's header gets shorter, and its chat sits right under the game panel.
- **Messages** at the top of the screen close when you tap them (or their ×), or press Escape.
