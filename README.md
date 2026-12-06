# Night Aurora: a free animated "Starting soon" screen for OBS

One HTML file. A WebGL shader draws a slow aurora over a starry night sky,
and the title, subtitle and accent colour come from the URL. It loops
seamlessly (every 12 seconds by default), has no dependencies and loads nothing
from the network, so you can add it to OBS Studio or Streamlabs Desktop as a
browser source and forget about it.

![Night Aurora starting-soon screen, 1920x1080 frame](docs/preview.png)

**Live demo:** https://mlaass.github.io/obs-shader-starting-soon/?title=Starting%20soon

## Add it to OBS Studio

**Option A, hosted (easiest, lets you change the text):**

1. In your scene, click **+** under Sources and pick **Browser**.
2. Leave **Local file** unchecked. Paste this as the URL, with your own text:
   `https://mlaass.github.io/obs-shader-starting-soon/?title=Starting%20soon&sub=Back%20in%20five`
3. Set **Width** 1920 and **Height** 1080 (or your canvas size), then OK.

**Option B, offline:**

1. Download `index.html` (or clone this repo).
2. Add a **Browser** source, tick **Local file** and pick `index.html`.
   OBS ignores URL parameters in Local file mode, so to change the text, edit the
   two defaults near the bottom of the file (`'Starting soon'` and the line after it).

Streamlabs Desktop works the same way: add a **Browser Source** and use either option.

Tip: tick **Shutdown source when not visible** so the shader only uses your GPU
while the scene is on screen. It is light anyway: one full-screen fragment shader.

## URL parameters

| Parameter | What it does | Default |
|---|---|---|
| `title` | the big line | `Starting soon` |
| `sub` | the small line under it | `Grab a drink. We'll be live in a moment.` |
| `accent` | hex colour without `#`, used for the aurora and the small bar | `7ee0b5` |
| `period` | loop length in seconds | `12` |
| `t` | freeze at this second (for screenshots) | off |

Spaces in the URL are `%20`. An empty value (`sub=`) hides that line. Example with a warmer aurora:
`?title=Be%20right%20back&sub=&accent=ffb27e`

## How the seamless loop works

Most procedural animations feed the clock straight into a noise function, so they
never repeat and you can't cut them into a clean loop. Here the shader never sees
raw time. It gets a phase from 0 to 1 and walks a circle through noise space:

```glsl
float ang = TAU * u_phase;              // 0..2π over one period
vec2 loopA = vec2(cos(ang), sin(ang));  // back to the start after one turn
float bend = fbm(vec2(uv.x * 2.2, 0.0) + loopA * 0.55);
```

Because `cos` and `sin` return to the same point after one turn, the frame at
`t = 0` and the frame at `t = period` are identical (checked: the two PNGs are
byte-for-byte equal). The star twinkle and the film grain use the same phase, so
nothing jumps at the seam. That also means you can capture exactly one period
frame by frame (`window.drawAt(seconds)` is exposed for that) and encode it as a
looping video.

## Want the full set?

This screen is a free sample in the spirit of a paid pack we make,
**[Lo-fi Dusk](https://www.etsy.com/listing/4633366122/animated-stream-overlay-pack-lo-fi-dusk?utm_source=github-own&utm_medium=content&utm_campaign=010-etsy-shader-overlays)**
(Lotus Cascade on Etsy): starting soon, be right back and ending screens, a webcam
frame and a follower alert you trigger yourself, as transparent WebM files plus
browser-source versions. The sample above is a different scene, not a piece cut
out of the pack, and it stays free.

## Licence and credits

MIT, see [LICENSE](LICENSE). Use it on stream, change it, ship it in your own
packs. Parts of the code were written with AI assistance and then checked and
tested by hand; the animation itself is a procedural shader, not AI-generated images.
