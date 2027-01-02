# Contributing

For full verification use Node.js 24 LTS with its bundled npm. From the repository root run `npm ci`, then `npm run check`. This typechecks, runs Node's built-in tests against TypeScript sources and the compiled CLI and builds browser ESM.

## Local previews

Open the repository root. Player and Demo require Python 3 (the `py` launcher on Windows). Run `npm ci` on first setup or when
dependencies change. Stop on any error. A failed build can leave old files
in `dist`. Reserve the full check above for review and integration testing.

In VS Code choose **Tasks: Run Task** and the **KaraXML** target below.
Player and Demo build their prerequisites and serve the repository on
loopback. Open the linked page in your preferred browser. Stop the server
with Ctrl+C before switching targets. For rebuilds use the matching
**Build** task and reload the page.

| Target    | Build from a terminal                                           | Page                                                         |
| --------- | --------------------------------------------------------------- | ------------------------------------------------------------ |
| Player    | `npm run build --workspace packages/player`                     | [Player](http://127.0.0.1:8000/packages/player/example.html) |
| Demo      | `npm run build --workspace packages/core --workspace apps/demo` | [Click demo](http://127.0.0.1:8000/apps/demo/)               |
| Build CLI | `npm run build --workspace packages/cli`                        | Terminal only                                                |

For terminal previews with Python 3, start the server after a successful
build with `py -3 -m http.server 8000 --bind 127.0.0.1` in Windows PowerShell
or `python3 -m http.server 8000 --bind 127.0.0.1` on Linux or macOS.

## Walk through a timing change

1. Branch from main. Read the issue and the interval contract in README.md.
2. In a clean worktree temporarily change the expected result for the ending cue at 100 ms to true. Run `npm test` and confirm a nonzero exit. Restore that assertion.
3. For a real bug add the smallest reproducing case first. Test the millisecond before, at and after the boundary. Keep seeks independent of previous frames.
4. Implement the fix and run the complete check. Update affected examples. Record compatibility decisions using docs/adr-template.md.
5. Link the issue in the PR and include evidence for each applicable review item. Do not merge on a failing check.

## Rights

Submit only material you can license under the terms in LICENSE. Record authorship and source for each new fixture. Use original text and synthetic clicks. Keep commercial recordings and third-party lyrics out of the repository.

## Checking XML structure

Run `node --test spec/0.1/schema.test.mjs` for the [0.1 corpus](fixtures/0.1/README.md).
Register new examples and fixtures in its expected.json. The development-only
xmllint-wasm pin provides a portable XSD 1.0 checker without a system libxml2
installation. Review bundled libxml2 fixes, worker compatibility and diagnostic
wording when updating the pin and lockfile. Its Node typings stay outside
browser compilation. Neither the checker nor its WebAssembly enters the player.

## Checking parser parity

Run `npm run check` first, then `npm run test:browser` with Chrome or Chromium
installed. Set `CHROME_BIN` to the executable path if it differs from
`/usr/bin/google-chrome`. For example on Debian run
`CHROME_BIN=/usr/bin/chromium npm run test:browser`. CI uses the Ubuntu runner's
Chrome. The browser test serves compiled modules from memory, blocks and
reports unexpected requests and compares full results with Node.

## Working on one workspace

After the root install, run these commands from the repository root.
Replace packages/converter with the package or app directory you need.

```sh
npm run typecheck --workspace packages/converter
npm test --workspace packages/converter
npm run build --workspace packages/converter
```

For a new component, follow the [workspace conventions](docs/architecture.md#workspace-commands).
Add a private package.json under packages/* or apps/* and run
`npm install --package-lock-only` at the root. Commit the updated lockfile.
Confirm the new workspace appears in the output of `npm run check`.

## Architecture checks

Run `npm run check:contracts` for manifests and synthetic lint cases, then
`npm run check` for typed source checks. Keep pure core and converter code free of
browser APIs and clocks. Use the core browser and Node adapters for platform XML.
Declare direct ESM imports and register test files with literal paths or globs.
Player browser tests also exercise renderer. Run `npm run check:builds` after
`npm ci` to reproduce CI's isolated builds. This uses the populated npm cache offline
and a temporary workspace copy, trading extra compile time for order independence.
The checks reuse Node and ESLint without adding dependencies.

## Source checks

On Node 24 run `npm ci`, then `npm run check` in Bash or PowerShell. Typechecking builds
workspace prerequisites for typed ESLint. Run `npm run typecheck` before standalone
`npm run lint` on a fresh checkout. CI also runs `npm run format:check`.
Use `npm run lint:fix` and `npm run format` locally and review the diff. Prettier leaves
embedded examples, compatibility fixtures, XML, schemas, generated output and the lockfile alone.
For browser tests with a non-default Chrome path use
`$env:CHROME_BIN = 'C:\Program Files\Google\Chrome\Application\chrome.exe'` in PowerShell,
then `npm run test:browser`, or use the Bash example above.

ESLint, its JS rules and Node globals check scripts. typescript-eslint loads TypeScript
projects for promise and unsafe operation checks, adding memory and startup cost.
Keep its supported compiler and ESLint versions aligned. Review formatting changes
when updating Prettier. These tools are development dependencies only.

### Windows line endings

Prettier follows each file's line endings. Git keeps the CLI launcher
on LF because npm can rewrite just its first line during installation.
If an existing checkout reports a formatting error for that file after
updating, run the following in PowerShell from the repository root
with Node 24 and dependencies installed via `npm ci`.

1. Run `git diff --ignore-space-at-eol -- packages/cli/bin/karaxml.js`.
   Expect no content changes. Review any edits before proceeding.
2. Run `npm exec -- prettier --end-of-line lf --write packages/cli/bin/karaxml.js`.
   Expect only the launcher to be processed.
3. Run `npm run check`. Require a zero exit and a completed build before
   serving the demo. A failed check can leave an older player in `dist`.

## Coverage and updates

After `npm ci`, run `npm run test:coverage` on Node 24. See the native file report
and `coverage.md` (also published to the CI job summary). See the
[baseline and update policy](docs/maintenance.md#node-coverage-baseline).
Keep advisory checks separate from local regression tests.
