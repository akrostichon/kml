# Local MP3 playback

Keep the three sibling packages and their dist directories together for relative ESM imports.

```js
import { parse } from '/packages/core/dist/browser.js';
import { createPlayer } from '/packages/player/dist/index.js';

const result = parse(xmlText);
if (!result.ok) throw new Error(result.error.code);
const player = createPlayer(host, result.value, mp3File);
// Native controls appear after metadata and layout. From a user gesture
// after loading, the host can also call player.audio.play().
// On teardown or before replacing the song
player.dispose();
```

Give the host a height. Pass one local MP3 File or Blob. The player owns
its audio element and object URL. Decode or interval errors appear in the
panel. Use dispose even after an error. See the [example](example.html)
for file selection with the existing synthetic demo clicks.

## Host-owned playback

```js
import { createRenderer } from '/packages/renderer/dist/index.js';

const view = createRenderer(host, song, durationMs, () => audio.currentTime * 1000);
view.renderAt();      // sample on host frames and transport changes
view.renderAt(1500);  // deterministic preview in milliseconds
view.dispose();       // leaves host audio alone
```

Use a validated Song and known duration. The renderer lays out chronological
lines once, exposes voice labels on groups and marks active spans with
aria-current and an underline. Scrolling snaps to the measured fragment.
A cyan fill follows absolute media time across each timed span and stays
on completed text. A wrapped cue uses measured widths to follow the text.
Reduced motion marks the whole active cue immediately. Forced colors
retain the underline without a gradient.
Geometry is refreshed on resize and font loading.

Pass an optional final argument to either factory, for example
`{host: {font: 'serif'}, user: {marker: 'highlight'}}`. The renderer applies
[0.1 preferences](../../spec/0.1/README.md) per property over centered,
inherited-color sans-serif defaults, then host and user values. Invalid
overrides are ignored. The default underline is double. Highlight adds a
tint to a single underline. None disables the fill while retaining a
single underline for accessibility.

Run `npm run check` then `CHROME_BIN=/usr/bin/chromium npm run test:browser`
on Debian. The integration test converts original synthetic LRC via the
compiled CLI and uses the existing demo MP3 in Chromium.

## Count-ins

A gap of at least three seconds gets only a countdown, draining to the
vocal onset over its last three seconds. Its centered row above the lyrics
limits the rail to 7.5 em or 64% of the lane. Shorter gaps before a line
get only a gradient approaching the first word for up to 1.5 seconds.
The full gap determines the choice, even after seeking. Touching lines
and the outro get neither. Reduced motion keeps the indicator static.
Pass `{ countIn: false }` to hide both indicators or `{ countIn: { minimumMs: 4000,
leadMs: 2000 } }` to tune it. A lead longer than the gap starts at the gap
boundary. An omitted end uses the next onset or media end, capped at
2500 ms unless the trimmed text contains whitespace. Mark exact rests
and long holds explicitly.

## Duets

Two referenced voices get labeled upper and lower lanes in declaration
order, with cyan and pink fills. Each voice has its own timing. A short entry marker in one lane can coexist with a countdown in the other.
A shared cue is stored once and displayed in both lanes in their own colors.
Both solo lanes remain available for the next entries. The 0.1 overlap
rule still applies. More than two referenced voices raise a RangeError.

## Opening screen

Standalone playback reads local MP3 tags automatically. For host playback
pass the `metadata` returned by `readPair` to `attachLyrics` as shown in
the [pilot](../../docs/karamel-pilot.md). For an archive use `createPlayer`
with its MP3 blob. Raw renderer calls draw lyrics only.

Pass `titleScreen: false` in the shared player options to disable the
default for all subsequent loads. The host stores this setting. Supply
optional `logo` artwork as a local PNG Blob up to 2 MiB and 2048 pixels
per side. The host chooses its built-in logo on override failure or reset.
Invalid artwork reaching the player leaves text alone. Set CSS colors
`--karaxml-title-from` and `--karaxml-title-to` on the host for branding.

Use the leading ID3v2.3/2.4 TIT2 and TPE1 fields, either alone or together.
Skip unreadable fields, transformed frames, unsynchronised tags and tags
over 4 MiB. Inspect at most 1024 frames and 16 KiB per text field.
No filename fallback. Missing both fields skips the screen.

From first playback, show up to five seconds of media time, reserving
at least five seconds before the earliest vocal onset across all lanes
(or a longer configured count-in lead). Skip windows shorter than two
seconds. Fade over the last 400 ms unless reduced motion is enabled.
Pause, seek and restart use the same media position as the underlying
lyrics. The loaded, unplayed song never shows the card.

### Visual check

Start the [Player target](../../CONTRIBUTING.md#local-previews) and use desktop Chrome.

1. Open http://127.0.0.1:8000/packages/player/example.html and select
   **Load opening sample**. Expect Ready, River Lights and Blue Sky in the status line and paused controls without a title card.
2. Play. Expect Title visible in the status line and centered River Lights above smaller Blue Sky on a dark
   gradient. Pause at one second. The card must hold.
3. Resume. Expect a fade from 2.6 to 3 seconds (instant cut with reduced
   motion), then the countdown and Eight on the eighth click.
4. Seek to one second. Expect the card again. Uncheck the setting,
   reload the sample via the button and play. Expect no card.

Pass only if every transition matches and both lines are legible.
