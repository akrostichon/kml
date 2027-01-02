# Local MP3 sync smoke test

Start the [Demo target](../../CONTRIBUTING.md#local-previews).

Open [the demo](http://127.0.0.1:8000/apps/demo/) in a foreground tab with wired audio. Only the two bundled fixtures are loaded as song data. The MP3 is buffered in full for seeking on servers without range support. The XML reader accepts a tiny prototype with explicit millisecond bounds. The [0.1 examples](../../spec/0.1/README.md) use the versioned grammar and cannot be loaded by this prototype.

1. Wait for Ready. Playback should remain paused at 0 ms with a dash. Press Play. At 1× each click should coincide with a new number from One through Eight. Compare the first and last clicks. Expect a dash again at 9000 ms.
2. Pause during Two. The number and time should hold. Seek to 7.2 s, then 2.2 s while paused. Expect Seven and Two immediately. Resume and check the next click at 3 s.
3. Press Restart during playback. Expect a dash followed by One at 1 s. Repeat at 0.75× and 1.25×. Change speed mid-cue and check that transitions still occur at whole media seconds.
4. At 1×, press Restart and immediately block the main thread in the browser console with `{ const end = performance.now() + 2300; while (performance.now() < end) {} }`. When frames resume, expect the number for the displayed media time without replaying missed numbers.
5. The local blob avoids network stalls. Run `node --test apps/demo/sync.test.mjs` to simulate buffering. It checks that waiting cancels the frame, playing resumes sampling and disposal removes callbacks. It also checks skipped frames, overlapping intervals, millisecond boundaries and jumps to an hour.

## Fixture origin

Codex created [the English count](clicks.kara.xml) and [the synthetic clicks](clicks.mp3) for KaraXML issue #3 under [CC0 1.0](../../LICENSES/CC0-1.0.txt). No recordings were sampled. To regenerate the ten-second mono clip in an empty directory, optionally use FFmpeg with MP3 encoding support. FFmpeg is only needed for regeneration.

```sh
ffmpeg -f lavfi -i "aevalsrc=if(between(t\,1\,8.02)\,if(lt(mod(t\,1)\,0.02)\,0.35*sin(2*PI*880*t)*exp(-200*mod(t\,1))\,0)\,0):s=44100:d=10" -b:a 64k clicks.mp3
ffmpeg -i clicks.mp3 -af silencedetect=n=-30dB:d=0.1 -f null -
```

Expect eight silence endings near seconds 1 through 8 plus the end of the file.

For a 100-cue diagnostic and a separate listening check, follow the [sync playbook](../../docs/playbooks/check-sync.md).
