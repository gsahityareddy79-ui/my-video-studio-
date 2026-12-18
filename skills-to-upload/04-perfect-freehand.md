# steveruizok/perfect-freehand

---
## CLAUDE.md
```
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

perfect-freehand is a TypeScript library for drawing pressure-sensitive freehand lines. It takes input points (from mouse/stylus) and generates polygon outline points that can be rendered as SVG paths or canvas shapes.

## Commands

```bash
# Install dependencies (uses yarn workspaces)
yarn

# Start development server (runs both dev app and library watch)
yarn start

# Run all tests
yarn test

# Run tests in watch mode
yarn test:watch

# Run a single test file
yarn test packages/perfect-freehand/src/test/getStroke.spec.ts

# Run benchmarks
yarn bench

# Build the library
yarn build:packages

# Lint the library
cd packages/perfect-freehand && yarn lint

# Format code with Prettier
yarn format

# Check formatting without making changes
yarn format:check

# Generate API documentation
cd packages/perfect-freehand && yarn docs
```

## Architecture

This is a **yarn workspaces monorepo** with two packages:

- `packages/perfect-freehand/` - The published npm library
- `packages/dev/` - Development/example React app (Vite, runs on port 5420)

### Library Core (`packages/perfect-freehand/src/`)

The library has a simple pipeline architecture:

1. **`getStroke()`** - Main entry point. Combines the two functions below.
2. **`getStrokePoints()`** - Converts raw input points `[x, y, pressure?]` into `StrokePoint[]` objects with computed vectors, distances, and running lengths. Handles streamlining/smoothing.
3. **`getStrokeOutlinePoints()`** - Takes `StrokePoint[]` and generates the final polygon outline points. Handles pressure simulation, tapering, caps, and sharp corner detection.

Supporting modules:

- `vec.ts` - 2D vector math utilities (add, sub, mul, dist, per, etc.)
- `getStrokeRadius.ts` - Calculates radius based on pressure and thinning
- `types.ts` - TypeScript interfaces (`StrokeOptions`, `StrokePoint`)

### Key Options

The `StrokeOptions` interface controls stroke appearance:

- `size` - Base diameter of stroke
- `thinning` - How much pressure affects thickness (negative = thinner with pressure)
- `smoothing` - Edge softness
- `streamline` - Point interpolation amount
- `simulatePressure` - Auto-calculate pressure from velocity
- `start`/`end` - Tapering and cap options

## Build & Tooling

- **Library build**: Rolldown (`packages/perfect-freehand/rolldown.config.mjs`) - outputs dual CJS/ESM to `dist/`
- **Dev app**: Vite with React plugin
- **Task orchestration**: lazyrepo (`lazy.config.js`)
- **Testing**: Vitest with jsdom environment
- **Git hooks**: Husky (pre-commit runs lint-staged, pre-push runs tests, commit-msg runs commitlint for conventional commits)

```

---
## README.md
```
# ![Screenshot](assets/perfect-freehand-logo.svg 'Perfect Freehand')

Draw perfect pressure-sensitive freehand lines.

🔗 Curious? Try out a [demo](https://perfect-freehand-example.vercel.app/).

💅 Designer? Check out the [Figma Plugin](https://www.figma.com/community/plugin/950892731860805817).

🕊 This library is written in TypeScript but are community ports in:
- [dart version](https://pub.dev/packages/perfect_freehand)
- [odin](https://github.com/sibaiper/odin-freehand)
- [python](https://github.com/bigbluebutton/perfect-freehand-python)
- [rust](https://crates.io/crates/perfect_freehand)
- ...and probably more. Make a pull request!

💕 Love this library? Consider [becoming a sponsor](https://github.com/sponsors/steveruizok?frequency=recurring&sponsor=steveruizok).

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [Documentation](#documentation)
- [Community](#community)
- [Author](#author)

## Installation

```bash
npm install perfect-freehand
```

or

```bash
yarn add perfect-freehand
```

## Introduction

This package exports a function named `getStroke` that will generate the points for a polygon based on an array of points.

![Screenshot](assets/process.gif 'A GIF showing a stroke with input points, outline points, and a curved path connecting these points')

To do this work, `getStroke` first creates a set of spline points (red) based on the input points (grey) and then creates outline points (blue). You can render the result any way you like, using whichever technology you prefer.

[![Edit perfect-freehand-example](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/perfect-freehand-example-biwyi?fontsize=14&hidenavigation=1&theme=dark)

## Usage

To use this library, import the `getStroke` function and pass it an array of **input points**, such as those recorded from a user's mouse movement. The `getStroke` function will return a new array of **outline points**. These outline points will form a polygon (called a "stroke") that surrounds the input points.

```js
import { getStroke } from 'perfect-freehand'

const inputPoints = [
  [0, 0],
  [10, 5],
  [20, 8],
  // ...
]

const outlinePoints = getStroke(inputPoints)
```

You then can **render** your stroke points using your technology of choice. See the [Rendering](#rendering) section for examples in SVG and HTML Canvas.

You can **customize** the appearance of the stroke shape by passing `getStroke` a second parameter: an options object containing one or more options. See the [Options](#options) section for a full list of available options.

```js
const stroke = getStroke(myPoints, {
  size: 32,
  thinning: 0.7,
})
```

The appearance of a stroke is effected by the **pressure** associated with each input point. By default, the `getStroke` function will simulate pressure based on the distance between input points.

To use **real pressure**, such as that from a pen or stylus, provide the pressure as the third number for each input point, and set the `simulatePressure` option to `false`.

```js
const inputPoints = [
  [0, 0, 0.5],
  [10, 5, 0.7],
  [20, 8, 0.8],
  // ...
]

const outlinePoints = getStroke(inputPoints, {
  simulatePressure: false,
})
```

In addition to providing points as an array of arrays, you may also provide your points as an **array of objects** as show in the example below. In both cases, the value for pressure is optional (it will default to `.5`).

```js
const inputPoints = [
  { x: 0, y: 0, pressure: 0.5 },
  { x: 10, y: 5, pressure: 0.7 },
  { x: 20, y: 8, pressure: 0.8 },
  // ...
]

const outlinePoints = getStroke(inputPoints, {
  simulatePressure: false,
})
```

**Note:** Internally, the `getStroke` function will convert your object points to array points, which will have an effect on performance. If you're using this library ambitiously and want to format your points as objects, consider modifying this library's `getStrokeOutlinePoints` to use the object syntax instead (e.g. replacing all `[0]` with `.x`, `[1]` with `.y`, and `[2]` with `.pressure`).

## Example

```jsx
import * as React from 'react'
import { getStroke } from 'perfect-freehand'
import { getSvgPathFromStroke } from './utils'

export default function Example() {
  const [points, setPoints] = React.useState([])

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId)
    setPoints([[e.pageX, e.pageY, e.pressure]])
  }

  function handlePointerMove(e) {
    if (e.buttons !== 1) return
    setPoints([...points, [e.pageX, e.pageY, e.pressure]])
  }

  const stroke = getStroke(points, {
    size: 16,
    thinning: 0.5,
    smoothing: 0.5,
    streamline: 0.5,
  })

  const pathData = getSvgPathFromStroke(stroke)

  return (
    <svg
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      style={{ touchAction: 'none' }}
    >
      {points && <path d={pathData} />}
    </svg>
  )
}
```

> **Tip:** For implementations in Typescript, see the example project included in this repository.

[![Edit perfect-freehand-example](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/perfect-freehand-example-biwyi?fontsize=14&hidenavigation=1&theme=dark)

## Documentation

### Options

The options object is optional, as are each of its properties.

| Property           | Type     | Default | Description                                           |
| ------------------ | -------- | ------- | ----------------------------------------------------- |
| `size`             | number   | 8       | The base size (diameter) of the stroke.               |
| `thinning`         | number   | .5      | The effect of pressure on the stroke's size.          |
| `smoothing`        | number   | .5      | How much to soften the stroke's edges.                |
| `streamline`       | number   | .5      | How much to streamline the stroke.                    |
| `simulatePressure` | boolean  | true    | Whether to simulate pressure based on velocity.       |
| `easing`           | function | t => t  | An easing function to apply to each point's pressure. |
| `start`            | { }      |         | Tapering options for the start of the line.           |
| `end`              | { }      |         | Tapering options for the end of the line.             |
| `last`             | boolean  | true    | Whether the stroke is complete.                       |

**Note:** When the `last` property is `true`, the line's end will be drawn at the last input point, rather than slightly behind it.

The `start` and `end` options accept an object:

| Property | Type              | Default | Description                                                                              |
| -------- | ----------------- | ------- | ---------------------------------------------------------------------------------------- |
| `cap`    | boolean           | true    | Whether to draw a cap.                                                                   |
| `taper`  | number or boolean | 0       | The distance to taper. If set to true, the taper will be the total length of the stroke. |
| `easing` | function          | t => t  | An easing function for the tapering effect.                                              |

**Note:** The `cap` property has no effect when `taper` is more than zero.

```js
getStroke(myPoints, {
  size: 8,
  thinning: 0.5,
  smoothing: 0.5,
  streamline: 0.5,
  easing: (t) => t,
  simulatePressure: true,
  last: true,
  start: {
    cap: true,
    taper: 0,
    easing: (t) => t,
  },
  end: {
    cap: true,
    taper: 0,
    easing: (t) => t,
  },
})
```

> **Tip:** To create a stroke with a steady line, set the `thinning` option to `0`.

> **Tip:** To create a stroke that gets thinner with pressure instead of thicker, use a negative number for the `thinning` option.

### Other Exports

For advanced usage, the library also exports smaller functions that `getStroke` uses to generate its outline points.

#### `getStrokePoints`

A function that accepts an array of points (formatted either as `[x, y, pressure]` or `{ x: number, y: number, pressure: number}`) and (optionally) an options object. Returns a set of adjusted points as `{ point, pressure, vector, distance, runningLength }`. The path's total length will be the `runningLength` of the last point in the array.

```js
import { getStrokePoints } from 'perfect-freehand'
import samplePoints from "./samplePoints.json'

const strokePoints = getStrokePoints(samplePoints)
```

#### `getStrokeOutlinePoints`

A function that accepts an array of points (formatted as `{ point, pressure, vector, distance, runningLength }`, i.e. the output of `getStrokePoints`) and (optionally) an options object, and returns an array of points (`[x, y]`) defining the outline of a pressure-sensitive stroke.

```js
import { getStrokePoints, getStrokeOutlinePoints } from 'perfect-freehand'
import samplePoints from "./samplePoints.json'

const strokePoints = getStrokePoints(samplePoints)

const outlinePoints = getStrokeOutlinePoints(strokePoints)
```

**Note:** Internally, the `getStroke` function passes the result of `getStrokePoints` to `getStrokeOutlinePoints`, just as shown in this example. This means that, in this example, the result of `outlinePoints` will be the same as if the `samplePoints` array had been passed to `getStroke`.

#### `StrokeOptions`

A TypeScript type for the options object. Useful if you're defining your options outside of the `getStroke` function.

```ts
import { StrokeOptions, getStroke } from 'perfect-freehand'

const options: StrokeOptions = {
  size: 16,
}

const stroke = getStroke(options)
```

## Tips & Tricks

### Freehand Anything

While this library was designed for rendering the types of input points generated by the movement of a human hand, you can pass any set of points into the library's functions. For example, here's what you get when running [Feather Icons](https://feathericons.com/) through `getStroke`.

![Icons](assets/icons.png)

### Rendering

While `getStroke` returns an array of points representing the outline of a stroke, it's up to you to decide how you will render these points.

The function below will turn the points returned by `getStroke` into SVG path data.

```js
const average = (a, b) => (a + b) / 2

function getSvgPathFromStroke(points, closed = true) {
  const len = points.length

  if (len < 4) {
    return ``
  }

  let a = points[0]
  let b = points[1]
  const c = points[2]

  let result = `M${a[0].toFixed(2)},${a[1].toFixed(2)} Q${b[0].toFixed(
    2
  )},${b[1].toFixed(2)} ${average(b[0], c[0]).toFixed(2)},${average(
    b[1],
    c[1]
  ).toFixed(2)} T`

  for (let i = 2, max = len - 1; i < max; i++) {
    a = points[i]
    b = points[i + 1]
    result += `${average(a[0], b[0]).toFixed(2)},${average(a[1], b[1]).toFixed(
      2
    )} `
  }

  if (closed) {
    result += 'Z'
  }

  return result
}
```

To use this function, first run your input points through `getStroke`, then pass the result to `getSvgPathFromStroke`.

```js
const outlinePoints = getStroke(inputPoints)

const pathData = getSvgPathFromStroke(outlinePoints)
```

You could then pass this string of SVG path data either to an [SVG path](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d) element:

```jsx
<path d={pathData} />
```

Or, if you are rendering with HTML Canvas, you can pass the string to a [`Path2D` constructor](https://developer.mozilla.org/en-US/docs/Web/API/Path2D/Path2D#using_svg_paths)).

```js
const myPath = new Path2D(pathData)

ctx.fill(myPath)
```

### Flattening

By default, the polygon's paths include self-crossings. You may wish to remove these crossings and render a stroke as a "flattened" polygon. To do this, install the [`polygon-clipping`](https://github.com/mfogel/polygon-clipping) package and use the following function together with the `getSvgPathFromStroke`.

```js
import polygonClipping from 'polygon-clipping'

function getFlatSvgPathFromStroke(stroke) {
  const faces = polygonClipping.union([stroke])

  const d = []

  faces.forEach((face) =>
    face.forEach((points) => {
      d.push(getSvgPathFromStroke(points))
    })
  )

  return d.join(' ')
}
```

## Development & Contributions

To work on this library:

- clone this repo
- run `yarn` in the folder root to install dependencies
- run `yarn start` to start the local development server

The development server is located at `packages/dev`. The library and its tests are located at `packages/perfect-freehand`.

Pull requests are very welcome!

## Community

### Support

Need help? Please [open an issue](https://github.com/steveruizok/perfect-freehand/issues/new) for support.

### Discussion

Have an idea or casual question? Visit the [discussion page](https://github.com/steveruizok/perfect-freehand/discussions).

### License

- MIT
- ...but if you're using `perfect-freehand` in a commercial product, consider [becoming a sponsor](https://github.com/sponsors/steveruizok?frequency=recurring&sponsor=steveruizok). 💰

## Author

- [@steveruizok](https://twitter.com/steveruizok)

```

---
## packages/perfect-freehand/src/bench/stroke.bench.ts
```
import { bench, describe } from 'vitest'
import { getStroke } from '../getStroke'
import { getStrokePoints } from '../getStrokePoints'
import { getStrokeOutlinePoints } from '../getStrokeOutlinePoints'
import type { StrokeOptions } from '../types'
import inputs from '../test/inputs.json'

const { onePoint, twoPoints, manyPoints, hey, withDuplicates, objectPairs } =
  inputs

// Generate synthetic large datasets for stress testing
function generateSyntheticPoints(count: number): number[][] {
  const points: number[][] = []
  for (let i = 0; i < count; i++) {
    const t = i / count
    // Create a spiral pattern for realistic stroke simulation
    const angle = t * Math.PI * 4
    const radius = 50 + t * 200
    const x = Math.cos(angle) * radius
    const y = Math.sin(angle) * radius
    const pressure = 0.3 + Math.sin(t * Math.PI) * 0.4
    points.push([x, y, pressure])
  }
  return points
}

const largePoints = generateSyntheticPoints(500)
const veryLargePoints = generateSyntheticPoints(1000)

// Pre-compute StrokePoints for isolated outline benchmarks
const precomputedStrokePoints = {
  manyPoints: getStrokePoints(manyPoints),
  hey: getStrokePoints(hey),
  large: getStrokePoints(largePoints),
  veryLarge: getStrokePoints(veryLargePoints),
}

// Option variations for testing different code paths
const defaultOptions: StrokeOptions = {}
const noSimulatePressure: StrokeOptions = { simulatePressure: false }
const withTaper: StrokeOptions = {
  start: { taper: 50 },
  end: { taper: 50 },
}
const noThinning: StrokeOptions = { thinning: 0 }
const typicalDrawing: StrokeOptions = {
  size: 16,
  thinning: 0.5,
  smoothing: 0.5,
  streamline: 0.5,
  simulatePressure: true,
}
const completedStroke: StrokeOptions = { last: true }

describe('getStrokePoints', () => {
  bench('manyPoints (97 pts)', () => {
    getStrokePoints(manyPoints)
  })

  bench('hey (302 pts)', () => {
    getStrokePoints(hey)
  })

  bench('large (500 pts)', () => {
    getStrokePoints(largePoints)
  })

  bench('veryLarge (1000 pts)', () => {
    getStrokePoints(veryLargePoints)
  })
})

describe('getStrokeOutlinePoints', () => {
  bench('default options', () => {
    getStrokeOutlinePoints(precomputedStrokePoints.manyPoints, defaultOptions)
  })

  bench('simulatePressure: false', () => {
    getStrokeOutlinePoints(
      precomputedStrokePoints.manyPoints,
      noSimulatePressure
    )
  })

  bench('with taper', () => {
    getStrokeOutlinePoints(precomputedStrokePoints.manyPoints, withTaper)
  })

  bench('thinning: 0', () => {
    getStrokeOutlinePoints(precomputedStrokePoints.manyPoints, noThinning)
  })

  bench('large dataset (500 pts)', () => {
    getStrokeOutlinePoints(precomputedStrokePoints.large, defaultOptions)
  })

  bench('veryLarge dataset (1000 pts)', () => {
    getStrokeOutlinePoints(precomputedStrokePoints.veryLarge, defaultOptions)
  })
})

describe('getStroke (end-to-end)', () => {
  bench('manyPoints - default', () => {
    getStroke(manyPoints)
  })

  bench('hey - default', () => {
    getStroke(hey)
  })

  bench('large (500 pts) - default', () => {
    getStroke(largePoints)
  })

  bench('veryLarge (1000 pts) - default', () => {
    getStroke(veryLargePoints)
  })

  bench('typical drawing config', () => {
    getStroke(manyPoints, typicalDrawing)
  })

  bench('last: true (completed stroke)', () => {
    getStroke(manyPoints, completedStroke)
  })
})

describe('Edge cases', () => {
  bench('onePoint', () => {
    getStroke(onePoint)
  })

  bench('twoPoints', () => {
    getStroke(twoPoints)
  })

  bench('withDuplicates (18 pts)', () => {
    getStroke(withDuplicates)
  })

  bench('objectPairs format', () => {
    getStroke(objectPairs)
  })
})

```

---
## packages/perfect-freehand/src/constants.ts
```
/**
 * Constants used throughout the stroke generation algorithm.
 * @internal
 */

const { PI } = Math

/**
 * Rate of change for simulated pressure.
 * Controls how quickly pressure changes based on drawing velocity.
 * Higher values make pressure more responsive to speed changes.
 */
export const RATE_OF_PRESSURE_CHANGE = 0.275

/**
 * PI with a tiny offset to fix browser rendering artifacts.
 * Some browsers render strokes incorrectly when using exact PI.
 */
export const FIXED_PI = PI + 0.0001

/**
 * Number of segments for rounded start caps.
 */
export const START_CAP_SEGMENTS = 13

/**
 * Number of segments for rounded end caps.
 * Higher than start caps for smoother appearance at stroke endings.
 */
export const END_CAP_SEGMENTS = 29

/**
 * Number of segments for sharp corner caps.
 */
export const CORNER_CAP_SEGMENTS = 13

/**
 * Pixels to skip at the end of a stroke to reduce noise.
 */
export const END_NOISE_THRESHOLD = 3

/**
 * Minimum interpolation factor for streamline.
 * Used when streamline is at maximum (1.0).
 */
export const MIN_STREAMLINE_T = 0.15

/**
 * Range for interpolation factor calculation.
 * Added to MIN_STREAMLINE_T based on (1 - streamline).
 */
export const STREAMLINE_T_RANGE = 0.85

/**
 * Minimum stroke radius to prevent invisible strokes.
 */
export const MIN_RADIUS = 0.01

/**
 * Default pressure for the first point of a stroke.
 * Lower than subsequent points to prevent fat starts,
 * since drawn lines almost always start slow.
 */
export const DEFAULT_FIRST_PRESSURE = 0.25

/**
 * Default pressure for subsequent points when no pressure is provided.
 */
export const DEFAULT_PRESSURE = 0.5

/**
 * Unit offset vector used as placeholder for initial vector
 * and for creating a second point when only one point is provided.
 */
export const UNIT_OFFSET: [number, number] = [1, 1]

```

---
## packages/perfect-freehand/src/getStroke.ts
```
import type { StrokeOptions, Vec2 } from './types'
import { getStrokeOutlinePoints } from './getStrokeOutlinePoints'
import { getStrokePoints } from './getStrokePoints'

/**
 * ## getStroke
 * @description Get an array of points describing a polygon that surrounds the input points.
 * @param points An array of points (as `[x, y, pressure]` or `{x, y, pressure}`). Pressure is optional in both cases.
 * @param options (optional) An object with options.
 * @param options.size	The base size (diameter) of the stroke.
 * @param options.thinning The effect of pressure on the stroke's size.
 * @param options.smoothing	How much to soften the stroke's edges.
 * @param options.easing	An easing function to apply to each point's pressure.
 * @param options.simulatePressure Whether to simulate pressure based on velocity.
 * @param options.start Cap, taper and easing for the start of the line.
 * @param options.end Cap, taper and easing for the end of the line.
 * @param options.last Whether to handle the points as a completed stroke.
 */

export function getStroke(
  points: (number[] | { x: number; y: number; pressure?: number })[],
  options: StrokeOptions = {} as StrokeOptions
): Vec2[] {
  return getStrokeOutlinePoints(getStrokePoints(points, options), options)
}

```

---
## packages/perfect-freehand/src/getStrokeOutlinePoints.ts
```
import {
  CORNER_CAP_SEGMENTS,
  END_CAP_SEGMENTS,
  END_NOISE_THRESHOLD,
  FIXED_PI,
  MIN_RADIUS,
  START_CAP_SEGMENTS,
} from './constants'
import { getStrokeRadius } from './getStrokeRadius'
import { simulatePressure } from './simulatePressure'
import type { StrokeOptions, StrokePoint, Vec2 } from './types'
import {
  add,
  addInto,
  dist2,
  dpr,
  lrpInto,
  mul,
  mulInto,
  neg,
  per,
  perInto,
  prj,
  rotAround,
  rotAroundInto,
  sub,
  subInto,
  uni,
} from './vec'

// Scratch buffers for allocation-free hot loop calculations
const _offset: Vec2 = [0, 0]
const _tl: Vec2 = [0, 0]
const _tr: Vec2 = [0, 0]

/**
 * Draw a dot (circle) for very short strokes.
 */
function drawDot(center: Vec2, radius: number): Vec2[] {
  const offsetPoint = add(center, [1, 1])
  const start = prj(center, uni(per(sub(center, offsetPoint))), -radius)
  const dotPts: Vec2[] = []
  const step = 1 / START_CAP_SEGMENTS
  for (let t = step; t <= 1; t += step) {
    dotPts.push(rotAround(start, center, FIXED_PI * 2 * t))
  }
  return dotPts
}

/**
 * Draw a rounded start cap by rotating points from right to left around the start point.
 */
function drawRoundStartCap(
  center: Vec2,
  rightPoint: Vec2,
  segments: number
): Vec2[] {
  const cap: Vec2[] = []
  const step = 1 / segments
  for (let t = step; t <= 1; t += step) {
    cap.push(rotAround(rightPoint, center, FIXED_PI * t))
  }
  return cap
}

/**
 * Draw a flat start cap with squared-off edges.
 */
function drawFlatStartCap(
  center: Vec2,
  leftPoint: Vec2,
  rightPoint: Vec2
): Vec2[] {
  const cornersVector = sub(leftPoint, rightPoint)
  const offsetA = mul(cornersVector, 0.5)
  const offsetB = mul(cornersVector, 0.51)
  return [
    sub(center, offsetA),
    sub(center, offsetB),
    add(center, offsetB),
    add(center, offsetA),
  ]
}

/**
 * Draw a rounded end cap (1.5 turns to handle sharp end turns correctly).
 */
function drawRoundEndCap(
  center: Vec2,
  direction: Vec2,
  radius: number,
  segments: number
): Vec2[] {
  const cap: Vec2[] = []
  const start = prj(center, direction, radius)
  const step = 1 / segments
  for (let t = step; t < 1; t += step) {
    cap.push(rotAround(start, center, FIXED_PI * 3 * t))
  }
  return cap
}

/**
 * Draw a flat end cap with squared-off edges.
 */
function drawFlatEndCap(center: Vec2, direction: Vec2, radius: number): Vec2[] {
  return [
    add(center, mul(direction, radius)),
    add(center, mul(direction, radius * 0.99)),
    sub(center, mul(direction, radius * 0.99)),
    sub(center, mul(direction, radius)),
  ]
}

/**
 * Compute the taper distance from a taper option value.
 * - false or undefined: no taper (0)
 * - true: taper the full length (max of size and totalLength)
 * - number: use that exact taper distance
 */
function computeTaperDistance(
  taper: boolean | number | undefined,
  size: number,
  totalLength: number
): number {
  if (taper === false || taper === undefined) return 0
  if (taper === true) return Math.max(size, totalLength)
  return taper
}

/**
 * Compute the initial pressure by averaging the first few points.
 * This prevents "fat starts" since drawn lines almost always start slow.
 */
function computeInitialPressure(
  points: StrokePoint[],
  shouldSimulatePressure: boolean,
  size: number
): number {
  return points.slice(0, 10).reduce((acc, curr) => {
    let pressure = curr.pressure
    if (shouldSimulatePressure) {
      pressure = simulatePressure(acc, curr.distance, size)
    }
    return (acc + pressure) / 2
  }, points[0].pressure)
}

/**
 * ## getStrokeOutlinePoints
 * @description Get an array of points (as `[x, y]`) representing the outline of a stroke.
 * @param points An array of StrokePoints as returned from `getStrokePoints`.
 * @param options (optional) An object with options.
 * @param options.size	The base size (diameter) of the stroke.
 * @param options.thinning The effect of pressure on the stroke's size.
 * @param options.smoothing	How much to soften the stroke's edges.
 * @param options.easing	An easing function to apply to each point's pressure.
 * @param options.simulatePressure Whether to simulate pressure based on velocity.
 * @param options.start Cap, taper and easing for the start of the line.
 * @param options.end Cap, taper and easing for the end of the line.
 * @param options.last Whether to handle the points as a completed stroke.
 */
export function getStrokeOutlinePoints(
  points: StrokePoint[],
  options: Partial<StrokeOptions> = {} as Partial<StrokeOptions>
): Vec2[] {
  const {
    size = 16,
    smoothing = 0.5,
    thinning = 0.5,
    simulatePressure: shouldSimulatePressure = true,
    easing = (t) => t,
    start = {},
    end = {},
    last: isComplete = false,
  } = options

  const { cap: capStart = true, easing: taperStartEase = (t) => t * (2 - t) } =
    start

  const { cap: capEnd = true, easing: taperEndEase = (t) => --t * t * t + 1 } =
    end

  // We can't do anything with an empty array or a stroke with negative size.
  if (points.length === 0 || size <= 0) {
    return []
  }

  // The total length of the line
  const totalLength = points[points.length - 1].runningLength

  const taperStart = computeTaperDistance(start.taper, size, totalLength)
  const taperEnd = computeTaperDistance(end.taper, size, totalLength)

  // The minimum allowed distance between points (squared)
  const minDistance = Math.pow(size * smoothing, 2)

  // Our collected left and right points
  const leftPts: Vec2[] = []
  const rightPts: Vec2[] = []

  // Previous pressure (averaged from first few points to prevent fat starts)
  let prevPressure = computeInitialPressure(
    points,
    shouldSimulatePressure,
    size
  )

  // The current radius
  let radius = getStrokeRadius(
    size,
    thinning,
    points[points.length - 1].pressure,
    easing
  )

  // The radius of the first saved point
  let firstRadius: number | undefined = undefined

  // Previous vector
  let prevVector = points[0].vector

  // Previous left and right points
  let prevLeftPoint = points[0].point
  let prevRightPoint = prevLeftPoint

  // Temporary left and right points
  let tempLeftPoint: Vec2 = prevLeftPoint
  let tempRightPoint: Vec2 = prevRightPoint

  // Keep track of whether the previous point is a sharp corner
  // ... so that we don't detect the same corner twice
  let isPrevPointSharpCorner = false

  /*
    Find the outline's left and right points

    Iterating through the points and populate the rightPts and leftPts arrays,
    skipping the first and last pointsm, which will get caps later on.
  */

  for (let i = 0; i < points.length; i++) {
    let { pressure } = points[i]
    const { point, vector, distance, runningLength } = points[i]
    const isLastPoint = i === points.length - 1

    // Removes noise from the end of the line
    if (!isLastPoint && totalLength - runningLength < END_NOISE_THRESHOLD) {
      continue
    }

    /*
      Calculate the radius

      If not thinning, the current point's radius will be half the size; or
      otherwise, the size will be based on the current (real or simulated)
      pressure.
    */

    if (thinning) {
      if (shouldSimulatePressure) {
        // If we're simulating pressure, then do so based on the distance
        // between the current point and the previous point, and the size
        // of the stroke. Otherwise, use the input pressure.
        pressure = simulatePressure(prevPressure, distance, size)
      }

      radius = getStrokeRadius(size, thinning, pressure, easing)
    } else {
      radius = size / 2
    }

    if (firstRadius === undefined) {
      firstRadius = radius
    }

    /*
      Apply tapering

      If the current length is within the taper distance at either the
      start or the end, calculate the taper strengths. Apply the smaller
      of the two taper strengths to the radius.
    */

    const taperStartStrength =
      runningLength < taperStart
        ? taperStartEase(runningLength / taperStart)
        : 1

    const taperEndStrength =
      totalLength - runningLength < taperEnd
        ? taperEndEase((totalLength - runningLength) / taperEnd)
        : 1

    radius = Math.max(
      MIN_RADIUS,
      radius * Math.min(taperStartStrength, taperEndStrength)
    )

    /* Add points to left and right */

    /*
      Handle sharp corners

      Find the difference (dot product) between the current and next vector.
      If the next vector is at more than a right angle to the current vector,
      draw a cap at the current point.
    */

    const nextVector = (!isLastPoint ? points[i + 1] : points[i]).vector
    const nextDpr = !isLastPoint ? dpr(vector, nextVector) : 1.0
    const prevDpr = dpr(vector, prevVector)

    const isPointSharpCorner = prevDpr < 0 && !isPrevPointSharpCorner
    const isNextPointSharpCorner = nextDpr !== null && nextDpr < 0

    if (isPointSharpCorner || isNextPointSharpCorner) {
      // It's a sharp corner. Draw a rounded cap and move on to the next point
      // Considering saving these and drawing them later? So that we can avoid
      // crossing future points.

      // Use mutable operations for the offset calculation
      perInto(_offset, prevVector)
      mulInto(_offset, _offset, radius)

      const step = 1 / CORNER_CAP_SEGMENTS
      for (let t = 0; t <= 1; t += step) {
        // Calculate left point: rotate (point - offset) around point
        subInto(_tl, point, _offset)
        rotAroundInto(_tl, _tl, point, FIXED_PI * t)
        tempLeftPoint = [_tl[0], _tl[1]]
        leftPts.push(tempLeftPoint)

        // Calculate right point: rotate (point + offset) around point
        addInto(_tr, point, _offset)
        rotAroundInto(_tr, _tr, point, FIXED_PI * -t)
        tempRightPoint = [_tr[0], _tr[1]]
        rightPts.push(tempRightPoint)
      }

      prevLeftPoint = tempLeftPoint
      prevRightPoint = tempRightPoint

      if (isNextPointSharpCorner) {
        isPrevPointSharpCorner = true
      }
      continue
    }

    isPrevPointSharpCorner = false

    // Handle the last point
    if (isLastPoint) {
      perInto(_offset, vector)
      mulInto(_offset, _offset, radius)
      leftPts.push(sub(point, _offset))
      rightPts.push(add(point, _offset))
      continue
    }

    /*
      Add regular points

      Project points to either side of the current point, using the
      calculated size as a distance. If a point's distance to the
      previous point on that side greater than the minimum distance
      (or if the corner is kinda sharp), add the points to the side's
      points array.
    */

    // Use mutable operations for offset calculation
    lrpInto(_offset, nextVector, vector, nextDpr)
    perInto(_offset, _offset)
    mulInto(_offset, _offset, radius)

    subInto(_tl, point, _offset)
    tempLeftPoint = [_tl[0], _tl[1]]

    if (i <= 1 || dist2(prevLeftPoint, tempLeftPoint) > minDistance) {
      leftPts.push(tempLeftPoint)
      prevLeftPoint = tempLeftPoint
    }

    addInto(_tr, point, _offset)
    tempRightPoint = [_tr[0], _tr[1]]

    if (i <= 1 || dist2(prevRightPoint, tempRightPoint) > minDistance) {
      rightPts.push(tempRightPoint)
      prevRightPoint = tempRightPoint
    }

    // Set variables for next iteration
    prevPressure = pressure
    prevVector = vector
  }

  /*
    Drawing caps

    Now that we have our points on either side of the line, we need to
    draw caps at the start and end. Tapered lines don't have caps, but
    may have dots for very short lines.
  */

  const firstPoint: Vec2 = [points[0].point[0], points[0].point[1]]

  const lastPoint: Vec2 =
    points.length > 1
      ? [points[points.length - 1].point[0], points[points.length - 1].point[1]]
      : add(points[0].point, [1, 1])

  const startCap: Vec2[] = []

  const endCap: Vec2[] = []

  // Draw a dot for very short or completed strokes
  if (points.length === 1) {
    if (!(taperStart || taperEnd) || isComplete) {
      return drawDot(firstPoint, firstRadius || radius)
    }
  } else {
    // Draw start cap (unless tapered)
    if (taperStart || (taperEnd && points.length === 1)) {
      // The start point is tapered, noop
    } else if (capStart) {
      startCap.push(
        ...drawRoundStartCap(firstPoint, rightPts[0], START_CAP_SEGMENTS)
      )
    } else {
      startCap.push(...drawFlatStartCap(firstPoint, leftPts[0], rightPts[0]))
    }

    // Draw end cap (unless tapered)
    const direction = per(neg(points[points.length - 1].vector))

    if (taperEnd || (taperStart && points.length === 1)) {
      // Tapered end - push the last point to the line
      endCap.push(lastPoint)
    } else if (capEnd) {
      endCap.push(
        ...drawRoundEndCap(lastPoint, direction, radius, END_CAP_SEGMENTS)
      )
    } else {
      endCap.push(...drawFlatEndCap(lastPoint, direction, radius))
    }
  }

  /*
    Return the points in the correct winding order: begin on the left side, then
    continue around the end cap, then come back along the right side, and finally
    complete the start cap.
  */

  return leftPts.concat(endCap, rightPts.reverse(), startCap)
}

```

---
## packages/perfect-freehand/src/getStrokePoints.ts
```
import {
  DEFAULT_FIRST_PRESSURE,
  DEFAULT_PRESSURE,
  MIN_STREAMLINE_T,
  STREAMLINE_T_RANGE,
  UNIT_OFFSET,
} from './constants'
import type { StrokeOptions, StrokePoint, Vec2 } from './types'
import { add, dist, isEqual, lrp, subInto, uni } from './vec'

// Scratch buffer for allocation-free vector calculation in hot loop
const _vectorDiff: Vec2 = [0, 0]

/**
 * Check if a pressure value is valid (defined and non-negative).
 * Returns false for undefined, NaN, and negative values.
 */
function isValidPressure(pressure: number | undefined): pressure is number {
  return pressure != null && pressure >= 0
}

/**
 * ## getStrokePoints
 * @description Get an array of points as objects with an adjusted point, pressure, vector, distance, and runningLength.
 * @param points An array of points (as `[x, y, pressure]` or `{x, y, pressure}`). Pressure is optional in both cases.
 * @param options (optional) An object with options.
 * @param options.size	The base size (diameter) of the stroke.
 * @param options.thinning The effect of pressure on the stroke's size.
 * @param options.smoothing	How much to soften the stroke's edges.
 * @param options.easing	An easing function to apply to each point's pressure.
 * @param options.simulatePressure Whether to simulate pressure based on velocity.
 * @param options.start Cap, taper and easing for the start of the line.
 * @param options.end Cap, taper and easing for the end of the line.
 * @param options.last Whether to handle the points as a completed stroke.
 */
export function getStrokePoints<
  T extends number[],
  K extends { x: number; y: number; pressure?: number },
>(points: (T | K)[], options = {} as StrokeOptions): StrokePoint[] {
  const { streamline = 0.5, size = 16, last: isComplete = false } = options

  // If we don't have any points, return an empty array.
  if (points.length === 0) return []

  // Find the interpolation level between points.
  const t = MIN_STREAMLINE_T + (1 - streamline) * STREAMLINE_T_RANGE

  // Whatever the input is, make sure that the points are in number[][].
  let pts = Array.isArray(points[0])
    ? (points as T[])
    : (points as K[]).map(({ x, y, pressure = DEFAULT_PRESSURE }) => [
        x,
        y,
        pressure,
      ])

  // Add extra points between the two, to help avoid "dash" lines
  // for strokes with tapered start and ends. Don't mutate the
  // input array!
  if (pts.length === 2) {
    const last = pts[1]
    pts = pts.slice(0, -1)
    for (let i = 1; i < 5; i++) {
      pts.push(lrp(pts[0] as Vec2, last as Vec2, i / 4))
    }
  }

  // If there's only one point, add another point at a 1pt offset.
  // Don't mutate the input array!
  if (pts.length === 1) {
    pts = [...pts, [...add(pts[0] as Vec2, UNIT_OFFSET), ...pts[0].slice(2)]]
  }

  // The strokePoints array will hold the points for the stroke.
  // Start it out with the first point, which needs no adjustment.
  const strokePoints: StrokePoint[] = [
    {
      point: [pts[0][0], pts[0][1]],
      pressure: isValidPressure(pts[0][2]) ? pts[0][2] : DEFAULT_FIRST_PRESSURE,
      vector: [...UNIT_OFFSET],
      distance: 0,
      runningLength: 0,
    },
  ]

  // A flag to see whether we've already reached out minimum length
  let hasReachedMinimumLength = false

  // We use the runningLength to keep track of the total distance
  let runningLength = 0

  // We're set this to the latest point, so we can use it to calculate
  // the distance and vector of the next point.
  let prev = strokePoints[0]

  const max = pts.length - 1

  // Iterate through all of the points, creating StrokePoints.
  for (let i = 1; i < pts.length; i++) {
    const point: Vec2 =
      isComplete && i === max
        ? // If we're at the last point, and `options.last` is true,
          // then add the actual input point.
          [pts[i][0], pts[i][1]]
        : // Otherwise, using the t calculated from the streamline
          // option, interpolate a new point between the previous
          // point the current point.
          lrp(prev.point, pts[i] as Vec2, t)

    // If the new point is the same as the previous point, skip ahead.
    if (isEqual(prev.point, point)) continue

    // How far is the new point from the previous point?
    const distance = dist(point, prev.point)

    // Add this distance to the total "running length" of the line.
    runningLength += distance

    // At the start of the line, we wait until the new point is a
    // certain distance away from the original point, to avoid noise
    if (i < max && !hasReachedMinimumLength) {
      if (runningLength < size) continue
      hasReachedMinimumLength = true
      // TODO: Backfill the missing points so that tapering works correctly.
    }
    // Create a new strokepoint (it will be the new "previous" one).
    // Use scratch buffer for vector difference to reduce allocations
    subInto(_vectorDiff, prev.point, point)
    prev = {
      // The adjusted point
      point,
      // The input pressure (or default if not specified)
      pressure: isValidPressure(pts[i][2]) ? pts[i][2] : DEFAULT_PRESSURE,
      // The vector from the current point to the previous point
      vector: uni(_vectorDiff),
      // The distance between the current point and the previous point
      distance,
      // The total distance so far
      runningLength,
    }

    // Push it to the strokePoints array.
    strokePoints.push(prev)
  }

  // Set the vector of the first point to be the same as the second point.
  strokePoints[0].vector = strokePoints[1]?.vector || [0, 0]

  return strokePoints
}

```

---
## packages/perfect-freehand/src/getStrokeRadius.ts
```
/**
 * Compute a radius based on the pressure.
 * @param size
 * @param thinning
 * @param pressure
 * @param easing
 * @internal
 */
export function getStrokeRadius(
  size: number,
  thinning: number,
  pressure: number,
  easing: (t: number) => number = (t) => t
) {
  return size * easing(0.5 - thinning * (0.5 - pressure))
}

```

---
## packages/perfect-freehand/src/index.ts
```
import { getStroke } from './getStroke'

export default getStroke

export * from './getStrokeOutlinePoints'
export * from './getStrokePoints'
export * from './getStroke'
export * from './types'

```

---
## packages/perfect-freehand/src/simulatePressure.ts
```
import { RATE_OF_PRESSURE_CHANGE } from './constants'

const { min } = Math

/**
 * Simulate pressure based on the distance between points and stroke size.
 * This creates a natural-looking pressure effect based on drawing velocity.
 *
 * @param prevPressure The previous pressure value
 * @param distance The distance from the previous point
 * @param size The base stroke size
 * @returns The simulated pressure value (0-1)
 * @internal
 */
export function simulatePressure(
  prevPressure: number,
  distance: number,
  size: number
): number {
  // Speed of change - how fast should the pressure be changing?
  const sp = min(1, distance / size)
  // Rate of change - how much of a change is there?
  const rp = min(1, 1 - sp)
  // Accelerate the pressure
  return min(
    1,
    prevPressure + (rp - prevPressure) * (sp * RATE_OF_PRESSURE_CHANGE)
  )
}

```

---
## packages/perfect-freehand/src/test/__snapshots__/getStrokeOutlinePoints.spec.ts.snap
```
// Vitest Snapshot v1, https://vitest.dev/guide/snapshot.html

exports[`getStrokeOutlinePoints > gets stroke outline points on a line with a many points > get-stroke-outline-points-many-points 1`] = `
[
  [
    -4.7870689199405465,
    -3.409507067976618,
  ],
  [
    0.5508495821598389,
    -10.853391824710275,
  ],
  [
    10.487263712280766,
    -25.70547175940249,
  ],
  [
    16.909302387744244,
    -34.79842438528664,
  ],
  [
    23.53504451646879,
    -44.502838180176255,
  ],
  [
    30.392699457210753,
    -54.98003015785006,
  ],
  [
    37.74339990102968,
    -66.54666595477848,
  ],
  [
    45.492278070157795,
    -78.55740883476514,
  ],
  [
    53.41943624372377,
    -91.07701326875332,
  ],
  [
    61.11663417290783,
    -103.13773016048455,
  ],
  [
    66.83916275239665,
    -112.8234188226388,
  ],
  [
    72.2686181495529,
    -121.89389447146331,
  ],
  [
    77.1070920654364,
    -130.19614306631112,
  ],
  [
    81.56386517750026,
    -137.7900260266369,
  ],
  [
    86.225083882178,
    -144.79556338527095,
  ],
  [
    94.22836246806321,
    -157.6734732272444,
  ],
  [
    101.85858473906248,
    -170.05569306449985,
  ],
  [
    108.23814675691673,
    -179.39482312230325,
  ],
  [
    113.11338626008067,
    -186.94785496465755,
  ],
  [
    118.62323256145517,
    -195.59381676477452,
  ],
  [
    119.93325669186845,
    -197.119222029652,
  ],
  [
    121.4856479506413,
    -198.42903103110712,
  ],
  [
    123.30639427690807,
    -199.32925381241918,
  ],
  [
    125.28967380863872,
    -199.76756938324158,
  ],
  [
    127.32021824626513,
    -199.7185028220039,
  ],
  [
    129.28001225166767,
    -199.1849058795507,
  ],
  [
    131.05515250517186,
    -198.1977912352483,
  ],
  [
    132.5424677718394,
    -196.81453003860292,
  ],
  [
    133.6555152184904,
    -195.11551749535585,
  ],
  [
    134.32960447522913,
    -193.19950029434835,
  ],
  [
    134.52555744278206,
    -191.1778374453267,
  ],
  [
    134.23198532546817,
    -189.1680280880634,
  ],
  [
    133.46595054853915,
    -187.28688243683317,
  ],
  [
    132.27197508922214,
    -185.64373276527067,
  ],
  [
    135.3238949673716,
    -174.60614425031852,
  ],
  [
    134.40796654502861,
    -156.5654560983854,
  ],
  [
    131.40265736852416,
    -141.3091951068142,
  ],
  [
    128.46533458044902,
    -127.02351557922663,
  ],
  [
    124.99589393006602,
    -112.06407928892905,
  ],
  [
    121.41174181056502,
    -96.26573617805788,
  ],
  [
    117.6604945096032,
    -79.01402032163087,
  ],
  [
    113.75485310869797,
    -61.49424948296114,
  ],
  [
    109.76414300596984,
    -43.80400620029065,
  ],
  [
    106.02491274195988,
    -26.880431802191975,
  ],
  [
    103.14655799826791,
    -11.367373620209019,
  ],
  [
    100.81906406209607,
    3.2092015092298887,
  ],
  [
    98.75189963948858,
    17.140026089225994,
  ],
  [
    97.15696861228545,
    30.03644961395648,
  ],
  [
    96.25181867630182,
    41.50113153346337,
  ],
  [
    95.53681323750074,
    52.05969003852795,
  ],
  [
    95.15198424587182,
    61.83366998223893,
  ],
  [
    95.13648775167786,
    76.51487184148942,
  ],
  [
    95.46900532851154,
    88.48534369509058,
  ],
  [
    95.84937355209802,
    97.50366709174861,
  ],
  [
    96.31956110411606,
    105.86899720252657,
  ],
  [
    96.42201088671735,
    107.41722242825804,
  ],
  [
    96.19339873023004,
    109.29002762522434,
  ],
  [
    95.52322444102498,
    111.05369688162311,
  ],
  [
    94.45043858027876,
    112.60572565740684,
  ],
  [
    93.03739151262258,
    113.85590996720519,
  ],
  [
    91.36620960002034,
    114.73158904019304,
  ],
  [
    89.53402201375263,
    115.18186836750472,
  ],
  [
    87.64731558241832,
    115.1805776934806,
  ],
  [
    85.81574577245304,
    114.7277920321556,
  ],
  [
    84.14576350726794,
    113.84982730744,
  ],
  [
    82.73442823457935,
    112.59771087038521,
  ],
  [
    81.66376682674725,
    111.04421578714333,
  ],
  [
    80.99600617509962,
    109.27963126494303,
  ],
  [
    80.76995656008484,
    107.40651503912324,
  ],
  [
    78.74460035174697,
    99.51102050737828,
  ],
  [
    74.36127774786802,
    85.64352758410783,
  ],
  [
    71.34682583138213,
    77.14068673706913,
  ],
  [
    67.91963640005311,
    66.68641534776448,
  ],
  [
    63.745203196747696,
    55.17644639601926,
  ],
  [
    59.13877102546526,
    43.40541226397938,
  ],
  [
    54.34836607737416,
    31.80340092980233,
  ],
  [
    49.26159908136444,
    20.164206653849508,
  ],
  [
    44.32938615038735,
    8.518469858959886,
  ],
  [
    39.688381992915126,
    -2.2387370265287476,
  ],
  [
    35.26372536257266,
    -11.926273297805608,
  ],
  [
    30.959687487414065,
    -21.235473627045142,
  ],
  [
    26.985316659740292,
    -29.791475184727044,
  ],
  [
    20.67178511289104,
    -42.525503240030126,
  ],
  [
    15.283350617750273,
    -52.48757162017931,
  ],
  [
    10.72283116470662,
    -59.405717004495735,
  ],
  [
    6.812014813329286,
    -65.54894112195734,
  ],
  [
    5.34663135357798,
    -67.70036269475662,
  ],
  [
    4.644934202531846,
    -70.20707061077566,
  ],
  [
    4.780391237135472,
    -72.80661188950066,
  ],
  [
    5.738820070108675,
    -75.22681387283684,
  ],
  [
    7.4198729496385205,
    -77.21428077425765,
  ],
  [
    9.64754319548337,
    -78.560924284544,
  ],
  [
    12.188593144855435,
    -79.12575047268956,
  ],
  [
    14.776974197283414,
    -78.84962188769585,
  ],
  [
    17.14168217331186,
    -77.76144926530257,
  ],
  [
    19.035131523628316,
    -75.975164566324,
  ],
  [
    20.25907760143256,
    -73.67779227027653,
  ],
  [
    20.685372929288096,
    -71.10986786300373,
  ],
  [
    20.269384273837417,
    -68.54025370781328,
  ],
  [
    19.054665757116553,
    -66.23798908506586,
  ],
  [
    17.168398728480714,
    -64.444121708502,
  ],
  [
    14.80807584375423,
    -63.3464699659829,
  ],
  [
    12.220823532032673,
    -63.05995828470223,
  ],
  [
    9.67752779332159,
    -63.61458451332184,
  ],
  [
    7.444472362828884,
    -64.95227913929813,
  ],
  [
    5.755458733596541,
    -66.93298518217429,
  ],
  [
    4.787327078461473,
    -69.3493221964056,
  ],
  [
    4.641441037278266,
    -71.94829905875098,
  ],
  [
    5.3330749170689735,
    -74.45780220565963,
  ],
  [
    6.789814468045898,
    -76.61508599520573,
  ],
  [
    8.859138674679858,
    -78.19428224515616,
  ],
  [
    11.32438874628773,
    -79.0300486912738,
  ],
  [
    13.927452349609373,
    -79.03488036602924,
  ],
  [
    16.395788038234947,
    -78.20827139180011,
  ],
  [
    18.470960413988006,
    -76.6367679463918,
  ],
  [
    18.469297239951885,
    -76.638516788245,
  ],
  [
    23.728589484320054,
    -67.79036491954464,
  ],
  [
    28.259019572960376,
    -59.554176394278954,
  ],
  [
    33.349491156408774,
    -48.421432621521866,
  ],
  [
    38.972942605456026,
    -35.143124095219285,
  ],
  [
    42.668762045200374,
    -26.517991096584762,
  ],
  [
    46.80984959023685,
    -17.107973593541775,
  ],
  [
    51.1689611775994,
    -7.2230772128426555,
  ],
  [
    55.84494610804276,
    3.479868234822921,
  ],
  [
    60.95718818232176,
    14.79040558671775,
  ],
  [
    66.57221785429451,
    26.44251132310081,
  ],
  [
    71.92161014209849,
    37.96133935187074,
  ],
  [
    77.32701691303012,
    49.698429447548904,
  ],
  [
    82.5462485833856,
    61.47869836729639,
  ],
  [
    86.42400534463177,
    71.5437013469928,
  ],
  [
    89.94324921389257,
    80.64128835799266,
  ],
  [
    94.50827564342275,
    95.23186430244567,
  ],
  [
    96.42201134382653,
    107.41643982549144,
  ],
  [
    96.19358646900167,
    109.28926787430932,
  ],
  [
    95.52358855007283,
    111.05300413931856,
  ],
  [
    94.45095789756785,
    112.60514018592802,
  ],
  [
    93.03803585540767,
    113.855465794182,
  ],
  [
    91.3669415190685,
    114.73131198098243,
  ],
  [
    89.5347989698944,
    115.18177452480103,
  ],
  [
    87.6480924189262,
    115.18067252142619,
  ],
  [
    85.81647733955272,
    114.72807001934582,
  ],
  [
    84.1464072862452,
    113.85027229724626,
  ],
  [
    82.7349468089698,
    112.5982969999791,
  ],
  [
    81.66413005698293,
    111.0449089906453,
  ],
  [
    80.99619295022218,
    109.28039125333297,
  ],
  [
    80.76995602471538,
    107.40729764184022,
  ],
  [
    81.05286020607011,
    103.10263176921475,
  ],
  [
    81.61400404437686,
    93.24889915299345,
  ],
  [
    82.21483023048896,
    82.44537131294317,
  ],
  [
    83.18846311016978,
    69.19457134140492,
  ],
  [
    83.9382435674237,
    61.054440839366976,
  ],
  [
    84.92894150491934,
    51.03422768160232,
  ],
  [
    86.25723284578287,
    40.458121146605315,
  ],
  [
    87.77336569598853,
    28.72105219278804,
  ],
  [
    89.80850430436428,
    15.7259250456917,
  ],
  [
    92.14854753691519,
    1.7841213992608547,
  ],
  [
    94.62857099106155,
    -12.889329060090944,
  ],
  [
    97.34902062800934,
    -28.711072963776186,
  ],
  [
    100.76920994881625,
    -45.71534016780618,
  ],
  [
    104.30159977698617,
    -63.42957404419856,
  ],
  [
    107.56983061732264,
    -80.95121388790268,
  ],
  [
    110.46673339753966,
    -98.32927554739545,
  ],
  [
    112.88571814320935,
    -114.3715607652393,
  ],
  [
    115.08569640625693,
    -129.16649477207864,
  ],
  [
    116.69461187584118,
    -143.26747028513412,
  ],
  [
    117.62272140476864,
    -157.55608277807076,
  ],
  [
    117.82643868218716,
    -174.5510396429664,
  ],
  [
    118.10962295627576,
    -188.5035185962929,
  ],
  [
    119.93268297910122,
    -197.11860503635728,
  ],
  [
    121.48494324921218,
    -198.42856927038895,
  ],
  [
    123.30559954409723,
    -199.32897412183223,
  ],
  [
    125.2888352343545,
    -199.7674880184159,
  ],
  [
    127.31938456848428,
    -199.71862451186698,
  ],
  [
    129.27923192378202,
    -199.18522355148195,
  ],
  [
    131.05447087987474,
    -198.19828642614019,
  ],
  [
    132.54192446522515,
    -196.81517396793754,
  ],
  [
    133.65514180756495,
    -195.11627273793,
  ],
  [
    134.32942266265303,
    -193.20032295542816,
  ],
  [
    134.52557779551077,
    -191.17867971181153,
  ],
  [
    134.23220666060013,
    -189.16884100738562,
  ],
  [
    133.4663600020661,
    -187.28761876208353,
  ],
  [
    132.27254886368584,
    -185.64434970119106,
  ],
  [
    131.22145893643386,
    -184.8843103079631,
  ],
  [
    125.96085426728841,
    -177.72755591680487,
  ],
  [
    120.40768139988137,
    -170.33331984830028,
  ],
  [
    113.85502001862912,
    -162.01926761239986,
  ],
  [
    105.74348271771476,
    -150.20198650864697,
  ],
  [
    101.20690262407587,
    -143.5511512200893,
  ],
  [
    92.07468191872637,
    -131.209216754576,
  ],
  [
    87.23161825975811,
    -123.94621473388507,
  ],
  [
    81.93061987199184,
    -115.82309404132988,
  ],
  [
    76.16395710517682,
    -107.07436211447894,
  ],
  [
    70.0420762822013,
    -97.54876738794232,
  ],
  [
    62.63357758405237,
    -85.48605106149196,
  ],
  [
    55.13315939141299,
    -72.58027978664668,
  ],
  [
    47.87115985980247,
    -60.379072960800826,
  ],
  [
    40.83369321196069,
    -48.31898984449831,
  ],
  [
    34.05286881600848,
    -37.418462815555,
  ],
  [
    27.373075439879276,
    -27.36912993802174,
  ],
  [
    21.11680350218738,
    -18.605627668028017,
  ],
  [
    10.13646067811521,
    -3.556971148710227,
  ],
  [
    4.382856963418741,
    3.5705125027592417,
  ],
  [
    3.4143777563645665,
    4.566380432591424,
  ],
  [
    2.2357083447341997,
    5.301528938848113,
  ],
  [
    0.9153530501111424,
    5.733231155804868,
  ],
  [
    -0.46994901574448544,
    5.836396530328719,
  ],
  [
    -1.839684031677017,
    5.6050290860051355,
  ],
  [
    -3.1142429342037286,
    5.052575909568958,
  ],
  [
    -4.219548300024874,
    4.2111456055915575,
  ],
  [
    -5.091359729346379,
    3.1296421428745345,
  ],
  [
    -5.679007500934192,
    1.8709225534852265,
  ],
  [
    -5.94833749869312,
    0.5081436790996228,
  ],
  [
    -5.883696250498996,
    -0.8794897080730903,
  ],
  [
    -5.48884070873402,
    -2.211328290372765,
  ],
  [
    -4.786719896037779,
    -3.4099655468199694,
  ],
]
`;

exports[`getStrokeOutlinePoints > gets stroke outline points with a single point > get-stroke-outline-points-one-point 1`] = `
[
  [
    469.8101723753737,
    282.75982762462627,
  ],
  [
    470.9648255891402,
    284.36732752782905,
  ],
  [
    471.5457396171903,
    286.2593684562639,
  ],
  [
    471.49209260744067,
    288.23785322527357,
  ],
  [
    470.8095014159735,
    290.0956339572734,
  ],
  [
    469.5694335207221,
    291.63820051921647,
  ],
  [
    467.90172435766533,
    292.7040457848694,
  ],
  [
    465.9809835164078,
    293.1815754735625,
  ],
  [
    464.00831307005535,
    293.0207921008339,
  ],
  [
    462.19025213507564,
    292.2385297282511,
  ],
  [
    460.71715217128246,
    290.91669143272065,
  ],
  [
    459.7432471337456,
    289.19367403271605,
  ],
  [
    459.37050513698114,
    287.2498779048502,
  ],
  [
    459.63795236644467,
    285.28881901682297,
  ],
  [
    460.5175870266121,
    283.51582075188014,
  ],
  [
    461.9173111363629,
    282.11651649638725,
  ],
  [
    463.69057321191497,
    281.2374137752749,
  ],
  [
    465.65171224586214,
    280.9705548755041,
  ],
  [
    467.5953964636598,
    281.34387999432477,
  ],
  [
    469.31812161462176,
    282.31830189324813,
  ],
  [
    470.63951792068696,
    283.79179834223453,
  ],
  [
    471.4212348397956,
    285.61009387410974,
  ],
  [
    471.5814264041639,
    287.5828124667031,
  ],
  [
    471.10332051471596,
    289.50340996262287,
  ],
  [
    470.03697498428465,
    291.17079929705784,
  ],
  [
    468.49403647139405,
    292.4104043665446,
  ],
  [
    466.63605104564004,
    293.09243819308386,
  ],
  [
    464.65755027155956,
    293.14549165499756,
  ],
  [
    462.76568370247224,
    292.56401004081863,
  ],
  [
    461.15853026756594,
    291.4088746290478,
  ],
  [
    461.1598276246263,
    291.4101723753737,
  ],
  [
    460.09608311652863,
    290.3702702486252,
  ],
  [
    459.31212368387924,
    289.1060090336526,
  ],
  [
    458.8535130857379,
    287.6908676516711,
  ],
  [
    458.74690579161626,
    286.20709418629167,
  ],
  [
    458.99849782245764,
    284.740925621037,
  ],
  [
    459.5936666376085,
    283.37757574180716,
  ],
  [
    460.49782099756845,
    282.19628250763986,
  ],
  [
    461.65841140845504,
    281.26570273680767,
  ],
  [
    463.0079843010575,
    280.63992176931447,
  ],
  [
    464.46810243544826,
    280.3553100243932,
  ],
  [
    465.9539036770533,
    280.42840915003103,
  ],
  [
    467.37903318790035,
    280.85497062161136,
  ],
  [
    468.6606623738596,
    281.61020266636405,
  ],
]
`;

exports[`getStrokeOutlinePoints > gets stroke outline points with duplicates > get-stroke-outline-points-duplicates 1`] = `
[
  [
    4.224688080042079,
    -4.224688080042079,
  ],
  [
    10.168344244742169,
    1.3316557552578319,
  ],
  [
    65.80475920006808,
    57.417924979619414,
  ],
  [
    87.50286525240143,
    79.86677552396576,
  ],
  [
    96.87876278474482,
    89.25333454521123,
  ],
  [
    102.96676306431297,
    94.52834701591033,
  ],
  [
    103.75529212050765,
    95.18012966358725,
  ],
  [
    104.65681228214318,
    96.33084424767203,
  ],
  [
    105.25674162717746,
    97.66387366851295,
  ],
  [
    105.52021223388954,
    99.10174219353863,
  ],
  [
    105.4319111782382,
    100.5608808365166,
  ],
  [
    104.99697052172671,
    101.95648439095966,
  ],
  [
    104.2406690357471,
    103.20744031271143,
  ],
  [
    103.2069629981992,
    104.24104298482376,
  ],
  [
    101.95593145255374,
    104.99721937142988,
  ],
  [
    100.56028441102313,
    105.43202046541147,
  ],
  [
    99.1011369452353,
    105.52017560675725,
  ],
  [
    97.66329477445959,
    105.25656121451026,
  ],
  [
    96.33032535321821,
    104.65649856953375,
  ],
  [
    95.17970092690302,
    103.75486334094761,
  ],
  [
    38.43703385226901,
    46.11052040597133,
  ],
  [
    14.406898944853781,
    21.525811614898366,
  ],
  [
    13.456662205181654,
    20.202898857344188,
  ],
  [
    12.978591520873394,
    18.64581939683893,
  ],
  [
    13.022741018774472,
    17.017599863926556,
  ],
  [
    13.584488234800315,
    15.488715273511204,
  ],
  [
    14.605018087146153,
    14.219240245795694,
  ],
  [
    15.977480830877656,
    13.342089151290704,
  ],
  [
    17.558179254431163,
    12.949099941136309,
  ],
  [
    19.181613815596755,
    13.08141868937475,
  ],
  [
    20.677810487275295,
    13.725191588136706,
  ],
  [
    21.890117082984474,
    14.813015444982257,
  ],
  [
    22.691604782135684,
    16.230994814942065,
  ],
  [
    22.99835761105558,
    17.83066688367114,
  ],
  [
    22.778258467581374,
    19.444545563301126,
  ],
  [
    22.054351790135343,
    20.90365733005217,
  ],
  [
    20.902430798938884,
    22.055232796777343,
  ],
  [
    19.443101925847895,
    22.77870170812411,
  ],
  [
    17.829157289100394,
    22.998316678097225,
  ],
  [
    16.229577318203866,
    22.691083961367784,
  ],
  [
    14.811838458359269,
    21.889170904478913,
  ],
  [
    13.724378342439053,
    20.676538016171378,
  ],
  [
    13.08105433164165,
    19.180148279954956,
  ],
  [
    12.949222619718594,
    17.556674096220046,
  ],
  [
    13.342686021708426,
    15.976093640559247,
  ],
  [
    14.220248815558557,
    14.603894103912967,
  ],
  [
    15.4900299450988,
    13.583745139993574,
  ],
  [
    17.01908299087662,
    13.0224566146166,
  ],
  [
    18.647315695368288,
    12.978795584554788,
  ],
  [
    20.204251664601827,
    13.457333371181011,
  ],
  [
    21.526879291607308,
    14.407966941913791,
  ],
  [
    21.525811614898366,
    14.406898944853781,
  ],
  [
    46.11052040597133,
    38.43703385226901,
  ],
  [
    103.75486334094761,
    95.17970092690302,
  ],
  [
    104.65649856953375,
    96.33032535321821,
  ],
  [
    105.25656121451026,
    97.66329477445959,
  ],
  [
    105.52017560675725,
    99.1011369452353,
  ],
  [
    105.43202046541147,
    100.56028441102313,
  ],
  [
    104.99721937142988,
    101.95593145255374,
  ],
  [
    104.24104298482376,
    103.2069629981992,
  ],
  [
    103.20744031271143,
    104.2406690357471,
  ],
  [
    101.95648439095966,
    104.99697052172671,
  ],
  [
    100.5608808365166,
    105.4319111782382,
  ],
  [
    99.10174219353863,
    105.52021223388954,
  ],
  [
    97.66387366851295,
    105.25674162717746,
  ],
  [
    96.33084424767203,
    104.65681228214318,
  ],
  [
    95.18012966358725,
    103.75529212050765,
  ],
  [
    94.52834701591033,
    102.96676306431297,
  ],
  [
    89.25333454521123,
    96.87876278474482,
  ],
  [
    79.86677552396576,
    87.50286525240143,
  ],
  [
    57.417924979619414,
    65.80475920006808,
  ],
  [
    1.3316557552578319,
    10.168344244742169,
  ],
  [
    -4.224688080042079,
    4.224688080042079,
  ],
  [
    -5.112984132720486,
    3.0908529576555086,
  ],
  [
    -5.704113307372647,
    1.7773773161468955,
  ],
  [
    -5.963719148593695,
    0.36060042151410965,
  ],
  [
    -5.876713352694334,
    -1.077134586559814,
  ],
  [
    -5.448152700620184,
    -2.452266481853931,
  ],
  [
    -4.702945157605631,
    -3.68487253400345,
  ],
  [
    -3.684402221064107,
    -4.7033136213436935,
  ],
  [
    -2.4517216543234426,
    -5.448397900027198,
  ],
  [
    -1.0765469098398524,
    -5.876821036769243,
  ],
  [
    0.3611967916249723,
    -5.963683058733008,
  ],
  [
    1.7779477185897927,
    -5.703935541120762,
  ],
  [
    3.091364240613661,
    -5.112675021860316,
  ],
  [
    4.225110527725936,
    -4.224265590111343,
  ],
]
`;

exports[`getStrokeOutlinePoints > gets stroke outline points with two equal points > get-stroke-outline-points-two-equal-points 1`] = `
[
  [
    6.728352660193719,
    -0.7849301948399909,
  ],
  [
    6.901686161036018,
    2.081711817738876,
  ],
  [
    5.722930094936034,
    4.700531221101572,
  ],
  [
    3.462140126572477,
    6.471550602628259,
  ],
  [
    0.6372683201289022,
    6.989025440622029,
  ],
  [
    -2.1045008430072114,
    6.134401086374877,
  ],
  [
    -4.13502188385132,
    4.103473900706759,
  ],
  [
    -4.98909786717701,
    1.361533867536321,
  ],
  [
    -4.4710580651752165,
    -1.4632343874429035,
  ],
  [
    -2.6995865610782586,
    -3.7236701067167184,
  ],
  [
    -0.08053145888030677,
    -4.9019023853644,
  ],
  [
    2.786075829665783,
    -4.727995559590081,
  ],
  [
    5.243489130398231,
    -3.241792074134711,
  ],
]
`;

exports[`getStrokeOutlinePoints > gets stroke outline points with two points > get-stroke-outline-points-two-points 1`] = `
[
  [
    4.893206982421875,
    200,
  ],
  [
    5.19757506225586,
    171.25,
  ],
  [
    5.4182419201354985,
    130.28125,
  ],
  [
    5.578225392098236,
    84.11953125,
  ],
  [
    5.694213409271221,
    35.75080078125,
  ],
  [
    5.919621905604509,
    34.375914323509875,
  ],
  [
    6.572247065536214,
    33.14497884082992,
  ],
  [
    7.583758862545174,
    32.186873603182136,
  ],
  [
    8.848251744471371,
    31.60191248186346,
  ],
  [
    10.233332972783426,
    31.451341060690705,
  ],
  [
    11.593984177251135,
    31.750924207207646,
  ],
  [
    12.787744817589694,
    32.469295486891696,
  ],
  [
    13.689627839633445,
    33.53124123712833,
  ],
  [
    14.205205852900416,
    34.82557545754132,
  ],
  [
    14.280497703302178,
    36.21678101358238,
  ],
  [
    13.907620314226547,
    37.55919831629139,
  ],
  [
    13.125614046739813,
    38.71227591971099,
  ],
  [
    12.016355163477442,
    39.55528629438021,
  ],
  [
    10.695983362332912,
    39.99996603153805,
  ],
  [
    9.302741919430359,
    39.999757045320045,
  ],
  [
    7.982503581621712,
    39.554681216638386,
  ],
  [
    6.8734976513846,
    38.711338102244646,
  ],
  [
    6.091837342363988,
    37.558025948836814,
  ],
  [
    5.719362695252612,
    36.215496843321525,
  ],
  [
    5.795071903926794,
    34.82431393743951,
  ],
  [
    6.3110381942530545,
    33.53013444867322,
  ],
  [
    7.213239759432362,
    32.4684593111267,
  ],
  [
    8.407215857432362,
    31.75044619195609,
  ],
  [
    9.767956875613374,
    31.451271254275607,
  ],
  [
    11.1529928701711,
    31.602258193034906,
  ],
  [
    12.417310206861348,
    32.187598635889216,
  ],
  [
    13.428534526785299,
    33.14600728395681,
  ],
  [
    14.08079037670961,
    34.37713849878971,
  ],
  [
    14.305786396968383,
    35.75209251720783,
  ],
  [
    14.30578659072878,
    35.75080078125,
  ],
  [
    14.421774607901764,
    84.11953125,
  ],
  [
    14.581758079864501,
    130.28125,
  ],
  [
    14.80242493774414,
    171.25,
  ],
  [
    15.106793017578125,
    200,
  ],
  [
    14.958389492516485,
    201.22217370487456,
  ],
  [
    14.521804137180853,
    202.37331461659824,
  ],
  [
    13.822411312936213,
    203.3865183712955,
  ],
  [
    12.900859763588496,
    204.2028975191382,
  ],
  [
    11.8107101084847,
    204.7750040656963,
  ],
  [
    10.615321896799927,
    205.06958715160349,
  ],
  [
    9.384171147562364,
    205.069525594066,
  ],
  [
    8.188812400163075,
    204.7748229708107,
  ],
  [
    7.098719961164591,
    204.20260741214784,
  ],
  [
    6.177250054339279,
    203.38613611323225,
  ],
  [
    5.4779585539669045,
    202.3728624243187,
  ],
  [
    5.04148831490518,
    201.22167785981526,
  ],
  [
    4.89320700795584,
    199.9994893206991,
  ],
]
`;

```

---
## packages/perfect-freehand/src/test/__snapshots__/getStrokePoints.spec.ts.snap
```
// Vitest Snapshot v1, https://vitest.dev/guide/snapshot.html

exports[`getStrokePoints > get stroke points from a array input points > get-stroke-points-array-pairs 1`] = `
[
  {
    "distance": 0,
    "point": [
      0,
      0,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      -1,
      0,
    ],
  },
  {
    "distance": 11.5,
    "point": [
      11.5,
      0,
    ],
    "pressure": 0.5,
    "runningLength": 17.25,
    "vector": [
      -1,
      0,
    ],
  },
  {
    "distance": 8.277803528110582,
    "point": [
      19.2625,
      2.875,
    ],
    "pressure": 0.5,
    "runningLength": 25.52780352811058,
    "vector": [
      -0.9377487607237036,
      -0.347314355823594,
    ],
  },
  {
    "distance": 6.293808566323833,
    "point": [
      25.4365625,
      4.096875,
    ],
    "pressure": 0.5,
    "runningLength": 31.821612094434414,
    "vector": [
      -0.9809739897453262,
      -0.19413920635239276,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a line with a many points > get-stroke-points-many-points 1`] = `
[
  {
    "distance": 0,
    "point": [
      -0.20210597826090293,
      0.08050271739131176,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      -0.6056813096883387,
      0.7957073275358338,
    ],
  },
  {
    "distance": 9.156236158669106,
    "point": [
      5.343655130137524,
      -7.205181486710251,
    ],
    "pressure": 0.5,
    "runningLength": 21.193707811223355,
    "vector": [
      -0.6056813096883387,
      0.7957073275358338,
    ],
  },
  {
    "distance": 7.885009905218172,
    "point": [
      10.04461757825764,
      -13.535610640152631,
    ],
    "pressure": 0.5,
    "runningLength": 29.078717716441528,
    "vector": [
      -0.5961897961610797,
      0.8028435258214457,
    ],
  },
  {
    "distance": 10.365866532164418,
    "point": [
      15.802033607234073,
      -22.155549713715253,
    ],
    "pressure": 0.5,
    "runningLength": 39.44458424860595,
    "vector": [
      -0.5554206212391074,
      0.8315695602307507,
    ],
  },
  {
    "distance": 10.949800699695052,
    "point": [
      22.14118891381176,
      -31.083777161654186,
    ],
    "pressure": 0.5,
    "runningLength": 50.394384948301,
    "vector": [
      -0.5789288298876737,
      0.81537807790306,
    ],
  },
  {
    "distance": 11.90848208913695,
    "point": [
      28.793956666238635,
      -40.96065049786563,
    ],
    "pressure": 0.5,
    "runningLength": 62.30286703743795,
    "vector": [
      -0.5586579131269471,
      0.8293981770540879,
    ],
  },
  {
    "distance": 12.678870104856667,
    "point": [
      35.61319633458572,
      -51.649510001174185,
    ],
    "pressure": 0.5,
    "runningLength": 74.98173714229462,
    "vector": [
      -0.5378428528686451,
      0.843045114817776,
    ],
  },
  {
    "distance": 13.831496654939157,
    "point": [
      42.807279880416075,
      -63.46286945778965,
    ],
    "pressure": 0.5,
    "runningLength": 88.81323379723378,
    "vector": [
      -0.5201232900028488,
      0.8540911913821687,
    ],
  },
  {
    "distance": 14.243814077559213,
    "point": [
      50.31271873078539,
      -75.56884431070591,
    ],
    "pressure": 0.5,
    "runningLength": 103.05704787479299,
    "vector": [
      -0.52692620175336,
      0.8499110411718259,
    ],
  },
  {
    "distance": 14.869934788613202,
    "point": [
      58.02650691388807,
      -88.28153216512264,
    ],
    "pressure": 0.5,
    "runningLength": 117.92698266340619,
    "vector": [
      -0.5187506396470271,
      0.854925595514487,
    ],
  },
  {
    "distance": 14.231321976797217,
    "point": [
      65.57935522755456,
      -100.34324877421344,
    ],
    "pressure": 0.5,
    "runningLength": 132.1583046402034,
    "vector": [
      -0.5307200782879251,
      0.8475471659453877,
    ],
  },
  {
    "distance": 11.28454079187292,
    "point": [
      71.50155992878673,
      -109.94889046855887,
    ],
    "pressure": 0.5,
    "runningLength": 143.44284543207633,
    "vector": [
      -0.524806884964014,
      0.8512213187499291,
    ],
  },
  {
    "distance": 10.522324132132322,
    "point": [
      77.09961901077237,
      -118.8584942563966,
    ],
    "pressure": 0.5,
    "runningLength": 153.96516956420865,
    "vector": [
      -0.5320173577328496,
      0.8467334474738535,
    ],
  },
  {
    "distance": 9.651446197643674,
    "point": [
      82.16935516259726,
      -127.07117890009809,
    ],
    "pressure": 0.5,
    "runningLength": 163.61661576185233,
    "vector": [
      -0.5252825377675131,
      0.8509278791510599,
    ],
  },
  {
    "distance": 8.763760541385777,
    "point": [
      86.81927354811332,
      -134.49962139060645,
    ],
    "pressure": 0.5,
    "runningLength": 172.3803763032381,
    "vector": [
      -0.5305848286882549,
      0.8476318419961908,
    ],
  },
  {
    "distance": 8.05041999701069,
    "point": [
      91.4806291224529,
      -141.06323520754015,
    ],
    "pressure": 0.5,
    "runningLength": 180.4307963002488,
    "vector": [
      -0.5790201723724292,
      0.815313215878292,
    ],
  },
  {
    "distance": 7.4956548569269,
    "point": [
      95.66677537179484,
      -147.28103395897077,
    ],
    "pressure": 0.5,
    "runningLength": 187.9264511571757,
    "vector": [
      -0.5584763878867015,
      0.8295204181772878,
    ],
  },
  {
    "distance": 7.935151740329139,
    "point": [
      99.98592259288898,
      -153.93772986794568,
    ],
    "pressure": 0.5,
    "runningLength": 195.86160289750484,
    "vector": [
      -0.5443055611832559,
      0.8388870341499985,
    ],
  },
  {
    "distance": 7.4232798202342725,
    "point": [
      103.95407769441589,
      -160.21139134906844,
    ],
    "pressure": 0.5,
    "runningLength": 203.28488271773912,
    "vector": [
      -0.534555506140367,
      0.8451333686791787,
    ],
  },
  {
    "distance": 7.012458404486258,
    "point": [
      107.8568023788458,
      -166.03748033844985,
    ],
    "pressure": 0.5,
    "runningLength": 210.2973411222254,
    "vector": [
      -0.556541580615027,
      0.8308197572557644,
    ],
  },
  {
    "distance": 5.71082407986615,
    "point": [
      111.19858975286897,
      -170.66845958888905,
    ],
    "pressure": 0.5,
    "runningLength": 216.00816520209153,
    "vector": [
      -0.585167276611591,
      0.8109126083512167,
    ],
  },
  {
    "distance": 5.2311147642179385,
    "point": [
      114.32291407839905,
      -174.86407148530176,
    ],
    "pressure": 0.5,
    "runningLength": 221.23927996630948,
    "vector": [
      -0.5972578439496682,
      0.8020492926501425,
    ],
  },
  {
    "distance": 4.895545802379959,
    "point": [
      117.07778426253444,
      -178.91092939876523,
    ],
    "pressure": 0.5,
    "runningLength": 226.13482576868944,
    "vector": [
      -0.5627299376498756,
      0.8266408030532771,
    ],
  },
  {
    "distance": 4.217953011633133,
    "point": [
      119.53712026368454,
      -182.3377054407312,
    ],
    "pressure": 0.5,
    "runningLength": 230.35277878032258,
    "vector": [
      -0.5830638687456324,
      0.8124263197135947,
    ],
  },
  {
    "distance": 3.497222535707202,
    "point": [
      121.51409615061961,
      -185.22251597293877,
    ],
    "pressure": 0.5,
    "runningLength": 233.8500013160298,
    "vector": [
      -0.565298852660883,
      0.8248861783181296,
    ],
  },
  {
    "distance": 2.739060981285646,
    "point": [
      123.10768994579016,
      -187.45027580631296,
    ],
    "pressure": 0.5,
    "runningLength": 236.58906229731542,
    "vector": [
      -0.5818029631536555,
      0.8133297683385419,
    ],
  },
  {
    "distance": 2.0301751591789534,
    "point": [
      124.16165683034923,
      -189.18543141409,
    ],
    "pressure": 0.5,
    "runningLength": 238.61923745649437,
    "vector": [
      -0.5191507145547584,
      0.8546827104705486,
    ],
  },
  {
    "distance": 1.4607992742301301,
    "point": [
      125.08543751709261,
      -190.31705138669176,
    ],
    "pressure": 0.5,
    "runningLength": 240.08003673072452,
    "vector": [
      -0.6323803023726413,
      0.7746580879143306,
    ],
  },
  {
    "distance": 0.9258989583719713,
    "point": [
      125.71596668936145,
      -190.99507929469576,
    ],
    "pressure": 0.5,
    "runningLength": 241.00593568909648,
    "vector": [
      -0.6809913398947008,
      0.7322914686027825,
    ],
  },
  {
    "distance": 0.5470479945680538,
    "point": [
      126.10290277777715,
      -191.38178586542153,
    ],
    "pressure": 0.5,
    "runningLength": 241.55298368366454,
    "vector": [
      -0.707316528454176,
      0.7068969716836627,
    ],
  },
  {
    "distance": 0.962780602884918,
    "point": [
      126.32683121045456,
      -190.44540851289207,
    ],
    "pressure": 0.5,
    "runningLength": 242.51576428654946,
    "vector": [
      -0.2325851102592036,
      -0.9725760466337395,
    ],
  },
  {
    "distance": 2.102038752198736,
    "point": [
      126.45174109189281,
      -188.34708431552306,
    ],
    "pressure": 0.5,
    "runningLength": 244.61780303874818,
    "vector": [
      -0.05942320583176708,
      -0.998232879947698,
    ],
  },
  {
    "distance": 3.180195854918988,
    "point": [
      126.51969794027924,
      -185.16761462036928,
    ],
    "pressure": 0.5,
    "runningLength": 247.79799889366717,
    "vector": [
      -0.02136876201549582,
      -0.9997716619358269,
    ],
  },
  {
    "distance": 4.507761871142225,
    "point": [
      126.55601467523107,
      -180.65999904429293,
    ],
    "pressure": 0.5,
    "runningLength": 252.3057607648094,
    "vector": [
      -0.008056489226797298,
      -0.999967545964037,
    ],
  },
  {
    "distance": 6.081437255467316,
    "point": [
      126.57516682477937,
      -174.57859194664246,
    ],
    "pressure": 0.5,
    "runningLength": 258.38719802027674,
    "vector": [
      -0.0031492801362188443,
      -0.9999950410050158,
    ],
  },
  {
    "distance": 7.82993963915608,
    "point": [
      126.5851652569343,
      -166.74865869123204,
    ],
    "pressure": 0.5,
    "runningLength": 266.2171376594328,
    "vector": [
      -0.001276948816428891,
      -0.9999991847005277,
    ],
  },
  {
    "distance": 9.70463262941624,
    "point": [
      126.01534397489863,
      -157.06076943822808,
    ],
    "pressure": 0.5,
    "runningLength": 275.9217702888491,
    "vector": [
      0.05871641965183304,
      -0.9982747027062592,
    ],
  },
  {
    "distance": 14.902779371041962,
    "point": [
      124.04863462218268,
      -142.28833269597416,
    ],
    "pressure": 0.5,
    "runningLength": 290.82454965989103,
    "vector": [
      0.1319692994004544,
      -0.991253804035956,
    ],
  },
  {
    "distance": 14.374199688085874,
    "point": [
      121.77551549335298,
      -128.09500517565263,
    ],
    "pressure": 0.5,
    "runningLength": 305.1987493479769,
    "vector": [
      0.15813883055442574,
      -0.9874168877788543,
    ],
  },
  {
    "distance": 15.14484122230329,
    "point": [
      118.94080603663768,
      -113.21782002708417,
    ],
    "pressure": 0.5,
    "runningLength": 320.3435905702802,
    "vector": [
      0.1871732700994397,
      -0.9823269145046787,
    ],
  },
  {
    "distance": 16.200796775076686,
    "point": [
      115.93923760405234,
      -97.29750586272667,
    ],
    "pressure": 0.5,
    "runningLength": 336.5443873453569,
    "vector": [
      0.18527288961509342,
      -0.9826871101086414,
    ],
  },
  {
    "distance": 17.63107618882056,
    "point": [
      112.61516256346292,
      -79.98261710476677,
    ],
    "pressure": 0.5,
    "runningLength": 354.1754635341774,
    "vector": [
      0.18853500518006586,
      -0.9820664701646995,
    ],
  },
  {
    "distance": 17.88410541196038,
    "point": [
      109.02822644284207,
      -62.46191176357985,
    ],
    "pressure": 0.5,
    "runningLength": 372.0595689461378,
    "vector": [
      0.20056558815751596,
      -0.9796802768490492,
    ],
  },
  {
    "distance": 18.097472444217743,
    "point": [
      105.26667647739305,
      -44.75967318404842,
    ],
    "pressure": 0.5,
    "runningLength": 390.1570413903555,
    "vector": [
      0.2078494650036536,
      -0.9781608251702247,
    ],
  },
  {
    "distance": 17.337500717884573,
    "point": [
      101.68696668498461,
      -27.79575238298408,
    ],
    "pressure": 0.5,
    "runningLength": 407.49454210824007,
    "vector": [
      0.2064720775305158,
      -0.978452493072726,
    ],
  },
  {
    "distance": 15.915530404613184,
    "point": [
      98.88756449466473,
      -12.128351340149981,
    ],
    "pressure": 0.5,
    "runningLength": 423.4100725128533,
    "vector": [
      0.17589122819987593,
      -0.9844096077560089,
    ],
  },
  {
    "distance": 14.821236625220607,
    "point": [
      96.48380579950563,
      2.4966614542453716,
    ],
    "pressure": 0.5,
    "runningLength": 438.23130913807387,
    "vector": [
      0.16218340992334837,
      -0.9867606303180296,
    ],
  },
  {
    "distance": 14.109455017507758,
    "point": [
      94.28020197192643,
      16.432975567458847,
    ],
    "pressure": 0.5,
    "runningLength": 452.3407641555816,
    "vector": [
      0.15617923051208235,
      -0.9877287319687799,
    ],
  },
  {
    "distance": 13.072392682203668,
    "point": [
      92.46516715413699,
      29.37875090337226,
    ],
    "pressure": 0.5,
    "runningLength": 465.41315683778527,
    "vector": [
      0.13884488187540206,
      -0.9903141414606809,
    ],
  },
  {
    "distance": 11.663874291144595,
    "point": [
      91.25452576104234,
      40.97962634003434,
    ],
    "pressure": 0.5,
    "runningLength": 477.0770311289299,
    "vector": [
      0.10379410501824306,
      -0.9945988054303413,
    ],
  },
  {
    "distance": 10.616604071987766,
    "point": [
      90.23287737121004,
      51.54695886006513,
    ],
    "pressure": 0.5,
    "runningLength": 487.69363520091764,
    "vector": [
      0.09623118493492266,
      -0.9953590101295214,
    ],
  },
  {
    "distance": 9.92096460621714,
    "point": [
      89.54511390664776,
      61.44405541080295,
    ],
    "pressure": 0.5,
    "runningLength": 497.61459980713477,
    "vector": [
      0.06932425342302723,
      -0.9975941799586341,
    ],
  },
  {
    "distance": 8.070144886746771,
    "point": [
      89.12603298476704,
      69.5033115597289,
    ],
    "pressure": 0.5,
    "runningLength": 505.68474469388156,
    "vector": [
      0.051929789088292294,
      -0.9986507382489865,
    ],
  },
  {
    "distance": 6.793472802911069,
    "point": [
      88.88453286824685,
      76.29249048045364,
    ],
    "pressure": 0.5,
    "runningLength": 512.4782174967926,
    "vector": [
      0.035548845712122475,
      -0.9993679400343678,
    ],
  },
  {
    "distance": 6.293832305936466,
    "point": [
      88.75019995636531,
      82.58488905047723,
    ],
    "pressure": 0.5,
    "runningLength": 518.772049802729,
    "vector": [
      0.02134357977012477,
      -0.9997721998548452,
    ],
  },
  {
    "distance": 5.815725565714784,
    "point": [
      88.67726078763545,
      88.40015720709508,
    ],
    "pressure": 0.5,
    "runningLength": 524.5877753684438,
    "vector": [
      0.012541714340830585,
      -0.9999213496077544,
    ],
  },
  {
    "distance": 4.904642796563393,
    "point": [
      88.63833780033514,
      93.30464555583654,
    ],
    "pressure": 0.5,
    "runningLength": 529.4924181650072,
    "vector": [
      0.00793594741039715,
      -0.9999685098735356,
    ],
  },
  {
    "distance": 4.163457729111344,
    "point": [
      88.61783361043746,
      97.4680527951411,
    ],
    "pressure": 0.5,
    "runningLength": 533.6558758941185,
    "vector": [
      0.004924798384360017,
      -0.999987873106906,
    ],
  },
  {
    "distance": 3.0964663930645253,
    "point": [
      88.60713836958341,
      100.56450071739026,
    ],
    "pressure": 0.5,
    "runningLength": 536.752342287183,
    "vector": [
      0.003454014833812881,
      -0.9999940348729727,
    ],
  },
  {
    "distance": 2.554496288339574,
    "point": [
      88.60160241214668,
      103.11899100711851,
    ],
    "pressure": 0.5,
    "runningLength": 539.3068385755225,
    "vector": [
      0.002167142485978238,
      -0.9999976517439655,
    ],
  },
  {
    "distance": 1.7049107133064463,
    "point": [
      88.59875439019919,
      104.82389934163919,
    ],
    "pressure": 0.5,
    "runningLength": 541.0117492888289,
    "vector": [
      0.0016704815831454498,
      -0.9999986047446668,
    ],
  },
  {
    "distance": 1.0342120506278043,
    "point": [
      88.59729636085305,
      105.85811036450357,
    ],
    "pressure": 0.5,
    "runningLength": 542.0459613394568,
    "vector": [
      0.0014097972898828425,
      -0.9999990062353069,
    ],
  },
  {
    "distance": 0.8818524884675063,
    "point": [
      88.59655288837173,
      106.73996253956751,
    ],
    "pressure": 0.5,
    "runningLength": 542.9278138279243,
    "vector": [
      0.0008430803235697883,
      -0.9999996446077208,
    ],
  },
  {
    "distance": 0.5959435393803407,
    "point": [
      88.59617500756256,
      107.33590595914295,
    ],
    "pressure": 0.5,
    "runningLength": 543.5237573673046,
    "vector": [
      0.0006340882721222839,
      -0.9999997989660114,
    ],
  },
  {
    "distance": 0.07635431618184173,
    "point": [
      88.59598345571636,
      107.41226003504913,
    ],
    "pressure": 0.5,
    "runningLength": 543.6001116834865,
    "vector": [
      0.0025087232232387413,
      -0.999996853148943,
    ],
  },
  {
    "distance": 1.4935104595891049,
    "point": [
      88.59588656993058,
      105.91874957860257,
    ],
    "pressure": 0.5,
    "runningLength": 545.0936221430755,
    "vector": [
      0.00006487117994914303,
      0.9999999978958652,
    ],
  },
  {
    "distance": 3.4583664008650974,
    "point": [
      88.02083765534607,
      102.50852716525945,
    ],
    "pressure": 0.5,
    "runningLength": 548.5519885439406,
    "vector": [
      0.16627761432122037,
      0.9860789800901565,
    ],
  },
  {
    "distance": 5.3229681795553585,
    "point": [
      86.62643799758486,
      97.37144240491197,
    ],
    "pressure": 0.5,
    "runningLength": 553.874956723496,
    "vector": [
      0.2619590444137674,
      0.9650789910933849,
    ],
  },
  {
    "distance": 6.919157434484671,
    "point": [
      84.59631620850494,
      90.75681126442595,
    ],
    "pressure": 0.5,
    "runningLength": 560.7941141579806,
    "vector": [
      0.29340592525932524,
      0.9559879512957887,
    ],
  },
  {
    "distance": 7.997032652776918,
    "point": [
      82.1522634808803,
      83.14240797105025,
    ],
    "pressure": 0.5,
    "runningLength": 568.7911468107576,
    "vector": [
      0.3056199510172026,
      0.9521535829582551,
    ],
  },
  {
    "distance": 9.387015518879041,
    "point": [
      78.88541558800695,
      74.34219404203097,
    ],
    "pressure": 0.5,
    "runningLength": 578.1781623296366,
    "vector": [
      0.34801773644702116,
      0.9374879493189721,
    ],
  },
  {
    "distance": 10.890395533528189,
    "point": [
      75.23294249171936,
      64.08255685753043,
    ],
    "pressure": 0.5,
    "runningLength": 589.0685578631648,
    "vector": [
      0.3353847970941688,
      0.9420812267942203,
    ],
  },
  {
    "distance": 12.55663290724631,
    "point": [
      70.53611005488891,
      52.43743792178408,
    ],
    "pressure": 0.5,
    "runningLength": 601.6251907704111,
    "vector": [
      0.3740519032072644,
      0.9274077709977544,
    ],
  },
  {
    "distance": 12.775648943504379,
    "point": [
      65.53019058378187,
      40.68337580792506,
    ],
    "pressure": 0.5,
    "runningLength": 614.4008397139155,
    "vector": [
      0.3918328918745245,
      0.9200364040869509,
    ],
  },
  {
    "distance": 12.623279098873876,
    "point": [
      60.46029196583433,
      29.12295612645157,
    ],
    "pressure": 0.5,
    "runningLength": 627.0241188127894,
    "vector": [
      0.4016308740571085,
      0.915801638458964,
    ],
  },
  {
    "distance": 12.816133467113609,
    "point": [
      55.1093936318431,
      17.47730612028363,
    ],
    "pressure": 0.5,
    "runningLength": 639.840252279903,
    "vector": [
      0.41751268802885966,
      0.9086710930446265,
    ],
  },
  {
    "distance": 12.528782852445586,
    "point": [
      50.087166129215056,
      5.999169046891403,
    ],
    "pressure": 0.5,
    "runningLength": 652.3690351323486,
    "vector": [
      0.40085517977093166,
      0.9161414327770653,
    ],
  },
  {
    "distance": 11.69769660901797,
    "point": [
      45.42867158525726,
      -4.7309071196857015,
    ],
    "pressure": 0.5,
    "runningLength": 664.0667317413665,
    "vector": [
      0.39824032881537325,
      0.9172811131300063,
    ],
  },
  {
    "distance": 10.726540728707697,
    "point": [
      41.036787476404754,
      -14.517123445673692,
    ],
    "pressure": 0.5,
    "runningLength": 674.7932724700743,
    "vector": [
      0.4094408644809789,
      0.9123366585274697,
    ],
  },
  {
    "distance": 10.268023904521122,
    "point": [
      36.81422476630722,
      -23.876732361814952,
    ],
    "pressure": 0.5,
    "runningLength": 685.0612963745954,
    "vector": [
      0.411234211116152,
      0.9115297162504776,
    ],
  },
  {
    "distance": 9.407752167503217,
    "point": [
      32.97912963259816,
      -32.46729963997316,
    ],
    "pressure": 0.5,
    "runningLength": 694.4690485420986,
    "vector": [
      0.4076526534102865,
      0.9131370730441039,
    ],
  },
  {
    "distance": 7.804886084194762,
    "point": [
      29.753961209813,
      -39.57465747758951,
    ],
    "pressure": 0.5,
    "runningLength": 702.2739346262933,
    "vector": [
      0.41322427873947676,
      0.9106292854176387,
    ],
  },
  {
    "distance": 6.5055196761937815,
    "point": [
      27.010638134649906,
      -45.473467930775996,
    ],
    "pressure": 0.5,
    "runningLength": 708.7794543024871,
    "vector": [
      0.4216916113868622,
      0.9067393147349195,
    ],
  },
  {
    "distance": 5.9054570947967875,
    "point": [
      24.58341257996588,
      -50.857054059480035,
    ],
    "pressure": 0.5,
    "runningLength": 714.6849113972839,
    "vector": [
      0.41101400208675093,
      0.9116290309597607,
    ],
  },
  {
    "distance": 5.8799370641164606,
    "point": [
      21.771185095355325,
      -56.02087400722913,
    ],
    "pressure": 0.5,
    "runningLength": 720.5648484614004,
    "vector": [
      0.4782750995368232,
      0.8782100712033778,
    ],
  },
  {
    "distance": 4.830578013304732,
    "point": [
      19.398160102460913,
      -60.22839540654745,
    ],
    "pressure": 0.5,
    "runningLength": 725.3954264747051,
    "vector": [
      0.4912507336303134,
      0.8710182068749648,
    ],
  },
  {
    "distance": 4.0092454660723496,
    "point": [
      17.225710324513337,
      -63.59804096202019,
    ],
    "pressure": 0.5,
    "runningLength": 729.4046719407775,
    "vector": [
      0.5418600074082801,
      0.8404687575225498,
    ],
  },
  {
    "distance": 2.927028874777048,
    "point": [
      15.720462090901881,
      -66.10836480347734,
    ],
    "pressure": 0.5,
    "runningLength": 732.3317008155545,
    "vector": [
      0.5142580746580815,
      0.8576354893828515,
    ],
  },
  {
    "distance": 2.251527265939797,
    "point": [
      14.502253052625145,
      -68.00186467628727,
    ],
    "pressure": 0.5,
    "runningLength": 734.5832280814943,
    "vector": [
      0.5410589765912742,
      0.8409846513759943,
    ],
  },
  {
    "distance": 1.7081788842198193,
    "point": [
      13.695274941861591,
      -69.50740824232678,
    ],
    "pressure": 0.5,
    "runningLength": 736.2914069657141,
    "vector": [
      0.4724201418355121,
      0.8813734790587443,
    ],
  },
  {
    "distance": 1.1037900582290139,
    "point": [
      13.207689610039116,
      -70.49766731794122,
    ],
    "pressure": 0.5,
    "runningLength": 737.3951970239432,
    "vector": [
      0.4417373831077853,
      0.8971444055251563,
    ],
  },
  {
    "distance": 0.8226886166682859,
    "point": [
      12.640656026640585,
      -71.09372895510117,
    ],
    "pressure": 0.5,
    "runningLength": 738.2178856406115,
    "vector": [
      0.6892444746529947,
      0.724528849777783,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a line with a single point > get-stroke-points-one-point 1`] = `
[
  {
    "distance": 0,
    "point": [
      464.91,
      286.51,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 0.8131727983645136,
    "point": [
      465.485,
      287.085,
    ],
    "pressure": 0.5,
    "runningLength": 0.8131727983645136,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a line with duplicates > get-stroke-points-with-duplicates 1`] = `
[
  {
    "distance": 0,
    "point": [
      0,
      0,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      -0.7071067811865476,
      -0.7071067811865476,
    ],
  },
  {
    "distance": 8.131727983645296,
    "point": [
      5.75,
      5.75,
    ],
    "pressure": 0.5,
    "runningLength": 16.263455967290593,
    "vector": [
      -0.7071067811865476,
      -0.7071067811865476,
    ],
  },
  {
    "distance": 3.455984393049251,
    "point": [
      8.19375,
      8.19375,
    ],
    "pressure": 0.5,
    "runningLength": 19.719440360339846,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 1.4687933670459323,
    "point": [
      9.23234375,
      9.23234375,
    ],
    "pressure": 0.5,
    "runningLength": 21.18823372738578,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 0.6242371809945199,
    "point": [
      9.67374609375,
      9.67374609375,
    ],
    "pressure": 0.5,
    "runningLength": 21.8124709083803,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 73.45085265473034,
    "point": [
      61.611342089843745,
      61.611342089843745,
    ],
    "pressure": 0.5,
    "runningLength": 95.26332356311065,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 31.216612378260407,
    "point": [
      83.6848203881836,
      83.6848203881836,
    ],
    "pressure": 0.5,
    "runningLength": 126.47993594137105,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 13.267060260760665,
    "point": [
      93.06604866497803,
      93.06604866497803,
    ],
    "pressure": 0.5,
    "runningLength": 139.74699620213173,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 5.638500610823275,
    "point": [
      97.05307068261565,
      97.05307068261565,
    ],
    "pressure": 0.5,
    "runningLength": 145.385496812955,
    "vector": [
      -0.7071067811865475,
      -0.7071067811865475,
    ],
  },
  {
    "distance": 2.3963627595998958,
    "point": [
      98.74755504011165,
      98.74755504011165,
    ],
    "pressure": 0.5,
    "runningLength": 147.7818595725549,
    "vector": [
      -0.7071067811865476,
      -0.7071067811865476,
    ],
  },
  {
    "distance": 1.0184541728299592,
    "point": [
      99.46771089204745,
      99.46771089204745,
    ],
    "pressure": 0.5,
    "runningLength": 148.80031374538487,
    "vector": [
      -0.7071067811865476,
      -0.7071067811865476,
    ],
  },
  {
    "distance": 80.88443681300024,
    "point": [
      42.27377712912017,
      42.27377712912017,
    ],
    "pressure": 0.5,
    "runningLength": 229.6847505583851,
    "vector": [
      0.7071067811865475,
      0.7071067811865475,
    ],
  },
  {
    "distance": 34.3758856455251,
    "point": [
      17.966355279876073,
      17.966355279876073,
    ],
    "pressure": 0.5,
    "runningLength": 264.06063620391024,
    "vector": [
      0.7071067811865475,
      0.7071067811865475,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a line with no points > get-stroke-points-no-points 1`] = `[]`;

exports[`getStrokePoints > get stroke points from a line with two equal points > get-stroke-points-two-equal-points 1`] = `
[
  {
    "distance": 0,
    "point": [
      1,
      1,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      0,
      0,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a line with two points > get-stroke-points-two-point 1`] = `
[
  {
    "distance": 0,
    "point": [
      10,
      200,
    ],
    "pressure": 0.25,
    "runningLength": 0,
    "vector": [
      0,
      1,
    ],
  },
  {
    "distance": 28.75,
    "point": [
      10,
      171.25,
    ],
    "pressure": 0.5,
    "runningLength": 28.75,
    "vector": [
      0,
      1,
    ],
  },
  {
    "distance": 40.96875,
    "point": [
      10,
      130.28125,
    ],
    "pressure": 0.5,
    "runningLength": 69.71875,
    "vector": [
      0,
      1,
    ],
  },
  {
    "distance": 46.161718750000006,
    "point": [
      10,
      84.11953125,
    ],
    "pressure": 0.5,
    "runningLength": 115.88046875,
    "vector": [
      0,
      1,
    ],
  },
  {
    "distance": 48.368730468749995,
    "point": [
      10,
      35.75080078125,
    ],
    "pressure": 0.5,
    "runningLength": 164.24919921875,
    "vector": [
      0,
      1,
    ],
  },
]
`;

exports[`getStrokePoints > get stroke points from a object input points > get-stroke-points-object-pairs 1`] = `
[
  {
    "distance": 0,
    "point": [
      0,
      0,
    ],
    "pressure": 0.5,
    "runningLength": 0,
    "vector": [
      -1,
      0,
    ],
  },
  {
    "distance": 11.5,
    "point": [
      11.5,
      0,
    ],
    "pressure": 0.5,
    "runningLength": 17.25,
    "vector": [
      -1,
      0,
    ],
  },
  {
    "distance": 8.277803528110582,
    "point": [
      19.2625,
      2.875,
    ],
    "pressure": 0.5,
    "runningLength": 25.52780352811058,
    "vector": [
      -0.9377487607237036,
      -0.347314355823594,
    ],
  },
  {
    "distance": 6.293808566323833,
    "point": [
      25.4365625,
      4.096875,
    ],
    "pressure": 0.5,
    "runningLength": 31.821612094434414,
    "vector": [
      -0.9809739897453262,
      -0.19413920635239276,
    ],
  },
]
`;

```

---
## packages/perfect-freehand/src/test/getStroke.spec.ts
```
import type { StrokeOptions } from '../types'
import { getStroke } from '../getStroke'
import inputs from './inputs.json'

const { onePoint, twoPoints, twoEqualPoints, manyPoints, withDuplicates } =
  inputs

function getRng(seed = ''): () => number {
  let x = 0
  let y = 0
  let z = 0
  let w = 0

  function next() {
    const t = x ^ (x << 11)
    x = y
    y = z
    z = w
    w ^= ((w >>> 19) ^ t ^ (t >>> 8)) >>> 0
    return w / 0x100000000
  }

  for (let k = 0; k < seed.length + 64; k++) {
    x ^= seed.charCodeAt(k) | 0
    next()
  }

  return next
}

const average = (a: number, b: number) => (a + b) / 2

function getSvgPathFromStroke(points: number[][]): string {
  const len = points.length

  if (!len) {
    return ''
  }

  const first = points[0]
  let result = `M${first[0].toFixed(3)},${first[1].toFixed(3)}Q`

  for (let i = 0, max = len - 1; i < max; i++) {
    const a = points[i]
    const b = points[i + 1]
    result += `${a[0].toFixed(3)},${a[1].toFixed(3)} ${average(
      a[0],
      b[0]
    ).toFixed(3)},${average(a[1], b[1]).toFixed(3)} `
  }

  result += 'Z'

  return result
}

describe('getStroke', () => {
  const rng = getRng('perfect')

  for (const [key, value] of Object.entries(inputs)) {
    it(`creates a stroke for "${key}" with default values.`, () => {
      const result = getStroke(value)

      expect(result).toMatchSnapshot('default_' + key)

      expect(
        result.find((t) => JSON.stringify(t).includes('null'))
      ).toBeUndefined()
    })

    describe('when testing random combinations of options', () => {
      for (let i = 0; i < 500; i++) {
        const options: StrokeOptions = {
          size: rng() * 100,
          thinning: rng(),
          streamline: rng(),
          smoothing: rng(),
          simulatePressure: rng() > -0.5,
          last: rng() > 0.5,
          start: {
            cap: rng() > 0,
            taper: rng() > 0 ? rng() * 100 : 0,
          },
          end: {
            cap: rng() > 0,
            taper: rng() > 0 ? rng() * 100 : 0,
          },
        }

        const result = getStroke(value, options)

        const optionsString = JSON.stringify(options, null, 2)

        it(`creates a stroke for "${key}" with options: ${optionsString}`, () => {
          expect(JSON.stringify(result).includes('null')).toBeFalsy()
        })

        it(`creates an SVG-pathable stroke for "${key}" with options: ${optionsString}`, () => {
          expect(getSvgPathFromStroke(result).includes('null')).toBeFalsy()
        })
      }
    })
  }

  it('gets stroke from a line with no points', () => {
    expect(getStroke([])).toMatchSnapshot('get-stroke-no-points')
  })

  it('gets stroke from a line with a single point', () => {
    expect(getStroke(onePoint)).toMatchSnapshot('get-stroke-one-point')
  })

  it('gets stroke from a line with two points', () => {
    expect(getStroke(twoPoints)).toMatchSnapshot('get-stroke-two-points')
  })

  it('gets stroke from a line with two equal points', () => {
    expect(getStroke(twoEqualPoints)).toMatchSnapshot(
      'get-stroke-two-equal-points'
    )
  })

  it('gets stroke from a line with a many points', () => {
    expect(getStroke(manyPoints)).toMatchSnapshot('get-stroke-many-points')
  })

  it('gets stroke from a line with with duplicates', () => {
    expect(getStroke(withDuplicates)).toMatchSnapshot(
      'get-stroke-with-duplicates'
    )
  })

  it('Caps points', () => {
    expect(getStroke(twoPoints).length > 4).toBeTruthy()
  })

  it('Succeeds on tricky points', () => {
    expect(JSON.stringify(getStroke(manyPoints)).includes('null')).toBeFalsy()
  })

  it('Solves a tricky stroke with only one point.', () => {
    const stroke = getStroke(onePoint, {
      size: 1,
      thinning: 0.6,
      smoothing: 0.5,
      streamline: 0.5,
      simulatePressure: true,
      last: false,
    })

    expect(stroke).toMatchSnapshot()

    expect(Number.isNaN([0][0])).toBe(false)
  })
})

```

---
## packages/perfect-freehand/src/test/getStrokeOutlinePoints.spec.ts
```
import { getStrokePoints } from '../getStrokePoints'
import { getStrokeOutlinePoints } from '../getStrokeOutlinePoints'
import inputs from './inputs.json'

const { onePoint, twoPoints, twoEqualPoints, manyPoints, withDuplicates } =
  inputs

describe('getStrokeOutlinePoints', () => {
  for (const [key, value] of Object.entries(inputs)) {
    it(`runs ${key} without generating NaN values`, () => {
      expect(
        getStrokeOutlinePoints(getStrokePoints(value)).find((t) =>
          JSON.stringify(t).includes('null')
        )
      ).toBeUndefined()
    })
  }

  it('gets stroke outline points with a single point', () => {
    expect(getStrokeOutlinePoints(getStrokePoints(onePoint))).toMatchSnapshot(
      'get-stroke-outline-points-one-point'
    )
  })

  it('gets stroke outline points with two points', () => {
    expect(getStrokeOutlinePoints(getStrokePoints(twoPoints))).toMatchSnapshot(
      'get-stroke-outline-points-two-points'
    )
  })

  it('gets stroke outline points with two equal points', () => {
    expect(
      getStrokeOutlinePoints(getStrokePoints(twoEqualPoints)).find((t) =>
        JSON.stringify(t).includes('null')
      )
    ).toBeUndefined()

    expect(
      getStrokeOutlinePoints(getStrokePoints(twoEqualPoints))
    ).toMatchSnapshot('get-stroke-outline-points-two-equal-points')
  })

  it('gets stroke outline points on a line with a many points', () => {
    expect(getStrokeOutlinePoints(getStrokePoints(manyPoints))).toMatchSnapshot(
      'get-stroke-outline-points-many-points'
    )
  })

  it('gets stroke outline points with duplicates', () => {
    expect(
      getStrokeOutlinePoints(getStrokePoints(withDuplicates))
    ).toMatchSnapshot('get-stroke-outline-points-duplicates')
  })
})

```

---
## packages/perfect-freehand/src/test/getStrokePoints.spec.ts
```
import { getStrokePoints } from '../getStrokePoints'
import inputs from './inputs.json'

const {
  onePoint,
  twoPoints,
  twoEqualPoints,
  numberPairs,
  objectPairs,
  manyPoints,
  withDuplicates,
} = inputs

describe('getStrokePoints', () => {
  for (const [key, value] of Object.entries(inputs)) {
    it(`runs ${key} without generating NaN values`, () => {
      expect(
        getStrokePoints(value).find((t) => JSON.stringify(t).includes('null'))
      ).toBeUndefined()
    })
  }

  it('get stroke points from a line with no points', () => {
    expect(getStrokePoints([])).toMatchSnapshot('get-stroke-points-no-points')
  })

  it('get stroke points from a line with a single point', () => {
    expect(getStrokePoints(onePoint)).toMatchSnapshot(
      'get-stroke-points-one-point'
    )
  })

  it('get stroke points from a line with two points', () => {
    expect(getStrokePoints(twoPoints)).toMatchSnapshot(
      'get-stroke-points-two-point'
    )
  })

  it('get stroke points from a line with two equal points', () => {
    expect(getStrokePoints(twoEqualPoints)).toMatchSnapshot(
      'get-stroke-points-two-equal-points'
    )
  })

  it('get stroke points from a line with a many points', () => {
    expect(getStrokePoints(manyPoints)).toMatchSnapshot(
      'get-stroke-points-many-points'
    )
  })

  it('get stroke points from a line with duplicates', () => {
    expect(getStrokePoints(withDuplicates)).toMatchSnapshot(
      'get-stroke-points-with-duplicates'
    )
  })

  it('get stroke points from a array input points', () => {
    expect(getStrokePoints(numberPairs)).toMatchSnapshot(
      'get-stroke-points-array-pairs'
    )
  })

  it('get stroke points from a object input points', () => {
    expect(getStrokePoints(objectPairs)).toMatchSnapshot(
      'get-stroke-points-object-pairs'
    )
  })

  it('computes same result for both input types', () => {
    expect(JSON.stringify(getStrokePoints(objectPairs))).toStrictEqual(
      JSON.stringify(getStrokePoints(objectPairs))
    )
  })
})

```

---
## packages/perfect-freehand/src/test/getStrokeRadius.spec.ts
```
import { getStrokeRadius } from '../getStrokeRadius'

describe('getStrokeRadius', () => {
  /*
  A shape's stroke radius is determined by four parameters: size, thinning, easing, and pressure. At 0 thinning, the stroke radius will always be equal to half of size. If the thinning parameter is positive, then the stroke radius will increase as the pressure parameter increases. If the pressure parameter is negative, then the stroke radius will decrease as the pressure parameter increases. This can be further complicated by the easing function, which may transform a given pressure value into a new pressure.
  */

  describe('when thinning is zero', () => {
    it('uses half the size', () => {
      expect(getStrokeRadius(100, 0, 0)).toBe(50)
      expect(getStrokeRadius(100, 0, 0.25)).toBe(50)
      expect(getStrokeRadius(100, 0, 0.5)).toBe(50)
      expect(getStrokeRadius(100, 0, 0.75)).toBe(50)
      expect(getStrokeRadius(100, 0, 1)).toBe(50)
    })
  })

  describe('when thinning is positive', () => {
    it('scales between 25% and 75% at .5 thinning', () => {
      expect(getStrokeRadius(100, 0.5, 0)).toBe(25)
      expect(getStrokeRadius(100, 0.5, 0.25)).toBe(37.5)
      expect(getStrokeRadius(100, 0.5, 0.5)).toBe(50)
      expect(getStrokeRadius(100, 0.5, 0.75)).toBe(62.5)
      expect(getStrokeRadius(100, 0.5, 1)).toBe(75)
    })

    it('scales between 0% and 100% at 1 thinning', () => {
      expect(getStrokeRadius(100, 1, 0)).toBe(0)
      expect(getStrokeRadius(100, 1, 0.25)).toBe(25)
      expect(getStrokeRadius(100, 1, 0.5)).toBe(50)
      expect(getStrokeRadius(100, 1, 0.75)).toBe(75)
      expect(getStrokeRadius(100, 1, 1)).toBe(100)
    })
  })

  describe('when thinning is negative', () => {
    it('scales between 75% and 25% at -.5 thinning', () => {
      expect(getStrokeRadius(100, -0.5, 0)).toBe(75)
      expect(getStrokeRadius(100, -0.5, 0.25)).toBe(62.5)
      expect(getStrokeRadius(100, -0.5, 0.5)).toBe(50)
      expect(getStrokeRadius(100, -0.5, 0.75)).toBe(37.5)
      expect(getStrokeRadius(100, -0.5, 1)).toBe(25)
    })

    it('scales between 100% and 0% at -1 thinning', () => {
      expect(getStrokeRadius(100, -1, 0)).toBe(100)
      expect(getStrokeRadius(100, -1, 0.25)).toBe(75)
      expect(getStrokeRadius(100, -1, 0.5)).toBe(50)
      expect(getStrokeRadius(100, -1, 0.75)).toBe(25)
      expect(getStrokeRadius(100, -1, 1)).toBe(0)
    })
  })

  describe('when easing is exponential', () => {
    it('scales between 0% and 100% at 1 thinning', () => {
      expect(getStrokeRadius(100, 1, 0, (t) => t * t)).toBe(0)
      expect(getStrokeRadius(100, 1, 0.25, (t) => t * t)).toBe(6.25)
      expect(getStrokeRadius(100, 1, 0.5, (t) => t * t)).toBe(25)
      expect(getStrokeRadius(100, 1, 0.75, (t) => t * t)).toBe(56.25)
      expect(getStrokeRadius(100, 1, 1, (t) => t * t)).toBe(100)
    })

    it('scales between 100% and 0% at -1 thinning', () => {
      expect(getStrokeRadius(100, -1, 0, (t) => t * t)).toBe(100)
      expect(getStrokeRadius(100, -1, 0.25, (t) => t * t)).toBe(56.25)
      expect(getStrokeRadius(100, -1, 0.5, (t) => t * t)).toBe(25)
      expect(getStrokeRadius(100, -1, 0.75, (t) => t * t)).toBe(6.25)
      expect(getStrokeRadius(100, -1, 1, (t) => t * t)).toBe(0)
    })
  })
})

```

---
## packages/perfect-freehand/src/test/inputs.json
```
{
  "onePoint": [[464.91, 286.51]],
  "twoPoints": [
    [10, 200],
    [10, 0]
  ],
  "twoEqualPoints": [
    [1, 1],
    [1, 1]
  ],
  "numberPairs": [
    [0, 0],
    [10, 0],
    [20, 0],
    [25, 5],
    [30, 5]
  ],
  "objectPairs": [
    {
      "x": 0,
      "y": 0
    },
    {
      "x": 10,
      "y": 0
    },
    {
      "x": 20,
      "y": 0
    },
    {
      "x": 25,
      "y": 5
    },
    {
      "x": 30,
      "y": 5
    }
  ],
  "withDuplicates": [
    [0, 0],
    [0, 0],
    [0, 0],
    [0, 0],
    [0, 0],
    [10, 10],
    [10, 10],
    [10, 10],
    [10, 10],
    [10, 10],
    [100, 100],
    [100, 100],
    [100, 100],
    [100, 100],
    [100, 100],
    [100, 100],
    [0, 0],
    [0, 0]
  ],
  "manyPoints": [
    [-0.20210597826090293, 0.08050271739131176],
    [-0.3031589673913402, 0.12075407608699606],
    [0.1463145380434412, -0.8591202445651902],
    [1.371051290760846, -2.849057404891255],
    [2.9834196671195343, -4.844025985054316],
    [6.289603855298878, -8.341510275135875],
    [9.442695949388536, -12.590252420176625],
    [13.51924199643338, -18.214623492697],
    [20.057515019955787, -28.52680902895719],
    [26.826651531717005, -37.68290179708731],
    [33.71121978759763, -48.260948181152344],
    [40.653503915537925, -59.54997137318486],
    [48.124645979508074, -72.19448296920109],
    [55.86021701149315, -84.51673876720923],
    [63.7280025274857, -97.67786666621328],
    [71.16189528548196, -109.25843061571533],
    [75.87884166448009, -117.04871259046638],
    [81.23731485397914, -125.44385357784188],
    [85.91655144872868, -133.14142407152963],
    [90.25616974610344, -139.9902093183735],
    [94.92597889479086, -145.91460194179547],
    [98.76088346913454, -151.87679825350642],
    [103.17833575630638, -158.8578964093619],
    [106.8870618998923, -164.8484454872896],
    [110.74142497168529, -170.3437200262535],
    [113.66860650758176, -174.0913572957354],
    [116.63219727552999, -177.9651759304764],
    [119.11399265950408, -181.9020852478469],
    [121.35489035149115, -184.87053990653214],
    [122.97533919748466, -187.35476723587476],
    [124.28556362048144, -189.09688090054607],
    [124.94067583197986, -190.46793773288175],
    [125.76823193772904, -191.15346614904956],
    [126.18200999060363, -191.49623035713347],
    [126.38889901704093, -191.6676124611754],
    [126.4923435302596, -189.75330351319639],
    [126.54406578686891, -186.79614903920685],
    [126.56992691517357, -182.81757180221211],
    [126.5828574793259, -177.32828318371475],
    [126.58932276140203, -170.08363887446603],
    [126.59255540244013, -160.9613167198417],
    [125.5941717229592, -149.9001556425295],
    [122.59497988321871, -131.36957510387344],
    [120.09538396334844, -117.60428483454541],
    [116.84558600341333, -102.2216396998814],
    [113.72068702344578, -85.53031713254938],
    [110.15823753346203, -67.18465584888338],
    [106.37701278847013, -49.51182520705038],
    [102.4864004159742, -31.675409886133878],
    [99.04109422972621, -15.257202225675655],
    [96.81844113660222, -0.548098395446516],
    [94.70711459004022, 13.306453519668025],
    [92.65145131675919, 26.733729477225324],
    [91.12361968011871, 38.94736745600392],
    [90.35970386179847, 49.55418644539327],
    [89.47774595263834, 59.35759594008789],
    [89.03676699805825, 68.75930068743526],
    [88.81627752076824, 75.46015306110894],
    [88.70603278212323, 81.31057924794584],
    [88.6509104128007, 87.23579234136423],
    [88.62334922813946, 92.69839888807348],
    [88.60956863580881, 96.92970216142805],
    [88.60267833964352, 100.54535379810534],
    [88.59923319156084, 102.85317961644398],
    [88.59751061751953, 105.0070925256133],
    [88.59664933049888, 106.08404898019796],
    [88.59621868698852, 106.6225272074903],
    [88.59600336523337, 107.39176632113652],
    [88.5958957043558, 107.77638587795957],
    [88.59584187391701, 107.4686956563711],
    [88.59581495869762, 104.81485054557686],
    [87.59580150108795, 99.98792799017974],
    [85.59579477228309, 93.57446671248124],
    [83.09579140788065, 85.86773607363193],
    [80.34578972567945, 77.51437075420733],
    [76.47078888457884, 67.83768809449498],
    [72.53328846402852, 56.499346764638744],
    [67.06453825375337, 43.830176099710684],
    [61.83016314861581, 31.995590767246654],
    [56.712975596047016, 20.57829810101464],
    [51.15438181976262, 8.869651767898631],
    [46.37508493162042, -2.4846713986593727],
    [41.98543648754932, -12.661832981938346],
    [37.79061226551377, -21.75041377357786],
    [33.693200154496, -30.79470416939762],
    [30.14449409898711, -38.8168493673075],
    [27.370141071232666, -44.827921966262466],
    [24.982964557355444, -49.83345826573992],
    [22.78937630041682, -54.83622641547868],
    [19.69258217194752, -59.83761049034803],
    [17.64418510771287, -63.33830252778273],
    [15.619986575595561, -66.08864854650005],
    [14.607887309536892, -67.96382155585871],
    [13.601837676507557, -69.40140806053807],
    [13.098812859992876, -70.62020131287773],
    [12.84730045173555, -71.22959793904755],
    [12.221544247606886, -71.53429625213244]
  ],
  "hey": [
    [546.25, 417.86],
    [547.15, 417.86],
    [549.59, 417.86],
    [553.75, 417.86],
    [562.66, 417.04],
    [565.91, 415.96],
    [573.33, 413.73],
    [579.65, 410.91],
    [587.75, 406.86],
    [594.55, 403.07],
    [605.07, 395.36],
    [611.12, 390.82],
    [615.66, 384.76],
    [619.44, 377.95],
    [622.92, 372.38],
    [625.73, 366.05],
    [627.24, 358.48],
    [627.94, 352.16],
    [628.64, 345.84],
    [628.64, 339.51],
    [628.64, 334.32],
    [627.34, 329.13],
    [625.88, 326.69],
    [623.49, 323.12],
    [621.12, 319.56],
    [618.95, 316.85],
    [617.65, 315.55],
    [615.7, 314.08],
    [615.04, 313.43],
    [614.38, 313.1],
    [613.24, 312.71],
    [612.58, 312.71],
    [611.93, 312.71],
    [610.79, 312.71],
    [609.81, 315.15],
    [608.02, 319.32],
    [606.73, 324.48],
    [605.21, 332.05],
    [604.4, 340.96],
    [603.32, 358.26],
    [603.32, 371.88],
    [603.32, 379.39],
    [603.32, 394.8],
    [603.32, 423.24],
    [605.59, 442.55],
    [607.86, 461.86],
    [610.13, 481.17],
    [611.26, 500.48],
    [611.26, 521.9],
    [611.26, 541.21],
    [610.5, 548.77],
    [606.73, 561.96],
    [600.57, 576.34],
    [594.14, 586.44],
    [589.6, 593.24],
    [583.54, 598.54],
    [579, 601.13],
    [573.81, 603.07],
    [568.62, 603.72],
    [562.29, 603.72],
    [555.97, 603.72],
    [549.64, 601.61],
    [542.84, 597.07],
    [536.78, 591.78],
    [531.95, 586.94],
    [528.7, 582.4],
    [525.18, 576.78],
    [523.88, 571.59],
    [523.23, 566.39],
    [523.23, 561.2],
    [523.23, 556.01],
    [523.23, 549.69],
    [526.74, 544.07],
    [532.04, 538.01],
    [538.52, 531.53],
    [545.81, 525.85],
    [554.27, 519.93],
    [571.3, 509.7],
    [583.95, 503.86],
    [591.51, 501.59],
    [602.42, 496.14],
    [613.44, 489.7],
    [624.46, 484.19],
    [633.1, 477.27],
    [640.29, 471.68],
    [647.2, 463.9],
    [651.97, 455.94],
    [656.02, 447.83],
    [658.12, 441.53],
    [658.66, 438.28],
    [659.36, 431.95],
    [659.36, 426.76],
    [659.36, 423.51],
    [659.36, 421.07],
    [659.36, 419.33],
    [659.36, 418.19],
    [659.03, 417.54],
    [658.75, 417.54],
    [658.75, 417.26],
    [658.48, 417.26],
    [658.25, 417.26],
    [658.01, 417.26],
    [658.01, 417.53],
    [658.01, 417.8],
    [658.01, 418.08],
    [658.01, 419.81],
    [658.01, 420.95],
    [657.52, 423.38],
    [657.52, 427.55],
    [656.98, 430.79],
    [656.98, 434.96],
    [656.32, 440.14],
    [655.62, 446.46],
    [654.92, 452.79],
    [654.21, 459.11],
    [653.4, 468.02],
    [653.4, 476.93],
    [652.55, 487.13],
    [652.55, 497.5],
    [652.55, 509.44],
    [652.55, 518.35],
    [652.55, 527.26],
    [652.55, 530.5],
    [652.55, 538.07],
    [652.55, 543.25],
    [653.63, 546.5],
    [655.24, 549.72],
    [656.7, 552.16],
    [658.65, 554.11],
    [662.22, 556.49],
    [665.46, 557.57],
    [668.71, 558.11],
    [672.88, 558.11],
    [677.04, 558.11],
    [682.21, 556.82],
    [686.75, 553.57],
    [692.36, 550.05],
    [696.57, 545.14],
    [701.49, 540.22],
    [705.27, 533.41],
    [709.32, 525.3],
    [712.56, 516.39],
    [714.99, 507.48],
    [716.61, 498.56],
    [717.41, 489.65],
    [717.95, 486.4],
    [717.95, 480.07],
    [717.95, 474.89],
    [717.95, 470.73],
    [716.98, 468.29],
    [715.51, 466.33],
    [713.56, 464.87],
    [712.41, 464.11],
    [710.68, 464.11],
    [709.53, 464.11],
    [707.09, 464.11],
    [705.79, 465.41],
    [704.34, 467.33],
    [702.55, 471.5],
    [700.93, 474.74],
    [699.63, 479.93],
    [698.32, 485.12],
    [697.67, 490.3],
    [697.67, 496.63],
    [697.67, 501.77],
    [697.67, 508.09],
    [697.67, 510.53],
    [697.67, 515.66],
    [697.67, 519.82],
    [699.29, 523.07],
    [701.46, 525.77],
    [705.65, 530.66],
    [708.89, 532.29],
    [713.06, 533.47],
    [717.22, 534.07],
    [721.39, 534.66],
    [723.82, 534.66],
    [731.39, 534.66],
    [735.55, 534.66],
    [739.12, 532.28],
    [742.68, 529.3],
    [745.64, 525.75],
    [748.23, 521.2],
    [751.04, 514.88],
    [753.31, 507.31],
    [755.74, 498.4],
    [757.25, 490.83],
    [757.79, 487.58],
    [758.49, 481.26],
    [759.08, 477.1],
    [759.62, 473.85],
    [759.62, 471.41],
    [759.62, 470.26],
    [759.62, 469.12],
    [759.62, 468.84],
    [759.62, 468.56],
    [759.62, 468.79],
    [759.62, 471.23],
    [759.62, 475.39],
    [759.62, 480.58],
    [759.62, 486.9],
    [760.32, 493.22],
    [760.8, 495.66],
    [761.45, 500.81],
    [762.74, 506],
    [764.36, 509.25],
    [765.98, 512.49],
    [767.93, 514.44],
    [770.37, 515.9],
    [774.54, 517.68],
    [777.78, 517.68],
    [781.03, 517.68],
    [784.27, 517.68],
    [787.47, 516.08],
    [791.04, 513.11],
    [794.28, 508.56],
    [796.84, 504.07],
    [798.79, 498.88],
    [799.76, 496.44],
    [802.19, 487.52],
    [802.84, 482.33],
    [803.38, 479.11],
    [803.38, 474.94],
    [803.38, 469.75],
    [803.38, 466.5],
    [803.38, 464.05],
    [803.38, 462.32],
    [803.38, 461.17],
    [803.38, 460.52],
    [803.38, 460.24],
    [803.1, 459.96],
    [802.85, 459.96],
    [802.85, 460.47],
    [803.81, 462.89],
    [806.41, 467.43],
    [809.62, 471.92],
    [816.05, 482.94],
    [821.55, 493.96],
    [828.36, 506.6],
    [831.17, 512.92],
    [837.01, 525.57],
    [846.89, 549.05],
    [851, 564.45],
    [852.51, 572.02],
    [855.59, 587.42],
    [856.56, 601.04],
    [856.56, 611.41],
    [856.56, 620.25],
    [854.45, 626.57],
    [845.7, 637.27],
    [840.5, 638.57],
    [831.6, 641.8],
    [822.68, 643.42],
    [813.79, 644.23],
    [809.62, 644.23],
    [803.34, 644.23],
    [798.15, 644.23],
    [794.9, 644.23],
    [793.16, 643.79],
    [790.18, 640.22],
    [790.18, 637.78],
    [790.18, 633.61],
    [790.18, 623.23],
    [795.37, 613.72],
    [804.61, 600.37],
    [814.34, 585.22],
    [829.93, 564.43],
    [844.23, 542.33],
    [859.57, 520.59],
    [873.87, 498.5],
    [879.92, 489.85],
    [889, 471.68],
    [896.95, 453.5],
    [901.82, 439.88],
    [905.7, 426.3],
    [906.61, 414.36],
    [906.61, 405.45],
    [906.61, 397.94],
    [904.5, 391.61],
    [900.29, 386.7],
    [893.58, 382.22],
    [886.77, 378.44],
    [879.21, 375.41],
    [871.73, 373.91],
    [868.48, 373.91],
    [856.54, 372.99],
    [850.21, 372.99],
    [845.02, 372.99],
    [840.89, 372.99],
    [836.72, 374.77],
    [835.42, 376.07],
    [832.44, 379.05],
    [829.46, 382.02],
    [828, 384.46],
    [827.02, 386.89],
    [826.15, 388.63],
    [825.77, 389.77],
    [825.44, 390.42],
    [825.44, 391.07],
    [825.44, 391.34],
    [825.44, 391.61],
    [825.44, 391.89]
  ],
  "he2": [
    [0, 140.99, 0.5, 0],
    [1, 141.99, 0.5, 10],
    [6.01, 140.99, 0.5, 144],
    [9.26, 141.53, 0.5, 149],
    [21.19, 145.2, 0.5, 152],
    [31.56, 147.79, 0.5, 166],
    [41.9, 150.37, 0.5, 168],
    [47.08, 150.37, 0.5, 181],
    [57.45, 150.37, 0.5, 184],
    [69.39, 150.37, 0.5, 197],
    [90.82, 150.37, 0.5, 200],
    [102.59, 150.37, 0.5, 215],
    [114.52, 150.37, 0.5, 217],
    [127.77, 148.48, 0.5, 231],
    [136.68, 145.23, 0.5, 234],
    [149.32, 138.42, 0.5, 241],
    [154.24, 134.21, 0.5, 249],
    [163.42, 125.94, 0.5, 257],
    [171.68, 116.75, 0.5, 266],
    [178.6, 108.1, 0.5, 274],
    [186.38, 96.43, 0.5, 282],
    [190.97, 84.49, 0.5, 291],
    [193.4, 75.57, 0.5, 298],
    [195.09, 65.44, 0.5, 307],
    [195.9, 56.53, 0.5, 315],
    [195.9, 47.61, 0.5, 323],
    [195.9, 40.05, 0.5, 332],
    [191.84, 31.94, 0.5, 339],
    [187.3, 25.89, 0.5, 348],
    [181.63, 18.59, 0.5, 356],
    [175.57, 13.29, 0.5, 365],
    [169.52, 8.75, 0.5, 372],
    [162.71, 4.97, 0.5, 383],
    [156.42, 2.87, 0.5, 388],
    [150.1, 0.76, 0.5, 399],
    [142.53, 0, 0.5, 404],
    [136.22000000000003, 0, 0.5, 415],
    [131.02999999999997, 0, 0.5, 420],
    [125.84000000000003, 0, 0.5, 432],
    [124.54000000000008, 1.2999999999999545, 0.5, 436],
    [117.85000000000002, 5.009999999999991, 0.5, 450],
    [114.88, 8.579999999999927, 0.5, 452],
    [113.09000000000003, 12.75, 0.5, 465],
    [111.13999999999999, 17.930000000000064, 0.5, 469],
    [109.84000000000003, 23.11999999999989, 0.5, 481],
    [109.02999999999997, 32.02999999999997, 0.5, 485],
    [108, 47.440000000000055, 0.5, 497],
    [108, 59.36999999999989, 0.5, 502],
    [108, 74.77999999999997, 0.5, 515],
    [108, 92.07999999999993, 0.5, 517],
    [108, 111.21000000000004, 0.5, 531],
    [108, 134.8699999999999, 0.5, 534],
    [109.30000000000007, 160.8599999999999, 0.5, 547],
    [114.33000000000004, 186.04999999999995, 0.5, 551],
    [119.97000000000003, 217.04999999999995, 0.5, 564],
    [127.01999999999998, 248.05999999999995, 0.5, 567],
    [132.21000000000004, 274.04999999999995, 0.5, 575],
    [138.98000000000002, 302.5, 0.5, 583],
    [140.71000000000004, 312.8699999999999, 0.5, 591],
    [144.27999999999997, 334.28999999999996, 0.5, 600],
    [145.41000000000008, 353.5999999999999, 0.5, 608],
    [146.49, 370.89999999999986, 0.5, 616],
    [146.49, 384.52, 0.5, 624],
    [145.19000000000005, 410.51, 0.5, 632],
    [142.59000000000003, 415.70000000000005, 0.5, 640],
    [135.77999999999997, 428.3399999999999, 0.5, 648],
    [129.39999999999998, 438.3499999999999, 0.5, 656],
    [122.49000000000001, 447, 0.5, 665],
    [114.70000000000005, 453.90999999999985, 0.5, 673],
    [107.89999999999998, 458.44000000000005, 0.5, 682],
    [99.08000000000004, 460.8499999999999, 0.5, 689],
    [90.17000000000007, 461.65999999999985, 0.5, 699],
    [76.54000000000008, 461.65999999999985, 0.5, 705],
    [66.23000000000002, 459.06999999999994, 0.5, 715],
    [53.89999999999998, 448.79999999999995, 0.5, 722],
    [40.92000000000007, 435.81999999999994, 0.5, 731],
    [29.57000000000005, 419.94000000000005, 0.5, 738],
    [19.350000000000023, 402.89999999999986, 0.5, 747],
    [16.32000000000005, 395.3299999999999, 0.5, 754],
    [11.450000000000045, 381.71000000000004, 0.5, 765],
    [9.5, 368.0899999999999, 0.5, 770],
    [8.630000000000052, 357.71000000000004, 0.5, 782],
    [8.630000000000052, 350.14999999999986, 0.5, 786],
    [8.630000000000052, 343.8499999999999, 0.5, 797],
    [11.230000000000018, 339.30999999999995, 0.5, 804],
    [17.28000000000003, 334.77, 0.5, 816],
    [28.30000000000001, 329.26, 0.5, 819],
    [40.24000000000001, 325.5899999999999, 0.5, 830],
    [57.54000000000008, 321.26, 0.5, 836],
    [74.84000000000003, 315.8499999999999, 0.5, 849],
    [96.25999999999999, 309.8899999999999, 0.5, 851],
    [120.96000000000004, 300.78999999999996, 0.5, 863],
    [143.37, 290.8299999999999, 0.5, 868],
    [166.74, 279.1399999999999, 0.5, 882],
    [187.89999999999998, 266.69000000000005, 0.5, 885],
    [208.70000000000005, 251.08999999999992, 0.5, 898],
    [226.13, 234.90999999999985, 0.5, 900],
    [240.34000000000003, 218.31999999999994, 0.5, 914],
    [252.24, 200.46000000000004, 0.5, 917],
    [256.2900000000001, 192.3599999999999, 0.5, 925],
    [263.86, 176.13999999999987, 0.5, 933],
    [268.99, 160.73000000000002, 0.5, 941],
    [271.9100000000001, 147.0999999999999, 0.5, 949],
    [272.86, 133.73000000000002, 0.5, 958],
    [273.73, 123.34999999999991, 0.5, 966],
    [273.73, 120.09999999999991, 0.5, 974],
    [273.73, 112.52999999999997, 0.5, 982],
    [273.73, 108.44000000000005, 0.5, 990],
    [273.73, 105.19000000000005, 0.5, 999],
    [272.86, 103.46000000000004, 0.5, 1006],
    [272.47, 102.30999999999995, 0.5, 1015],
    [272.15, 101.65999999999985, 0.5, 1023],
    [271.87, 101.37999999999988, 0.5, 1031],
    [271.62, 101.37999999999988, 0.5, 1049],
    [271.62, 103.14999999999986, 0.5, 1065],
    [270.97, 108.33999999999992, 0.5, 1072],
    [270.97, 115.89999999999986, 0.5, 1082],
    [270.97, 123.46000000000004, 0.5, 1088],
    [270.1, 133.82999999999993, 0.5, 1096],
    [270.1, 155.26, 0.5, 1104],
    [267.83000000000004, 174.56999999999994, 0.5, 1114],
    [266.69000000000005, 193.8699999999999, 0.5, 1120],
    [265.55000000000007, 213.18000000000006, 0.5, 1131],
    [264.36, 234.6099999999999, 0.5, 1136],
    [264.36, 253.78999999999996, 0.5, 1148],
    [264.36, 262.70000000000005, 0.5, 1153],
    [264.36, 279.79999999999995, 0.5, 1165],
    [265.33000000000004, 293.41999999999985, 0.5, 1169],
    [269.9200000000001, 305.3499999999999, 0.5, 1181],
    [274.24, 314.8599999999999, 0.5, 1185],
    [279.1, 322.96000000000004, 0.5, 1198],
    [284.02, 327.8799999999999, 0.5, 1202],
    [285.97, 329.3399999999999, 0.5, 1215],
    [294.61, 335.3899999999999, 0.5, 1218],
    [299.72, 336.66999999999985, 0.5, 1233],
    [304.9100000000001, 336.66999999999985, 0.5, 1234],
    [315.28, 336.66999999999985, 0.5, 1247],
    [323.38, 332.6099999999999, 0.5, 1250],
    [334.08000000000004, 322.8799999999999, 0.5, 1262],
    [345.97, 309.89999999999986, 0.5, 1266],
    [357.33000000000004, 294, 0.5, 1275],
    [369.23, 276.1399999999999, 0.5, 1283],
    [374.4200000000001, 266.6199999999999, 0.5, 1291],
    [388.51, 238.43000000000006, 0.5, 1299],
    [390.93000000000006, 229.54999999999995, 0.5, 1307],
    [395.0400000000001, 214.13999999999987, 0.5, 1316],
    [398.11, 198.73000000000002, 0.5, 1324],
    [398.98, 188.3499999999999, 0.5, 1332],
    [398.98, 185.0999999999999, 0.5, 1340],
    [398.98, 178.77999999999997, 0.5, 1348],
    [398.98, 174.6099999999999, 0.5, 1356],
    [398.49, 172.16999999999985, 0.5, 1365],
    [397.02, 170.21000000000004, 0.5, 1372],
    [395.2900000000001, 169.77999999999997, 0.5, 1381],
    [392.0400000000001, 169.77999999999997, 0.5, 1389],
    [390.30000000000007, 169.77999999999997, 0.5, 1398],
    [387.86, 171.24, 0.5, 1405],
    [381.4200000000001, 181.33999999999992, 0.5, 1414],
    [377.1, 190.8499999999999, 0.5, 1422],
    [374.99, 197.16999999999985, 0.5, 1431],
    [371.31000000000006, 209.0999999999999, 0.5, 1437],
    [365.12, 232.6199999999999, 0.5, 1448],
    [362.96000000000004, 249.91999999999985, 0.5, 1454],
    [362.96000000000004, 257.48, 0.5, 1465],
    [362.96000000000004, 271.05999999999995, 0.5, 1470],
    [362.96000000000004, 283, 0.5, 1481],
    [363.82000000000005, 293.3699999999999, 0.5, 1486],
    [367.87, 301.47, 0.5, 1499],
    [373.5, 308.70000000000005, 0.5, 1503],
    [379.55000000000007, 313.24, 0.5, 1515],
    [387.11, 316.26, 0.5, 1519],
    [397.48, 318.8499999999999, 0.5, 1532],
    [414.78, 319.93000000000006, 0.5, 1535],
    [421.1, 319.93000000000006, 0.5, 1548],
    [433.0400000000001, 319.93000000000006, 0.5, 1551],
    [443.4100000000001, 319.05999999999995, 0.5, 1564],
    [452.9200000000001, 314.74, 0.5, 1568],
    [461.02, 309.8699999999999, 0.5, 1581],
    [467.5, 303.3899999999999, 0.5, 1584],
    [473.1700000000001, 296.0899999999999, 0.5, 1597],
    [480.36, 281.71000000000004, 0.5, 1600],
    [483.25, 268.23, 0.5, 1613],
    [484.27, 252.81999999999994, 0.5, 1616],
    [485.35, 235.51, 0.5, 1625],
    [486.1600000000001, 226.5999999999999, 0.5, 1633],
    [486.1600000000001, 211.21000000000004, 0.5, 1641],
    [486.1600000000001, 206.01, 0.5, 1650],
    [486.1600000000001, 197.0999999999999, 0.5, 1658],
    [486.1600000000001, 190.77999999999997, 0.5, 1666],
    [486.1600000000001, 187.52999999999997, 0.5, 1674],
    [486.1600000000001, 185.08999999999992, 0.5, 1682],
    [486.1600000000001, 183.95000000000005, 0.5, 1690],
    [486.1600000000001, 183.29999999999995, 0.5, 1698],
    [486.1600000000001, 183.53999999999996, 0.5, 1715],
    [486.1600000000001, 189.8599999999999, 0.5, 1723],
    [486.97, 198.76999999999998, 0.5, 1731],
    [487.72, 206.33999999999992, 0.5, 1739],
    [488.63, 218.15999999999985, 0.5, 1748],
    [491.5400000000001, 231.77999999999997, 0.5, 1755],
    [495.4, 245.28999999999996, 0.5, 1765],
    [499.08000000000004, 257.23, 0.5, 1772],
    [502.31000000000006, 266.1399999999999, 0.5, 1781],
    [506.36, 274.24, 0.5, 1788],
    [510.48, 279.03999999999996, 0.5, 1799],
    [515.02, 282.28, 0.5, 1804],
    [519.1800000000001, 284.05999999999995, 0.5, 1815],
    [523.35, 284.05999999999995, 0.5, 1820],
    [528.53, 284.05999999999995, 0.5, 1831],
    [536.63, 280.01, 0.5, 1836],
    [543.5500000000001, 271.3599999999999, 0.5, 1848],
    [549.98, 260.3399999999999, 0.5, 1853],
    [556.79, 247.69000000000005, 0.5, 1865],
    [561.9200000000001, 232.27999999999997, 0.5, 1869],
    [563.4300000000001, 224.71000000000004, 0.5, 1881],
    [565.3800000000001, 211.08999999999992, 0.5, 1885],
    [566.28, 199.27999999999997, 0.5, 1900],
    [566.28, 188.90999999999985, 0.5, 1902],
    [566.28, 185.65999999999985, 0.5, 1915],
    [566.28, 180.49, 0.5, 1918],
    [566.28, 177.24, 0.5, 1932],
    [566.28, 174.79999999999995, 0.5, 1934],
    [565.4100000000001, 173.05999999999995, 0.5, 1948],
    [565.0799999999999, 172.39999999999986, 0.5, 1950],
    [564.81, 172.12999999999988, 0.5, 1964],
    [564.81, 171.8499999999999, 0.5, 1966],
    [564.81, 172.62999999999988, 0.5, 2000],
    [567.19, 176.20000000000005, 0.5, 2007],
    [570.1300000000001, 179.73000000000002, 0.5, 2016],
    [573.6500000000001, 185.3499999999999, 0.5, 2024],
    [579.3199999999999, 192.63999999999987, 0.5, 2032],
    [590.6700000000001, 208.54999999999995, 0.5, 2040],
    [599.9200000000001, 220.8699999999999, 0.5, 2049],
    [609.1600000000001, 234.22000000000003, 0.5, 2056],
    [621.06, 253.26999999999998, 0.5, 2065],
    [632.26, 274.43000000000006, 0.5, 2073],
    [643.96, 297.8299999999999, 0.5, 2081],
    [653.75, 319.8499999999999, 0.5, 2090],
    [662.46, 342.26, 0.5, 2098],
    [669.6000000000001, 363.69000000000005, 0.5, 2106],
    [670.47, 374.05999999999995, 0.5, 2116],
    [673.71, 391.3599999999999, 0.5, 2122],
    [674.8399999999999, 410.66999999999985, 0.5, 2131],
    [674.8399999999999, 439.1199999999999, 0.5, 2138],
    [674.8399999999999, 452.73, 0.5, 2149],
    [670.25, 464.66999999999985, 0.5, 2154],
    [661.05, 476.93000000000006, 0.5, 2166],
    [651.3199999999999, 487.6299999999999, 0.5, 2171],
    [644.99, 490.44000000000005, 0.5, 2182],
    [632.3500000000001, 497.25, 0.5, 2187],
    [609.9300000000001, 505.96000000000004, 0.5, 2199],
    [594.52, 506.99, 0.5, 2203],
    [580.9000000000001, 506.99, 0.5, 2215],
    [569.01, 504.24, 0.5, 2219],
    [557.3299999999999, 496.46000000000004, 0.5, 2232],
    [553.8399999999999, 490.8699999999999, 0.5, 2236],
    [545.08, 480.16999999999985, 0.5, 2249],
    [539.57, 469.1399999999999, 0.5, 2251],
    [532.26, 445.99, 0.5, 2265],
    [532.26, 428.69000000000005, 0.5, 2268],
    [532.26, 409.3699999999999, 0.5, 2281],
    [538.11, 375.69000000000005, 0.5, 2284],
    [553.6100000000001, 347.5, 0.5, 2298],
    [573.3600000000001, 315.5899999999999, 0.5, 2301],
    [586.45, 297.73, 0.5, 2315],
    [610.0699999999999, 264.65999999999985, 0.5, 2317],
    [654.6200000000001, 205.26, 0.5, 2329],
    [665.97, 189.3499999999999, 0.5, 2333],
    [684.6300000000001, 160.63999999999987, 0.5, 2341],
    [691.06, 149.6199999999999, 0.5, 2349],
    [702.76, 126.22000000000003, 0.5, 2358],
    [711.0899999999999, 105.98000000000002, 0.5, 2366],
    [714.3299999999999, 88.68000000000006, 0.5, 2374],
    [715.4100000000001, 71.36999999999989, 0.5, 2382],
    [715.4100000000001, 59.430000000000064, 0.5, 2390],
    [714.54, 49.049999999999955, 0.5, 2399],
    [708.8600000000001, 41.75999999999999, 0.5, 2407],
    [702.3800000000001, 35.26999999999998, 0.5, 2415],
    [695.5699999999999, 31.49000000000001, 0.5, 2423],
    [688.01, 28.460000000000036, 0.5, 2432],
    [680.44, 26.190000000000055, 0.5, 2439],
    [674.1100000000001, 25.49000000000001, 0.5, 2448],
    [667.79, 25.49000000000001, 0.5, 2455],
    [661.47, 25.49000000000001, 0.5, 2465],
    [656.27, 25.49000000000001, 0.5, 2472],
    [654.54, 25.49000000000001, 0.5, 2481],
    [651.29, 26.029999999999973, 0.5, 2488],
    [649.55, 26.889999999999873, 0.5, 2498],
    [647.81, 27.75999999999999, 0.5, 2504],
    [646.6700000000001, 28.139999999999873, 0.5, 2515],
    [646.3900000000001, 28.409999999999854, 0.5, 2521],
    [646.1100000000001, 28.690000000000055, 0.5, 2532],
    [645.8299999999999, 28.960000000000036, 0.5, 2537],
    [645.8299999999999, 29.230000000000018, 0.5, 2549],
    [645.8299999999999, 29.50999999999999, 0.5, 2553]
  ],
  "waves": [
    [0.24, 399.05, 0.5, 0],
    [0, 398.37, 0.5, 154],
    [2.38, 394.8, 0.5, 159],
    [6.17, 387.99, 0.5, 165],
    [11.35, 378.47, 0.5, 177],
    [21.08, 363.33, 0.5, 181],
    [30.24, 350.09, 0.5, 189],
    [43.93, 330.17, 0.5, 197],
    [59.53, 309.37, 0.5, 204],
    [72.62, 291.51, 0.5, 213],
    [85.38, 274.12, 0.5, 221],
    [99.07, 254.2, 0.5, 230],
    [114.54, 238.72, 0.5, 238],
    [128.83, 222.05, 0.5, 246],
    [135.27, 215.61, 0.5, 254],
    [146.08, 201.55, 0.5, 263],
    [155.81, 191.81, 0.5, 270],
    [158.78, 188.84, 0.5, 279],
    [165.26, 182.35, 0.5, 286],
    [168.5, 177.81, 0.5, 296],
    [171.11, 175.72, 0.5, 303],
    [173.06, 174.26, 0.5, 313],
    [174.36, 172.96, 0.5, 319],
    [175.01, 172.63, 0.5, 330],
    [175.28, 172.63, 0.5, 335],
    [175.55, 172.63, 0.5, 346],
    [175.55, 173.54, 0.5, 363],
    [175.55, 179.86, 0.5, 367],
    [172.96, 190.23, 0.5, 378],
    [163.89, 214.84, 0.5, 384],
    [152.61, 244.44, 0.5, 396],
    [136.86, 280.65, 0.5, 399],
    [118.94, 319.76, 0.5, 413],
    [99.79, 365, 0.5, 416],
    [90.27, 385.23, 0.5, 429],
    [84.1, 399.61, 0.5, 432],
    [80.86, 408.52, 0.5, 445],
    [73.29, 424.74, 0.5, 448],
    [68.72, 436.62, 0.5, 462],
    [66.12, 441.81, 0.5, 464],
    [64.82, 446.99, 0.5, 478],
    [65.53, 445.22, 0.5, 495],
    [77.43, 426.17, 0.5, 497],
    [97.16, 394.3, 0.5, 506],
    [125, 352.53, 0.5, 514],
    [159.96, 300.08, 0.5, 522],
    [201.43, 242.01, 0.5, 530],
    [241.77, 187.55, 0.5, 538],
    [258.67, 166.76, 0.5, 547],
    [269.48, 152.69, 0.5, 554],
    [277.75, 143.51, 0.5, 563],
    [292.39, 125.2, 0.5, 571],
    [303.69, 113.9, 0.5, 579],
    [314.39, 104.17, 0.5, 586],
    [316.83, 104.17, 0.5, 595],
    [317.42, 108.33, 0.5, 603],
    [317.42, 134.32, 0.5, 612],
    [294.17, 206.19, 0.5, 619],
    [266.48, 276.47, 0.5, 629],
    [231.17, 361.21, 0.5, 636],
    [214.87, 401.94, 0.5, 644],
    [183.49, 480.4, 0.5, 652],
    [176.34, 501.82, 0.5, 660],
    [171.83, 513.55, 0.5, 668],
    [170.31, 521.11, 0.5, 678],
    [160.06, 553.33, 0.5, 684],
    [160.06, 558.47, 0.5, 695],
    [161.2, 558.47, 0.5, 701],
    [176.14, 539.79, 0.5, 712],
    [200.58, 503.94, 0.5, 717],
    [234.9, 454.36, 0.5, 729],
    [308.12, 351.3, 0.5, 733],
    [331.73, 318.24, 0.5, 746],
    [350.05, 292.87, 0.5, 749],
    [386.27, 245.2, 0.5, 763],
    [393.95, 233.68, 0.5, 766],
    [399.24, 227.63, 0.5, 779],
    [420.38, 203.67, 0.5, 782],
    [426.36, 198.43, 0.5, 796],
    [426.68, 199.08, 0.5, 799],
    [426.68, 232.76, 0.5, 812],
    [406.93, 281.24, 0.5, 814],
    [377.11, 351.52, 0.5, 827],
    [358.22, 387.73, 0.5, 831],
    [325.47, 459.77, 0.5, 839],
    [316.75, 482.18, 0.5, 847],
    [310.91, 494.83, 0.5, 855],
    [302.57, 515.06, 0.5, 863],
    [294.11, 546.06, 0.5, 872],
    [294.39, 546.06, 0.5, 880],
    [321.74, 520.23, 0.5, 887],
    [368.33, 460.92, 0.5, 896],
    [481.39, 319.59, 0.5, 904],
    [524.94, 263.6, 0.5, 912],
    [606.61, 153.76, 0.5, 920],
    [640.47, 114.55, 0.5, 929],
    [662.43, 88.19, 0.5, 937],
    [676.06, 73.42, 0.5, 946],
    [682.98, 65.64, 0.5, 953],
    [742.72, 1.3, 0.5, 962],
    [747.9, 0, 0.5, 969],
    [747.9, 2.440000000000012, 0.5, 979],
    [736.88, 41.80000000000001, 0.5, 985],
    [708.28, 95.17999999999999, 0.5, 995],
    [672.0699999999999, 161.2, 0.5, 1002],
    [624.99, 241.23000000000002, 0.5, 1012],
    [609.49, 269.42, 0.5, 1018],
    [598.36, 290.43, 0.5, 1029],
    [591.92, 300.53, 0.5, 1035],
    [582.4, 320.77, 0.5, 1045],
    [576.7199999999999, 340.08, 0.5, 1051],
    [576.7199999999999, 341.81, 0.5, 1060],
    [586.8199999999999, 335.38, 0.5, 1067],
    [618.14, 297.09, 0.5, 1079],
    [657.38, 246.07, 0.5, 1083],
    [682.5699999999999, 214.57999999999998, 0.5, 1096],
    [701.53, 192.89999999999998, 0.5, 1099],
    [714.02, 178.14, 0.5, 1112],
    [721.8, 170.35000000000002, 0.5, 1116],
    [751.13, 137.76, 0.5, 1129],
    [763.4499999999999, 127.49, 0.5, 1132],
    [765.1899999999999, 127.49, 0.5, 1145],
    [765.1899999999999, 136.39999999999998, 0.5, 1148],
    [760.23, 159.94, 0.5, 1162],
    [743.93, 200.68, 0.5, 1164],
    [719.87, 252.51, 0.5, 1177],
    [688.76, 316.78999999999996, 0.5, 1180],
    [676.63, 342.39, 0.5, 1192],
    [667.54, 360.56, 0.5, 1197],
    [662.9499999999999, 372.49, 0.5, 1204],
    [653.42, 392.73, 0.5, 1213],
    [642.5799999999999, 419.82, 0.5, 1222],
    [640.9599999999999, 428.73, 0.5, 1230],
    [645.89, 426.75, 0.5, 1246],
    [654.16, 417.56, 0.5, 1254],
    [670.3399999999999, 398.89, 0.5, 1263],
    [704.4499999999999, 359.38, 0.5, 1270],
    [716.3499999999999, 346.4, 0.5, 1278],
    [724.61, 337.21, 0.5, 1286],
    [731.0899999999999, 330.73, 0.5, 1295],
    [740.77, 320.08, 0.5, 1303],
    [748.54, 313.17, 0.5, 1312],
    [756.3, 306.26, 0.5, 1319],
    [758.04, 306.26, 0.5, 1329],
    [758.31, 306.26, 0.5, 1335],
    [758.31, 313.83, 0.5, 1345],
    [758.31, 327.44, 0.5, 1352],
    [745.62, 357.03999999999996, 0.5, 1362],
    [740.75, 370.65, 0.5, 1368],
    [736.16, 382.59, 0.5, 1379],
    [733.13, 390.15, 0.5, 1384],
    [728.27, 403.77, 0.5, 1395],
    [725.89, 412.48, 0.5, 1401],
    [723.29, 422.84999999999997, 0.5, 1412],
    [723.29, 424.59, 0.5, 1416],
    [723.29, 425.24, 0.5, 1429],
    [728.48, 425.24, 0.5, 1433],
    [736.26, 417.46, 0.5, 1445],
    [745.99, 406.76, 0.5, 1449],
    [752.9, 398.96999999999997, 0.5, 1462],
    [762.63, 389.24, 0.5, 1465],
    [767.54, 385.03, 0.5, 1479],
    [774.02, 378.55, 0.5, 1482],
    [778.56, 375.3, 0.5, 1495],
    [781, 373.83, 0.5, 1498],
    [785.16, 372.64, 0.5, 1511],
    [785.81, 372.64, 0.5, 1514],
    [786.3499999999999, 375.89, 0.5, 1527],
    [786.3499999999999, 384.8, 0.5, 1530],
    [786.3499999999999, 398.42, 0.5, 1539],
    [783.27, 413.82, 0.5, 1547],
    [781.65, 422.73, 0.5, 1555],
    [780.24, 429.05, 0.5, 1563],
    [777.81, 437.96000000000004, 0.5, 1571],
    [776.89, 449.9, 0.5, 1579],
    [776.89, 453.15, 0.5, 1588],
    [777.27, 454.28999999999996, 0.5, 1596],
    [783.5899999999999, 454.28999999999996, 0.5, 1604],
    [793.6899999999999, 446.93999999999994, 0.5, 1612],
    [818.5799999999999, 423.51, 0.5, 1620],
    [838.9, 401.83, 0.5, 1629],
    [848.52, 391.24, 0.5, 1637],
    [856.79, 382.05, 0.5, 1645],
    [862.8399999999999, 376.75, 0.5, 1653],
    [873.54, 367.02, 0.5, 1662],
    [881.3199999999999, 360.09999999999997, 0.5, 1669],
    [885.86, 356.86, 0.5, 1679],
    [890.4, 353.61, 0.5, 1685],
    [891.54, 353.61, 0.5, 1694],
    [892.02, 356.05, 0.5, 1702],
    [892.02, 364.96, 0.5, 1712],
    [890.18, 376.9, 0.5, 1718],
    [884.02, 391.28, 0.5, 1729],
    [880.99, 398.84, 0.5, 1734],
    [878.88, 405.15999999999997, 0.5, 1745],
    [876.61, 412.71999999999997, 0.5, 1750],
    [875.1999999999999, 419.03999999999996, 0.5, 1762],
    [874.55, 424.23, 0.5, 1767],
    [874.55, 424.88, 0.5, 1779],
    [876.98, 424.88, 0.5, 1783],
    [894.41, 408.69, 0.5, 1795],
    [931.4200000000001, 364.28, 0.5, 1800],
    [951.74, 342.59999999999997, 0.5, 1812],
    [989.8599999999999, 296.84, 0.5, 1815],
    [1006.05, 278.15999999999997, 0.5, 1829],
    [1019.6800000000001, 263.39, 0.5, 1831],
    [1027.45, 255.61, 0.5, 1846],
    [1041.08, 240.83999999999997, 0.5, 1848],
    [1059.76, 224.64999999999998, 0.5, 1861],
    [1066.08, 221.83999999999997, 0.5, 1864],
    [1066.35, 222.12, 0.5, 1875],
    [1066.35, 239.42000000000002, 0.5, 1880],
    [1056.56, 268.8, 0.5, 1889],
    [1036.34, 310.92, 0.5, 1897],
    [1009.6399999999999, 364.3, 0.5, 1905],
    [978.24, 419.24, 0.5, 1913],
    [946.8399999999999, 474.18999999999994, 0.5, 1921],
    [935.1499999999999, 497.58000000000004, 0.5, 1929],
    [926.06, 514.62, 0.5, 1937],
    [920.8699999999999, 524.12, 0.5, 1947],
    [911.78, 542.3, 0.5, 1958],
    [900.0799999999999, 565.6899999999999, 0.5, 1963],
    [898.01, 571.88, 0.5, 1970],
    [901.5, 567.89, 0.5, 1986],
    [933.8199999999999, 526.59, 0.5, 1994],
    [967.1399999999999, 480.30999999999995, 0.5, 2003],
    [986.8699999999999, 454.93999999999994, 0.5, 2012],
    [1026.8999999999999, 409.18, 0.5, 2019],
    [1041.19, 392.51, 0.5, 2029],
    [1052.49, 381.21, 0.5, 2035],
    [1057.3999999999999, 376.28999999999996, 0.5, 2045],
    [1083.23, 350.46, 0.5, 2052],
    [1094.8999999999999, 342.67, 0.5, 2062],
    [1095.55, 342.67, 0.5, 2067],
    [1095.55, 350.13, 0.5, 2079],
    [1093.06, 373.78999999999996, 0.5, 2084],
    [1076.92, 412.53, 0.5, 2095],
    [1052.85, 464.35, 0.5, 2100],
    [1030.6299999999999, 516.18, 0.5, 2112],
    [1022.6800000000001, 534.35, 0.5, 2117],
    [1018.0899999999999, 545.37, 0.5, 2129],
    [1015.8199999999999, 552.9399999999999, 0.5, 2132],
    [1008.02, 578.93, 0.5, 2145],
    [1008.02, 587.76, 0.5, 2149],
    [1008.6700000000001, 587.76, 0.5, 2162],
    [1032.06, 574.76, 0.5, 2165],
    [1066.25, 540.5699999999999, 0.5, 2179],
    [1089.68, 515.68, 0.5, 2182],
    [1133.49, 473.77, 0.5, 2196],
    [1152.98, 455.56999999999994, 0.5, 2198],
    [1167.04, 444.76, 0.5, 2211],
    [1176.1499999999999, 436.54999999999995, 0.5, 2214],
    [1192.81, 422.26, 0.5, 2225],
    [1205.1399999999999, 413.02, 0.5, 2230],
    [1218.3899999999999, 404.86, 0.5, 2238],
    [1220.83, 404.86, 0.5, 2246],
    [1221.48, 404.86, 0.5, 2255],
    [1221.92, 406.59, 0.5, 2263],
    [1221.92, 409.83, 0.5, 2271],
    [1221.92, 413.07, 0.5, 2279],
    [1221.92, 419.39, 0.5, 2287],
    [1222.3999999999999, 421.8, 0.5, 2296],
    [1226.93, 424.39, 0.5, 2304],
    [1238.87, 424.39, 0.5, 2312],
    [1257.02, 417.58, 0.5, 2320],
    [1288.5, 393.96999999999997, 0.5, 2329],
    [1361.47, 337.46999999999997, 0.5, 2337],
    [1387.3, 311.64, 0.5, 2345],
    [1435.61, 265.34, 0.5, 2353],
    [1480.74, 220.20999999999998, 0.5, 2362],
    [1494.37, 205.44, 0.5, 2369],
    [1504.05, 195.76, 0.5, 2379]
  ],
  "corners": [
    [8.49, 272.75, 0.5, 0],
    [9.49, 273.75, 0.5, 10],
    [7.91, 273.33, 0.5, 18],
    [7.91, 272.65, 0.5, 207],
    [11.13, 268.13, 0.5, 213],
    [15.34, 263.21, 0.5, 215],
    [23.12, 255.43, 0.5, 221],
    [34.42, 244.13, 0.5, 230],
    [46.74, 233.86, 0.5, 237],
    [59.72, 220.88, 0.5, 245],
    [77.91, 205.1, 0.5, 254],
    [95.34, 187.67, 0.5, 262],
    [112.77, 171.48, 0.5, 270],
    [131.45, 155.3, 0.5, 279],
    [137.09, 148.03, 0.5, 287],
    [150.72, 133.26, 0.5, 296],
    [154.29, 130.29, 0.5, 302],
    [162.55, 121.1, 0.5, 312],
    [167.47, 116.18, 0.5, 319],
    [170.44, 112.61, 0.5, 329],
    [172.6, 109.9, 0.5, 334],
    [173.74, 109.14, 0.5, 346],
    [174.07, 108.49, 0.5, 351],
    [174.34, 108.21, 0.5, 364],
    [174.62, 107.93, 0.5, 367],
    [174.62, 108.16, 0.5, 410],
    [173.74, 109.9, 0.5, 416],
    [171.83, 111.81, 0.5, 429],
    [167.29, 118.62, 0.5, 432],
    [160.38, 126.38, 0.5, 446],
    [150.65, 137.08, 0.5, 448],
    [131.07, 162.25, 0.5, 463],
    [123.29, 173.92, 0.5, 465],
    [93.7, 215.69, 0.5, 479],
    [85.04, 230.83, 0.5, 483],
    [65.29, 262.74, 0.5, 496],
    [58.86, 273.76, 0.5, 498],
    [54.12, 281.65, 0.5, 512],
    [45.9, 295, 0.5, 514],
    [40.8, 304.34, 0.5, 522],
    [38.2, 309.53, 0.5, 530],
    [36.12, 315.79, 0.5, 538],
    [36.12, 316.06, 0.5, 546],
    [40.28, 314.87, 0.5, 555],
    [58.47, 295.37, 0.5, 563],
    [101.64, 248.28, 0.5, 570],
    [144.02, 195.81, 0.5, 579],
    [166.81, 166.94, 0.5, 587],
    [211.2, 116.49, 0.5, 595],
    [255.4, 66.25, 0.5, 603],
    [271.59, 48.81, 0.5, 611],
    [282.88, 37.52, 0.5, 619],
    [289.79, 29.74, 0.5, 628],
    [304.56, 16.11, 0.5, 635],
    [312.82, 6.92, 0.5, 645],
    [321.46, 0, 0.5, 652],
    [322.6, 0, 0.5, 662],
    [322.6, 3.25, 0.5, 668],
    [307.66, 21.92, 0.5, 679],
    [284.87, 50.79, 0.5, 684],
    [252.54, 92.09, 0.5, 695],
    [179.28, 181.05, 0.5, 701],
    [158.77, 208.87, 0.5, 710],
    [140.45, 234.24, 0.5, 717],
    [108.98, 280.51, 0.5, 729],
    [100.33, 295.65, 0.5, 733],
    [95.14, 305.16, 0.5, 746],
    [84.42, 324.21, 0.5, 749],
    [77.61, 336.85, 0.5, 762],
    [74.84, 343.08, 0.5, 766],
    [72.73, 349.4, 0.5, 777],
    [72.73, 350.05, 0.5, 782],
    [75.16, 350.05, 0.5, 797],
    [88.78, 345.18, 0.5, 799],
    [107.39, 330.29, 0.5, 811],
    [129.94, 307.74, 0.5, 815],
    [159.27, 276.77, 0.5, 829],
    [191.28, 243.07, 0.5, 831],
    [203.77, 228.3, 0.5, 845],
    [212.04, 219.12, 0.5, 847],
    [217.33, 213.06, 0.5, 859],
    [227.06, 203.33, 0.5, 863],
    [238.35, 192.03, 0.5, 872],
    [240.79, 191.05, 0.5, 880],
    [240.79, 195.15, 0.5, 888],
    [214.69, 236.91, 0.5, 896],
    [182.27, 288.38, 0.5, 904],
    [135.2, 357.87, 0.5, 913],
    [82.17, 439.82, 0.5, 920],
    [60.98, 477.3, 0.5, 929],
    [44.87, 508.05, 0.5, 937],
    [34.65, 525.08, 0.5, 945],
    [29.13, 536.1, 0.5, 953],
    [17.93, 557.27, 0.5, 962],
    [0, 596.38, 0.5, 969],
    [11.810000000000002, 584.56, 0.5, 986],
    [85.44, 480.93, 0.5, 995],
    [160.3, 372.8, 0.5, 1002],
    [204.01, 307.23, 0.5, 1012],
    [288.06000000000006, 188.39000000000004, 0.5, 1018],
    [318.59000000000003, 145.29000000000002, 0.5, 1028],
    [341.38, 116.42, 0.5, 1034],
    [353.87, 100.51, 0.5, 1045],
    [359.78, 92.05999999999999, 0.5, 1051],
    [393.1, 47.64, 0.5, 1062],
    [404.99, 34.66000000000001, 0.5, 1067],
    [404.99, 35.790000000000006, 0.5, 1079],
    [390.09000000000003, 60.17, 0.5, 1083],
    [344.19000000000005, 125.74, 0.5, 1096],
    [299.47, 185.37, 0.5, 1099],
    [251.21000000000004, 258.89000000000004, 0.5, 1112],
    [229.16999999999996, 291.95, 0.5, 1115],
    [210.85000000000002, 317.32, 0.5, 1128],
    [198.94, 336.37, 0.5, 1132],
    [190.72000000000003, 349.72, 0.5, 1146],
    [175.82, 374.1, 0.5, 1148],
    [167.60000000000002, 387.45, 0.5, 1160],
    [157.81, 409.47999999999996, 0.5, 1164],
    [163.88, 406.16, 0.5, 1181],
    [203.31, 362.98, 0.5, 1196],
    [226.73000000000002, 338.08000000000004, 0.5, 1198],
    [271.13, 287.63, 0.5, 1206],
    [318.82000000000005, 233.72000000000003, 0.5, 1213],
    [337.78, 212.04000000000002, 0.5, 1226],
    [351.40999999999997, 197.27000000000004, 0.5, 1229],
    [359.33000000000004, 188.47000000000003, 0.5, 1238],
    [375.51, 171.03000000000003, 0.5, 1246],
    [385.02, 160.58000000000004, 0.5, 1255],
    [399.78, 146.94, 0.5, 1263],
    [397.96000000000004, 155.42000000000002, 0.5, 1278],
    [379.25, 184.21000000000004, 0.5, 1287],
    [356.44000000000005, 221.69, 0.5, 1295],
    [326.82000000000005, 269.81, 0.5, 1303],
    [294.4, 319.38, 0.5, 1312],
    [280.99, 338.88, 0.5, 1320],
    [272.78, 352.24, 0.5, 1328],
    [267.90999999999997, 360.34000000000003, 0.5, 1336],
    [257.69000000000005, 377.37, 0.5, 1345],
    [252.82000000000005, 385.47, 0.5, 1352],
    [246.98000000000002, 398.12000000000006, 0.5, 1362],
    [254.24, 393.28000000000003, 0.5, 1379],
    [274.54999999999995, 372.96000000000004, 0.5, 1384],
    [302.73, 344.78000000000003, 0.5, 1395],
    [316.36, 330.01, 0.5, 1401],
    [342.19000000000005, 302.66, 0.5, 1412],
    [351.90999999999997, 291.96000000000004, 0.5, 1417],
    [370.11, 272.46000000000004, 0.5, 1427],
    [374.32000000000005, 267.54, 0.5, 1433],
    [382.53, 258.40000000000003, 0.5, 1446],
    [386.74, 253.49, 0.5, 1450],
    [392.74, 248.99, 0.5, 1463],
    [390.21000000000004, 258.45, 0.5, 1479],
    [376.66999999999996, 284.19, 0.5, 1482],
    [357.77, 320.40000000000003, 0.5, 1496],
    [338.34000000000003, 359.25, 0.5, 1498],
    [328.81000000000006, 379.48, 0.5, 1512],
    [322, 392.13, 0.5, 1514],
    [318.87, 400.72999999999996, 0.5, 1529],
    [311.68000000000006, 415.11000000000007, 0.5, 1532],
    [307.16999999999996, 425.92, 0.5, 1546],
    [304.58000000000004, 436.3, 0.5, 1548],
    [304.58000000000004, 437.44, 0.5, 1555],
    [309.77, 436.13000000000005, 0.5, 1563],
    [325.24, 420.66, 0.5, 1572],
    [346.38, 396.7, 0.5, 1580],
    [358.87, 380.79, 0.5, 1588],
    [380.84000000000003, 354.43, 0.5, 1596],
    [391.11, 342.1, 0.5, 1604],
    [396.78, 334.81, 0.5, 1612],
    [409.16999999999996, 320.15000000000003, 0.5, 1621],
    [416.09000000000003, 311.51, 0.5, 1629],
    [419.97, 307.63, 0.5, 1637],
    [426.02, 302.33000000000004, 0.5, 1645],
    [426.02, 307.29, 0.5, 1662],
    [421.41999999999996, 319.23, 0.5, 1669],
    [414.23, 333.61, 0.5, 1679],
    [411.20000000000005, 341.17, 0.5, 1686],
    [405.03999999999996, 355.55, 0.5, 1696],
    [403.85, 359.71000000000004, 0.5, 1702],
    [400.82000000000005, 367.28000000000003, 0.5, 1710],
    [398.89, 372.42, 0.5, 1719],
    [397.90999999999997, 374.86, 0.5, 1728],
    [397.90999999999997, 378.11, 0.5, 1734],
    [397.90999999999997, 378.38, 0.5, 1745],
    [399.65, 378.38, 0.5, 1751],
    [403.21000000000004, 375.40000000000003, 0.5, 1763],
    [409.24, 370.13, 0.5, 1767],
    [417.02, 362.35, 0.5, 1778],
    [424.78999999999996, 355.43, 0.5, 1784],
    [427.77, 352.45, 0.5, 1795],
    [432.65999999999997, 347.55, 0.5, 1799],
    [436.23, 344.58000000000004, 0.5, 1812],
    [438.39, 341.87, 0.5, 1816],
    [440.33000000000004, 340.42, 0.5, 1828],
    [440.98, 340.09000000000003, 0.5, 1832],
    [441.63, 340.09000000000003, 0.5, 1843],
    [441.9, 340.09000000000003, 0.5, 1848],
    [441.9, 345.28000000000003, 0.5, 1862],
    [441.9, 354.19, 0.5, 1865],
    [438.02, 367.78000000000003, 0.5, 1878],
    [433.90999999999997, 383.19, 0.5, 1881],
    [431.68000000000006, 390.6, 0.5, 1895],
    [428.76, 404.21999999999997, 0.5, 1898],
    [427.46000000000004, 409.40000000000003, 0.5, 1912],
    [426.65, 418.31, 0.5, 1914],
    [426.01, 423.41, 0.5, 1926],
    [426.01, 430.96999999999997, 0.5, 1930],
    [426.01, 432.11000000000007, 0.5, 1937],
    [427.13, 432.11000000000007, 0.5, 1946],
    [433.45000000000005, 432.11000000000007, 0.5, 1955],
    [441.56000000000006, 428.06, 0.5, 1963],
    [452.23, 419.32, 0.5, 1971],
    [465.21000000000004, 407.42, 0.5, 1979],
    [478.84000000000003, 392.65000000000003, 0.5, 1987],
    [494.31000000000006, 377.17, 0.5, 1995],
    [500.78999999999996, 370.69, 0.5, 2003],
    [513.77, 358.79, 0.5, 2012],
    [516.74, 355.22, 0.5, 2019],
    [524.52, 348.3, 0.5, 2029],
    [529.4300000000001, 344.09000000000003, 0.5, 2036],
    [532.11, 341.94, 0.5, 2045],
    [533.84, 341.07, 0.5, 2052],
    [534.49, 341.07, 0.5, 2062],
    [534.77, 341.07, 0.5, 2069],
    [534.77, 348.63, 0.5, 2079],
    [532.01, 360.57, 0.5, 2084],
    [526.91, 375.87, 0.5, 2096],
    [520.09, 394.05, 0.5, 2101],
    [517.87, 401.45, 0.5, 2114],
    [513.76, 416.84999999999997, 0.5, 2118],
    [512.57, 421.02000000000004, 0.5, 2129],
    [511.04999999999995, 428.58, 0.5, 2133],
    [509.76, 433.72999999999996, 0.5, 2145],
    [509.76, 441.3, 0.5, 2150],
    [509.76, 441.95, 0.5, 2163],
    [511.5, 441.95, 0.5, 2166],
    [517.74, 441.95, 0.5, 2179],
    [529.42, 434.16, 0.5, 2182],
    [541.74, 423.89000000000004, 0.5, 2196],
    [557.64, 412.53000000000003, 0.5, 2198],
    [563.69, 407.22999999999996, 0.5, 2212],
    [576.02, 396.96, 0.5, 2215],
    [579.58, 394.58000000000004, 0.5, 2229],
    [586.88, 388.90000000000003, 0.5, 2232],
    [591.42, 385.65000000000003, 0.5, 2244],
    [594.63, 384.05, 0.5, 2248],
    [597.87, 383.5, 0.5, 2262],
    [598.53, 383.5, 0.5, 2265],
    [598.53, 387.65000000000003, 0.5, 2276],
    [598.53, 399.58, 0.5, 2280],
    [595.35, 416.49000000000007, 0.5, 2288],
    [592.76, 426.87000000000006, 0.5, 2296],
    [588.65, 442.27000000000004, 0.5, 2304],
    [587.24, 448.59, 0.5, 2313],
    [584.65, 458.96, 0.5, 2321],
    [583.13, 466.53000000000003, 0.5, 2329],
    [583.13, 476.90000000000003, 0.5, 2337],
    [583.13, 478.04, 0.5, 2346],
    [584.28, 478.42, 0.5, 2353],
    [590.6, 478.42, 0.5, 2361],
    [602.75, 469.3, 0.5, 2370],
    [617.51, 455.67, 0.5, 2378],
    [634.94, 438.22999999999996, 0.5, 2386],
    [654.44, 420.03000000000003, 0.5, 2395],
    [662.22, 413.12000000000006, 0.5, 2402],
    [668.27, 408.58, 0.5, 2412],
    [676.91, 401.66, 0.5, 2419],
    [682.96, 396.36000000000007, 0.5, 2426],
    [692.47, 392.04, 0.5, 2435],
    [694.2, 392.04, 0.5, 2445],
    [695.94, 392.04, 0.5, 2451],
    [696.67, 399.45, 0.5, 2462],
    [696.67, 409.82, 0.5, 2467],
    [696.67, 416.14000000000004, 0.5, 2479],
    [695.8100000000001, 426.51000000000005, 0.5, 2483],
    [693.23, 436.8, 0.5, 2495],
    [692.63, 440.96, 0.5, 2500],
    [691.9300000000001, 447.28000000000003, 0.5, 2511],
    [691.9300000000001, 452.46999999999997, 0.5, 2516],
    [691.9300000000001, 457.65000000000003, 0.5, 2529],
    [691.9300000000001, 458.8, 0.5, 2532],
    [695.15, 459.33, 0.5, 2545],
    [702.72, 459.33, 0.5, 2548],
    [711.63, 458.52000000000004, 0.5, 2561],
    [724.98, 450.3, 0.5, 2565],
    [740.1200000000001, 441.65000000000003, 0.5, 2576],
    [746.0799999999999, 436.43, 0.5, 2581],
    [759.4300000000001, 427.19, 0.5, 2595],
    [769.53, 419.83, 0.5, 2598],
    [772.23, 417.67, 0.5, 2611],
    [777.8499999999999, 414.15000000000003, 0.5, 2614],
    [781.4200000000001, 411.17, 0.5, 2622],
    [783.8499999999999, 410.2, 0.5, 2630],
    [786.28, 409.71, 0.5, 2638],
    [786.55, 409.71, 0.5, 2646],
    [787.03, 412.09999999999997, 0.5, 2655],
    [787.6200000000001, 416.27000000000004, 0.5, 2662],
    [788.3199999999999, 422.59, 0.5, 2671],
    [789.02, 428.91, 0.5, 2679],
    [789.51, 431.34999999999997, 0.5, 2687],
    [792.0999999999999, 441.71999999999997, 0.5, 2695],
    [793.8399999999999, 445.8, 0.5, 2704],
    [795.3, 447.74000000000007, 0.5, 2712],
    [799.0799999999999, 454.55, 0.5, 2720],
    [801.03, 456.01000000000005, 0.5, 2728],
    [805.95, 460.21999999999997, 0.5, 2738],
    [809.1700000000001, 461.83, 0.5, 2745],
    [812.74, 464.21, 0.5, 2752],
    [815.98, 465.29, 0.5, 2762],
    [820.1500000000001, 466.47999999999996, 0.5, 2768],
    [824.3, 467.07, 0.5, 2778],
    [828.46, 467.66, 0.5, 2785],
    [832.6300000000001, 467.66, 0.5, 2795],
    [837.81, 467.66, 0.5, 2801],
    [843.8700000000001, 463.12000000000006, 0.5, 2812],
    [849.9200000000001, 458.58, 0.5, 2817],
    [862.8900000000001, 446.69, 0.5, 2828],
    [866.1300000000001, 442.14000000000004, 0.5, 2834],
    [872.8700000000001, 433.71, 0.5, 2845],
    [879.79, 425.93, 0.5, 2850],
    [892.8800000000001, 408.07, 0.5, 2862],
    [895.8499999999999, 404.50000000000006, 0.5, 2866],
    [898.02, 401.8, 0.5, 2878],
    [903.31, 395.74, 0.5, 2882],
    [906.28, 392.17, 0.5, 2896],
    [908.44, 389.47, 0.5, 2899],
    [909.74, 388.17, 0.5, 2912],
    [910.3900000000001, 387.51, 0.5, 2916],
    [911.04, 387.18, 0.5, 2929],
    [911.04, 387.94, 0.5, 2964],
    [911.04, 391.19, 0.5, 2977],
    [911.04, 395.35, 0.5, 2980],
    [908.1300000000001, 408.92, 0.5, 2988],
    [907.69, 410.65000000000003, 0.5, 2996],
    [904.79, 424.21, 0.5, 3005],
    [904.3, 426.65000000000003, 0.5, 3012],
    [904.3, 427.3, 0.5, 3022],
    [904.3, 430.55, 0.5, 3029],
    [904.3, 433.8, 0.5, 3037],
    [906.03, 434.22999999999996, 0.5, 3045],
    [906.03, 433.75000000000006, 0.5, 3094],
    [912.45, 422.74000000000007, 0.5, 3102],
    [921.7, 409.38000000000005, 0.5, 3111],
    [929.48, 397.71, 0.5, 3119],
    [935.6400000000001, 383.32, 0.5, 3130],
    [940.5, 369.7, 0.5, 3135],
    [944.1700000000001, 357.76, 0.5, 3145],
    [945.8700000000001, 347.57, 0.5, 3151],
    [946.73, 337.2, 0.5, 3162],
    [947.9200000000001, 315.77000000000004, 0.5, 3167],
    [948.5699999999999, 310.58000000000004, 0.5, 3179],
    [949.3800000000001, 301.66, 0.5, 3183],
    [949.3800000000001, 292.75, 0.5, 3196],
    [949.3800000000001, 289.5, 0.5, 3200],
    [949.3800000000001, 283.17, 0.5, 3212],
    [949.3800000000001, 279.01, 0.5, 3216],
    [949.3800000000001, 268.63, 0.5, 3229],
    [949.3800000000001, 266.89000000000004, 0.5, 3232],
    [949.8599999999999, 264.45, 0.5, 3246],
    [949.8599999999999, 262.71000000000004, 0.5, 3249],
    [949.8599999999999, 260.27000000000004, 0.5, 3261],
    [949.8599999999999, 259.99, 0.5, 3264],
    [949.8599999999999, 259.44, 0.5, 3281],
    [949.8599999999999, 259.17, 0.5, 3295],
    [949.8599999999999, 258.89000000000004, 0.5, 3299],
    [949.8599999999999, 259.12, 0.5, 3347],
    [949.8599999999999, 259.38, 0.5, 3355],
    [949.8599999999999, 259.66, 0.5, 3363]
  ],
  "scribble": [
    [156.93, 64.66, 0.5, 0],
    [156.93, 68.35, 0.5, 187],
    [156.93, 72.51, 0.5, 195],
    [156.93, 77.69, 0.5, 202],
    [156.93, 91.31, 0.5, 216],
    [156.93, 100.22, 0.5, 219],
    [157.85, 112.15, 0.5, 230],
    [161.74, 125.77, 0.5, 233],
    [169.31, 141.99, 0.5, 241],
    [178.55, 155.34, 0.5, 250],
    [190.33, 168.2, 0.5, 259],
    [195.25, 173.11, 0.5, 266],
    [204.43, 181.38, 0.5, 274],
    [216.1, 189.16, 0.5, 282],
    [225.01, 192.4, 0.5, 289],
    [232.47, 194.63, 0.5, 299],
    [241.38, 194.63, 0.5, 306],
    [250.29, 194.63, 0.5, 316],
    [257.85, 191.6, 0.5, 322],
    [265.14, 185.93, 0.5, 336],
    [273.34, 176.81, 0.5, 339],
    [279.39, 168.17, 0.5, 347],
    [285.82, 158.06, 0.5, 355],
    [290.14, 148.55, 0.5, 366],
    [292.57, 139.64, 0.5, 372],
    [293.11, 136.39, 0.5, 383],
    [294.09, 122.77, 0.5, 388],
    [294.09, 116.44, 0.5, 400],
    [294.09, 112.28, 0.5, 404],
    [292.3, 108.11, 0.5, 417],
    [289.32, 105.13, 0.5, 420],
    [286.88, 104.15, 0.5, 433],
    [283.31, 101.77, 0.5, 436],
    [278.12, 99.82, 0.5, 450],
    [273.98, 99.82, 0.5, 452],
    [270.73, 99.82, 0.5, 466],
    [266.57, 99.82, 0.5, 469],
    [263, 102.2, 0.5, 482],
    [260.02, 105.77, 0.5, 485],
    [257.42, 110.95, 0.5, 497],
    [254.61, 117.27, 0.5, 501],
    [251.8, 123.59, 0.5, 514],
    [250.29, 131.15, 0.5, 517],
    [247.85, 140.06, 0.5, 525],
    [246.34, 147.62, 0.5, 534],
    [246.34, 150.06, 0.5, 542],
    [245.63, 156.38, 0.5, 550],
    [245.63, 168.32, 0.5, 558],
    [245.63, 173.51, 0.5, 566],
    [245.63, 179.83, 0.5, 574],
    [246.28, 185.01, 0.5, 583],
    [249.73, 190.53, 0.5, 591],
    [253.94, 195.45, 0.5, 599],
    [258.86, 199.66, 0.5, 607],
    [264.91, 204.19, 0.5, 615],
    [271.23, 207, 0.5, 623],
    [277.55, 209.11, 0.5, 632],
    [283.87, 209.81, 0.5, 640],
    [291.43, 210.56, 0.5, 649],
    [297.68, 211.25, 0.5, 656],
    [304, 211.25, 0.5, 665],
    [306.44, 211.25, 0.5, 672],
    [311.63, 211.25, 0.5, 682],
    [315.79, 210.65, 0.5, 689],
    [319.04, 209.57, 0.5, 699],
    [321.48, 208.1, 0.5, 705],
    [323.43, 206.64, 0.5, 717],
    [324.4, 204.2, 0.5, 721],
    [324.4, 202.46, 0.5, 733],
    [324.4, 201.31, 0.5, 738],
    [323.25, 200.55, 0.5, 749],
    [320, 200.01, 0.5, 753],
    [314.81, 200.01, 0.5, 766],
    [304.48, 200.01, 0.5, 770],
    [294.38, 207.36, 0.5, 783],
    [283.08, 218.65, 0.5, 786],
    [262.16, 243.76, 0.5, 800],
    [248.61, 269.49, 0.5, 802],
    [241.42, 283.87, 0.5, 816],
    [228.73, 313.46, 0.5, 819],
    [218.52, 345.53, 0.5, 833],
    [216.57, 359.15, 0.5, 835],
    [211.81, 380.58, 0.5, 847],
    [211.81, 397.88, 0.5, 851],
    [211.81, 409.81, 0.5, 859],
    [214.73, 423.43, 0.5, 868],
    [223.62, 426.67, 0.5, 876],
    [237.24, 426.67, 0.5, 884],
    [252.64, 426.67, 0.5, 892],
    [270.82, 417.58, 0.5, 900],
    [288.67, 405.67, 0.5, 908],
    [297.31, 399.61, 0.5, 916],
    [309.64, 390.37, 0.5, 924],
    [313.53, 386.47, 0.5, 932],
    [320.82, 380.8, 0.5, 941],
    [324.39, 377.82, 0.5, 949],
    [326.55, 375.11, 0.5, 957],
    [327.74, 370.95, 0.5, 965],
    [327.74, 370.29, 0.5, 973],
    [325.3, 369.8, 0.5, 982],
    [317.73, 369.8, 0.5, 989],
    [308.82, 369.8, 0.5, 999],
    [297.79, 374.39, 0.5, 1006],
    [283.73, 385.2, 0.5, 1015],
    [268.96, 398.83, 0.5, 1022],
    [256.46, 414.74, 0.5, 1032],
    [251.7, 422.67, 0.5, 1038],
    [242.61, 439.71, 0.5, 1049],
    [238.93, 451.65, 0.5, 1054],
    [238.01, 463.58, 0.5, 1065],
    [238.01, 480.88, 0.5, 1071],
    [240.12, 487.2, 0.5, 1082],
    [248.76, 493.25, 0.5, 1087],
    [262.38, 497.14, 0.5, 1099],
    [279.68, 498.22, 0.5, 1103],
    [301.1, 498.22, 0.5, 1116],
    [322.53, 495.84, 0.5, 1119],
    [364.65, 477.3, 0.5, 1132],
    [392.47, 456.8, 0.5, 1136],
    [402.68, 444.54, 0.5, 1149],
    [411.92, 432.22, 0.5, 1152],
    [416.45, 425.41, 0.5, 1166],
    [427.27, 411.35, 0.5, 1168],
    [437.98, 392.29, 0.5, 1182],
    [438.68, 385.97, 0.5, 1185],
    [438.68, 381.8, 0.5, 1197],
    [437.8, 380.06, 0.5, 1201],
    [428.89, 377.63, 0.5, 1209],
    [419.98, 377.63, 0.5, 1217],
    [408.1, 379.45, 0.5, 1226],
    [392.95, 389.19, 0.5, 1234],
    [375.52, 405.37, 0.5, 1242],
    [360.58, 424.04, 0.5, 1250],
    [344.39, 448.32, 0.5, 1258],
    [332.2, 475.41, 0.5, 1266],
    [328.52, 487.35, 0.5, 1274],
    [322.59, 508.69, 0.5, 1282],
    [320.32, 527.99, 0.5, 1290],
    [320.32, 543.4, 0.5, 1299],
    [320.32, 564.64, 0.5, 1307],
    [325.18, 572.74, 0.5, 1316],
    [335.28, 579.17, 0.5, 1323],
    [347.22, 583.76, 0.5, 1332],
    [362.58, 587.85, 0.5, 1339],
    [384, 589.04, 0.5, 1349],
    [405.43, 590.23, 0.5, 1355],
    [426.86, 590.23, 0.5, 1365],
    [448.28, 590.23, 0.5, 1372],
    [469.71, 586.65, 0.5, 1383],
    [491.75, 578.08, 0.5, 1388],
    [510.79, 566.17, 0.5, 1399],
    [529.47, 551.23, 0.5, 1404],
    [545.65, 532.55, 0.5, 1416],
    [557.55, 514.69, 0.5, 1421],
    [562.74, 505.18, 0.5, 1431],
    [569.93, 490.8, 0.5, 1437],
    [572.03, 484.47, 0.5, 1447],
    [576.35, 474.96, 0.5, 1453],
    [578.62, 467.4, 0.5, 1465],
    [579.91, 462.2, 0.5, 1469],
    [580.45, 458.95, 0.5, 1482],
    [580.94, 456.53, 0.5, 1486],
    [580.94, 454.09, 0.5, 1499],
    [580.94, 452.35, 0.5, 1502],
    [580.94, 450.61, 0.5, 1516],
    [580.94, 449.47, 0.5, 1518],
    [580.07, 447.73, 0.5, 1532],
    [579.3, 446.58, 0.5, 1534],
    [578.54, 445.44, 0.5, 1548],
    [577.78, 444.3, 0.5, 1551],
    [577.45, 443.64, 0.5, 1562],
    [576.8, 443.31, 0.5, 1567],
    [576.47, 442.66, 0.5, 1575],
    [576.47, 442.38, 0.5, 1583],
    [576.19, 442.38, 0.5, 1592],
    [575.91, 442.1, 0.5, 1600],
    [575.26, 442.1, 0.5, 1608],
    [574.6, 441.78, 0.5, 1616],
    [573.46, 441.78, 0.5, 1624],
    [571.03, 441.78, 0.5, 1632],
    [568.59, 441.78, 0.5, 1640],
    [565.34, 441.78, 0.5, 1650],
    [562.09, 441.78, 0.5, 1657],
    [557.55, 444.37, 0.5, 1668],
    [555.59, 445.83, 0.5, 1673],
    [552.34, 447.45, 0.5, 1681],
    [549.65, 449.6, 0.5, 1689],
    [547.7, 451.06, 0.5, 1699],
    [544.99, 453.22, 0.5, 1705],
    [543.04, 455.17, 0.5, 1716],
    [541.09, 456.63, 0.5, 1722],
    [539.78, 457.94, 0.5, 1733],
    [538.04, 458.8, 0.5, 1738],
    [536.3, 459.67, 0.5, 1749],
    [534.57, 460.1, 0.5, 1754],
    [533.42, 460.48, 0.5, 1765],
    [532.28, 460.86, 0.5, 1771],
    [531.63, 460.86, 0.5, 1782],
    [530.97, 460.86, 0.5, 1786],
    [530.31, 460.86, 0.5, 1799],
    [529.66, 460.86, 0.5, 1803],
    [529.38, 460.86, 0.5, 1816],
    [528.72, 460.2, 0.5, 1819],
    [527.96, 459.06, 0.5, 1831],
    [527.52, 457.32, 0.5, 1835],
    [527.14, 456.18, 0.5, 1849],
    [526.27, 454.44, 0.5, 1852],
    [525.78, 452, 0.5, 1865],
    [525.78, 450.26, 0.5, 1868],
    [525.29, 447.82, 0.5, 1882],
    [524.86, 446.08, 0.5, 1884],
    [524.86, 444.36, 0.5, 1898],
    [524.86, 442.63, 0.5, 1901],
    [524.86, 440.89, 0.5, 1913],
    [524.86, 439.15, 0.5, 1917],
    [524.86, 437.42, 0.5, 1925],
    [524.86, 434.97, 0.5, 1933],
    [526.32, 433.02, 0.5, 1941],
    [527.77, 431.08, 0.5, 1950],
    [528.63, 429.35, 0.5, 1958],
    [530.58, 427.39, 0.5, 1966],
    [532.02, 425.47, 0.5, 1974],
    [533.48, 423.52, 0.5, 1982],
    [535.43, 422.06, 0.5, 1990],
    [537.38, 420.59, 0.5, 1999],
    [539.32, 419.13, 0.5, 2007],
    [541.27, 417.66, 0.5, 2016],
    [542.41, 416.9, 0.5, 2023],
    [544.15, 416.46, 0.5, 2032],
    [545.29, 416.08, 0.5, 2039],
    [547.02, 415.64, 0.5, 2049],
    [548.16, 415.64, 0.5, 2056],
    [549.89, 415.64, 0.5, 2065],
    [551.03, 415.64, 0.5, 2071],
    [552.76, 415.64, 0.5, 2082],
    [555.2, 415.64, 0.5, 2088],
    [556.93, 416.51, 0.5, 2099],
    [559.37, 417.97, 0.5, 2104],
    [563.54, 419.75, 0.5, 2116],
    [566.78, 421.37, 0.5, 2121],
    [570.95, 423.15, 0.5, 2132],
    [574.1, 424.73, 0.5, 2137],
    [579.29, 426.68, 0.5, 2149],
    [584.48, 427.97, 0.5, 2153],
    [589.66, 429.27, 0.5, 2166],
    [594.85, 429.92, 0.5, 2169],
    [600.04, 429.92, 0.5, 2183],
    [604.2, 429.92, 0.5, 2185],
    [608.37, 429.32, 0.5, 2199],
    [612.86, 426.11, 0.5, 2202],
    [617.4, 420.05, 0.5, 2215],
    [622.26, 411.95, 0.5, 2218],
    [626.31, 403.84, 0.5, 2231],
    [630.61, 394.38, 0.5, 2235],
    [634.06, 384.01, 0.5, 2247],
    [636.49, 375.1, 0.5, 2251],
    [638.1, 366.25, 0.5, 2258],
    [638.64, 363, 0.5, 2267],
    [639.34, 356.68, 0.5, 2275],
    [639.34, 351.49, 0.5, 2283],
    [639.34, 347.32, 0.5, 2291],
    [639.34, 344.89, 0.5, 2300],
    [639.34, 343.15, 0.5, 2308],
    [639.34, 342.01, 0.5, 2316],
    [639.01, 341.35, 0.5, 2324],
    [638.73, 341.07, 0.5, 2332],
    [638.73, 341.32, 0.5, 2349],
    [640.84, 347.64, 0.5, 2356],
    [646.51, 354.93, 0.5, 2365],
    [654.65, 363.98, 0.5, 2373],
    [665.95, 375.28, 0.5, 2382],
    [678.27, 385.54, 0.5, 2389],
    [685.07, 390.08, 0.5, 2400],
    [709.4, 404.94, 0.5, 2406],
    [727.57, 411.76, 0.5, 2416],
    [744.87, 416.08, 0.5, 2422],
    [760.28, 418.13, 0.5, 2432],
    [779.27, 418.13, 0.5, 2438],
    [800.69, 418.13, 0.5, 2450],
    [818.86, 409.04, 0.5, 2455],
    [834.77, 396.54, 0.5, 2467],
    [848.39, 381.78, 0.5, 2470],
    [856.34, 363.6, 0.5, 2482],
    [860.89, 344.29, 0.5, 2487],
    [860.89, 322.86, 0.5, 2498],
    [859.86, 307.45, 0.5, 2503],
    [847.95, 289.59, 0.5, 2516],
    [834.97, 276.61, 0.5, 2519],
    [817.93, 266.38, 0.5, 2532],
    [800.63, 260.97, 0.5, 2536],
    [781.73, 258.75, 0.5, 2549],
    [762.42, 258.75, 0.5, 2555],
    [756.1, 260.15, 0.5, 2566],
    [746.59, 264.47, 0.5, 2568],
    [738.94, 271.26, 0.5, 2580],
    [732.13, 283.91, 0.5, 2584],
    [732.13, 294.28, 0.5, 2596],
    [736.67, 313.59, 0.5, 2600],
    [746.46, 320.71, 0.5, 2612],
    [764.32, 333.81, 0.5, 2617],
    [785.48, 346.26, 0.5, 2625],
    [810.18, 355.35, 0.5, 2633],
    [820.55, 357.08, 0.5, 2641],
    [859.89, 363.37, 0.5, 2650],
    [878.96, 363.37, 0.5, 2658],
    [915.43, 355.78, 0.5, 2666],
    [926.72, 344.47, 0.5, 2674],
    [963.27, 311.41, 0.5, 2682],
    [982.39, 280.5, 0.5, 2691],
    [989.54, 260.26, 0.5, 2699],
    [1015.38, 198.63, 0.5, 2707],
    [1017.65, 179.31, 0.5, 2715],
    [1020.57, 145.63, 0.5, 2722],
    [1020.57, 117.18, 0.5, 2732],
    [1017.25, 98.33, 0.5, 2739],
    [1004.15, 80.47, 0.5, 2749],
    [985.1, 68.57, 0.5, 2755],
    [962.68, 58.61, 0.5, 2766],
    [913.96, 49.9, 0.5, 2771],
    [874.59, 49.9, 0.5, 2782],
    [832.55, 49.9, 0.5, 2788],
    [813.24, 49.9, 0.5, 2796],
    [773.88, 49.9, 0.5, 2804],
    [737.6, 55.95, 0.5, 2815],
    [701.14, 63.54, 0.5, 2821],
    [670.13, 71.99, 0.5, 2832],
    [658.19, 76.58, 0.5, 2836],
    [612.79, 93.4, 0.5, 2849],
    [591.62, 104.6, 0.5, 2853],
    [572.57, 115.31, 0.5, 2866],
    [564.01, 121.3, 0.5, 2869],
    [548.86, 131.03, 0.5, 2883],
    [535.51, 140.27, 0.5, 2885],
    [511.69, 159.88, 0.5, 2899],
    [507.15, 165.94, 0.5, 2901],
    [498.91, 175.08, 0.5, 2916],
    [492.48, 185.18, 0.5, 2918],
    [488.16, 194.69, 0.5, 2931],
    [485.72, 203.6, 0.5, 2934],
    [485.02, 209.92, 0.5, 2942],
    [485.02, 217.47, 0.5, 2951],
    [485.02, 219.9, 0.5, 2958],
    [485.02, 225.09, 0.5, 2967],
    [485.02, 228.34, 0.5, 2975],
    [485.56, 231.58, 0.5, 2983],
    [487, 233.99, 0.5, 2991],
    [488.46, 236.43, 0.5, 3000],
    [489.93, 238.87, 0.5, 3007],
    [492.52, 243.41, 0.5, 3016],
    [493.6, 246.65, 0.5, 3024],
    [494.04, 248.39, 0.5, 3032],
    [494.52, 250.83, 0.5, 3040],
    [495.06, 254.07, 0.5, 3049],
    [495.06, 256.51, 0.5, 3056],
    [495.06, 258.95, 0.5, 3066],
    [495.06, 260.67, 0.5, 3073],
    [494.3, 261.81, 0.5, 3082],
    [492.56, 262.24, 0.5, 3089],
    [491.41, 262.24, 0.5, 3099],
    [489.68, 262.24, 0.5, 3105],
    [488.53, 262.24, 0.5, 3116],
    [487.66, 260.5, 0.5, 3121],
    [486.57, 257.25, 0.5, 3132],
    [486.57, 254, 0.5, 3138],
    [486.57, 246.44, 0.5, 3149],
    [487.66, 243.19, 0.5, 3154],
    [496.41, 232.48, 0.5, 3165],
    [505.59, 224.21, 0.5, 3170],
    [511.21, 220.7, 0.5, 3182],
    [522.23, 214.26, 0.5, 3187],
    [531.74, 209.08, 0.5, 3199],
    [541.25, 204.75, 0.5, 3203],
    [548.81, 201.72, 0.5, 3216],
    [552.05, 200.64, 0.5, 3219],
    [557.24, 199.34, 0.5, 3232],
    [566.12, 196.92, 0.5, 3236],
    [567.86, 196.92, 0.5, 3249],
    [574.18, 196.92, 0.5, 3252],
    [575.32, 196.92, 0.5, 3265],
    [580.5, 196.92, 0.5, 3268],
    [582.93, 198.37, 0.5, 3281],
    [585.09, 201.08, 0.5, 3284],
    [586.88, 205.24, 0.5, 3292],
    [587.36, 207.68, 0.5, 3301],
    [588.44, 210.92, 0.5, 3309],
    [589.04, 215.09, 0.5, 3317],
    [589.73, 221.41, 0.5, 3325],
    [589.73, 223.14, 0.5, 3333],
    [589.73, 226.35, 0.5, 3341],
    [589.73, 228.08, 0.5, 3349],
    [589.73, 229.82, 0.5, 3357],
    [589.35, 230.96, 0.5, 3366],
    [589.35, 231.61, 0.5, 3373],
    [589.35, 232.26, 0.5, 3382],
    [589.35, 233.4, 0.5, 3390],
    [589.35, 233.67, 0.5, 3399],
    [590.49, 234.05, 0.5, 3406],
    [592.23, 234.49, 0.5, 3416],
    [593.95, 234.49, 0.5, 3423],
    [595.69, 234.92, 0.5, 3432],
    [598.13, 234.92, 0.5, 3439],
    [599.86, 234.92, 0.5, 3449],
    [601.59, 235.35, 0.5, 3455],
    [603.31, 235.78, 0.5, 3466],
    [605.05, 236.22, 0.5, 3471],
    [606.78, 237.08, 0.5, 3483],
    [609.48, 239.25, 0.5, 3488],
    [610.95, 241.69, 0.5, 3499],
    [612.4, 244.11, 0.5, 3504],
    [612.83, 245.85, 0.5, 3516],
    [613.37, 249.09, 0.5, 3520],
    [614.67, 254.28, 0.5, 3532],
    [614.67, 258.44, 0.5, 3536],
    [614.67, 261.66, 0.5, 3549],
    [614.67, 265.83, 0.5, 3552],
    [614.18, 268.23, 0.5, 3565],
    [613.1, 271.47, 0.5, 3569],
    [611.49, 274.69, 0.5, 3582],
    [610.02, 277.13, 0.5, 3585],
    [609.05, 279.56, 0.5, 3599],
    [607.6, 281.49, 0.5, 3602],
    [606.73, 283.23, 0.5, 3615],
    [605.86, 284.96, 0.5, 3618],
    [604.55, 286.26, 0.5, 3626],
    [603.27, 287.54, 0.5, 3634],
    [601.32, 289.49, 0.5, 3646],
    [600.18, 290.24, 0.5, 3650],
    [597.75, 291.7, 0.5, 3659],
    [596.01, 292.56, 0.5, 3667],
    [594.27, 293.43, 0.5, 3675],
    [592.53, 293.86, 0.5, 3683],
    [590.79, 294.3, 0.5, 3691],
    [589.05, 294.73, 0.5, 3699],
    [587.32, 294.73, 0.5, 3707],
    [586.17, 294.73, 0.5, 3715],
    [584.46, 294.73, 0.5, 3724],
    [583.32, 294.73, 0.5, 3732],
    [582.18, 294.73, 0.5, 3740],
    [581.03, 293.97, 0.5, 3748],
    [579.89, 293.21, 0.5, 3756],
    [578.43, 291.27, 0.5, 3765],
    [577.56, 289.53, 0.5, 3773],
    [576.69, 287.79, 0.5, 3781],
    [575.82, 286.06, 0.5, 3790],
    [575.34, 283.67, 0.5, 3800],
    [575.34, 281.23, 0.5, 3805],
    [575.34, 277.98, 0.5, 3815],
    [575.34, 275.54, 0.5, 3821],
    [575.34, 270.42, 0.5, 3832],
    [575.93, 266.26, 0.5, 3838],
    [578.53, 261.71, 0.5, 3846],
    [583.06, 255.66, 0.5, 3854],
    [587.21, 250.81, 0.5, 3865],
    [591.43, 245.89, 0.5, 3870],
    [593.38, 244.43, 0.5, 3882],
    [598.22, 240.27, 0.5, 3886],
    [601.79, 237.88, 0.5, 3899],
    [608.59, 233.35, 0.5, 3902],
    [610.33, 232.91, 0.5, 3915],
    [616.65, 230.1, 0.5, 3919],
    [620.81, 228.31, 0.5, 3932],
    [624.98, 227.12, 0.5, 3935],
    [629.14, 225.33, 0.5, 3948],
    [634.33, 223.38, 0.5, 3952],
    [639.52, 221.44, 0.5, 3965],
    [641.95, 219.97, 0.5, 3968],
    [650.05, 215.92, 0.5, 3979],
    [654.59, 212.67, 0.5, 3983],
    [660.52, 208.22, 0.5, 3992],
    [662.47, 206.27, 0.5, 4000],
    [669.36, 198.51, 0.5, 4009],
    [670.82, 196.56, 0.5, 4016],
    [675.36, 189.75, 0.5, 4025],
    [677.14, 185.59, 0.5, 4033],
    [678.54, 179.26, 0.5, 4041],
    [678.54, 175.1, 0.5, 4050],
    [678.54, 161.48, 0.5, 4057],
    [676.92, 152.57, 0.5, 4066],
    [669.57, 142.46, 0.5, 4073],
    [660.81, 131.76, 0.5, 4082],
    [653.52, 126.08, 0.5, 4090],
    [642.81, 117.33, 0.5, 4099],
    [630.48, 108.08, 0.5, 4106],
    [617.13, 99.86, 0.5, 4115],
    [606.35, 95.37, 0.5, 4123],
    [595.32, 90.78, 0.5, 4132],
    [583.38, 88.94, 0.5, 4139],
    [573.01, 88.94, 0.5, 4149],
    [562.67, 88.94, 0.5, 4155],
    [555.11, 88.94, 0.5, 4166],
    [548.78, 89.63, 0.5, 4171],
    [542.73, 94.93, 0.5, 4182],
    [538.19, 100.98, 0.5, 4187],
    [535.16, 108.54, 0.5, 4199],
    [533.54, 117.45, 0.5, 4204],
    [533.54, 121.61, 0.5, 4215],
    [533.54, 127.94, 0.5, 4220],
    [533.54, 132.09, 0.5, 4232],
    [533.54, 135.34, 0.5, 4236],
    [533.54, 137.78, 0.5, 4249],
    [534.29, 138.9, 0.5, 4253],
    [534.94, 139.55, 0.5, 4265],
    [535.27, 140.2, 0.5, 4269],
    [535.54, 140.48, 0.5, 4282],
    [535.81, 140.48, 0.5, 4285],
    [534.36, 140.48, 0.5, 4318],
    [531.11, 139.94, 0.5, 4326],
    [524.79, 138.53, 0.5, 4334],
    [518.46, 138.53, 0.5, 4342],
    [509.55, 138.53, 0.5, 4350],
    [500.63, 138.53, 0.5, 4358],
    [491.72, 138.53, 0.5, 4367],
    [483.05, 138.53, 0.5, 4375],
    [475.48, 140.79, 0.5, 4383],
    [473.04, 142.26, 0.5, 4391],
    [467.94, 144.17, 0.5, 4399],
    [464.69, 145.25, 0.5, 4407],
    [462.25, 146.22, 0.5, 4415],
    [460.51, 147.09, 0.5, 4423],
    [457.26, 148.17, 0.5, 4432],
    [454.82, 148.65, 0.5, 4439],
    [452.38, 148.65, 0.5, 4449],
    [449.94, 148.65, 0.5, 4456],
    [446.69, 148.65, 0.5, 4466],
    [443.98, 146.49, 0.5, 4472],
    [440.41, 143.51, 0.5, 4482],
    [437.44, 140.53, 0.5, 4488],
    [434.19, 135.99, 0.5, 4499],
    [430.68, 130.37, 0.5, 4505],
    [428.08, 125.18, 0.5, 4516],
    [425.85, 117.76, 0.5, 4521],
    [423.58, 110.19, 0.5, 4532],
    [419.59, 95.24, 0.5, 4538],
    [419.59, 88.91, 0.5, 4548],
    [418.67, 76.97, 0.5, 4554],
    [418.67, 65.03, 0.5, 4566],
    [418.67, 56.18, 0.5, 4570],
    [418.67, 52.93, 0.5, 4582],
    [418.67, 47.74, 0.5, 4586],
    [418.67, 43.57, 0.5, 4598],
    [418.67, 41.14, 0.5, 4603],
    [418.67, 40, 0.5, 4616],
    [419, 39.34, 0.5, 4620],
    [419.27, 39.06, 0.5, 4632],
    [419.27, 40.51, 0.5, 4663],
    [419.27, 46.83, 0.5, 4667],
    [416.68, 57.2, 0.5, 4676],
    [415.27, 63.52, 0.5, 4684],
    [415.27, 75.45, 0.5, 4692],
    [415.27, 87.39, 0.5, 4700],
    [415.27, 97.76, 0.5, 4708],
    [415.27, 106.67, 0.5, 4716],
    [418.78, 112.29, 0.5, 4724],
    [423.32, 114.88, 0.5, 4733],
    [432.17, 116.49, 0.5, 4741],
    [439.73, 116.49, 0.5, 4748],
    [448.64, 113.25, 0.5, 4757],
    [459.34, 103.52, 0.5, 4766],
    [471.83, 87.61, 0.5, 4774],
    [483.68, 69.84, 0.5, 4785],
    [488, 60.33, 0.5, 4790],
    [495.19, 45.94, 0.5, 4799],
    [499.02, 32.51, 0.5, 4806],
    [501.78, 20.56, 0.5, 4815],
    [502.32, 17.31, 0.5, 4822],
    [502.32, 9.75, 0.5, 4832],
    [502.32, 5.58, 0.5, 4839],
    [502.32, 2.33, 0.5, 4849],
    [501.56, 1.2, 0.5, 4855],
    [499.82, 0.33, 0.5, 4865],
    [499.17, 0, 0.5, 4871],
    [498.51, 0, 0.5, 4882],
    [497.86, 0, 0.5, 4887],
    [497.86, 0.55, 0.5, 4904],
    [497.86, 2.99, 0.5, 4915],
    [499.32, 5.42, 0.5, 4920],
    [502.88, 8.4, 0.5, 4932],
    [506.45, 11.37, 0.5, 4936],
    [512.07, 14.88, 0.5, 4949],
    [517.25, 17.47, 0.5, 4952],
    [523.53, 19.56, 0.5, 4965],
    [529.85, 20.97, 0.5, 4969],
    [536.17, 21.67, 0.5, 4982],
    [541.34, 21.67, 0.5, 4986],
    [547.66, 21.67, 0.5, 4998],
    [553.98, 20.96, 0.5, 5002],
    [559.17, 18.36, 0.5, 5015],
    [561.61, 17.39, 0.5, 5018],
    [566.73, 16.11, 0.5, 5031],
    [569.97, 15.02, 0.5, 5035],
    [572.41, 14.53, 0.5, 5042],
    [574.14, 14.53, 0.5, 5050],
    [575.88, 14.53, 0.5, 5058],
    [577.61, 14.53, 0.5, 5067],
    [579.55, 19.72, 0.5, 5074],
    [580.31, 27.28, 0.5, 5083],
    [581.22, 39.15, 0.5, 5091],
    [581.22, 54.56, 0.5, 5099],
    [581.22, 71.86, 0.5, 5107],
    [577.64, 93.28, 0.5, 5115],
    [569.88, 119.15, 0.5, 5123],
    [550.13, 167.63, 0.5, 5132],
    [528.94, 205.11, 0.5, 5139],
    [503.98, 243.37, 0.5, 5148],
    [487.8, 260.8, 0.5, 5156],
    [461.03, 290.71, 0.5, 5166],
    [437.07, 311.85, 0.5, 5172],
    [426.96, 318.28, 0.5, 5182],
    [407.91, 330.19, 0.5, 5188],
    [395.27, 336.99, 0.5, 5199],
    [391.1, 337.59, 0.5, 5205],
    [382.18, 339.2, 0.5, 5213],
    [376.99, 339.85, 0.5, 5221],
    [373.79, 339.85, 0.5, 5232],
    [371.35, 339.85, 0.5, 5237],
    [369.89, 337.9, 0.5, 5248],
    [369.89, 336.76, 0.5, 5253],
    [369.89, 332.64, 0.5, 5266],
    [370.54, 327.45, 0.5, 5270],
    [377.83, 321.77, 0.5, 5282],
    [388.53, 313.01, 0.5, 5286],
    [414.23, 298.13, 0.5, 5299],
    [439.96, 284.58, 0.5, 5303],
    [453.58, 280.69, 0.5, 5315],
    [480.67, 271.2, 0.5, 5319],
    [506.19, 267.38, 0.5, 5332],
    [529.85, 266.13, 0.5, 5336],
    [537.41, 266.13, 0.5, 5348],
    [552.6, 266.13, 0.5, 5353],
    [563.62, 272.56, 0.5, 5364],
    [579.09, 288.03, 0.5, 5369],
    [579.74, 293.22, 0.5, 5381],
    [582.98, 302.13, 0.5, 5384],
    [584, 317.54, 0.5, 5392],
    [584, 331.15, 0.5, 5400],
    [576.81, 345.53, 0.5, 5408],
    [564.91, 363.39, 0.5, 5416],
    [550.04, 381.96, 0.5, 5424],
    [531.84, 401.46, 0.5, 5433],
    [512.34, 419.65, 0.5, 5441],
    [488.48, 439.31, 0.5, 5449],
    [467.68, 454.9, 0.5, 5457],
    [446.51, 467.35, 0.5, 5465],
    [426.6, 475.54, 0.5, 5473],
    [405.17, 479.11, 0.5, 5482],
    [385.86, 480.25, 0.5, 5489],
    [364.43, 480.25, 0.5, 5499],
    [324, 467.31, 0.5, 5506],
    [293.24, 451.2, 0.5, 5516],
    [279.89, 441.95, 0.5, 5522],
    [250.6, 422.92, 0.5, 5532],
    [194.09, 386.59, 0.5, 5538],
    [178.19, 375.23, 0.5, 5549],
    [148.9, 356.19, 0.5, 5555],
    [120.71, 340.69, 0.5, 5565],
    [92.52, 326.59, 0.5, 5571],
    [65.42, 317.11, 0.5, 5583],
    [56.51, 315.49, 0.5, 5587],
    [37.2, 312.08, 0.5, 5599],
    [32, 312.08, 0.5, 5603],
    [21.63, 311.21, 0.5, 5615],
    [14.06, 311.21, 0.5, 5621],
    [5.15, 311.21, 0.5, 5632],
    [2.44, 313.37, 0.5, 5637],
    [0.66, 317.54, 0.5, 5649],
    [0, 322.72, 0.5, 5653],
    [0, 325.96000000000004, 0.5, 5665],
    [0, 330.13, 0.5, 5669],
    [0, 333.31000000000006, 0.5, 5682],
    [0, 336.56000000000006, 0.5, 5686],
    [0, 338.28999999999996, 0.5, 5698],
    [0, 339.44000000000005, 0.5, 5702],
    [0, 340.09000000000003, 0.5, 5709],
    [0, 340.74, 0.5, 5717],
    [0, 341.01, 0.5, 5726]
  ]
}

```

---
## packages/perfect-freehand/src/types.ts
```
/**
 * A 2D vector represented as a fixed-length tuple [x, y].
 */
export type Vec2 = [number, number]

/**
 * The options object for `getStroke` or `getStrokePoints`.
 * @param points An array of points (as `[x, y, pressure]` or `{x, y, pressure}`). Pressure is optional in both cases.
 * @param options (optional) An object with options.
 * @param options.size	The base size (diameter) of the stroke.
 * @param options.thinning The effect of pressure on the stroke's size.
 * @param options.smoothing	How much to soften the stroke's edges.
 * @param options.easing	An easing function to apply to each point's pressure.
 * @param options.simulatePressure Whether to simulate pressure based on velocity.
 * @param options.start Cap, taper and easing for the start of the line.
 * @param options.end Cap, taper and easing for the end of the line.
 * @param options.last Whether to handle the points as a completed stroke.
 */
export interface StrokeOptions {
  size?: number
  thinning?: number
  smoothing?: number
  streamline?: number
  easing?: (pressure: number) => number
  simulatePressure?: boolean
  start?: {
    cap?: boolean
    taper?: number | boolean
    easing?: (distance: number) => number
  }
  end?: {
    cap?: boolean
    taper?: number | boolean
    easing?: (distance: number) => number
  }
  // Whether to handle the points as a completed stroke.
  last?: boolean
}

/**
 * The points returned by `getStrokePoints`, and the input for `getStrokeOutlinePoints`.
 */
export interface StrokePoint {
  point: Vec2
  pressure: number
  distance: number
  vector: Vec2
  runningLength: number
}

```

---
## packages/perfect-freehand/src/vec.ts
```
import type { Vec2 } from './types'

/**
 * Negate a vector.
 * @param A
 * @internal
 */
export function neg(A: Vec2): Vec2 {
  return [-A[0], -A[1]]
}

/**
 * Add vectors.
 * @param A
 * @param B
 * @internal
 */
export function add(A: Vec2, B: Vec2): Vec2 {
  return [A[0] + B[0], A[1] + B[1]]
}

/**
 * Add vectors into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @param B
 * @internal
 */
export function addInto(out: Vec2, A: Vec2, B: Vec2): Vec2 {
  out[0] = A[0] + B[0]
  out[1] = A[1] + B[1]
  return out
}

/**
 * Subtract vectors.
 * @param A
 * @param B
 * @internal
 */
export function sub(A: Vec2, B: Vec2): Vec2 {
  return [A[0] - B[0], A[1] - B[1]]
}

/**
 * Subtract vectors into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @param B
 * @internal
 */
export function subInto(out: Vec2, A: Vec2, B: Vec2): Vec2 {
  out[0] = A[0] - B[0]
  out[1] = A[1] - B[1]
  return out
}

/**
 * Vector multiplication by scalar
 * @param A
 * @param n
 * @internal
 */
export function mul(A: Vec2, n: number): Vec2 {
  return [A[0] * n, A[1] * n]
}

/**
 * Vector multiplication by scalar into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @param n
 * @internal
 */
export function mulInto(out: Vec2, A: Vec2, n: number): Vec2 {
  out[0] = A[0] * n
  out[1] = A[1] * n
  return out
}

/**
 * Vector division by scalar.
 * @param A
 * @param n
 * @internal
 */
export function div(A: Vec2, n: number): Vec2 {
  return [A[0] / n, A[1] / n]
}

/**
 * Perpendicular rotation of a vector A
 * @param A
 * @internal
 */
export function per(A: Vec2): Vec2 {
  return [A[1], -A[0]]
}

/**
 * Perpendicular rotation into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @internal
 */
export function perInto(out: Vec2, A: Vec2): Vec2 {
  const temp = A[0]
  out[0] = A[1]
  out[1] = -temp
  return out
}

/**
 * Dot product
 * @param A
 * @param B
 * @internal
 */
export function dpr(A: Vec2, B: Vec2): number {
  return A[0] * B[0] + A[1] * B[1]
}

/**
 * Get whether two vectors are equal.
 * @param A
 * @param B
 * @internal
 */
export function isEqual(A: Vec2, B: Vec2): boolean {
  return A[0] === B[0] && A[1] === B[1]
}

/**
 * Length of the vector
 * @param A
 * @internal
 */
export function len(A: Vec2): number {
  return Math.hypot(A[0], A[1])
}

/**
 * Length of the vector squared
 * @param A
 * @internal
 */
export function len2(A: Vec2): number {
  return A[0] * A[0] + A[1] * A[1]
}

/**
 * Dist length from A to B squared (inlined for performance).
 * @param A
 * @param B
 * @internal
 */
export function dist2(A: Vec2, B: Vec2): number {
  const dx = A[0] - B[0]
  const dy = A[1] - B[1]
  return dx * dx + dy * dy
}

/**
 * Get normalized / unit vector.
 * @param A
 * @internal
 */
export function uni(A: Vec2): Vec2 {
  return div(A, len(A))
}

/**
 * Dist length from A to B
 * @param A
 * @param B
 * @internal
 */
export function dist(A: Vec2, B: Vec2): number {
  return Math.hypot(A[1] - B[1], A[0] - B[0])
}

/**
 * Mean between two vectors or mid vector between two vectors
 * @param A
 * @param B
 * @internal
 */
export function med(A: Vec2, B: Vec2): Vec2 {
  return mul(add(A, B), 0.5)
}

/**
 * Rotate a vector around another vector by r (radians)
 * @param A vector
 * @param C center
 * @param r rotation in radians
 * @internal
 */
export function rotAround(A: Vec2, C: Vec2, r: number): Vec2 {
  const s = Math.sin(r)
  const c = Math.cos(r)

  const px = A[0] - C[0]
  const py = A[1] - C[1]

  const nx = px * c - py * s
  const ny = px * s + py * c

  return [nx + C[0], ny + C[1]]
}

/**
 * Rotate a vector around another vector by r (radians) into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A vector
 * @param C center
 * @param r rotation in radians
 * @internal
 */
export function rotAroundInto(out: Vec2, A: Vec2, C: Vec2, r: number): Vec2 {
  const s = Math.sin(r)
  const c = Math.cos(r)

  const px = A[0] - C[0]
  const py = A[1] - C[1]

  const nx = px * c - py * s
  const ny = px * s + py * c

  out[0] = nx + C[0]
  out[1] = ny + C[1]
  return out
}

/**
 * Interpolate vector A to B with a scalar t
 * @param A
 * @param B
 * @param t scalar
 * @internal
 */
export function lrp(A: Vec2, B: Vec2, t: number): Vec2 {
  return add(A, mul(sub(B, A), t))
}

/**
 * Interpolate vector A to B with a scalar t into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @param B
 * @param t scalar
 * @internal
 */
export function lrpInto(out: Vec2, A: Vec2, B: Vec2, t: number): Vec2 {
  const dx = B[0] - A[0]
  const dy = B[1] - A[1]
  out[0] = A[0] + dx * t
  out[1] = A[1] + dy * t
  return out
}

/**
 * Project a point A in the direction B by a scalar c
 * @param A
 * @param B
 * @param c
 * @internal
 */
export function prj(A: Vec2, B: Vec2, c: number): Vec2 {
  return add(A, mul(B, c))
}

/**
 * Project a point A in the direction B by a scalar c into an existing output vector (allocation-free).
 * @param out Output vector to mutate
 * @param A
 * @param B
 * @param c
 * @internal
 */
export function prjInto(out: Vec2, A: Vec2, B: Vec2, c: number): Vec2 {
  out[0] = A[0] + B[0] * c
  out[1] = A[1] + B[1] * c
  return out
}

```
