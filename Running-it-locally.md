How to run the site on your own computer, and the checks every change goes through.

## Serving the site

Browsers won't load JavaScript modules from a file on disk, so serve the folder:

```
python -m http.server 8000
```

Then open http://localhost:8000 and pick a game. Open more tabs to play as more people.

The tests, ESLint and the type check need their tools installed once (Node 24 recommended). Nothing they install is served by the site:

```
npm install
npm run check
```

`npm run check` runs the tests (`npm test`), then `npm run lint` (ESLint) and `npm run typecheck` (TypeScript checking the JavaScript and its type comments, with no build step). Pull requests run the same checks on GitHub.

## Pull requests

Work happens on a branch and goes in through a pull request. The check on GitHub runs `npm test`, ESLint and the type check, and fails if `common/net.js`, `common/scoreboard.js` or a game's `js/rules.js` changed without a new `BUILD` in `common/version.js`.

The pull-request template has a checklist:

- **New field in a game's state:** handle it in `normalizeState` (old saves won't have it), in `shiftClock` if it's a time, and in `viewFor`: who may see it?
- **New field in a view:** add it to `VIEW_SHAPE` in the game's `ui.js` and to its view type, and pass any player text through `esc()`.
- **Changed a rule:** update the rules on the game's page (`index.html`), the help card in `ui.js`, and the game's page in this wiki.
- **Changed a screen:** check it at phone width (375 px) as well as on a computer.

## Tests

Tests live in each `test/` folder and run with Node's own test runner. Shared test helpers are in `common/testing/`, so `node --test` doesn't run them as tests.

```
node --test outrank/test/rules.test.js
node --test --test-name-pattern="tiebreak" crosstalk/test/rules.test.js
```

The first runs one file; the second runs only the tests whose names match.
