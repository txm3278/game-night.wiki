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
  - **Checking first:** before handing the game on, Leave checks who's there. Each player's page answers at once if it's awake; anyone who hasn't answered within about a second (a phone that's gone to sleep, say) is skipped, and the game goes to the next. Players looking at the game come first, ahead of anyone whose page is out of sight (with a 💤 by their name), who may still answer for a while but isn't there to play. If nobody answers, it tries the first anyway, as before. **Make host** doesn't check: the host picked that player, so there's nobody else to try.
  - **Leave during the heads-up** before the room moves to another game calls the move off at once: everyone stays, with the new host.
  - **If that player can't be reached:** after a few seconds the host is told so, and is still the host. **Leave** again tries someone else, and goes whether or not that works; with nobody else to try, it goes at once.
  - **Leave while the game is being handed over** waits for it to finish, rather than closing the room under the player taking it.
- **If the host's tab closes:** the game is saved in their browser. The others are told so, and rejoin where they left off when the host opens the room again.
- **If the host reloads:** the room opens again as it was, and any turn clock stands still while the room is closed.
- **Screen on:** the host's screen stays on while others are playing, on browsers that allow it, since a phone that locks would stop the game for everyone.
- **What next:** after a game, everyone votes for what to play next, and the host sees the votes beside the buttons for playing something else. The host still decides, or taps **Pick for us** to go where the most votes are. A new host starts the count again from the votes of those still in the room. See [What next?](In-both-games#what-next).
- **Tonight's standings:** the host's browser keeps one table of the night for the whole room, and sends it to everyone. It's saved with the game, goes to the next host when the game changes hands, and goes along when the host takes the room to another game. The host can also join two names into one person there, for someone who changed their name partway through the night. See [Tonight's standings](In-both-games#tonights-standings).
- **Who's looking:** each page tells the host when it goes out of sight and when it's back, and the host shows everyone a 💤 by that name. See [Who's looking](In-both-games#whos-looking).

## Connections

Direct connections work on most home and phone networks. Some office and school networks block them, and there's no relay server to fall back on yet (PeerJS's free ones have shut down), so on those networks try a phone hotspot. The page says so if its first try to reach the host times out, and **Cancel** stops trying while keeping the room to rejoin.

When a phone wakes up or gets its network back, the page checks its connection straight away and reconnects within a few seconds if it needs to.

## On a phone

- **Install it:** add the site to your home screen and it opens like an app, full screen.
- **Notifications:** switch on **Notify me on my turn** and your phone tells you when it's your turn while you're in another app, for a while. Once the phone has put the page to sleep it can't tell you, so keep the game close at hand when your turn is near. On an iPhone, add the site to your home screen first. See [Notifications on your turn](In-both-games#notifications-on-your-turn).
- **Between games:** a bar at the foot of the screen holds the vote for what's next, tonight's standings and the switch for notifications. On a phone it keeps small, and the page leaves room for it at the end, so nothing has to stay hidden behind it.
- **Layouts:** every game is laid out for narrow screens. Crosstalk's header gets shorter, and its chat sits right under the game panel.
- **Messages** at the top of the screen close when you tap them (or their ×), or press Escape.
