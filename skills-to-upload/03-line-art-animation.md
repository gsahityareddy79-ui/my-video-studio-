# JDhruv14/line-art-animation

---
## README.md
```
# line-art-animation

An agent plugin and a small TypeScript library for animated line-art components:
ink-on-paper figures that walk, ride and react, in scenes that run from day to night.
Everything is drawn live in SVG, so it stays sharp at any size and responds to the
pointer.

![A Japanese street drawn in line art, going from late afternoon to night](media/village.gif)

| Day | Night |
|---|---|
| ![The village at midday](media/day.png) | ![The village at night with lit windows](media/night.png) |

## What's in the repo

| | |
|---|---|
| `skills/line-art-animation/`, `references/` | The skill: workflow, the rules that make the style work, and guides for style, motion, scenes, verification, matching a reference clip and rendering video. |
| `lib/` | Four dependency-free TypeScript modules: drawing primitives (`ink.ts`), a walk/run solver (`gait.ts`), springs, pendulums and wind (`motion.ts`), and a time-of-day palette (`daynight.ts`). |
| `examples/walker/` | One figure in about 150 lines: a man with a briefcase walks across the card; click him and he tips his hat. |
| `examples/village/` | A full scene: a street of machiya, a tea house and a bath house by a canal, villagers on schedules, a cat, birds, a boatman, lit windows and reflections, about a dozen interactions. |
| `scripts/` | Deterministic frame capture for video, and tools for measuring a reference clip. |
| `mcp/server.mjs` | Local MCP server for browsing and reading the bundled kit. |

## Install the plugin

Clone this repository, or download it for clients other than Cursor. Run the
commands below from the repository root, or replace `"$PWD"` with its absolute
path. Node 22.18 or newer must be on the agent client's PATH. The skill and MCP
server work without `npm install`.

| Client | Local installation |
|---|---|
| Codex | Run `codex plugin marketplace add "$PWD"` and then `codex plugin add line-art-animation@line-art-animation-kit`. In the ChatGPT desktop app, install from **Line-Art Animation Kit** in the Plugins Directory. |
| Claude Code | Run `claude plugin marketplace add "$PWD"` and then `claude plugin install line-art-animation@line-art-animation-kit`. For a one-session preview, use `claude --plugin-dir "$PWD"`. |
| GitHub Copilot CLI | Run `copilot plugin marketplace add "$PWD"` and then `copilot plugin install line-art-animation@line-art-animation-kit`. |
| VS Code | Open **Chat: Install Plugin from Source** and select the checkout folder. For live development, add its absolute path with value `true` to `chat.pluginLocations` in Settings JSON. |
| Cursor | Use the Cursor-native copy below, then reload Cursor and open **Customize**. Local plugin imports must be enabled. |
| Gemini CLI | Run `gemini extensions install "$PWD"` and restart Gemini CLI. |

Cursor uses its own MCP path variables. Run the following from a Git clone of
this repository. The archive omits the portable manifests so Cursor loads its
native configuration.

```sh
cursor_plugin="$HOME/.cursor/plugins/local/line-art-animation"
mkdir -p "$HOME/.cursor/plugins/local"
mkdir "$cursor_plugin" &&
  git archive HEAD -- . ':(exclude,top)plugin.json' ':(exclude,top)mcp.json' |
  tar -xf - -C "$cursor_plugin"
```

Start a new session and ask for an animation, for example:

- “Make a line-art animation of a bakery at dawn with a baker carrying trays.”
- “Turn this clip into a looping line-art component that matches its walk.”
- “Add a day-night cycle and render a 30-second 1080p video.”

The plugin provides the `line-art-animation` skill. Its local MCP server exposes
`list_kit_files` and `read_kit_file` for reading the guides, library, scripts, and
examples. It uses stdio and does not require credentials or a network connection.
Run builds, capture, and clip analysis in a writable project or checkout. The
example preview needs npm dependencies, capture needs Chrome or Chromium, and
video encoding and clip analysis need FFmpeg.

For a client without plugin support, install the full checkout under its skills
directory, such as `~/.claude/skills/line-art-animation`. The root `SKILL.md`
loads the same workflow. For clients that register MCP servers separately, use
command `node` with the absolute path to `mcp/server.mjs` as its only argument.

Check the server from a checkout with `node --test mcp/server.test.mjs`.

## Run the examples

Requires Node 22.18 or newer.

```sh
npm install
npm run dev        # http://localhost:5173
```

In the village, drag the sun or moon across the sky to change the time, move the pointer
to make wind, and click people, windows, lanterns, the wind chime, the cat, the birds or
the water. URL flags: `?start=0.9` sets the starting time (0 is midnight, 0.5 noon),
`?tau=0.5` pins it, `?day=30` makes a full day last 30 seconds, `?debug` steps time by hand.

```sh
npm run typecheck  # strict for lib/ and the walker
npm run build
```

## The library in brief

![The walker example: a man with a briefcase and a red scarf walking past a lamp post](media/walker.gif)

Figures are drawn in their own space, about 95 units tall with feet on y = 120, and placed
into a scene with a transform. Limbs are two open pen strokes around a curve through the
joints, which is most of what makes the drawing read as hand-inked.

A complete program that draws a pair of legs walking across the page (the walker
example adds the body, arms, clothes and the click reaction):

```ts
import { el, limb, shoe, place, inkDefs, run } from './lib/ink.ts';
import { gait } from './lib/gait.ts';

const svg = el('svg', { viewBox: '0 0 480 240' });
document.body.append(svg);
const fig = el('g', { filter: inkDefs(svg).filter }, svg);
const legs = [limb(fig, 4.2), limb(fig, 4.2)];
const shoes = [el('path', {}, fig), el('path', {}, fig)];

const walk = gait({ kind: 'walk' });
let phase = 0, x = 60;
run((t, dt) => {
  phase += dt / walk.period;
  x += walk.speed * 1.25 * dt;           // move at the gait's speed and the feet stay planted
  place(fig, x % 520 - 20, 196, 1, 1.25);
  const p = walk.pose(phase);
  p.feet.forEach((foot, i) => {
    legs[i].draw([p.hip, foot.knee, foot.ankle]);
    shoe(shoes[i], foot.ankle, foot.pitch);
  });
});
```

`gait()` solves the legs rather than animating them: the planted foot slides back at
exactly the travel speed, the swing follows a minimum-jerk path, the heel peels off the
toe before each step, and hip height comes from what the planted legs can reach, so the
body rises over each step and dips when both feet are down. Clothes are then drawn
around the knees and ankles, so a coat or kimono opens and closes with the stride.

`palette(τ)` gives sky, paper and ink colours for any time of day. Ink is `currentColor`
and paper fills carry a `pp` class, so `applyPalette()` can turn the whole drawing into
pale ink on indigo at night while windows and lanterns glow.

## Render a video

```sh
npm run dev
node scripts/capture.ts "http://localhost:5173/examples/village/?debug&capture&day=30&start=0.3" \
  captures/village 900 30 1920 1080
ffmpeg -framerate 30 -i captures/village/f%04d.png -c:v libx264 -preset slow -crf 15 \
  -pix_fmt yuv420p -movflags +faststart -tune animation village.mp4
```

The capture script drives headless Chrome over the DevTools protocol, with no npm
dependencies, and advances the scene by exactly one frame between screenshots, so the
result doesn't depend on machine speed. It finds a local Chrome or Chromium, or uses
`$CHROME`. The video encoding step uses FFmpeg.

## Match a reference clip

```sh
node scripts/clip.ts period clip.mp4 X Y W H          # loop length of a region
node scripts/clip.ts blobs clip.mp4 X Y W H Y0 Y1     # dark blobs per frame, e.g. feet
scripts/frames.sh clip.mp4 X Y W H out/               # frames with a measuring grid
```

`references/matching.md` covers the rest: why to resample by time (most social clips
are variable-frame-rate), reading poses off the grid, and an overlay mode for checking
your drawing against the clip.

## License

MIT

```

---
## lib/daynight.ts
```
// daynight.ts — time-of-day palette for line-art scenes.
// τ ∈ [0,1): 0 midnight · 0.25 dawn · 0.5 noon · 0.75 dusk.
//
// Day is dark ink on warm paper. Night inverts it: pale ink on indigo paper, with
// warm light from windows and lanterns. The ink flips while the paper is mid-dark,
// so the low-contrast moment lasts about a second of a three-minute day.

export type RGB = [number, number, number];
type Ramp = Array<[pos: number, hex: string]>;

export const toRGB = (h: string): RGB => [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16)) as RGB;
export const rgb = (c: RGB): string => `rgb(${c.map((v) => Math.round(v)).join(',')})`;
export const mix = (a: RGB, b: RGB, t: number): RGB => a.map((v, i) => v + (b[i] - v) * t) as RGB;
const lum = (c: RGB) => (0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]) / 255;
const smooth = (e0: number, e1: number, x: number) => { const t = Math.max(0, Math.min(1, (x - e0) / (e1 - e0))); return t * t * (3 - 2 * t); };

/** Sample a cyclic colour ramp at u ∈ [0,1). */
export function ramp(keys: Ramp, u: number): RGB {
  u = ((u % 1) + 1) % 1;
  const n = keys.length;
  let i = n - 1;
  for (let j = 0; j < n; j++) if (keys[j][0] <= u) i = j;
  const [p0, c0] = keys[i], [p1, c1] = keys[(i + 1) % n];
  const span = (i + 1 < n ? p1 : p1 + 1) - p0;
  let x = u - p0; if (x < 0) x += 1;
  return mix(toRGB(c0), toRGB(c1), smooth(0, 1, x / span));
}

export const SKY_TOP: Ramp = [[0, '#0d1222'], [0.19, '#131a30'], [0.235, '#3d4066'], [0.27, '#cfd8e2'], [0.33, '#f3f2ee'], [0.5, '#f6f5f1'], [0.68, '#f3eee4'], [0.735, '#e3c6a6'], [0.762, '#5a5279'], [0.8, '#1b2140'], [0.86, '#0d1222']];
export const SKY_BOTTOM: Ramp = [[0, '#1a2240'], [0.19, '#283050'], [0.235, '#d49884'], [0.27, '#f3d0b3'], [0.33, '#faf6ee'], [0.5, '#fcfbf7'], [0.68, '#f9efdc'], [0.735, '#f0a379'], [0.762, '#d47f68'], [0.8, '#383a60'], [0.86, '#1a2240']];
export const PAPERS: Ramp = [[0, '#1a2036'], [0.19, '#1f263e'], [0.235, '#4a4561'], [0.27, '#ede4d8'], [0.33, '#fbf8f1'], [0.5, '#fdfcf8'], [0.68, '#faf4e8'], [0.735, '#f0dbc4'], [0.756, '#5d5571'], [0.8, '#262c48'], [0.86, '#1a2036']];
const INK_DARK = toRGB('#1c1c1c'), INK_LIGHT = toRGB('#efe6cf');

export interface Palette {
  top: RGB; bottom: RGB; paper: RGB; ink: RGB;
  /** 0 day ink … 1 night ink — use to darken flat colours at night. */
  inkT: number;
  /** 0 bright day … 1 dark. Give each light its own threshold so they come on one by one. */
  lamp: number;
  /** Stars, moon glow, fireflies. */
  night: number;
  /** Warm horizon light around dawn and dusk. */
  sunset: number;
}

export function palette(tau: number): Palette {
  const top = ramp(SKY_TOP, tau), bottom = ramp(SKY_BOTTOM, tau), paper = ramp(PAPERS, tau);
  const L = lum(paper);
  const inkT = smooth(0.56, 0.36, L);
  return {
    top, bottom, paper, inkT,
    ink: mix(INK_DARK, INK_LIGHT, inkT),
    lamp: smooth(0.78, 0.4, L),
    night: smooth(0.42, 0.1, lum(top)),
    sunset: Math.max(smooth(0.67, 0.735, tau) * smooth(0.79, 0.745, tau), smooth(0.215, 0.245, tau) * smooth(0.3, 0.26, tau)),
  };
}

/** Apply a palette to an <svg> drawn with ink.ts (needs `.pp { fill: var(--paper) }` in CSS). */
export function applyPalette(svg: SVGSVGElement, P: Palette): void {
  svg.style.color = rgb(P.ink);
  svg.style.setProperty('--paper', rgb(P.paper));
}

/** Darken a flat colour (clothes, props) toward night so it sits in the inverted palette. */
export const nightTint = (colour: string, P: Palette, amount = 0.55): string =>
  rgb(mix(toRGB(colour), mix(toRGB(colour), [12, 16, 30], 0.6), P.inkT * amount));

```

---
## lib/gait.ts
```
// gait.ts — walk and run solvers for a figure drawn in ink.ts figure space
// (feet on y = 120, facing +x, hip above x = 40).
//
// A believable gait comes from four rules, all built in here:
//  1. The planted foot slides back at exactly the travel speed (`speed`), so it
//     stays still on the ground while the figure moves by `speed`.
//  2. The swinging foot follows a minimum-jerk path: low for walking, with a heel
//     kick for running.
//  3. The heel peels off before the swing: the foot pivots on its toe.
//  4. Hip height comes from what the planted legs can reach, so a walker rises over
//     each step and dips when both feet are down. A runner compresses over the
//     planted foot and is highest in flight. No sine bobbing.
//
//   const walk = gait({ kind: 'walk' });
//   phase += dt / walk.period;  x += dir * walk.speed * scale * dt;
//   const p = walk.pose(phase);  // hip, feet[0..1] { ankle, knee, pitch, stance }, front, bob

import type { Vec } from './ink.ts';

export type GaitKind = 'walk' | 'shuffle' | 'run';

export interface GaitOptions {
  kind?: GaitKind;
  /** Seconds for one full left+right cycle. */
  period?: number;
  /** Fraction of the cycle each foot is planted (walk ≈ 0.6, run ≈ 0.35). */
  duty?: number;
  /** Distance a planted foot travels under the body, figure units. */
  stride?: number;
  /** Peak foot lift during the swing. */
  lift?: number;
  /** Degrees the foot pitches toe-down as the heel peels off. */
  heelOff?: number;
  /** Runners: how far the heel kicks back before the foot comes through. 0 for walks. */
  heelKick?: number;
  thigh?: number;
  shin?: number;
  /** Ankle height when the foot is flat: ground − 1.6 for shoes, ground − 4 for geta or clogs. */
  ankleY?: number;
  ground?: number;
  /** Ankle-to-toe distance; the foot pivots on the toe at heel-off. */
  toe?: number;
}

export interface Foot { ankle: Vec; knee: Vec; pitch: number; stance: boolean }
export interface Pose { hip: Vec; feet: [Foot, Foot]; front: 0 | 1; bob: number }
export interface Gait extends Required<GaitOptions> {
  /** Figure units per second. Multiply by the figure's scale for scene speed. */
  speed: number;
  /** phase in cycles; go ∈ [0,1] blends both feet to a standstill (for stopping to bow, wave …). */
  pose(phase: number, go?: number): Pose;
}

const clamp = (x: number, a: number, b: number) => Math.max(a, Math.min(b, x));
const smooth = (e0: number, e1: number, x: number) => { const t = clamp((x - e0) / (e1 - e0), 0, 1); return t * t * (3 - 2 * t); };
const minJerk = (s: number) => s * s * s * (10 - 15 * s + 6 * s * s);

function knee(hip: Vec, ankle: Vec, l1: number, l2: number): Vec {
  const dx = ankle[0] - hip[0], dy = ankle[1] - hip[1];
  const d = Math.min(Math.hypot(dx, dy), l1 + l2 - 0.01);
  const th = Math.atan2(dy, dx);
  const al = Math.acos(clamp((l1 * l1 + d * d - l2 * l2) / (2 * l1 * d), -1, 1));
  const c1: Vec = [hip[0] + l1 * Math.cos(th - al), hip[1] + l1 * Math.sin(th - al)];
  const c2: Vec = [hip[0] + l1 * Math.cos(th + al), hip[1] + l1 * Math.sin(th + al)];
  return c1[0] > c2[0] ? c1 : c2; // knees bend forward
}

export const GAIT_PRESETS: Record<GaitKind, Required<Omit<GaitOptions, 'kind'>>> = {
  // natural adult walk, ~2 steps/s
  walk: { period: 1.0, duty: 0.62, stride: 24, lift: 3.4, heelOff: 15, heelKick: 0, thigh: 23, shin: 23, ankleY: 118.4, ground: 120, toe: 4.2 },
  // kimono, tight skirt, geta: shorter stride, very low lift
  shuffle: { period: 0.9, duty: 0.64, stride: 18, lift: 2.4, heelOff: 12, heelKick: 0, thigh: 23, shin: 23, ankleY: 116, ground: 120, toe: 4.2 },
  // child's or adult's run: short ground contact, flight phase, heel kick
  run: { period: 0.5, duty: 0.36, stride: 16, lift: 12, heelOff: 10, heelKick: 3.5, thigh: 13, shin: 13, ankleY: 118, ground: 120, toe: 3 },
};

export function gait(opts: GaitOptions = {}): Gait {
  const kind = opts.kind ?? 'walk';
  const o = { ...GAIT_PRESETS[kind], ...opts, kind };
  const { period, duty, stride: S, lift, heelOff, heelKick, thigh, shin, ankleY, ground, toe } = o;
  const reach = (thigh + shin) * 0.983; // a planted leg is nearly, not perfectly, straight
  const restHip = ankleY - reach;
  const speed = S / (duty * period);

  const foot = (u: number): Omit<Foot, 'knee'> => {
    u = ((u % 1) + 1) % 1;
    if (u < duty) {
      const x = 40 + S / 2 - (S * u) / duty;
      const peel = smooth(duty - 0.14, duty, u);
      const th = (heelOff * peel * Math.PI) / 180;
      const px = x + toe, py = ground, ox = -toe, oy = ankleY - ground; // pivot on the toe, on the ground
      return { ankle: [px + ox * Math.cos(th) - oy * Math.sin(th), py + ox * Math.sin(th) + oy * Math.cos(th)], pitch: heelOff * peel, stance: true };
    }
    const s = (u - duty) / (1 - duty);
    const x = 40 - S / 2 + S * minJerk(s) - heelKick * Math.sin(Math.PI * Math.min(1, s * 1.6));
    const y = ankleY - lift * Math.pow(Math.sin(Math.PI * Math.pow(s, heelKick ? 0.7 : 1)), 1.2);
    return { ankle: [x, y], pitch: heelOff * Math.pow(1 - smooth(0, 0.55, s), 1.4), stance: false };
  };

  return {
    ...o,
    speed,
    pose(phase, go = 1) {
      const raw = [foot(phase), foot(phase + 0.5)];
      if (go < 1) raw.forEach((fo, i) => {
        const rest = 40 + (i ? -2 : 2);
        fo.ankle = [rest + (fo.ankle[0] - rest) * go, ankleY + (fo.ankle[1] - ankleY) * go];
        fo.pitch *= go; fo.stance = true;
      });
      let hipY = restHip;
      const half = (((phase % 0.5) + 0.5) % 0.5);
      if (heelKick && go >= 1) {
        // run: compress over the planted foot, highest mid-flight
        hipY = half < duty ? restHip + 1.4 * Math.sin((Math.PI * half) / duty) : restHip - 2.6 * Math.sin((Math.PI * (half - duty)) / (0.5 - duty));
      } else {
        // walk: lowest at double support, highest as the legs pass
        for (const fo of raw) if (fo.stance) {
          const dx = fo.ankle[0] - 40;
          hipY = Math.max(hipY, fo.ankle[1] - Math.sqrt(Math.max(1, reach * reach - dx * dx)));
        }
      }
      const hip: Vec = [40, hipY];
      const feet = raw.map((fo) => ({ ...fo, knee: knee(hip, fo.ankle, thigh, shin) })) as [Foot, Foot];
      const front: 0 | 1 = feet[0].ankle[0] >= feet[1].ankle[0] ? 0 : 1;
      return { hip, feet, front, bob: hipY - restHip };
    },
  };
}

```

---
## lib/ink.ts
```
// ink.ts — pen, paper and the drawing primitives every line-art figure shares.
//
// Conventions
//  - Draw each figure in its own space: ~95 units tall, feet on y = 120, facing +x,
//    standing on x = 40. Place it in a scene with `place()`.
//  - Ink is `currentColor`; paper fills get class "pp". Set `color` and `--paper`
//    on the <svg> (with `.pp { fill: var(--paper) }` in CSS) to retint everything,
//    e.g. pale ink on indigo paper at night.
//  - Create nodes once, then update `d`/attributes each frame. Nothing here allocates DOM per frame.

/** A point produced by the library. */
export type Vec = [number, number];
/** Any point you pass in: a tuple or a plain [x, y] array. */
export type Pt = readonly number[];
export type Attrs = Record<string, string | number>;

export const NS = 'http://www.w3.org/2000/svg';
export const INK = 'currentColor';
export const PAPER = '#fdfdfc';
export const INK_DAY = '#1c1c1c';
/** Pen width in figure units: ≈1.4 % of a 95-unit figure. */
export const PEN = 1.35;

export function el<K extends keyof SVGElementTagNameMap>(tag: K, attrs: Attrs = {}, parent?: Element | null): SVGElementTagNameMap[K] {
  const n = document.createElementNS(NS, tag);
  for (const k in attrs) n.setAttribute(k, String(attrs[k]));
  if (attrs.fill === PAPER) n.classList.add('pp');
  if (parent) parent.appendChild(n);
  return n;
}
export const f = (n: number): string => n.toFixed(2);
export const pt = (p: readonly number[]): string => `${f(p[0])} ${f(p[1])}`;

/** Open pen stroke. */
export const pen = (parent: Element, w = PEN): SVGPathElement =>
  el('path', { fill: 'none', stroke: INK, 'stroke-width': w, 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, parent);

/** Closed outline filled with paper — hides what is behind it (coats, heads, walls, roofs). */
export const shape = (parent: Element, w = PEN): SVGPathElement =>
  el('path', { fill: PAPER, stroke: INK, 'stroke-width': w, 'stroke-linejoin': 'round', 'stroke-linecap': 'round' }, parent);

/** Solid ink: shoes, hair, feet, small dark details. */
export const blot = (parent: Element): SVGPathElement => el('path', { fill: INK }, parent);

/** Closed outline with a flat colour fill (clothes, props). Re-set `fill` per frame if it should darken at night. */
export const paint = (parent: Element, colour: string, w = PEN): SVGPathElement =>
  el('path', { fill: colour, stroke: INK, 'stroke-width': w, 'stroke-linejoin': 'round', 'stroke-linecap': 'round' }, parent);

export interface Limb {
  g: SVGGElement;
  /** joints: [start, end] or [start, bend, end]. endGap: how far each pen line stops short at the far end. */
  draw(joints: readonly Pt[], endGap?: readonly [number, number]): void;
}

/**
 * A limb drawn as two separate pen lines either side of a soft curve through the
 * joints, open at the ends, paper between them. This open double stroke is the
 * single most recognisable trait of the style — never draw limbs as closed tubes.
 */
export function limb(parent: Element, width: number, w = PEN): Limb {
  const g = el('g', {}, parent);
  const fill = el('path', { fill: PAPER }, g);
  const a = pen(g, w), b = pen(g, w);
  const half = (width - w) / 2;
  return {
    g,
    draw(joints, endGap = [0.4, 0.9]) {
      const s = joints[0], e = joints[joints.length - 1];
      let c: Vec = [(s[0] + e[0]) / 2, (s[1] + e[1]) / 2];
      if (joints.length === 3) { const m = joints[1]; c = [m[0] + 0.55 * (m[0] - c[0]), m[1] + 0.55 * (m[1] - c[1])]; }
      const P: Vec[] = [];
      for (let i = 0; i <= 16; i++) {
        const t = i / 16, u = 1 - t;
        P.push([u * u * s[0] + 2 * u * t * c[0] + t * t * e[0], u * u * s[1] + 2 * u * t * c[1] + t * t * e[1]]);
      }
      const side = (sgn: number): Vec[] => P.map((p, i) => {
        const q = P[Math.min(P.length - 1, i + 1)], o = P[Math.max(0, i - 1)];
        const dx = q[0] - o[0], dy = q[1] - o[1], l = Math.hypot(dx, dy) || 1;
        return [p[0] - (dy / l) * half * sgn, p[1] + (dx / l) * half * sgn];
      });
      const L = side(1), R = side(-1);
      fill.setAttribute('d', 'M' + L.map(pt).join('L') + 'L' + R.slice().reverse().map(pt).join('L') + 'Z');
      const cut = (arr: Vec[], gap: number) => arr.slice(0, arr.length - Math.round(gap * 2));
      a.setAttribute('d', 'M' + cut(L, endGap[0]).map(pt).join('L'));
      b.setAttribute('d', 'M' + cut(R, endGap[1]).map(pt).join('L'));
    },
  };
}

/** Give a limb a solid fill (black trousers, sleeves). Drops the paper class so CSS can't override it. */
export function solid(l: Limb, colour = INK): Limb {
  const n = l.g.querySelector('path');
  if (n) { n.classList.remove('pp'); n.setAttribute('fill', colour); }
  return l;
}

/** Two-bone IK. bend = +1 puts the middle joint toward +x (knees), -1 toward -x. */
export function joint(a: Pt, b: Pt, l1: number, l2: number, bend: 1 | -1 = 1): Vec {
  const dx = b[0] - a[0], dy = b[1] - a[1];
  const d = Math.min(Math.hypot(dx, dy), l1 + l2 - 0.01);
  const th = Math.atan2(dy, dx);
  const al = Math.acos(Math.max(-1, Math.min(1, (l1 * l1 + d * d - l2 * l2) / (2 * l1 * d))));
  const c1: Vec = [a[0] + l1 * Math.cos(th - al), a[1] + l1 * Math.sin(th - al)];
  const c2: Vec = [a[0] + l1 * Math.cos(th + al), a[1] + l1 * Math.sin(th + al)];
  return (c1[0] - c2[0]) * bend > 0 ? c1 : c2;
}

/** Point `len` away at `deg` from straight down (forward = positive). */
export const hang = (from: Pt, len: number, deg: number): Vec => {
  const r = (deg * Math.PI) / 180;
  return [from[0] + len * Math.sin(r), from[1] + len * Math.cos(r)];
};

/** Periodic Catmull-Rom through [time, value] keys — the place for keyed or measured poses. */
export function curve(keys: readonly Pt[], period: number): (x: number) => number {
  return (x) => {
    x = ((x % period) + period) % period;
    const n = keys.length;
    let i = n - 1;
    for (let j = 0; j < n; j++) if (keys[j][0] <= x) i = j;
    const k = (j: number): Vec => { const w = Math.floor(j / n); const e = keys[((j % n) + n) % n]; return [e[0] + w * period, e[1]]; };
    const p0 = k(i - 1), p1 = k(i), p2 = k(i + 1), p3 = k(i + 2);
    const span = p2[0] - p1[0];
    const u = (x - p1[0]) / span;
    const m1 = ((p2[1] - p0[1]) / (p2[0] - p0[0])) * span;
    const m2 = ((p3[1] - p1[1]) / (p3[0] - p1[0])) * span;
    const u2 = u * u, u3 = u2 * u;
    return (2 * u3 - 3 * u2 + 1) * p1[1] + (u3 - 2 * u2 + u) * m1 + (-2 * u3 + 3 * u2) * p2[1] + (u3 - u2) * m2;
  };
}

/** Shoe: a fat ink wedge at the ankle, pitched by `toe` degrees (toe down positive). */
export function shoe(node: SVGPathElement, ankle: Pt, toe = 0): void {
  const r = (toe * Math.PI) / 180, c = Math.cos(r), s = Math.sin(r);
  const S = (x: number, y: number): Vec => [ankle[0] + x * c - y * s, ankle[1] + x * s + y * c];
  node.setAttribute('d', `M${pt(S(-1.6, -0.6))} L${pt(S(4.6, -0.2))} Q${pt(S(6.6, 0.4))} ${pt(S(5.6, 1.6))} L${pt(S(-1.4, 1.5))} Q${pt(S(-2.2, 0.5))} ${pt(S(-1.6, -0.6))}Z`);
}

/** Place a figure group: its local (40, 120) lands on scene (x, y); dir ±1 mirrors it; s scales it. */
export const place = (g: SVGGElement, x: number, y: number, dir: 1 | -1 = 1, s = 0.5): void =>
  g.setAttribute('transform', `translate(${f(x)} ${f(y)}) scale(${f(dir * s)} ${f(s)}) translate(-40 -120)`);

/** Scene coordinates of a figure-local point (for glows or effects drawn outside the figure). */
export const toScene = (x: number, y: number, dir: 1 | -1, lx: number, ly: number, s = 0.5): Vec => [x + dir * s * (lx - 40), y + s * (ly - 120)];

export interface InkDefs { defs: SVGDefsElement; filter: string; stripes: string }

/** Wobble filter (so lines read as ink, not vector) and a stripe hatch for striped clothes. */
export function inkDefs(svg: SVGSVGElement, id = 'ink'): InkDefs {
  if (!svg.style.color) svg.style.color = INK_DAY;
  const defs = el('defs', {}, svg);
  const flt = el('filter', { id: `${id}-edge`, x: '-2%', y: '-2%', width: '104%', height: '104%' }, defs);
  el('feTurbulence', { type: 'fractalNoise', baseFrequency: '0.6', numOctaves: 1, seed: 7, result: 'n' }, flt);
  el('feDisplacementMap', { in: 'SourceGraphic', in2: 'n', scale: 0.45, xChannelSelector: 'R', yChannelSelector: 'G', result: 'd' }, flt);
  el('feGaussianBlur', { in: 'd', stdDeviation: 0.12 }, flt);
  const stripes = el('pattern', { id: `${id}-stripes`, width: 4, height: 2.2, patternUnits: 'userSpaceOnUse', patternTransform: 'rotate(-12)' }, defs);
  el('rect', { width: 4, height: 2.2, fill: PAPER }, stripes);
  el('rect', { width: 4, height: 1.0, fill: INK }, stripes);
  return { defs, filter: `url(#${id}-edge)`, stripes: `url(#${id}-stripes)` };
}

declare global { interface Window { __step?: (seconds?: number) => number } }

/**
 * Animation loop calling draw(t, dt) with t and dt in seconds.
 *  ?t=1.25  freeze at a time (check a pose)
 *  ?debug   no rAF; exposes window.__step(seconds) to advance in exact 1/60 s steps —
 *           for headless checks and frame capture (background tabs throttle rAF)
 */
export function run(draw: (t: number, dt: number) => void): () => void {
  const q = new URLSearchParams(location.search);
  if (q.has('debug')) {
    let t = 0;
    draw(t, 1 / 60);
    window.__step = (s = 1) => { for (let i = 0, n = Math.round(s * 60); i < n; i++) draw((t += 1 / 60), 1 / 60); return t; };
    return () => {};
  }
  const frozen = q.has('t') ? Number(q.get('t')) : null;
  const still = frozen !== null || matchMedia('(prefers-reduced-motion: reduce)').matches;
  const t0 = performance.now();
  let id = 0, prev = 0;
  const tick = (now: number) => {
    const t = frozen ?? (now - t0) / 1000;
    draw(t, Math.min(0.05, t - prev)); prev = t;
    if (!still) id = requestAnimationFrame(tick);
  };
  id = requestAnimationFrame(tick);
  return () => cancelAnimationFrame(id);
}

```

---
## lib/motion.ts
```
// motion.ts — the small physics that make things feel alive without looking procedural.

export const clamp = (x: number, a: number, b: number): number => Math.max(a, Math.min(b, x));
export const lerp = (a: number, b: number, t: number): number => a + (b - a) * t;
export const smooth = (e0: number, e1: number, x: number): number => { const t = clamp((x - e0) / (e1 - e0), 0, 1); return t * t * (3 - 2 * t); };
export const ease = (t: number): number => smooth(0, 1, t);
export const minJerk = (s: number): number => s * s * s * (10 - 15 * s + 6 * s * s);
export const rnd = (a: number, b: number): number => a + Math.random() * (b - a);

/** Seeded random for static drawing, so a scene looks the same on every load. */
export function seeded(seed = 11): (a?: number, b?: number) => number {
  let s = seed;
  return (a = 0, b = 1) => { s = (s * 16807) % 2147483647; return a + ((s - 1) / 2147483646) * (b - a); };
}

/** Layered sines: organic drift for idle motion that doesn't read as a loop. */
export const wobble = (t: number, k = 1): number => Math.sin(t * 1.3 * k) * 0.6 + Math.sin(t * 2.7 * k + 1.7) * 0.3 + Math.sin(t * 5.1 * k + 4.1) * 0.1;

export interface Spring { x: number; v: number; step(target: number, dt: number): number; kick(v: number): void }

/**
 * Damped spring toward a moving target. Use for anything attached to a moving body:
 * sleeves, bags, ears, a parasol's tilt, arms swinging opposite the legs.
 */
export function spring(stiffness = 40, damping = 6, x = 0): Spring {
  return {
    x, v: 0,
    step(target, dt) { this.v += (stiffness * (target - this.x) - damping * this.v) * dt; this.x += this.v * dt; return this.x; },
    kick(v) { this.v += v; },
  };
}

export interface Pendulum { a: number; v: number; step(force: number, dt: number): number; kick(v: number): void }

/**
 * Pendulum (angle in radians) for hanging things: lanterns, curtains, chimes, signs, a briefcase.
 * `force` is this frame's push — wind, the carrier's acceleration, a click.
 */
export function pendulum(stiffness = 10, damping = 1.1, a = 0): Pendulum {
  return {
    a, v: 0,
    step(force, dt) { this.v += (-this.a * stiffness + force - this.v * damping) * dt; this.a += this.v * dt; return this.a; },
    kick(v) { this.v += v; },
  };
}

export interface Wind { value: number; step(t: number): number }

/** Wind from pointer movement plus a slow breeze; `value` ≈ -2.4…2.4. A quick sideways swipe gusts it. */
export function pointerWind(target: EventTarget, base = 0.3): Wind {
  let aim = base, lastX: number | null = null, lastT = 0;
  const w: Wind = {
    value: base,
    step(t) {
      aim = lerp(aim, base + 0.25 * Math.sin(t * 0.21) + 0.15 * Math.sin(t * 0.67), 0.012);
      w.value = lerp(w.value, aim, 0.05);
      return w.value;
    },
  };
  target.addEventListener('pointermove', (e) => {
    const { clientX } = e as PointerEvent;
    const now = performance.now();
    if (lastX !== null) aim = clamp(aim + ((clientX - lastX) / Math.max(8, now - lastT)) * 0.8, -2.4, 2.4);
    lastX = clientX; lastT = now;
  });
  return w;
}

export interface SequenceStep { from: string; to: string; u: number }

/** A timed sequence of named poses for an interaction (sleep → sit → stretch …). Returns null when finished. */
export function sequence(steps: Array<[name: string, seconds: number]>): (t: number) => SequenceStep | null {
  const total = steps.reduce((a, s) => a + s[1], 0);
  return (t) => {
    if (t < 0 || t >= total) return null;
    let acc = 0, prev = steps[0][0];
    for (const [name, d] of steps) { if (t < acc + d) return { from: prev, to: name, u: (t - acc) / d }; acc += d; prev = name; }
    return null;
  };
}

```

---
## references/matching.md
```
# Matching a reference clip

When someone shares an animation and wants it "exactly like this", measure it. Guessed
timing and poses were rejected every time; measured ones landed.

## 0. Get the clip and fix the clock

For an X post, `https://cdn.syndication.twimg.com/tweet-result?id=<id>&token=4` lists
`mediaDetails[].video_info.variants`; take the highest-bitrate mp4.

```sh
ffprobe -v error -select_streams v -show_entries stream=r_frame_rate,avg_frame_rate,nb_frames clip.mp4
```

If `nb_frames / duration` isn't `r_frame_rate`, the clip is variable-frame-rate (most
social clips are). Resample by time (`-vf fps=30`) everywhere and index by time.
ffmpeg's `trim=start_frame` and `select='…n…'` count decoded frames, and `-f rawvideo`
pads to the nominal rate — mixing those once doubled a walk's speed.

## 1. Loop lengths

```sh
node scripts/clip.ts period clip.mp4 X Y W H --fps 60
```

Measure parts separately when they might loop independently: a dog's legs (0.52 s) and
its body sway (1.3 s) had different periods. Identical-looking legs also match at half
the cycle; use arms or props to tell which lag is the real one.

## 2. Read poses off a grid

```sh
scripts/frames.sh clip.mp4 X Y W H out/ 6 40
```

Every 3 frames (30 fps) over one step, read hip, knees (only when bent), ankles and
toe angle in source pixels (`px / scale`). Note the head height for body bob. Rigid
parts (coat, head, an arm holding something) are measured once and ride on the hip.
Put the numbers into `curve()` keys, or into `gait()` overrides (`stride`, `period`,
`duty`, `lift`).

## 3. Track what you can automatically

```sh
node scripts/clip.ts blobs clip.mp4 X Y W H BAND_Y0 BAND_Y1 --fps 30
```

prints dark-run centres per frame, e.g. ink-dot feet in the ground band. Fit centres,
amplitudes and the period over the whole clip so nothing drifts by the end.

## 4. Overlay check

Add an `?overlay&t=` mode to the page: a `<video>` of the clip positioned so the crop
lines up (`width: W_clip / W_crop × 100%`, `left: −X / W_crop × 100%`,
`top: −Y / H_crop × 100%`), `currentTime = t` on `loadeddata`, and CSS that turns your
ink red at 65 % opacity with paper fills set to `none`. Freeze your drawing at the same
`t`. Check 0–0.6 s in 0.1 s steps and a few points late in the clip.

## Copying vs. making new

Measuring a clip's motion to match its feel is fine. Shipping its characters as your
own is not: if the brief is "like this but new", reuse the medium and timing and draw
new characters doing new things.

```

---
## references/motion.md
```
# Motion

Animation here is mechanics first: solve where the body has to be, then draw around
it. Free-running sines look procedural immediately; every rejected version of a walk
had one.

## Walking and running — `gait()`

```ts
import { gait } from '../lib/gait.ts';
const walk = gait({ kind: 'walk' });           // or 'shuffle' (kimono, geta), 'run'
let phase = 0;
// per frame:
phase += (dt / walk.period) * go;              // go ∈ [0,1] slows to a stop
x += dir * walk.speed * SCALE * dt * go;       // exactly this speed, or feet slide
const p = walk.pose(phase, go);                // hip, feet[0..1] {ankle, knee, pitch, stance}, front, bob
```

What it does, so you can extend it rather than replace it:

- **Planted foot** slides back under the hip at `stride / (duty × period)` — the travel
  speed. Move by anything else and feet skate.
- **Swing** follows a minimum-jerk curve with a low lift (walk 3.4, geta 2.4); runs add
  a heel kick and a high, early lift.
- **Heel-off**: in the last 14 % of stance the foot pivots on its toe (`pitch`).
- **Hip height** is solved, not animated: for a walk, the lowest the planted legs can
  reach (high at passing, dipped at double support); for a run, compressed over the
  planted foot and highest in flight.

Natural numbers to sanity-check against: adults ≈ 2 steps/s; kimono or geta steps
are shorter and lower; children run at ≈ 4 steps/s with a forward lean.

Draw from the pose: legs with `limb().draw([hip, knee, ankle])`, the leading leg on
top (`p.front`), shoes at `ankle` with `pitch`. Hidden legs (under a kimono or coat)
are still solved; the garment is drawn from `p.feet[p.front].knee` and both ankles:

- front edge: from the waist, out over the forward knee, down to just past the front ankle
- hem: from the front ankle to the rear ankle, so it opens into an A when the legs part
- back edge: pushed back only when the rear leg extends behind
- a fold line from the rear knee, an overlap line toward the front foot

The upper body rides on `p.bob` (with a degree or two of lean), arms swing opposite
the legs through springs, sleeves and bags hang on springs/pendulums.

## Things that roll or push

- **Wheels** roll without slipping: angle = distance / radius. Cranks turn at a
  gear ratio of the wheel angle; feet sit on the pedals; legs are IK to the pedals.
- **Poling a boat**: plant the pole tip at a fixed world point, let the boat surge
  while the tip stays put (the pole leans back), lift it out, swing it forward. The
  boat's speed follows the push, not a constant.

## Things that hang or trail — springs and pendulums

```ts
const sleeve = spring(40, 6);                 // stiffness, damping
sleeve.step(-1.4 + Math.sin(stepPhase) * 0.9, dt);   // target moves, the sleeve lags
const lantern = pendulum(10, 1.1);
lantern.step(wind.value * 0.5 + carrierAccel, dt);   // force this frame
```

Use them for sleeves, scarves, bags, parasol tilt, lanterns on hooks or sticks,
curtains (one pendulum per panel), wind chimes (bell + clapper + paper strip, three
coupled pendulums), willow strands, laundry. Drive them with wind, the carrier's
acceleration, and clicks (`kick()`).

## Idle life

Things should never be perfectly still: breathing (±0.35 units), a tail-tip flick
every few seconds, an ear twitch, birds that hop, turn, preen at random intervals
(1–4 s), smoke puffs, water strokes drifting, stars twinkling. Randomise intervals,
not shapes.

## Gestures and reactions — keyed poses

For interactions, key a few poses and blend between them over time
(`sequence([['sit', 0.7], ['yawn', 0.9], ['stretch', 1.5], …])`, `curve()` for single
channels). Ease each transition. Stop walking before gesturing (blend `go` to 0 over
~0.4 s), then resume. Typical durations: bow 2.6 s, hat tip 1.6 s, cat wake-up 8 s.

## Time compression

If a scene runs a day in 30 s, people still walk at natural speed. Compress what can
be compressed without looking fake — how often people arrive, the sky, the lights.

```

---
## references/scenes.md
```
# Scenes

`examples/village` is the reference implementation of everything here.

## The component

- A card (rounded corners, soft shadow, `overflow: hidden`) on a fixed neutral page
  background (`#ebe8e2`). The page never changes with the scene's time of day.
- Any readout (a clock) or hint lives inside the card, coloured with the scene ink.
- 2:1 is a good default aspect; size with `width: min(94vw, calc((100vh - 48px) * 2))`.
- `touch-action: none` on the card if you use drag interactions.

## Coordinates and layers

Pick a scene viewBox (the village uses 960 × 480) and a figure scale (0.5 → figures
≈ 48 tall; a doorway ≈ 60–66; a two-storey house ≈ 140–180). Set the scene pen to
pen × figure scale so everything shares one line weight.

Layer order, back to front:

1. sky (gradient rect, stars, sun/moon, clouds, far hills in diluted ink at ~40 % opacity)
2. behind-buildings (trees whose canopies rise above roofs, chimneys, wires, birds on wires)
3. buildings
4. street (paper fill), street furniture, a cat on a bench
5. walkers — re-sorted every frame by their ground y
6. foreground (water, a boat, a willow on the near bank)
7. airborne particles (petals) with `pointer-events: none`
8. glow layer: `mix-blend-mode: screen; pointer-events: none` — all light lives here
9. hit areas for small targets

Put `inkDefs().filter` on the scene group, not the sky or glow.

## Day and night

`palette(τ)` from `lib/daynight.ts`; call `applyPalette(svg, P)` each frame and keep
`.pp { fill: var(--paper) }` in CSS. Things that follow time:

- **Windows**: a pane drawn before its lattice, filled `mix(paper, warm, lit)`, plus a
  radial glow. Give each its own on-threshold on `P.lamp` and some an off-time late at
  night, so lights come on and go out one by one.
- **Lanterns, street lamp, bike lamp, boat lantern**: same, with a light cone or flicker.
- **Reflections**: horizontal warm strokes in the water under each lit source, jittered.
- **Shops** take in their curtains after hours; laundry or stalls follow the day.
- **Creatures**: birds roost at dusk, fireflies and moths at night, a cat's eyes glow.
- Flat colours go through `nightTint(colour, P)`.

Start the live component in the afternoon (τ ≈ 0.66) so a visitor sees dusk within a
minute. Let the user drag the sun or moon along its arc to scrub time.

## People and traffic

Spawn walkers on per-type timers that depend on the hour (children by day, a lantern
instead of a parasol after dark, fewer people deep at night). Start with two or three
already on screen so the scene is never empty. Remove them when off-screen.

## Wind

`pointerWind(svg)` gives a smoothed value from pointer speed plus a slow breeze. Feed
it to everything that hangs or floats — curtains, lanterns, chimes, petals, smoke,
willow strands, water strokes, clouds.

## Interactions

Every clickable thing reacts in character, takes 1–8 s, and returns to idle by itself:
a person bows or tips a hat; a cyclist rings the bell (and the birds scatter); a kid
hops; a boatman sings; a cat wakes, yawns, stretches, grooms, curls up; birds flush and
resettle; a lantern swings; a chime rings; a window slides open and someone waves;
a tree drops petals; the water ripples and a fish jumps; the night sky gets a shooting
star. Give small targets a transparent hit path with a `<title>`. Moving characters
take `pointerdown` on their own group.

## Performance

Create every node once and only update attributes. Keep per-frame work to path strings
(`f()` rounds to 2 dp). The village runs ~40 animated objects at 60 fps with the ink
filter on.

```

---
## references/style.md
```
# Style

The look in one sentence: one thin, slightly wobbly ink line on warm paper; open,
economical figures without faces; flat muted colour used sparingly; buildings drawn
straight-on like an elevation. Most of the effort goes into the line, not the colour.

## Pen and paper

| | value | why |
|---|---|---|
| pen | `1.35` figure units (≈1.4 % of a 95-unit figure) | thinner reads as vector, thicker as cartoon |
| scene pen | pen × figure scale (0.5 scale → ~0.7–0.8) | architecture and figures must share one pen |
| detail pen | 0.4–0.6 × pen | tile lines, slats, hatching, ribs |
| ink (day) | `#1c1c1c` | not pure black |
| paper (day) | `#fdfcf8` / `#fdfdfc` | warm, never pure white |
| caps/joins | round | |
| wobble | `inkDefs()` filter: turbulence 0.6, displacement 0.45, blur 0.12 | ink, not vector — keep it subtle |

Fills are paper (`shape`) so things occlude each other like a drawing, solid ink
(`blot`) for small dark parts, or one flat colour (`paint`) for clothes and props.
No gradients on objects; gradients only for sky and light.

## Figures

Work in figure space: ~95 units tall, feet on y = 120, facing +x, standing at x = 40.

- **Head**: small oval, about 7 × 9 units, faceless. Character comes from hair and
  hats (bun, cap, bowler, straw hat, kasa), not faces.
- **Neck**: short open double stroke.
- **Body**: a simple garment silhouette — boxy coat with a straight front, kimono
  column, striped shirt (`inkDefs().stripes`), solid trousers via `solid()`.
- **Limbs**: `limb()` — two open strokes, rounded joints. Legs ~4.2 wide, arms ~3.6.
  Arm length ≈ 0.44 × height: a hand holding a bag hangs at the thigh, not the waist.
- **Feet**: `shoe()` wedges, or drawn geta/tabi; they peel off at the heel.
- **Proportions**: head ≈ 1/9.5 of height for adults; children have bigger heads
  (≈1/6), shorter limbs, and a straw hat or cap helps read age instantly.

## Animals

Open strokes only: a back line and a separate belly line, single-stroke legs ending
in fat ink-dot feet, a small head with an ear. A cat sitting is a closed paper shape
with a few patches; birds are a body oval, a cap blot, a tail line.

## Architecture

Draw buildings as street elevations (no perspective), with enough detail that the eye
can wander — this is where richness comes from:

- tiled roofs: tile channels converging to the ridge, round tile ends along the eave,
  rafter ends under the fascia, a stacked ridge with end tiles, a slight upward sweep
- façades: lattice slats with a rhythm (every fourth slat full height), plaster
  windows with fat bars, shoji grids, low curved fences, blinds, signboards with real
  lettering in the right script
- props that tell you who lives there: barrels, pots, a bench, buckets, a bicycle

Keep large areas of plain paper. Density belongs on the buildings, not the sky.

## Colour

Pick one or two accents and use them in small areas (a red parasol and lanterns, an
indigo kimono, yellow pails). At night every flat colour is pushed toward the night
palette with `nightTint()`, and ink becomes pale — see `scenes.md`.

## Day and night

Day: dark ink on warm paper, soft gradient sky. Night: the drawing inverts — pale ink
on indigo paper — and light comes from the windows, lanterns, a street lamp, a bike
lamp, fireflies, each with a warm radial glow on a `mix-blend-mode: screen` layer. The
moon is a pale crescent, stars twinkle. This inversion is why ink is `currentColor`.

```

---
## references/verify.md
```
# Verifying

Check what the person will check — motion frame by frame and detail at zoom — before
showing them anything.

## 1. Types and build

```sh
npm run typecheck     # tsc, strict for lib/ and small examples
npm run build         # vite build
```

## 2. Step time exactly

Load the page with `?debug`. `run()` then skips rAF and exposes `window.__step(s)`,
which advances in exact 1/60 s steps. Background tabs, embedded preview panes and
headless browsers throttle rAF to a frame or two per second, which makes everything
crawl and can make a working scene look broken — always check in debug mode.

`?t=1.25` freezes a normal page at one moment.

## 3. Look at frames, not screenshots of the whole card

Pane screenshots are too downscaled to judge a 1-unit pen. Either temporarily widen
the SVG container 4–11× and pan it over the area, or capture headless and crop:

```sh
node scripts/capture.ts "http://localhost:5173/examples/walker/?debug" /tmp/w 8 8 1920 1080
ffmpeg -i /tmp/w/f%04d.png -vf "crop=560:500:330:330,scale=280:-1,tile=8x1" -frames:v 1 -update 1 strip.png
```

To follow a moving figure, pass setup and per-frame JS to `capture.ts` that pick the
figure and re-centre a zoomed container on it, so one stride reads in place:

```sh
SETUP='window.K = __village.people[0]; true'
FRAME='(() => { const v = document.querySelector("#village"), z = 11;
  v.style.cssText = `width:${960*z}px;height:${480*z}px;position:fixed;left:${-(K.x-22)*z}px;top:${-(K.y-58)*z}px`;
  return true })()'
node scripts/capture.ts "http://localhost:5173/examples/village/?debug&tau=0.5" /tmp/g 9 8 480 640 "$SETUP" "$FRAME"
```

Expose whatever handles you need on `window` in the example (the village exposes
`__village` with its people, cat, boat and spawn function).

What to look for in a strip:

- feet stay still while planted; no skating, no popping between frames
- the body rises over the planted foot and dips at double support (walk)
- clothing opens and closes with the stride; sleeves and bags lag, then settle
- the leading leg is drawn on top
- nothing is ruler-straight; limbs are open at the ends
- props sit where hands are; a held bag hangs at the thigh

## 4. Trigger every interaction

Dispatch `pointerdown` on each hit area (`<title>` names them) and step through the
reaction, taking frames at the start, middle and end. Check it returns to idle.

## 5. Sweep the day

Render at τ = 0.3, 0.5, 0.72, 0.75, 0.8, 0.95, 0.24: day, golden hour, sunset, the ink
flip, night, late night (lights going out), dawn. Contrast must hold everywhere except
the brief flip.

## 6. Real frame rate

In a foreground tab, count rAF callbacks for 3 s; expect ~60.

```

---
## references/video.md
```
# Rendering to video

Capture is deterministic: the page runs in `?debug` mode and `scripts/capture.ts`
advances it by exactly 1/fps between screenshots, so motion is right regardless of
machine speed.

```sh
npm run dev                                      # or any server for the built files
node scripts/capture.ts "http://localhost:5173/examples/village/?debug&capture&day=30&start=0.3" \
  captures/village 900 30 1920 1080
ffmpeg -framerate 30 -i captures/village/f%04d.png \
  -c:v libx264 -preset slow -crf 15 -pix_fmt yuv420p -movflags +faststart -tune animation village.mp4
```

- 1080p at 30 fps for 30 s is 900 frames, about 90 s to capture.
- Use page flags rather than code edits: the village supports `capture` (hides the
  hint), `day=<seconds>` (length of a full day), `start=<τ>` (starting time, keeps
  running) and `tau=<τ>` (pins the time).
- A full day in 30 s from τ = 0.3 shows morning → noon → sunset → night → dawn.
- Render the component in its card on the page background, so the video shows it as
  a component.
- Check a contact sheet before sending: `ffmpeg -i out.mp4 -vf "fps=1/3.75,scale=480:-1,tile=4x2" -frames:v 1 sheet.png`.
- For a README or post, a short GIF: `ffmpeg -i out.mp4 -vf "fps=15,scale=800:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" out.gif`.

`capture.ts` uses `$CHROME`, a Playwright Chromium in the user cache, or a system
Chrome/Chromium; it exits non-zero and prints page errors if the page threw.

```

---
## scripts/capture.ts
```
// Deterministic frame capture of a page that uses ink.js `run()` with ?debug.
// Drives headless Chrome over the DevTools protocol (Node ≥ 22, no npm deps),
// advances the scene by exactly 1/fps between screenshots, writes PNGs.
//
//   node scripts/capture.ts <url> <outDir> <frames> <fps> [width] [height] [setupJs] [perFrameJs]
// (Node ≥ 22.18 runs .ts directly by stripping types.)
//
// The url must include ?debug (so the page exposes window.__step). Encode with:
//   ffmpeg -framerate 30 -i out/f%04d.png -c:v libx264 -preset slow -crf 15 -pix_fmt yuv420p -tune animation out.mp4
// Set CHROME=/path/to/chrome to choose the browser.
import { spawn } from 'node:child_process';
import { mkdirSync, writeFileSync, existsSync, readdirSync } from 'node:fs';
import { join } from 'node:path';

const [url, outDir, framesArg, fpsArg, wArg, hArg, setupJs = '', frameJs = ''] = process.argv.slice(2);
if (!url || !outDir || !framesArg) { console.error('usage: capture.ts <url> <outDir> <frames> <fps> [w] [h] [setupJs] [perFrameJs]'); process.exit(1); }
const FRAMES = +framesArg, FPS = +(fpsArg || 30), W = +(wArg || 1920), H = +(hArg || 1080);

function findChrome(): string | undefined {
  if (process.env.CHROME) return process.env.CHROME;
  const home = process.env.HOME || '';
  const fromCache = (dir: string, test: (d: string) => string): string | null => {
    if (!existsSync(dir)) return null;
    for (const d of readdirSync(dir).sort().reverse()) { const p = test(join(dir, d)); if (p && existsSync(p)) return p; }
    return null;
  };
  return fromCache(join(home, 'Library/Caches/ms-playwright'), (d) => join(d, 'chrome-headless-shell-mac-arm64/chrome-headless-shell'))
    || fromCache(join(home, 'Library/Caches/ms-playwright'), (d) => join(d, 'chrome-headless-shell-mac-x64/chrome-headless-shell'))
    || fromCache(join(home, '.cache/ms-playwright'), (d) => join(d, 'chrome-headless-shell-linux64/chrome-headless-shell'))
    || ['/Applications/Google Chrome.app/Contents/MacOS/Google Chrome', '/Applications/Chromium.app/Contents/MacOS/Chromium', '/usr/bin/google-chrome', '/usr/bin/chromium', '/usr/bin/chromium-browser'].find(existsSync);
}
const CHROME = findChrome();
if (!CHROME) { console.error('No Chrome found. Set CHROME=/path/to/chrome (or `npx playwright install chromium-headless-shell`).'); process.exit(1); }

mkdirSync(outDir, { recursive: true });
const port = 9400 + Math.floor(Math.random() * 400);
const proc = spawn(CHROME, [`--remote-debugging-port=${port}`, '--headless', `--window-size=${W},${H}`, '--hide-scrollbars',
  '--force-device-scale-factor=1', `--user-data-dir=${join(outDir, '.profile')}`, '--no-first-run', 'about:blank'], { stdio: 'ignore' });
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
const quit = (code: number): never => { try { proc.kill(); } catch {} return process.exit(code); };

interface Target { type: string; webSocketDebuggerUrl: string }
let list: Target[] = [];
for (let i = 0; i < 60 && !list.length; i++) { try { list = ((await (await fetch(`http://127.0.0.1:${port}/json/list`)).json()) as Target[]).filter((t) => t.type === 'page'); } catch {} if (!list.length) await sleep(200); }
if (!list.length) { console.error('Chrome did not start.'); quit(1); }
const ws = new WebSocket(list[0].webSocketDebuggerUrl);
await new Promise((r) => (ws.onopen = r));
type Reply = { id?: number; method?: string; params?: any; result?: any; error?: { message: string } };
let id = 0; const pending = new Map<number, (d: Reply) => void>(); const errors: string[] = [];
ws.onmessage = (m: MessageEvent<string>) => {
  const d: Reply = JSON.parse(m.data);
  if (d.id && pending.has(d.id)) { pending.get(d.id)!(d); pending.delete(d.id); }
  if (d.method === 'Runtime.exceptionThrown') errors.push(d.params.exceptionDetails.exception?.description || d.params.exceptionDetails.text);
  if (d.method === 'Runtime.consoleAPICalled' && d.params.type === 'error') errors.push(d.params.args.map((a: { value?: unknown; description?: string }) => a.value ?? a.description).join(' '));
};
const send = (method: string, params: object = {}): Promise<any> => new Promise((res, rej) => { const i = ++id; pending.set(i, (d) => (d.error ? rej(new Error(`${method}: ${d.error.message}`)) : res(d.result))); ws.send(JSON.stringify({ id: i, method, params })); });
const evalJs = async (expression: string): Promise<any> => { const r = await send('Runtime.evaluate', { expression, awaitPromise: true, returnByValue: true }); if (r.exceptionDetails) throw new Error(r.exceptionDetails.exception?.description || r.exceptionDetails.text); return r.result.value; };

await send('Page.enable'); await send('Runtime.enable');
await send('Emulation.setDeviceMetricsOverride', { width: W, height: H, deviceScaleFactor: 1, mobile: false });
await send('Page.navigate', { url });
let ready = false;
for (let i = 0; i < 100 && !ready; i++) { await sleep(150); try { ready = await evalJs('typeof __step === "function" && document.readyState === "complete"'); } catch {} }
if (!ready) { console.error('Page never exposed __step — is ?debug in the url, and does the page use run()?', errors.join('\n')); quit(1); }
await evalJs('document.fonts.ready.then(() => true)');
await sleep(400);
if (setupJs) await evalJs(setupJs);

const t0 = Date.now();
for (let i = 0; i < FRAMES; i++) {
  if (i > 0) await evalJs(`__step(${1 / FPS})`);
  if (frameJs) await evalJs(frameJs);
  const { data } = (await send('Page.captureScreenshot', { format: 'png' })) as { data: string };
  writeFileSync(join(outDir, `f${String(i).padStart(4, '0')}.png`), Buffer.from(data, 'base64'));
  if (i % 60 === 0) process.stdout.write(`frame ${i}/${FRAMES}  ${((Date.now() - t0) / 1000).toFixed(1)}s\n`);
}
console.log(`done: ${FRAMES} frames in ${((Date.now() - t0) / 1000).toFixed(1)}s`);
if (errors.length) { console.error('page errors:\n' + [...new Set(errors)].join('\n')); quit(2); }
ws.close(); quit(0);

```

---
## scripts/clip.ts
```
// Measure a reference clip. Needs ffmpeg on PATH; run with Node ≥ 22.18.
//
//   node scripts/clip.ts period <clip> <x> <y> <w> <h> [--fps 60] [--min 10] [--max 200]
//     Loop length of a cropped region: frame-differences it against several
//     reference frames and prints the best lags in frames and seconds.
//
//   node scripts/clip.ts blobs <clip> <x> <y> <w> <h> <bandY0> <bandY1> [--fps 30] [--dark 110] [--frames N]
//     Per frame, the x centres (source px) of dark runs inside a horizontal band of
//     the crop — e.g. ink-dot feet on a ground line. Fit centres, amplitude and
//     period from this output instead of eyeballing.
//
// Both resample by time (fps filter), because social-media clips are usually
// variable-frame-rate and decoded frame numbers are not a clock.
import { execFileSync } from 'node:child_process';

const [mode, clip, ...rest] = process.argv.slice(2);
const flags = new Map<string, string>();
const pos: number[] = [];
for (let i = 0; i < rest.length; i++) {
  if (rest[i].startsWith('--')) flags.set(rest[i].slice(2), rest[++i]);
  else pos.push(Number(rest[i]));
}
const flag = (k: string, d: number) => (flags.has(k) ? Number(flags.get(k)) : d);

function frames(x: number, y: number, w: number, h: number, fps: number): Uint8Array[] {
  const raw = execFileSync('ffmpeg', ['-v', 'error', '-i', clip, '-vf', `fps=${fps},crop=${w}:${h}:${x}:${y},format=gray`, '-f', 'rawvideo', '-'], { maxBuffer: 1 << 30 });
  const n = w * h, out: Uint8Array[] = [];
  for (let i = 0; i + n <= raw.length; i += n) out.push(raw.subarray(i, i + n));
  return out;
}

if (mode === 'period' && pos.length >= 4) {
  const [x, y, w, h] = pos;
  const fps = flag('fps', 60), min = flag('min', 10), max = flag('max', 200);
  const F = frames(x, y, w, h, fps), N = w * h;
  const refs: number[] = [];
  for (let r = 0; r < F.length - max - 1 && refs.length < 12; r += Math.max(1, Math.floor(fps / 6))) refs.push(r);
  if (!refs.length) refs.push(0);
  const score = new Map<number, number>();
  for (let lag = min; lag < Math.min(max, F.length - 1); lag++) {
    let s = 0;
    for (const r of refs) {
      if (r + lag >= F.length) continue;
      const A = F[r], B = F[r + lag];
      for (let i = 0; i < N; i += 3) s += Math.abs(A[i] - B[i]);
    }
    score.set(lag, s);
  }
  console.log(`${F.length} frames @ ${fps} fps`);
  [...score.entries()].sort((a, b) => a[1] - b[1]).slice(0, 8)
    .forEach(([lag, s]) => console.log(`lag ${String(lag).padStart(4)} frames = ${(lag / fps).toFixed(3)} s   score ${s}`));
} else if (mode === 'blobs' && pos.length >= 6) {
  const [x, y, w, h, y0, y1] = pos;
  const fps = flag('fps', 30), dark = flag('dark', 110), minPx = flag('min-px', 2), limit = flag('frames', 0);
  const F = frames(x, y, w, h, fps);
  const count = limit ? Math.min(limit, F.length) : F.length;
  for (let i = 0; i < count; i++) {
    const fr = F[i], runs: number[] = [];
    const col = Array.from({ length: w }, (_, cx) => { let c = 0; for (let cy = y0; cy <= y1; cy++) if (fr[cy * w + cx] < dark) c++; return c; });
    for (let cx = 0; cx < w;) {
      if (col[cx] >= minPx) { const s = cx; while (cx < w && col[cx] >= minPx) cx++; runs.push(+(x + (s + cx - 1) / 2).toFixed(1)); }
      else cx++;
    }
    console.log(`${String(i).padStart(3)}  t=${(i / fps).toFixed(3).padStart(6)}  [${runs.join(', ')}]`);
  }
} else {
  console.error('usage:\n  clip.ts period <clip> <x> <y> <w> <h> [--fps 60] [--min 10] [--max 200]\n  clip.ts blobs  <clip> <x> <y> <w> <h> <bandY0> <bandY1> [--fps 30] [--dark 110] [--frames N]');
  process.exit(1);
}

```

---
## scripts/frames.sh
```
#!/usr/bin/env bash
# Grid frames for reading poses off a clip:
#   scripts/frames.sh <clip> <x> <y> <w> <h> <outDir> [scale=6] [count=40]
# Resamples to 30 fps by time, crops (x,y,w,h) in source px, scales up and draws a
# light grid every 5 source px and a red one every 10. outDir/f01.png is t = 0.
set -euo pipefail
clip=$1 x=$2 y=$3 w=$4 h=$5 out=$6 s=${7:-6} n=${8:-40}
mkdir -p "$out"
ffmpeg -y -v error -i "$clip" -vf "fps=30,crop=$w:$h:$x:$y,scale=$((w*s)):$((h*s)):flags=neighbor,drawgrid=w=$((5*s)):h=$((5*s)):t=1:c=0x40a0ff@0.35,drawgrid=w=$((10*s)):h=$((10*s)):t=1:c=red@0.6" -frames:v "$n" "$out/f%02d.png"
echo "wrote $n frames to $out (1 source px = $s px, f01 = t 0)"

```

---
## skills/line-art-animation/SKILL.md
```
---
name: line-art-animation
description: Build animated line-art components in SVG and TypeScript — thin ink lines on paper, people and animals that walk, run, cycle and react, scenes with wind, lit windows and a day/night cycle, exported to video if needed. Use this whenever someone asks for a line art (or ink, pen, doodle, hand-drawn) animation, an animated illustration or scene component, little characters doing everyday things, a living street/village/shop/park, a day-night cycle illustration, "make it like this clip" for a drawn animation, or a video of such a component — even if they never say "SVG" or "line art".
---

# Line-art animation

Animated illustration components: everything is drawn with one thin pen on paper,
built live in SVG from TypeScript, so it stays crisp at any size, responds to the
pointer, and can be stepped frame by frame for checking or video export.

This skill ships a small library (`lib/`), two examples (`examples/walker`, a single
figure in ~150 lines; `examples/village`, a full scene) and tools (`scripts/`).
Paths below are relative to the kit root, two directories above this skill file.
Read the example closest to the request before writing anything. If the installed
files are unavailable through the host's file tools, use the line-art-animation
MCP server's `list_kit_files` and `read_kit_file` tools to retrieve the bundled
guides and source. Run the examples and scripts in a writable copy of the kit
or in the user's project.

## How people judge this work

They look at it like an animator would: frame by frame, at zoom, against life or
against a reference. These were all rejected in practice, and each has a rule below:

- walks that bob on a sine wave, feet that slide, gaits sped up to fit a time-lapse
- limbs drawn as closed tubes; ruler-straight lines; rigid clothes that ignore the legs
- a whole set of components built in one go that all look alike ("AI slop")
- interactions that feel like UI instead of the world reacting
- a page whose background changes with the scene ("looks like a video, not a component")
- reusing characters from a reference clip when asked for something new
- leftover props nobody asked for (they asked to remove hanging laundry)

## Workflow

1. **Pin the look** before anything moves. Read `references/style.md`. Decide the pen
   weight, paper colour, figure proportions and the one or two flat accent colours.
2. **Set up the project.** Copy `lib/` into the project (it's four dependency-free
   `.ts` files) and use Vite + TypeScript (`package.json`, `tsconfig.json` and
   `vite.config.ts` in this repo show the setup). Components are plain DOM/SVG — no framework needed.
3. **Build one figure or one corner first** and show it (screenshot or a short clip,
   next to the reference if there is one). Get a yes before building the rest. A
   full set built at once comes back as generic; one good piece shows the bar.
4. **Make it move** with `references/motion.md`: `gait()` for walking and running,
   `spring()` / `pendulum()` for anything attached or hanging, keyed poses with
   `curve()` or `sequence()` for gestures. Never animate a figure with free sines.
5. **Compose the scene** with `references/scenes.md`: a self-contained card on a fixed
   page background, layers, a time-of-day palette from `lib/daynight.ts`, lights,
   wind, people arriving on schedules, interactions that are reactions.
6. **Verify** with `references/verify.md` before showing anything: typecheck,
   `?debug` stepping, zoomed frame strips of every moving thing, interactions
   triggered and stepped through, 60 fps in a real tab.
7. **If there's a reference clip to match**, follow `references/matching.md` — measure
   timing and poses from the clip instead of guessing, and check with an overlay.
8. **If they want a video**, follow `references/video.md` (deterministic headless
   capture with `scripts/capture.ts`, then ffmpeg).

## Rules that make it work

- **Limbs are two open strokes.** `limb()` draws a paper-filled band between two pen
  lines that stop short of each other at the far end. This is the style's signature.
- **Lines curve.** Joints are rounded, edges bow slightly, nothing is ruler-straight.
- **Draw each figure in its own space** — ~95 units tall, feet on y = 120, facing +x,
  standing at x = 40 — and place it with `place(g, x, y, dir, scale)`. Proportions,
  pen weight and the gait presets all assume this space.
- **Clothes are drawn around the skeleton.** Solve the legs (even if hidden), then
  draw the coat or kimono hem from the forward knee and the ankles so the cloth opens
  and closes with the stride. Sleeves, scarves and bags swing on springs.
- **Feet are planted.** Move a walker by exactly `gait.speed × scale` per second and
  the stance foot stays still on the ground. Don't speed a gait up to match a
  compressed clock; compress arrivals instead.
- **Ink is `currentColor`, paper is `.pp`.** Retint the whole drawing with
  `applyPalette()` (day: dark ink on warm paper; night: pale ink on indigo, warm
  windows). Solid-colour limb fills must use `solid()`, or the paper CSS wins.
- **The component is a card.** The page around it never changes colour.
- **Interactions are the world reacting**: a person bows or tips a hat, a cat wakes and
  stretches, a lantern swings, birds scatter, a fish jumps. Pointer movement is wind.
  No buttons inside the scene; a single faint hint line is enough.
- **New means new.** If the brief is "like this but new", keep the medium, pen,
  proportions and timing feel; invent the characters, activities and props.

## Library at a glance

| module | what it gives you |
|---|---|
| `lib/ink.ts` | `pen` `shape` `blot` `paint` `limb` `solid` `joint` `hang` `curve` `shoe` `place` `toScene` `inkDefs` `run` |
| `lib/gait.ts` | `gait({ kind: 'walk' \| 'shuffle' \| 'run', …overrides })` → `{ speed, period, pose(phase, go) }` |
| `lib/motion.ts` | `spring` `pendulum` `pointerWind` `sequence` `seeded` `wobble` `ease` `minJerk` … |
| `lib/daynight.ts` | `palette(τ)` → `top` and `bottom` sky colors, `paper`, `ink`, `inkT`, `lamp`, `night`, `sunset`; `applyPalette` `nightTint` |

`run(draw)` drives everything with `draw(t, dt)`. Two URL flags matter for checking:
`?t=1.25` freezes time; `?debug` disables rAF and exposes `window.__step(seconds)`
for exact stepping (background and headless tabs throttle rAF, so always verify in debug mode).

## Scripts

- `scripts/capture.ts <url?debug> <outDir> <frames> <fps> [w] [h] [setupJs] [frameJs]` — deterministic PNG frames from headless Chrome
- `scripts/clip.ts period|blobs …` — loop length of a region; dark-blob tracking per frame
- `scripts/frames.sh <clip> x y w h outDir` — grid-overlaid frames for reading poses off a clip

`capture.ts` and `clip.ts` need Node ≥ 22.18. Capture uses Chrome or Chromium
and accepts a browser path in `$CHROME`. Clip analysis needs FFmpeg.
`frames.sh` needs Bash and FFmpeg. The video workflow also uses FFmpeg to encode
the captured frames.

```

---
## skills/line-art-animation/agents/openai.yaml
```
interface:
  display_name: "Line-Art Animation"
  short_description: "Build and verify animated SVG scenes"
  default_prompt: "Use $line-art-animation to build an animated ink-on-paper SVG scene."

```
