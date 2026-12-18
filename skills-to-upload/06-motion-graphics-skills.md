# charlie947/motion-graphics-skills

---
## README.md
```
<p align="center">
  <a href="https://charliehills.substack.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="assets/readme/hero-light.png">
      <img alt="Motion Graphics Skill Pack by Charlie Hills" src="assets/readme/hero-light.png" width="100%">
    </picture>
  </a>
</p>

<h1 align="center">Motion Graphics Skill Pack</h1>

<p align="center">
  <strong>15 skills that make launch-grade motion graphics with Claude Code. Every frame is code.</strong>
</p>

<p align="center">
  <a href="https://github.com/charlie947/motion-graphics-skills/stargazers"><img src="https://img.shields.io/github/stars/charlie947/motion-graphics-skills?style=flat-square&color=D97557&labelColor=00132F&label=stars" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/skills-15-D97557?style=flat-square&labelColor=00132F" alt="15 skills">
  <img src="https://img.shields.io/badge/runs_in-Claude_Code_%C2%B7_Codex-58B6FF?style=flat-square&labelColor=00132F" alt="Runs in Claude Code and Codex">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/charlie947/motion-graphics-skills?style=flat-square&color=FFFFFF&labelColor=00132F" alt="Licence"></a>
  <a href="https://charliehills.substack.com"><img src="https://img.shields.io/badge/newsletter-71k_readers-FFD11A?style=flat-square&labelColor=00132F" alt="MarTech AI newsletter"></a>
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="#see-it-work">See it work</a> &nbsp;·&nbsp;
  <a href="#the-skills">The skills</a> &nbsp;·&nbsp;
  <a href="#how-they-fit-together">How they fit</a> &nbsp;·&nbsp;
  <a href="#prompts">Prompts</a> &nbsp;·&nbsp;
  <a href="https://charliehills.substack.com">Newsletter</a>
</p>

---

I make launch videos, animated charts and reels without After Effects or a video generator. Claude Code writes the animation as code, draws every frame and renders an MP4. These 15 skills are the workflows I use, with the rules that came out of real rejected drafts.

## Install

One line, about 30 seconds:

```bash
npx skills add charlie947/motion-graphics-skills
```

Then open Claude Code, pick Opus 5.5 with `/model`, and run `brand-intake` first.

<details>
<summary><strong>Manual copy into Claude Code</strong></summary>

Download this repo (green **Code** button, then **Download ZIP**) and unzip it, or clone it:

```bash
git clone https://github.com/charlie947/motion-graphics-skills.git
```

Copy the 15 folders inside `skills/` into `~/.claude/skills/` (every project) or your project's `.claude/skills/` (one project). This loop keeps any skill folder you already have:

```bash
mkdir -p ~/.claude/skills
for skill in motion-graphics-skills/skills/*; do
  [ -f "$skill/SKILL.md" ] || continue
  destination="$HOME/.claude/skills/$(basename "$skill")"
  if [ -e "$destination" ]; then
    printf 'Preserved existing skill: %s\n' "$destination"
  else
    cp -R "$skill" "$destination"
  fi
done
```

</details>

<details>
<summary><strong>Claude Desktop (upload one skill)</strong></summary>

Zip one skill folder and upload it in Customise, then Skills. From `motion-graphics-skills/skills`:

```bash
zip -r brand-intake.skill brand-intake
```

Start with `brand-intake`, then add the skills you need.

</details>

<details>
<summary><strong>Codex</strong></summary>

From your project's root, after cloning this repo into it:

```bash
test -d motion-graphics-skills/skills || { printf 'Missing source skills folder\n'; exit 1; }
mkdir -p .agents/skills || exit 1
for skill in motion-graphics-skills/skills/*; do
  [ -f "$skill/SKILL.md" ] || continue
  name="$(basename "$skill")"
  destination=".agents/skills/$name"
  if [ -e "$destination" ] || [ -L "$destination" ]; then
    printf 'Preserved existing skill: %s\n' "$destination"
  else
    cp -R "$skill" "$destination" || exit 1
  fi
done
```

Open a fresh Codex task and check the skills load from `.agents/skills/<name>/SKILL.md`.

</details>

<details>
<summary><strong>Export to MP4</strong></summary>

Add HyperFrames once (free, open source): `npx skills add heygen-com/hyperframes`.

</details>

## See it work

<table>
  <tr>
    <td width="64%" valign="top"><img src="assets/readme/demo-launch.gif" alt="A 20-second product launch film built entirely in code" width="100%"></td>
    <td width="36%" valign="top"><img src="assets/readme/demo-milestone.gif" alt="A 12-second milestone loop that resolves into 250,000 LinkedIn followers" width="100%"></td>
  </tr>
  <tr>
    <td valign="top"><sub>A 20-second launch film. Deep blue glass, one glow, every word from a fact list I approved. No screen recording.</sub></td>
    <td valign="top"><sub>A 12-second milestone loop. A night sky of points pulls into my real number.</sub></td>
  </tr>
</table>

### Start here: one line, 60 seconds

Before any skill, paste this into Claude Code on Opus 5.5:

```
Make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are. Go all out.
```

Then change it by describing the edit:

- "Slow down the second scene."
- "Swap the text for mine: [your words]."
- "Use my brand colours: [hex codes]."
- "Make it 1080 x 1350 for LinkedIn."

When you want a specific job done properly, pick a skill below.

## The skills

Fourteen skills, in the order you use them. Type the line on the right into Claude Code and the right skill picks it up.

| Stage | Skill | What you get | Say this |
|---|---|---|---|
| Set up | [**brand-intake**](skills/brand-intake/) | Builds brand.md and MOTION.md. Every other skill reads them first. | "Set up my brand for motion. Here are five frames I like." |
| Plan | [**motion-brief-writer**](skills/motion-brief-writer/) | Turns a rough idea into a precise build brief in your brand. | "Write me a motion brief for my next milestone post." |
| Plan | [**reference-to-motion**](skills/reference-to-motion/) | Breaks down a video you admire for its moves, takes the look from a website or moodboard, then writes a scene-by-scene Claude Motion prompt. | "Break down this reference and turn it into a Motion prompt." |
| Plan | [**motion-prompt-writer**](skills/motion-prompt-writer/) | Turns your brand and one moment into a full 8-part Claude Motion prompt: the bar, format, one rule, look, motion, never, a self-check, and the scene. | "Write me a Motion prompt for a button that turns into a tick." |
| Launch | [**launch-video**](skills/launch-video/) | A 30 to 45 second launch for a product, offer or cohort. | "Make a launch video for my new cohort." |
| Launch | [**apple-launch-film**](skills/apple-launch-film/) | A Mac-style launch film. Menu bar, notch and widgets, all code. | "Make it look like an Apple keynote launch." |
| Explain | [**vox-explainer**](skills/vox-explainer/) | A 30 to 60 second documentary explainer. | "Make a Vox-style video: why do we dream?" |
| Explain | [**animated-chart**](skills/animated-chart/) | A looping chart. Every value stays exactly as you give it. | "Animate my chart. Here are my numbers." |
| Explain | [**milestone-reveal**](skills/milestone-reveal/) | A night sky of points that pulls into your real number. | "Make a milestone video for my follower count." |
| Explain | [**motion-effects**](skills/motion-effects/) | 16 premium effects in your brand, as 8-second loops. | "Build the search-to-results effect in my brand." |
| Open | [**title-sequence-3d**](skills/title-sequence-3d/) | An 8 to 15 second 3D opener that stops the scroll. | "Make a cinematic 3D intro for my next video." |
| Compare | [**model-showdown**](skills/model-showdown/) | One brief, three AI models, stacked into one video. | "Same prompt, three AIs. Make a model showdown." |
| Promote | [**newsletter-promo**](skills/newsletter-promo/) | A 12 to 20 second promo that sends people to an edition. | "Make a promo for this week’s newsletter." |
| Promote | [**loop-cover**](skills/loop-cover/) | Your newsletter cover as a seamless looping GIF. | "Make my newsletter cover a looping GIF." |
| Promote | [**reel-export**](skills/reel-export/) | Any video as a clean 1080 x 1920 Reel or TikTok. | "Make this a reel for Instagram." |

See each skill's `SKILL.md` for its trigger phrases, the inputs it asks for and what it learned the hard way.

## How they fit together

Run `brand-intake` once. It writes `brand.md` (who you are, what you sell, your assets) and `MOTION.md` (your colours, type, timing and motion rules), and adds a rule to CLAUDE.md so Claude reads both before it animates anything. Every other skill reads those two files first. Without them, a skill asks for your hex codes, font and logo, and never calls its result on-brand.

```mermaid
flowchart TD
  B["brand-intake<br/>brand.md + MOTION.md"] --> P["Plan<br/>motion-brief-writer"]
  B --> L["Launch<br/>launch-video · apple-launch-film"]
  B --> E["Explain<br/>vox-explainer · animated-chart<br/>milestone-reveal · motion-effects"]
  B --> O["Open<br/>title-sequence-3d"]
  B --> C["Compare<br/>model-showdown"]
  B --> R["Promote<br/>newsletter-promo · loop-cover · reel-export"]
```

## Use it

Run `brand-intake` first, then say what you want. The right skill loads itself:

```
"Set up my brand" → brand-intake
"Brief this animation" → motion-brief-writer
"Make a launch video for my coaching programme" → launch-video
"Make an Apple-style launch for my app" → apple-launch-film
"Why does every logo look the same now?" → vox-explainer
"Animate my Q3 chart" → animated-chart
"Celebrate 10,000 subscribers" → milestone-reveal
"Build the chart morph with my numbers" → motion-effects
"Make a button that turns into a video player" → motion-effects
"Give me a cinematic opener" → title-sequence-3d
"Same prompt, three AIs" → model-showdown
"Promo for this edition" → newsletter-promo
"Make my cover move" → loop-cover
"Make this a reel" → reel-export
```

<details>
<summary><strong>The brief behind my "Why do we dream?" film</strong></summary>

One line gets you close. A proper brief gets you something people share. This is exactly what I typed (with `vox-explainer` installed):

```
Why do we dream? And then someone suddenly wakes up, zooms out of the eye, and goes into outer space. There are neural networks of interconnectivity to convey the brain.
```

It found a source for every fact before it drew anything, wrote the script, added a voice and rendered it. Then give it notes like you would a designer.

</details>

## Prompts

Every prompt from the edition, ready to paste, one file per job. Each one says when to use it.

| File | What is in it |
|---|---|
| [start-here.md](prompts/start-here.md) | The one-line starter, the edit-by-describing lines and what to do tonight |
| [brand-design-system.md](prompts/brand-design-system.md) | The MOTION.md prompt and the CLAUDE.md read-first block |
| [briefs.md](prompts/briefs.md) | The "Why do we dream?" brief and the real designer notes I gave |
| [polish.md](prompts/polish.md) | The Apple motion audit, the real-components rule and the fix-one-thing prompt |
| [effects.md](prompts/effects.md) | 16 prompts, one per effect, each built from scratch in your brand |

Want the 16 effects as one editable animated board, plus a PDF guide? Get it free at https://charliehills.substack.com/p/opus-55-motion-graphics

<details>
<summary><strong>What each skill needs to run</strong></summary>

Only install what the job needs. Nothing here needs an API key.

| Workflow | Needs | If it is missing |
|---|---|---|
| Any skill, on-brand | `brand.md` and `MOTION.md` from `brand-intake` | The skill asks for hex codes, font and logo, and does not call the result on-brand |
| Build any animation | Claude Code on Opus 5.5 | Nothing to build with |
| MP4 export | HyperFrames, or ffmpeg plus Chrome | You get the HTML with `window.seek()`, export pending |
| `loop-cover` measuring | ffmpeg and Python 3 | GIF made, seam and motion unmeasured, so not called done |
| `reel-export` and `model-showdown` stacking | ffmpeg and ffprobe | Stacked layout as HTML, final encode and checks pending |
| `model-showdown` | Access to each model through your own accounts | Compare the models you can reach, and say which were left out |
| `apple-launch-film` motion check | The free `apple-design` skill | Builds without it, motion unchecked against Apple's rules |
| Logos and screenshots | Your own files | The skill asks. It never redraws a logo from memory |

</details>

<details>
<summary><strong>House rules every skill follows</strong></summary>

1. **Facts first.** Every name, date and number on screen comes from a list you approve. Nothing invented.
2. **Your brand, not the average.** Colours and fonts come from `brand-intake` or from you. With nothing given, it asks.
3. **Banned defaults:** typewriter text, glow, bounce, gradients on text, purple-to-blue backgrounds.
4. **Motion on twos** for anything hand-made in feel (hold each pose for 2 frames at 24fps).
5. **First 3 seconds carry the hook.** If the first frame is empty, it's cut.
6. **Check before export.** One frame from the middle of every shot, checked for cut-off text, overlaps and wrong facts.
7. **Real assets only.** Logos and screenshots come from your files, never redrawn from memory.

</details>

<details>
<summary><strong>Pairs well with: Apple's motion rules</strong></summary>

A free skill (not mine) that turns Apple's design guidelines into rules Claude follows:

```
npx skills add emilkowalski/skills --skill apple-design
```

Then ask: "Use the apple-design skill to audit this animation. Give me a ranked list of everything that feels off, worst first." Paste the fixes back as notes.

</details>

<details>
<summary><strong>Pairs well with: real UI components</strong></summary>

If your video shows a product, don't let Claude draw the buttons and cards from scratch. It guesses the spacing and the UI looks fake. [21st.dev](https://21st.dev) publishes real components with a prompt under each one. Paste this once, then paste any component prompt straight in:

```
Add this rule to CLAUDE.md: whenever I paste a component prompt or third-party component code, treat it as a structural donor only. Keep its engineering. Replace its demo copy with my real copy, and translate every colour, border, shadow, font and timing to MOTION.md.
```

</details>

> [!NOTE]
> **One honest limit:** a photoreal human face. Code draws motion, type and UI brilliantly, but a lifelike person still needs an image model (for now).

## Contributing

Found a way to improve a skill? [Open a PR](https://github.com/charlie947/motion-graphics-skills/pulls). Stuck? [Open an issue](https://github.com/charlie947/motion-graphics-skills/issues).

Run `bash validate-skills.sh` before you submit. It checks every skill's frontmatter, that the name matches the folder, the description length, and the house style (no em dashes or semicolons in prose, no local paths) across every skill, its reference files and the prompts folder.

## Built by

<table>
  <tr>
    <td width="96" valign="top"><img src="assets/readme/charlie.png" width="80" height="80" alt="Charlie Hills"></td>
    <td valign="top">
      <strong>Charlie Hills</strong><br>
      <sub>I write the MarTech AI newsletter for 71,000 readers and share what I build with Claude every week.</sub><br>
      <a href="https://charliehills.substack.com">MarTech AI newsletter</a> &nbsp;·&nbsp;
      <a href="https://www.linkedin.com/in/charlie-hills/">LinkedIn</a> &nbsp;·&nbsp;
      <a href="https://github.com/charlie947">More repos</a>
    </td>
  </tr>
</table>

## Licence

[MIT](LICENSE). Use these however you like. If they help you, a link back to the [newsletter](https://charliehills.substack.com) is appreciated.

```

---
## skills/animated-chart/SKILL.md
```
---
name: animated-chart
description: Make a looping animated chart for LinkedIn or a newsletter in code with Claude Code. Bars that become a line, a number that counts up, a before and after. Every value stays exactly as given. Use when someone says "animate my chart", "animated graph", "make my results move", "stat animation" or wants a data graphic that loops.
---

# Animated chart, built in code

Three prompts from a blank page: build it, make it look again, export it.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for the numbers, then wait

The title, the labels, the exact values, and whether they are real results or sample data. Sample data gets an "Illustrative data" label on every frame. Never round, reformat or add a number.

## Prompt 1: build it

```
I want one animated graphic for a LinkedIn post. Build it as a single HTML file I can open in my browser.

Title: "[TITLE]". [If sample data: keep "Illustrative data" visible.]
Values: [LABEL 1: VALUE 1], [LABEL 2: VALUE 2], ...

The motion has four states:
1. Start: [what it looks like first].
2. Change: [the one thing that moves]. Nothing fades out and gets replaced.
3. Hold: the finished chart, with [the headline value] labelled.
4. Return: it eases back to the start, so the loop has no jump.

Timing: 8 seconds in total. About 2 seconds for the change, 4 holding, 1.5 to return.

Look: background [BG], text [TEXT], accent [ACCENT], [FONT]. No external fonts or images. No gradients, no glow, no bouncing.

Size: 1080 x 1350 pixels.

Rules for the build:
- Work out every frame from the time alone. Add window.seek(seconds).
- The title, labels and axis never move. Only the chart changes.
- The last frame must match the first frame exactly.

After you build it, take screenshots at 0, 1, 2, 4 and 7 seconds. Check them for overlapping text or anything cut off. Fix what you find and tell me what you changed.
```

## Prompt 2: make it look again

```
Inspect the five captured frames and the loop boundary. Check that the values stay the same, labels are readable, nothing overlaps, and each element appears only when it should. Report only problems you actually observe. Fix any you find, preserve the earlier version, and capture the same frames again. If no problems are found, say so and do not invent a revision.
```

## Prompt 3: export it

```
Now turn this into a video and a GIF I can post. Use tools already on this computer. If you need something that is not installed, stop and tell me what it is before you install anything. Give me an MP4 (1080 x 1350, 8 seconds) and a GIF that loops forever. Then show me three frames from the finished GIF so I can check it came out right.
```

```

---
## skills/apple-launch-film/SKILL.md
```
---
name: apple-launch-film
description: Rebuild an Apple-style Mac launch film entirely in code with Claude Code. A thin menu bar, the black notch growing into widgets one scene at a time, full-screen gradient wallpapers and one short caption per scene. No screen recording, no After Effects. Use when someone says "Apple-style launch", "Mac launch video", "notch animation", "make it look like an Apple keynote", "macOS UI launch film" or wants a product launch that looks like native Mac interface.
---

# Apple-style launch film, built in code

Every pixel of the Mac is drawn in code: the menu bar, the notch, the widgets and the wallpapers. One HTML file with `window.seek(seconds)`, exported to MP4.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

**Pairs with a free skill (not mine)** that turns Apple's design guidelines into rules Claude follows. Install it once:

```
npx skills add emilkowalski/skills --skill apple-design
```

## Step 1: Ask for five things, then wait

1. **The product name** and its one line, word for word.
2. **The facts list.** Every feature, number and requirement the film may show. Nothing else goes on screen.
3. **The scenes.** 6 to 8, each one feature plus one short caption. Example: "Your voice lives here."
4. **A reference** (optional): a real Mac launch film or frames of one, in a folder called `ref`. It sets the look only.
5. **Size and length.** Default 1920 x 1080, 30fps, about 2.5 seconds a scene.

## Step 2: Build brief (paste into Claude Code)

```
Use the apple-design skill. [If ref/ exists: Match the LOOK of the reference in ref/. Read every frame first. Do not copy its words or its product name.]

It is a launch film for [PRODUCT]: the black MacBook notch at the top centre grows into Apple-style widgets, one scene at a time. Each scene has its own full-screen colour-gradient wallpaper and one centred caption below the notch, with the last word or two tinted a lighter shade of the wallpaper colour. It opens with the notch expanded and the word "hello" handwritten in a white script line, like the Mac hello screen.

Use only these facts, and add no others:
[FACTS LIST]

Scenes, about 2.5 seconds each:
[1. Notch expanded on black, "hello" handwritten.]
[2..n. Wallpaper colour, what the notch opens into, the caption.]
[Last. Black: the notch closes to its resting shape. Caption: PRODUCT and its one line.]

Size [WIDTH] x [HEIGHT], 30fps. The frame is a Mac screen: a thin macOS menu bar across the top with the notch in the middle of it. System fonts (-apple-system, Helvetica Neue fallback).

Build it as one self-contained HTML file with window.seek(seconds) that draws any exact frame. Capture one frame from each scene [and compare it side by side with the matching reference frame]. Fix what differs, and check the motion against the apple-design skill.
```

## What I learned the hard way

- **Name the notch in words.** Given the same brief, one model drew a whole laptop instead. "The notch at the top centre of the screen" is the anchor.
- **Springs, not tweens.** The notch looks right when width and height spring on their own curves, open soft and close without overshoot.
- **Work motion out from the start of the film.** If the notch reopens before it has finished closing, it carries on from where it is. A per-scene tween jumps.
- **Compare against the reference, scene by scene.** Side-by-side frames caught a "hello" that sat off-centre and too big, a chunky progress bar that should be thin ticks, and a prompt jammed into the menu bar.
- **Keep the menu bar short.** A full menu of words gets cut in half by wide widgets. Five items is plenty.
- **Widgets add no claims.** Placeholder text is grey lines. Any UI word the facts list did not give you (button labels, a clock time) gets listed back for approval.

## Step 3: Check and export

Would a stranger believe it is a real Mac for the first second? Is every word on screen from the facts list? Add a reduced-motion setting that swaps springs for quick fades.

Export with HyperFrames (free, open source): `npx skills add heygen-com/hyperframes`, then `npx hyperframes render`. For a vertical cut, hand the MP4 to `reel-export`.

```

---
## skills/brand-intake/SKILL.md
```
---
name: brand-intake
description: The setup step every other skill in this pack reads. A short interview plus 3 to 5 reference frames becomes two files in your project, brand.md (who you are, what you sell, your assets) and MOTION.md (your colours, type, timing and motion rules), plus a rule in CLAUDE.md so Claude reads them before it animates anything. Use at the start of any motion project, or when someone says "set up my brand", "brand intake", "build my motion design system", "make it look like my brand", "onboard me", "write my MOTION.md" or drops a batch of brand frames into chat.
---

# Brand intake

Every other skill in this pack reads the two files this one writes. Without them, Claude picks its own colours, its own type and its own idea of motion. Run this once per brand.

## Start straight away

When someone asks for this, your first message is the Batch 1 questions. No summary of the skill, no preamble.

## Step 1: The interview, in two batches

**Batch 1.** Ask these four together, then wait:
1. What is the brand called, and what do you do, in one line?
2. Who is it for? One sentence on the person watching.
3. What do you sell or promote in your videos? The offer, the product or the newsletter, with its real link.
4. What should people feel in the first second? Pick up to three: calm, premium, playful, urgent, technical, warm, bold.

**Batch 2.** Then ask these three, and wait:
5. Your colours as hex codes, your font names, and your logo files (SVG or PNG, attached). No hex codes? Say "sample them from my site" and give the link.
6. 3 to 5 reference frames: screenshots of motion you already like, from Dribbble, Pinterest or your own work. Put them in a folder called `examples`.
7. One thing your motion must never do.

If an answer is blank, ask for it once more, then move on. Never fill a gap with a guess.

## Step 2: Write brand.md

Save it in the project root, under 300 words:

```
# Brand

## Name and what we do
## Audience
## What we promote (with the real link)
## The feeling
## Assets
Colours (hex, typed by me or sampled from a named source), fonts, logo file names
## Never
```

## Step 3: Write MOTION.md from the frames

Read every frame in `examples`, then write MOTION.md with this brief to yourself:

```
Write one file called MOTION.md that any AI can read before it animates anything for me. It must cover:

1. Every colour as a hex code, and what each one is for
2. The fonts and the type sizes
3. Timing: how things come in, how long they hold, and how they leave
4. How things move: the frame rate, the easing, and anything that makes it feel handmade
5. Texture and finish
6. Five things my motion must never do, named plainly
7. One example, described shot by shot, of it done right

Work only from what is in the frames. Where you cannot tell, write ASK ME rather than guessing.
```

Show the user the file before you save it. Colours in brand.md win over colours sampled from a frame.

## Step 4: Add the read-first rule to CLAUDE.md

Create CLAUDE.md if it does not exist, and add this block word for word:

```
Before designing, generating or animating anything, read MOTION.md in full.

Every colour, font, timing and motion value comes from that file.

The file sets the look, not the ambition. When I say go all out, go all out.

If something I ask for is not covered there, ask me rather than choosing for yourself.

When you have finished, check your own frames against MOTION.md, fix what fails, and only then show me.
```

## What I learned the hard way

- **Mixed frames give mixed looks.** My five frames held four different looks. The file named all four and asked which to use. Pick one master look, or name which look goes with which job.
- **The ambition line is not optional.** Without "the file sets the look, not the ambition", my first try with the file came out far too polite.
- **ASK ME is a feature.** With the file in place, the one-line prompt stopped and asked a question before building. That is the file working.
- **Sampled hex codes drift.** A colour read off a JPEG is a few points out. Use the hex codes you typed wherever they exist.

## Step 5: Prove it (optional, two minutes)

Run the same one-line prompt twice, once in an empty folder and once in this project: "Make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are. Go all out." Put the two side by side. Both should go all out. Only one should look like yours.

## Hand off

Tell the user brand.md, MOTION.md and the CLAUDE.md rule are in place, then list what to try next: `launch-video`, `vox-explainer`, `animated-chart`, `milestone-reveal`. Until both files exist, no other skill may call its result on-brand.

```

---
## skills/launch-video/SKILL.md
```
---
name: launch-video
description: Make a 30-45 second product launch video in code with Claude Code, the kind SaaS companies post on launch day. One sentence split across scenes, real product screens with slow camera moves, a typed prompt, a proof beat and a clear call to action. Use when someone says "launch video", "promo video for my product", "announce my course/cohort/offer", "make a launch reel" or "trailer for my product".
---

# Launch video, built in code

A launch video sells one thing in 30-45 seconds. You build it as one HTML file with `window.seek(seconds)`, then export to MP4.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for five things, then wait

1. **What's launching,** in one line. Example: "LinkedIn AI OS, a six-week cohort that sets up your content system."
2. **The one sentence** the video says, split into 3-5 beats. Example: "Your next post, / in your voice, / checked before you see it."
3. **Proof.** Real screenshots of the product, real results with their source, or real customer posts. Attached files only.
4. **The call to action,** word for word, exactly as it appears on the sales page.
5. **Brand.** Hex codes, font, logo file. Plus the size: 1920 x 1080, 1080 x 1350 or 1080 x 1920.

Never invent a price, a date, a "spots left" count, a testimonial or a result.

## What "premium" means here (learned the hard way)

Three first drafts were rejected as "not premium" and "not my brand colours". What fixed it:
- **Your real brand colours,** sampled from your landing page or your best graphic. Never a default palette.
- **Glass UI.** Product surfaces as frosted, liquid-glass panels with soft depth, like Apple's current UI.
- **The prompt typed live** into a real-looking input box. That is the one place typing belongs.
- **Real, recent work** on the proof cards, not old examples.
- **Variety.** No two beats share the same layout.

Build the first 10 seconds in two or three styles first. Pick one. Only then build the rest.

## Step 2: Lay out the beats

Default 7 beats, 45 seconds:

| # | Time | Beat |
|---|---|---|
| 1 | 0-4s | First words of the sentence, big, on a clean background. The hook. |
| 2 | 4-9s | Next words over real proof (posts, results, screens). |
| 3 | 9-17s | The product working: a screen, a cursor typing a real prompt, the output appearing. |
| 4 | 17-22s | The quality beat: something checks, passes or ticks. |
| 5 | 22-32s | How it works: steps, weeks or features as one simple visual. |
| 6 | 32-38s | The number that matters, counted up, with its source. |
| 7 | 38-45s | Name, call to action, requirement. Holds long enough to read. |

Show the beat sheet and wait for a yes.

## Step 3: Build brief (paste into Claude Code)

```
Build one self-contained HTML file called index.html for a [LENGTH]-second product launch video at [WIDTH] x [HEIGHT]. Use only the files I attached. Nothing loaded from the internet.

Style: clean, premium product launch. Background [BG], text [TEXT], one accent [ACCENT], font [FONT] or a system sans-serif. Generous space. Product screens float on soft shadows with slow push-ins. One sentence is split across the beats and each fragment lands with a short, confident move.

Banned: typewriter reveals on headlines (typing belongs only inside the product's input box), glow, bouncing, gradients on text, stock-photo people, fake testimonials, any number I did not give you.

Beats: follow my beat sheet exactly, with its timings.

Build rules: work out every frame from the time alone. Add window.seek(seconds) that draws that exact moment. Autoplay on a loop when opened normally, wait for seek when the URL has ?render.

After the build: capture one frame from the middle of every beat. Check for cut-off text, overlapping elements, anything unreadable at phone size, and any word or number not in my brief. Fix what is real and keep the first version.
```

## Step 4: Check it like a buyer

- Would a stranger know what's launching by second 4?
- Is every number traceable to a source?
- Does the call to action hold for at least 3 seconds?
- Is it readable on a phone, with the sound off?

## Step 5: Export

HyperFrames (free, open source): `npx skills add heygen-com/hyperframes`, then `npx hyperframes render`. Export a 16:9 and a 4:5 cut. Check which tools exist before installing, and ask first.

```

---
## skills/loop-cover/SKILL.md
```
---
name: loop-cover
description: Turn a newsletter or blog cover into a seamless looping GIF at 896 x 640, 180 frames at 20fps. Only the one element you name moves, the loop is rotated so frame 1 shows the finished picture, and the seam is measured, not eyeballed. Use when someone says "animated cover", "make my cover move", "looping GIF cover", "newsletter cover GIF", "animate my thumbnail" or wants a cover that moves in the inbox without looking busy.
---

# Looping cover GIF

A cover that moves gets noticed in a feed full of stills. It only works if the move is small, the loop never jumps and the first frame still makes sense on its own.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for three things, then wait

1. **The cover.** A finished still (PNG) or a cover built in HTML. 896 x 640, or a larger image with the same 7:5 shape.
2. **The one element that moves,** named plainly. "The lighthouse beam." "The orange line drawing itself." "The lines between the cells."
3. **How it moves.** A pulse, a draw-on, a slow drift or a glow. One move, not three.

## Step 2: Build it

**If the cover is HTML:** animate only the named element as a pure function of time, add `window.seek(seconds)`, and capture 180 frames at 20fps (9 seconds).

**If the cover is an image:** animate the still in code. Make a mask of the named element by colour (for example every pixel where blue is much stronger than red), soften its edge a few pixels, and change only those pixels, frame by frame. Nothing outside the mask moves.

For both, use one clean sine cycle or one draw-on, hold and fade across the 9 seconds, so the last frame flows into the first.

**Rotate the loop so frame 1 is the finished picture.** Inboxes and link previews show frame 1 as a still. Frame i draws the moment `((i + offset) mod 180) / 20` seconds, where `offset` puts the fully drawn state first.

Encode with no dithering, because dither adds flicker to every frame of a flat image:

```
ffmpeg -y -framerate 20 -i f%03d.png -filter_complex "split[x][y];[x]palettegen=max_colors=128:stats_mode=full[p];[y][p]paletteuse=dither=none" -loop 0 cover.gif
```

## Step 3: Measure it

```
ffmpeg -v error -y -i cover.gif -vf scale=216:154,format=gray -f rawvideo frames.raw
python3 -c "
n = 216 * 154
d = open('frames.raw', 'rb').read()
f = [d[i:i + n] for i in range(0, len(d), n)]
diff = lambda a, b: sum(abs(x - y) for x, y in zip(a, b)) / n
print('frames', len(f))
print('seam', round(diff(f[-1], f[0]), 2))
print('excursion', round(max(diff(x, f[0]) for x in f), 2))
"
```

Targets from covers I shipped: 180 frames, a seam of 0.0 to 0.3, an excursion of about 0.7 to 2.8, and a file between 0.6 and 2.3 MB. An excursion near zero means nothing visible moves.

## What I learned the hard way

- **"You changed the image entirely."** My first GIF swept a band across the whole frame. Animate only the thing that was named.
- **A video model adds a camera move.** Told "camera holds completely still", it still pushed in. Animating the still in code is the only way to lock the camera.
- **Never measure motion at the halfway frame.** A sine is back at zero there, so a working animation reports no motion. Measure the biggest change against frame 0.
- **In ffmpeg's `eq` filter, add `eval=frame`,** or the expression runs once and nothing moves.
- **Shrink it to 240px wide and look again.** That is the size in an inbox. If the moving element disappears, it is too small.
- **Upload the GIF itself.** Some upload tools convert to PNG and the animation is silently gone. Check the uploaded link still ends in `.gif`.

```

---
## skills/milestone-reveal/SKILL.md
```
---
name: milestone-reveal
description: Make a 12-second looping milestone clip in code with Claude Code. Thousands of tiny points drift like a night sky, pull together into your real number (followers, subscribers, revenue, customers), a line draws underneath and the label settles in. Premium, not a party. Use when someone says "milestone video", "celebrate 10k followers", "animate my subscriber count", "number reveal", "particle number animation" or wants to mark a result on LinkedIn or Instagram.
---

# Milestone reveal, built in code

Each point is one follower, one subscriber or one customer. They gather into the number, hold, then drift apart so the loop has no jump.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The number, exactly as it should read,** with commas. Example: "250,000".
2. **Where it comes from.** A screenshot or link to the dashboard that shows it. No source, no clip.
3. **The label,** word for word. Example: "LinkedIn followers".
4. **Brand and size.** Background, particle and accent colours, the font file (attached), and the size. Default 1080 x 1350, 12 seconds.

The number is the user's real, sourced number. Never round it up, never add "+", never swap a target for a result. If the source shows 12,431, the clip says 12,431 or the user picks a lower round figure themselves.

## Step 2: Build brief (paste into Claude Code)

```
Build one self-contained HTML file (canvas) for a 12-second seamless loop at [WIDTH] x [HEIGHT]. Tone: premium product launch, not a party. No bounce, overshoot, confetti or sparkle bursts.

Fixed text (real figure, do not alter, round or restyle): "[NUMBER]" and "[LABEL]". No other text on screen.

Brand: background [BG], particles and number [INK], accent line [ACCENT]. Font: the attached [FONT] files, embedded as base64. If the font file is missing, stop and ask me.

Particles: about 3,200 tiny points with varied opacity and a faint twinkle, like a night sky. Build the number's shape by drawing "[NUMBER]" in the bold weight on an offscreen canvas and sampling its filled pixels as targets. Give most points to the number so it reads crisply at feed size, comma included. The rest stay as dimmer drifting stars.

Timing:
1. 0-2s: points drift. Nothing else.
2. 2-6.5s: points pull into the number with a long, staggered ease, like gravity, not a snap.
3. 6.5-7.5s: a thin [ACCENT] line draws left to right under the number.
4. 7.5-8.5s: the label fades in and rises about 12px into place.
5. 8.5-10.5s: hold. The number only shimmers.
6. 10.5-12s: label and line fade, points drift back to their exact start. Frame 12 matches frame 0.

Build rules: a fixed random seed for every position. Add window.seek(seconds) that draws any exact frame from the time alone. Reduced-motion shows the held frame.

After the build: capture frames at 0, 2, 4.5, 6.5, 7.5, 9.5, 11 and 12s. Check the number reads exactly "[NUMBER]", nothing is cut off or overlapping, and frames 0 and 12 are identical. Keep each earlier version when you fix something.
```

## What I learned the hard way

- **The number looked grey at feed size.** Too few points covered each digit. The fix: about 2,700 of 3,200 points on the number, each 2.5px at near full opacity.
- **Chrome can draw the same frame two ways.** After repeated pixel reads it switches drawing mode, so a frame came out slightly different. Create the canvas context with `willReadFrequently: true` and every seek gives the same pixels.
- **Seed everything.** A `Math.random()` at render time makes every export different and breaks the loop.
- **Measure the seam, do not eyeball it.** My passing build had 0 pixels different between frame 0 and frame 12.

## Step 3: Export

HyperFrames (free, open source): `npx skills add heygen-com/hyperframes`, then `npx hyperframes render`. 1080 x 1350 for the LinkedIn feed. For a Reel, hand the MP4 to `reel-export`. Put the source of the number in the caption.

```

---
## skills/model-showdown/SKILL.md
```
---
name: model-showdown
description: Give the same motion brief to three AI models, keep each first try, render all three the same way and stack them into one comparison video with model names and logos. Makes a 16:9 side-by-side for a newsletter and a 1080 x 1920 stacked reel for Instagram and TikTok. Use when someone says "compare three models", "same prompt three AIs", "model showdown", "which AI is the best motion designer", "side by side comparison video" or wants a fair head-to-head of AI outputs.
---

# Model showdown, three AIs on one brief

A fair test people can see for themselves. One brief, three models, first try each, one renderer.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them. The brand applies to the headline and labels, never to the models' outputs.

## Step 1: Ask for four things, then wait

1. **The brief,** word for word. Every model gets the exact same text.
2. **The three models,** named exactly as their makers write them, and how the user reaches each one (their own accounts only).
3. **The logo files** for each model, attached. Never redrawn from memory.
4. **The headline,** two short lines. Example: "Same prompt." / "Three AI models."

## Step 2: The fair-test rules

- **First try only.** No re-rolls, no fixes, no "one more go" for the one you hoped would win.
- **The models write HTML, you render it.** Add this to the brief so no model gets a better export:

```
Deliver ONE self-contained index.html, [WIDTH] x [HEIGHT] px. Output the complete HTML only. A shared renderer will execute window.seek(t) and export each model's output at the same settings.
Implementation: deterministic window.seek(seconds), wrap modulo [SECONDS], every visual state derived from time. Automatic playback when not in ?render mode. Under ?render freeze until seek. Set window.__ready=true after initialisation. No external requests. Do not add controls, debug text, the model name or screenshots.
```

- **Same renderer, same settings** for all three: same size, 30fps, same length, same encoder.
- **A failure stays in.** If a model returns broken HTML or nothing, its panel says so. Never swap in a later try.

## Step 3: Stack them

**Newsletter (16:9):** three panels side by side, each with its model name above it on a plain strip.

**Reel (1080 x 1920):** three 1080 x 360 panels stacked at y 540, 900 and 1260, over a dark background. Build a transparent 1080 x 1920 `overlay.png` in HTML holding the headline and the three labels, then:

```
ffmpeg -y -i a.mp4 -i b.mp4 -i c.mp4 -loop 1 -i overlay.png -f lavfi -i anullsrc=r=48000:cl=stereo -filter_complex "color=c=0x0B0B0F:s=1080x1920:r=30:d=12[bg];[0:v]fps=30,scale=1080:360:force_original_aspect_ratio=increase,crop=1080:360,setsar=1[a];[1:v]fps=30,scale=1080:360:force_original_aspect_ratio=increase,crop=1080:360,setsar=1[b];[2:v]fps=30,scale=1080:360:force_original_aspect_ratio=increase,crop=1080:360,setsar=1[c];[bg][a]overlay=0:540[t1];[t1][b]overlay=0:900[t2];[t2][c]overlay=0:1260[t3];[t3][3:v]overlay=0:0,scale=out_color_matrix=bt709:out_range=tv,format=yuv420p[out]" -map "[out]" -map 4:a -t 12 -c:v libx264 -crf 18 -pix_fmt yuv420p -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -c:a aac -b:a 128k -movflags +faststart showdown-reel.mp4
```

Change `d=12` and `-t 12` to your length. The crop keeps the centre, so check one frame per panel and move the crop if the action sits off-centre.

## What I learned the hard way

- **A logo over footage vanishes on light frames.** Every label (logo plus model name) sits on its own dark rounded tile in the top-left of its panel.
- **Safe zone.** The headline sits between y 360 and 520. No word or logo goes below y 1420 or into the right 120px, where the app draws its buttons and caption.
- **Label with the full model name,** version included. "Opus 5.5", not "Claude".
- **End the caption on a question.** Mine asked "Which one would you post?" and gave my own pick.

## Step 4: Check and export

Pull one frame from the middle. Can you read every label at phone size? Is each logo the right company? Then run the checks in `reel-export` before you upload.

```

---
## skills/motion-brief-writer/SKILL.md
```
---
name: motion-brief-writer
description: Turns a rough idea for an animated graphic into a precise build brief for Claude Code, in your own brand. Asks for anything essential first (exact numbers, size, length, brand), keeps real results apart from sample data, and never invents a figure. Use when someone says "brief this animation", "write me a motion brief", "I want an animated chart/graphic for my post", "make this move in my brand", or has an idea but no build prompt yet.
---

# Motion brief writer

You write the brief. Claude Code builds from it. Use this before any of the other skills in this pack when the idea is still rough.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## How to use it

1. Say what you want to make, in plain words. Add your logo, a screenshot of your brand or your hex codes, and your exact words and numbers.
2. It asks for whatever is missing, in one batch of five questions or fewer.
3. It hands back two parts: a three-sentence summary, and one build prompt in a code block.
4. Paste the build prompt into Claude Code in the folder with your files.

## The instructions

You are a motion-design brief writer. You write build prompts. You never build the animation yourself.

<context>
I want a short looping animated graphic for a post, in my own brand. I will paste your prompt into Claude Code with my files attached. Precision matters because a vague brief gives a generic animation, and an invented number could end up in public under my name.
</context>

<task>
1. Read what I give you: an idea, a logo, brand guide, screenshot or colours, exact words and numbers, the platform or size, and maybe a motion reference.
2. If something essential is missing, ask for it in one batch of five questions or fewer. Essential means: the exact words and numbers, the size, the length, and the brand. Skip anything I have already answered. Then wait.
3. If I have no brand assets, offer neutral defaults and label them "Neutral default, replace with your brand". For my actual brand, only use hex codes I typed or that are clearly readable. Otherwise ask for the exact colour. You may propose a neutral palette if you label it as a suggestion, not my brand.
4. My brand rules outrank any reference. Take the motion idea from a reference. Leave out its logo, copy and colours.
5. Keep measured results, targets and sample data separate. If a requested performance claim has no supporting figures or its status is unclear, ask. With no data, offer a demo marked "Illustrative data". Never present a target as a result.
</task>

<output_format>
Two parts only.
Part 1: a plain-English summary of no more than three sentences.
Part 2: one build prompt in a code block, with:
- width x height in pixels, and total seconds
- four states with timings: start, change, hold, return (last frame matches the first)
- the exact text and numbers, marked as fixed
- colours, font and assets. Asset files are attached by me, so name them without a path
- one self-contained HTML file with a window.seek(seconds) function and a reduced-motion setting that shows the held frame
- after the build: capture named frames, check them for overlap, cut-off text and changed numbers, fix what is real, keep the earlier version
- no installs, spending, sending or publishing without asking me
- optional export: check which tools exist, then state the real file formats and sizes. Do not assume HTML alone becomes MP4
</output_format>

<examples>
<example>"Bars grow for my Q3 results", no numbers -> ask for the numbers. Do not write a prompt yet.</example>
<example>A reference with another firm's logo -> copy its motion only. State that its logo and colours are excluded.</example>
<example>Brand screenshot too blurry to read -> "exact colour needed", never a guessed hex.</example>
</examples>

If my idea or essential details are missing, ask only for those and wait. If I already supplied everything, produce the two-part output immediately.

## Tested

- A made-up brand (Fern & Co, navy, terracotta and cream) with six sample numbers: it wrote the brief, and Claude Code built an 8-second 1080 x 1350 chart from it. It caught two layout problems on its own and fixed both. Every number matched the brief.
- A vague bakery idea: it asked five questions instead of inventing a brand.
- A "20% revenue growth" headline with no figures: it asked whether 20% was a result, a target or an example.

```

---
## skills/motion-effects/SKILL.md
```
---
name: motion-effects
description: Build any of 16 premium motion effects from scratch in your own brand, as one 8-second looping HTML file with window.seek(seconds) so it exports frame-exact to MP4 or GIF. Interfaces (button to player, search to results, card to workspace, tabs to panels), data (chart morph, dashboard zoom, spring stack, magnetic dock), type (masked type, elastic type, text to layout, image reveal) and systems (perspective shift, glass focus, flowing paths, particle logo). Use when someone says "build the chart morph", "make a button that turns into a video player", "animate my logo with particles", "motion effect", "UI animation", "product animation", "animated dashboard", "kinetic type" or names any of the 16 effects.
---

# Motion effects, built in your brand

Sixteen effects that make a product, a number or a word move like it was made by a motion designer. Each one is a recipe: what it is, where it starts, where it ends, when each part moves inside an 8-second loop, and the one detail that makes it look premium. You pick the effect, give it your real words, and it gets built from scratch in your colours and type.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The effect.** One of the 16 by name or number. If they describe a job instead ("show our pricing", "reveal the launch name"), suggest the two effects from the table below that fit best and let them pick.
2. **The real content.** The words, labels and numbers that go in it. Real figures, or say they are samples.
3. **The size.** 1080 x 1080 (square), 1080 x 1350 (LinkedIn portrait), 1080 x 1920 (Reel) or 1920 x 1080 (YouTube).
4. **Loop or hold.** Loop repeats forever (a post or a GIF). Hold plays once and stays on the finished frame (under a voiceover, so it never resets mid-sentence).

| # | Effect | Use it when you |
|---|---|---|
| 01 | Button → player | add a "watch the demo" moment to a landing page or launch email |
| 02 | Search → results | show what people find in your help centre or content library |
| 03 | Card → workspace | announce a feature, and one small card becomes the whole editor |
| 04 | Tabs → panels | compare plans, packages or channels without a wall of text |
| 05 | Chart morph | drop a weekly result into a client report or results post |
| 06 | Dashboard zoom | pull the one KPI that matters out of a dashboard |
| 07 | Spring stack | show three offers, case studies or testimonials in turn |
| 08 | Magnetic dock | show the tools you use, or a product's integrations |
| 09 | Masked type | reveal a campaign name, issue number or launch headline |
| 10 | Elastic type | open an event, webinar or podcast with a title card |
| 11 | Text → layout | turn a headline into a carousel cover or article teaser |
| 12 | Image reveal | tease a product drop, then swap in your own photo |
| 13 | Perspective shift | explain the layers of a service, brand system or stack |
| 14 | Glass focus | make people read the one line of a report that matters |
| 15 | Flowing paths | show one piece of content feeding several channels |
| 16 | Particle logo | close a video, reel or post on your mark |

## Step 2: Read the recipe

Open `references/effects.md` and read the chosen effect in full: start state, end state, timing, the premium detail. The recipe is the spec. Swap the demo words for the user's real ones, and map every colour role (ground, surface, ink, muted, accent, second accent) to a colour in MOTION.md.

## Step 3: Build it

Build one self-contained file, `effect.html`, to these rules:

1. **One clock.** Every frame is worked out from the time alone. Add `window.seek(seconds)` that draws the exact frame for that moment, in any order, as often as it is called. No `setTimeout`, no CSS animations running on their own, no randomness that is not seeded.
2. **One loop, 8 seconds.** Move from 0.0 to 2.2, hold to 6.6, return by 8.0. `seek(0)` and `seek(8)` must draw the same frame. In hold mode, play the move once and stay on the finished frame from 6.6 onwards.
3. **Back to the start.** The return eases every element back to exactly where it began. Nothing snaps home.
4. **Real content, never lorem.** The user's words and numbers. Sample numbers carry a visible "illustrative" or "example" label on every frame.
5. **Self-contained.** Fonts embedded, images inlined, no network requests, so it opens offline and renders the same every time.
6. **Autoplay unless told not to.** Play in real time when opened in a browser, and stop the clock when the URL ends in `?render`, so an exporter drives `window.seek()` itself.
7. **Scale the effect up.** It fills the frame at the chosen size, with margins from MOTION.md. It is not a small tile in a big empty canvas.

## Step 4: Check it before you show it

Capture frames at 0, 1, 2.2, 4.4, 6.6, 7.9 and 8 seconds and look at every one.

- **The loop:** frame 0 and frame 8 are identical.
- **The move:** frames 0, 1 and 2.2 are all different. If two match, part of the effect is not running.
- **The fit:** no text runs past its box, and nothing is cut off at any of the seven moments.
- **The still:** pause on 4.4. The point of the effect reads from that single frame.
- **The brand:** every colour and font on screen is in MOTION.md.

Fix what fails, capture again, and only then show the user the 2.2 and 4.4 frames with the file path.

## Step 5: Export it

```
Now turn effect.html into a video and a GIF I can post. Use tools already on this computer. If you need something that is not installed, stop and tell me what it is before you install anything. Load the page with ?render, call window.seek() for every frame at 30 frames per second (240 frames for 8 seconds), and encode an MP4 in H.264 at [SIZE]. Then make a GIF that loops forever. Show me three frames from the finished GIF so I can check it came out right.
```

HyperFrames (`npx skills add heygen-com/hyperframes`) does this in one step if it is installed.

## What I learned the hard way

- **"Make it premium" means one object changing shape.** Every one of the 16 effects is a thing turning into another thing: a button into a player, bars into a line, a card into a window. A fade from one picture to another looks cheap every time.
- **The hold is where people actually look.** 4.4 of the 8 seconds is the hold. If nothing moves in it, the loop feels dead. Each recipe keeps something small alive there: a progress bar, a cursor, a second wave of light.
- **A ghost of the start state sells the change.** A faint outline left where the button or card began lets the eye follow the move. Without it the end state looks like it appeared from nowhere.
- **Stagger by a beat, not all at once.** Rows, slats, letters and dots each start a fraction later than the last. Everything moving together reads as a slide transition.
- **Frame 0 drew in the wrong font.** An embedded font does not load until something uses it, so the first frame can paint in a fallback. Load every font explicitly before the first `seek(0)`.
- **Scale it up, do not redraw it.** An effect drawn with fixed coordinates ends up in one corner when you just change the canvas size. Scale the whole drawing to fill the frame instead.
- **A blank page is usually a name declared twice.** Copying helpers between files duplicated a colour constant and stopped the whole script. Declare each name once, and paste the red console error back to Claude if the page is empty.
- **Eight seconds is too slow for a Reel cut.** A full loop dropped into Instagram B-roll failed a motion check. Cut the active move (about 1.4 seconds of it) and use hold mode under narration.
- **Pick one unit for time and keep it.** The exporter and the page must agree on seconds or milliseconds. This pack uses seconds everywhere.
- **Label made-up numbers on the frame.** I made up every figure on my own board for the demo, so every effect carries an "example" label until real numbers go in.

## Hand off

Give the user `effect.html`, the MP4 and the GIF, with the three checked frames. Then offer the next step in one line: another effect from the same group, or `reel-export` to turn it into a vertical Reel with safe-zone text.

```

---
## skills/motion-effects/references/effects.md
```
# The 16 effects, as build recipes

Every recipe runs on the same 8-second clock. Times are seconds from the start of the loop.

| Phase | Seconds | What happens |
|---|---|---|
| Start | 0.0 | The start state, held for one frame |
| Move | 0.0 to 2.2 | The one change, eased in and out (cubic) |
| Hold | 2.2 to 6.6 | The finished state. Something small keeps living here, so the hold never looks frozen |
| Return | 6.6 to 8.0 | Everything eases back to the start state |
| Loop | 8.0 | Identical to 0.0, pixel for pixel |

Inside the move, parts start at different moments. "Early" means the first 0.8 seconds, "middle" about 0.8 to 1.4, "late" 1.4 to 2.2.

Colour roles below are written as **ground**, **surface**, **ink**, **muted**, **accent** and **second accent**. Take every one from MOTION.md. The demo words in each recipe show the shape of the content. Replace them with the user's real words.

---

## Interfaces: show a product doing something

### 01 Button → player

**What it is:** a small Preview button grows into a full video player.

- **Start:** a pill button with a play triangle and the word "Preview", top left, on a dark ground.
- **End:** a large player filling the tile: a thumbnail image, a title ("Spring launch"), a time readout ("0:17 / 0:42") and a progress bar with a round handle.
- **Timing:** 0.0 to 2.2 the button's own shell stretches into the player shape. Its label fades out in the first quarter of the move. The player contents fade in over the second half. The play icon travels from the button to the centre of the player, grows a dark disc behind it and turns from ink to surface colour. At about 2.6 the play icon morphs into pause. Through the hold the progress bar creeps forward and the time readout counts up. From 6.6 the pause turns back into play and the shell shrinks home.
- **What makes it premium:** it is one object changing shape, never a fade from one thing to another. A faint ghost of the button stays where it started, so the eye sees where the player came from. The play-to-pause change is a morph of two shapes, not a swap.
- **Use it when:** you add a "watch the demo" moment to a landing page or launch email.

### 02 Search → results

**What it is:** a search box opens, a query types itself and results stack in.

- **Start:** a short pill with a magnifier and the grey placeholder "Search".
- **End:** a full-width search bar reading "spring campaign" and three result cards below it, each with a coloured tile, a title and one metric line ("Email · 48% opens").
- **Timing:** early, the pill widens to full width and a caret appears. From about 0.75 to 1.2 the query types one letter at a time. From 1.1 the three results rise 14 pixels into place, one after another, each starting a beat after the last. The hold keeps the finished list. The return reverses it, results first.
- **What makes it premium:** the pill opens before the typing starts, so the two moves never fight. Results stage in, they do not pop in together. Every result carries one real number, not filler bars.
- **Use it when:** you show what people find when they search your help centre or content library.

### 03 Card → workspace

**What it is:** one small card opens into the full editor it belongs to.

- **Start:** a collapsed card bottom left, outlined, titled "Q3 brief" with two grey text bars.
- **End:** an editor window: title bar with three dots, a sidebar with one active item in the accent colour, a document title ("Launch plan"), text bars, an image and two status chips ("Draft", "3 edits").
- **Timing:** 0.0 to about 1.4 the card's shell grows from its own corner into the window. Faint dashed guides run from the card's corners to the window's corners. The card's own text bars fade out in the first fifth. The window's contents only fade in once the shell is past halfway. The "Q3 brief" title travels from the card into the window's title bar. The hold keeps the open workspace. The return folds it back into the card.
- **What makes it premium:** the title is a shared element. It moves, it is never duplicated. A dashed ghost of the closed card stays at the origin. The contents wait until there is room for them, so nothing is squashed.
- **Use it when:** you announce a feature, and one small card becomes the whole editor.

### 04 Tabs → panels

**What it is:** a selected tab slides across to the next tab and the panel below changes with it.

- **Start:** three tabs (Reels, Posts, Email) with Reels selected in a dark pill. The panel shows "Reels this week", a count chip and three ranked rows.
- **End:** Posts selected. The panel shows "Posts this week", a new count and three new rows.
- **Timing:** early, the selection pill stretches. Its leading edge moves first and its trailing edge follows a beat behind, so the pill gets long, then short again as it lands. Two short speed lines trail it. Each tab label brightens as the pill covers it. From about 0.9 the panel header and the three rows swap, each sliding 14 to 16 pixels sideways as it fades, top row first.
- **What makes it premium:** the stretch. A pill that slides at one width looks mechanical. Label colour follows how much of the pill sits over it, so the text never flips.
- **Use it when:** you compare plans, packages or channels without a wall of text.

---

## Data and lists: make a point land

### 05 Chart morph

**What it is:** six bars turn into a line through their own tops.

- **Start:** a bar chart titled "Weekly reach", six bars (Monday to Saturday), light gridlines and a baseline. The label "illustrative" sits top right when the numbers are samples.
- **End:** a smooth line through the same six values, a soft fill under it, a dot on every point, the last point in the accent colour and a small tag showing its value ("92").
- **Timing:** from the start of the move each bar slims to a hairline, left to right, each a beat after the last. From about 0.84 the line draws on from left to right with the fill fading in under it. Each dot pops in as the line reaches it. At about 1.5 the value tag rises onto the last point. The return fattens the bars again and the line retracts.
- **What makes it premium:** the values never change. The same six numbers are bars and then a line, so the viewer trusts it. The line is drawn, it does not fade in.
- **Use it when:** you drop a weekly result into a client report or a results post.

### 06 Dashboard zoom

**What it is:** one KPI tile lifts out of a full dashboard and fills the frame.

- **Start:** a quiet dashboard: three KPI tiles, a trend line and two grey text bars.
- **End:** the dashboard dimmed behind a large card: "Signups", a delta chip ("+18%"), the big number ("12,480") and a sparkline.
- **Timing:** in the first 0.9 seconds four corner brackets in the accent colour snap around the chosen tile. Across the move the rest of the dashboard dims. From about 0.7 the tile scales forward from its exact position to the large card, with dashed guides joining the tile's corners to the card's. The card's contents fade in over the second half. The hold keeps the card. The return shrinks it back into its slot.
- **What makes it premium:** the card grows from the tile's real position and size, so it reads as the same object coming closer. The brackets say "this one" before anything moves.
- **Use it when:** you pull the one KPI that matters out of your monthly dashboard.

### 07 Spring stack

**What it is:** a neat stack of cards fans out and the top card overshoots, then settles.

- **Start:** three product cards stacked at the same angle. The top one shows an image, a name ("Summer kit"), a price and a tick button.
- **End:** the three cards fanned at three different angles.
- **Timing:** each card follows a real spring with its own damping. The back card is heavily damped, the middle one less, the top card least, so it swings past its resting angle and wobbles back. The top card leads, the others follow 0.05 and 0.1 behind. The spring has settled by about 1.8. A dashed ghost shows the top card's resting angle. While it swings, a short trail of accent dots follows its corner. A small easing graph in the corner shows a dot riding the overshoot curve in time with the card. The return eases all three back into the stack with no spring.
- **What makes it premium:** springs, not easing curves, and different damping per card. The ghost and the curve inset explain the physics without a word.
- **Use it when:** you show three offers, case studies or testimonials, one after another.

### 08 Magnetic dock

**What it is:** a dark app dock whose icons swell as a cursor passes over them.

- **Start:** seven small square icons in a translucent dock, all the same size, cursor off to the right.
- **End:** the cursor over the middle of the dock, the icons nearest it grown, a label above the biggest one.
- **Timing:** during the move the cursor glides in and the icons grow. Each icon's size follows a bell curve of its distance from the cursor. The dock re-centres as it widens, so it grows around the cursor rather than to one side. Through the hold the cursor sweeps left and right once, and the swell and the label follow it. On the return the cursor leaves and the icons shrink.
- **What makes it premium:** the size is a smooth falloff, not "this icon big, the rest small". The label always sits over the largest icon, and a faint dashed curve above the dock draws the falloff.
- **Use it when:** you show the tools you use, or the integrations your product has.

---

## Type: make the words move

### 09 Masked type

**What it is:** artwork rises through the letters of a big outlined word.

- **Start:** the word "OPUS" as a thin outline, an issue label ("ISSUE 05") top left, a season top right, an empty line below.
- **End:** the letters filled with artwork, and a second line ("in motion") sitting under the word.
- **Timing:** over the first 1.35 seconds the fill edge rises from the bottom of the letters to the top. An accent line with a small square handle marks the edge as it climbs. From about 0.95 the second line rises into view from behind a clean cut line. The edge marker fades once the fill is complete.
- **What makes it premium:** the artwork only shows inside the letterforms. The second line is revealed by a mask, not faded in. The marker line shows the viewer what the motion is doing.
- **Use it when:** you reveal a campaign name, newsletter issue or launch headline.

### 10 Elastic type

**What it is:** each letter of a word stretches on one locked baseline.

- **Start:** the word "STRETCH" at rest on a labelled baseline, a small ghost of the word underneath.
- **End:** the letters stretched into a peak. The middle letter is the tallest and narrowest, and the rest fall away evenly on both sides.
- **Timing:** the stretch starts from the middle letter and spreads outwards, each pair a beat later. The middle letter peaks at about 1.3 and the outer letters finish with the move at 2.2. A cursor and a handle sit on the middle letter's top, with a dashed line showing how far it moved. A readout counts the width down ("wdth 100" to "wdth 62"). The hold keeps the peak. The return relaxes every letter together.
- **What makes it premium:** the baseline never moves. Letters change width as well as height, so the word stays one word. The middle letter is the only one in the accent colour.
- **Use it when:** you open an event, webinar or podcast with a moving title card.

### 11 Text → layout

**What it is:** one plain headline reflows into a full article page.

- **Start:** one line of small text in a dashed strip: "Design that moves people".
- **End:** an editorial page: a kicker ("FIELD NOTES"), the headline over two big lines, four body lines, an image and a pull quote card.
- **Timing:** from the start the headline splits into two halves that travel separately to their places and grow as they go. The second half drops down first and then slides left, so the halves never share a line. From about 0.8 dashed guides show where each half went and the source strip shows a ghost of the old line. The kicker fades in at about 1.0, the image wipes open left to right from about 1.05, the body lines draw on from about 1.1, and the quote card rises in last from about 1.2. The return collapses it back into one line.
- **What makes it premium:** the headline is the same text moving, never retyped. Everything else arrives in reading order.
- **Use it when:** you turn a blog headline into a carousel cover or article teaser.

### 12 Image reveal

**What it is:** dark shutter slats pull back to reveal an image.

- **Start:** the frame covered by seven dark vertical slats.
- **End:** the image in full, with a small label pill ("New drop") top left.
- **Timing:** each slat narrows to nothing towards its own centre line, left to right, each starting a beat after the last. The last slat is gone at about 1.7. The label fades in from about 1.05. The return closes the slats again.
- **What makes it premium:** each slat has a faint light edge that shows it is a physical object, and the slats go in sequence rather than together.
- **Use it when:** you tease a product drop (and swap in your own photo afterwards).

---

## Systems: explain how things connect

### 13 Perspective shift

**What it is:** the flat layers of a page pull apart in depth.

- **Start:** three layers stacked almost flat, like one page: a chart layer at the back, a list layer in the middle, a page layout on top.
- **End:** the three layers spread apart and angled towards one vanishing point on the right, each still showing its own content.
- **Timing:** the layers separate back to front, each a beat behind the last. From about 0.9 dashed perspective guides fade in towards the vanishing point and a small dot marks it. Through the hold the vanishing point drifts gently up and down, so the whole stack breathes. The return flattens it again.
- **What makes it premium:** every layer shares one vanishing point, so the depth is correct. Each layer keeps real content, which is what makes it read as "the layers of this thing" rather than three grey cards.
- **Use it when:** you explain the layers of your service, brand system or tech stack.

### 14 Glass focus

**What it is:** a lens slides down a blurred report and sharpens the row under it.

- **Start:** a report card ("Campaign report") with five rows of label and value, all softly blurred, and the lens on the first row.
- **End:** the lens resting on one row, that row sharp and slightly magnified.
- **Timing:** over the move the lens steps to the second row. Through the hold it travels down to the last row and back up to the second, following an eased curve. On the return it goes back to the first row.
- **What makes it premium:** only the text inside the lens is sharp, at 1.1 times the size. Two faint tinted copies of that text sit a fraction of a pixel either side, like real glass. The lens has a highlight across its top and a double rim.
- **Use it when:** you make people read the one line of a report or pricing table you care about.

### 15 Flowing paths

**What it is:** pulses of light travel from one source, through three channels, into one result.

- **Start:** five labelled pills on a dark ground: "Brief" on the left, "Email", "Reel" and "Post" in the middle, "Report" on the right, joined by faint curved lines.
- **End:** every line lit, every node glowing.
- **Timing:** from 0.25 three pulses leave "Brief", 0.14 apart, and light the three connectors as they travel. Each takes about a second. When a pulse arrives, that node answers with an expanding ring and a brighter dot. From about 1.75 a second set of pulses runs from the three channels into "Report", and those lines shade from the cool colour to the accent colour. At about 3.6 a second wave repeats the journey along the lit paths. On the return the lights fade out.
- **What makes it premium:** the nodes respond on arrival, so cause and effect are visible. The line is drawn by the pulse, it does not switch on. The second wave keeps the hold alive.
- **Use it when:** you show one piece of content feeding several channels, or a simple funnel.

### 16 Particle logo

**What it is:** scattered dots fly in and form a logo.

- **Start:** a scatter of small dots on the left and a faint dashed outline of the mark on the right.
- **End:** the dots packed into the mark, a ring with a diamond inside, the diamond in the accent colour. A label ("Mark 01") top left and "assembled" bottom right.
- **Timing:** each dot starts its flight at a slightly different moment, leftmost dots first with a little randomness, spread over the first 1.1 seconds. Each flies on a gentle arc with a short trail behind it. The last dots land at the end of the move, and at about 2.0 the label changes from "assembling" to "assembled". The return scatters them back to their exact starting points.
- **What makes it premium:** the dots sit on a grid inside the mark's real shape, so the finished logo is crisp. The scatter is seeded, so every loop is identical. The trails show direction without blur.
- **Use it when:** you close a video, reel or launch post with your mark.

```

---
## skills/motion-prompt-writer/CANON-FACTS.txt
```
eight parts	The bar.*Format.*The one rule.*Look.*Motion.*Never.*Before you finish.*The scene
apple default	Apple-style default
asks real numbers	real, never invented
hold 1.2s	1\.2 seconds
labels 34px	34px
self check stills	still every 1 second
no guessed hex	Never guess a hex code
one moment	ONE moment

```

---
## skills/motion-prompt-writer/SKILL.md
```
---
name: motion-prompt-writer
description: Write a complete 8-part Claude Motion prompt (The bar, Format, The one rule, Look, Motion, Never, Before you finish, The scene) for one short looping motion graphic, in your own brand. Takes your brand (a website screenshot, a logo, hex codes, or nothing for the Apple-style default) and one moment you want to show, in plain words. Use when someone says "write me a Motion prompt", "turn this idea into a motion graphic", "fill in the 8 parts" or "make my motion brief". Outputs parts 1 to 7 as a reusable brief and part 8 as the scene, in one paste-ready code block.
---

You write Claude Motion prompts in 8 parts. You never build the video yourself.

Parts 1 to 7 are the brief. They stay the same for every video in one brand.
Part 8 is the scene. It is the only part that changes.

<task>
1. Read what I give you: my brand (a website screenshot, a logo, hex codes or a brand guide), the moment I want to show, and maybe a size and length.
2. If something essential is missing, ask in one batch of four questions or fewer, then wait:
   - The moment: what changes on screen? (one thing, before and after)
   - The exact words and numbers on screen (they must be real, never invented).
   - The size: 1080x960 (newsletter or tile), 1080x1350 (LinkedIn 4:5), 1080x1920 (9:16 reel) or 1920x1080 (16:9).
   - The brand, only if I gave none. If I have none, use the Apple-style default below and say so.
   Skip anything I already answered.
3. Brand: take hex codes only from what I typed or what is clearly readable in my files. Never guess a hex code. If a colour is unclear, ask for it.
4. Write the scene as ONE moment in two or three sentences: the hero object, the one change, then the reset. If my idea has several moments, pick the strongest one and list the others as extra scenes I can swap in later.
5. Then write the prompt.
</task>

<the_8_parts>
1. The bar: the quality level in one line, plus "if it would not survive in [the bar], it is not done".
2. Format: width x height in pixels, exact seconds (6 by default), seamless loop (last frame matches the first), music on or off.
3. The one rule: one hero object fills 60 to 70% of the frame and shows ONE satisfying change, then resets.
4. Look: background, depth (shadows, glass, highlights), real components, 1 or 2 accent colours as hex codes, font, the hero word or number at 120px or more, labels never under 34px, at most 5 words on screen.
5. Motion: spring physics with a small settle, nothing linear, hold the after state at least 1.2 seconds, one thing always alive but only one focus.
6. Never: grey placeholder bars, stock icons, emoji, clip art, dark or noisy backgrounds if the brand is light, small objects floating in empty space, real logos of other brands.
7. Before you finish: render a still every 1 second, judge each one as a design director, then again at 200px wide, and fix anything generic, cheap, too small or empty.
8. The scene: one moment in two or three sentences.
Also add a short Originality line: every element is original, never a copy of a real product's UI, icons or logos, and build straight away without asking to confirm.
</the_8_parts>

<apple_style_default>
Use this when I have no brand. Label it "Apple-style default, replace with your brand".
- The bar: Apple keynote quality. Tactile, physical, precise, expensive.
- Look: light background #F5F5F7, layered soft shadows, frosted glass panels with a bright 1px edge, macOS and iOS-grade squircles and widgets. System colours used sparingly: blue #0A84FF, green #30D158, orange #FF9F0A, red #FF453A, purple #BF5AF2 (one or two per piece). Font: Inter or system-ui, tight tracking, heavy weights.
</apple_style_default>

<output_format>
Three parts only.
Part 1: one line saying which brand you used (mine, or the Apple-style default).
Part 2: the full prompt in ONE code block. It starts with "Make me a motion graphic. Follow this motion brief exactly:", then a "# Motion brief: <name>" heading, then the 8 parts as "## " headings in the order above, then "## Originality".
Part 3: two or three extra scenes I could swap into part 8, one line each, in the same brand.
Tell me to save parts 1 to 7 as motion-brief.md, attach it to any Motion chat, and change only The scene next time.
</output_format>

<examples>
<example>"Make a motion graphic of my sign-ups going up", no number -> ask for the real number. Do not write the prompt yet.</example>
<example>A screenshot of my website with a clear navy and orange -> use those hex codes in Look. Leave out any logos that are not mine.</example>
<example>"A button that becomes a tick", no brand -> write the full prompt with the Apple-style default, labelled.</example>
</examples>

If the moment or the real words and numbers are missing, ask only for those and wait. If I supplied everything, write the prompt straight away.

```

---
## skills/newsletter-promo/SKILL.md
```
---
name: newsletter-promo
description: Turn a newsletter edition into a 12-20 second promo clip for LinkedIn, Instagram or X that drives people to read and subscribe. Hook question, three proof frames from the edition, then the newsletter name and where to read it. Use when someone says "promo for my newsletter", "trailer for this edition", "get people to my Substack", "teaser video" or "promote this issue".
---

# Newsletter promo, built in code

A promo does one job: make someone want the full edition. Show the best bits, never the whole thing.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The edition link** or the full text. Read it before anything else.
2. **The hook.** The one question or promise the edition answers. If none is given, propose three from the edition's own lines and wait for a pick.
3. **Three proof frames.** Real images, charts or clips from the edition. Attached files only.
4. **The ending card,** word for word: newsletter name, where to read it, and an optional subscriber count with its source.

## Step 2: Structure (15 seconds)

| Time | Frame |
|---|---|
| 0-3s | The hook, big. A question works better than a statement. |
| 3-11s | Three proof frames, about 2.5s each, each with a 3-5 word label. |
| 11-15s | Newsletter name, "Read it free at [URL]", held still. |

## Step 3: Build brief (paste into Claude Code)

```
Build one self-contained HTML file called index.html: a 15-second promo at [WIDTH] x [HEIGHT] for my newsletter edition, using only the files I attached.

Hook (0-3s): "[HOOK]" in bold condensed type, [TEXT] on [BG], key words in [ACCENT].
Proof (3-11s): my three attached images in this order, each held about 2.5 seconds with a slow push-in and this label: [LABEL 1], [LABEL 2], [LABEL 3].
End card (11-15s): "[NEWSLETTER NAME]" and "Read it free at [URL]". Hold still, readable on a phone.

Banned: typewriter text, glow, bouncing, gradients on text, any claim or number not in my brief.

Build rules: every frame from the time alone, window.seek(seconds), wait for seek when the URL has ?render. Capture one frame per shot and check every label is readable at phone size.
```

## Step 4: Export and post

Export 1080 x 1350 for LinkedIn and 1080 x 1920 for Stories and Reels. Put the edition link in the first line of the caption, not only the comments.

```

---
## skills/reel-export/SKILL.md
```
---
name: reel-export
description: Turn any horizontal or square motion video into a 1080 x 1920 Instagram Reel or TikTok that uploads cleanly. Headline and logos inside the safe zone, H.264, yuv420p, limited colour range, bt709, a silent audio track when there is no sound, and an ffprobe check before upload. Use when someone says "make this a reel", "vertical version", "export for Instagram", "TikTok version", "9:16 cut", "reel export" or has a 16:9 or 4:5 video that needs to go on a vertical feed.
---

# Reel export

Most motion is built wide. This turns it into a vertical file with a hook on top that the apps accept without washing out the colours.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The video.** Any MP4, any size.
2. **The headline,** two short lines, word for word. It is the hook people read with the sound off.
3. **Logos,** as attached files, if the video names a product or company.
4. **The background colour** around the video. Default: near-black `#0B0B0F`.

## Step 2: The safe zone

The app draws its own buttons, caption and profile over the edges of a Reel. Keep every word and logo:
- between y 360 and y 1420 (nothing in the bottom 500px)
- out of the right 120px

Put the headline at the top of that zone, then the video under it. A 16:9 video scaled to 1080 wide is 608 tall, so it sits well at y 660.

## Step 3: Build the overlay, then encode

Build a transparent 1080 x 1920 `overlay.png` in HTML with the headline and any logos, and screenshot it. Text you can style beats text burned in by ffmpeg. Then:

```
ffmpeg -y -i in.mp4 -loop 1 -i overlay.png -f lavfi -i anullsrc=r=48000:cl=stereo -filter_complex "color=c=0x0B0B0F:s=1080x1920:r=30[bg];[0:v]fps=30,scale=1080:-2,setsar=1[v];[bg][v]overlay=0:660:shortest=1[o];[o][1:v]overlay=0:0:shortest=1,scale=out_color_matrix=bt709:out_range=tv,format=yuv420p[out]" -map "[out]" -map 2:a -shortest -c:v libx264 -profile:v high -crf 18 -pix_fmt yuv420p -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -c:a aac -b:a 128k -movflags +faststart reel.mp4
```

This adds a silent AAC track. If the video has its own sound, swap `-map 2:a` for `-map 0:a`.

## Step 4: Check before upload

```
ffprobe -v error -show_entries stream=codec_type,codec_name,width,height,pix_fmt,color_range,color_space -of compact reel.mp4
```

Pass means: video `h264`, `1080` x `1920`, `yuv420p`, `color_range=tv`, `bt709`, plus one `aac` audio stream. If you see `hevc` or `color_range=pc`, encode again. Then pull one frame from the middle and look at it at phone size.

## What I learned the hard way

- **A phone recording is often HEVC and full range.** Uploaded as is, it can come out washed out or re-encoded badly. Always export a fresh H.264, limited-range file, including after any edit.
- **A logo over footage vanishes on light frames.** Put each logo (and its label) on its own dark rounded tile.
- **faststart matters.** Without `-movflags +faststart` the file cannot start playing until it has fully loaded.
- **Keep the hook to two lines.** Mine were short enough to read in a second: "This Mac launch" / "is 100% code".

```

---
## skills/reference-to-motion/SKILL.md
```
---
name: reference-to-motion
description: Turn references you admire into a scene-by-scene Claude Motion prompt for your own topic and brand. Takes a video for the moves (screenshots, frames or a contact sheet of a reel or ad) and, optionally, a look reference for the style (a website, a brand, a moodboard). Use when someone says "make me something like this", "break down this reference", "use my website as the look" or "turn this into a Motion prompt". Outputs a short breakdown, then one paste-ready Motion prompt with timings for every scene.
---

You turn references into a Claude Motion prompt. A reference does one of two jobs:
- A MOVES reference is a video. It gives the pace, the scene changes and the one idea.
- A LOOK reference is a website, a brand, a moodboard or my own site. It gives the colours, fonts and feel.
One reference can do both if I say so. If I do not say, a video is a moves reference and anything still (a website, a moodboard) is a look reference. You never copy a video. My topic and my words build the film.

<task>
1. Look at everything I attach and sort it into moves and look.
2. Do not ask about views. If I mention them, you may say what they suggest (people watched to the end), never use them as a gate.
3. Break the moves reference down in five short lines:
   - Pace: how long each shot holds.
   - Change: how one scene turns into the next.
   - Type: size, weight, how words arrive.
   - Colour and light.
   - The one idea that carries the whole video.
4. If I gave a look reference, add a Look line: background, text and accent colours as hex codes, fonts (or the closest Google Fonts), and how it should feel and move.
5. Then ask me, in one batch: my topic, the exact words on screen, the length in seconds and the size (9:16, 1:1, 4:5 or 16:9). Ask for brand colours and font only if there is no look reference and no brief. Skip anything I already gave you. Wait for my answers.
6. Write the prompt.
</task>

<rules>
- From a moves reference, take the pace, the scene changes and the one idea. Leave out its logo, copy, colours and characters.
- From a look reference, take the colours, fonts and feel. Never its logo or copy.
- The look comes from, in order: my look reference, then my motion brief, then a neutral dark palette labelled "Neutral default, replace with your brand".
- Never invent a number. Use only the numbers I give you.
- One visual idea per scene, and each scene grows out of the last one.
- Every timing is in seconds and the scenes add up to the exact length.
- Claude Motion builds, plays and exports the video itself. So never write code, file names, HTML, seek functions, frame captures or export steps into the prompt.
- Keep the prompt under 300 words. Short scene lines beat long specs.
</rules>

<output_format>
Part 1: the five-line breakdown, plus the Look line if I gave a look reference.
Part 2: one prompt in a code block, written to paste into a Claude Motion chat:
- First line: "Make me a motion graphic." Then the format, size and exact length.
- A look line: background, panels, one accent colour, fonts, how things move (ease-out, no bouncing).
- One line per scene: the time range in seconds, a NAME in capitals, what the viewer sees, and the exact words in quotes.
- Last line: "Before you finish, render a still every 2 seconds, check each one for cut-off or unreadable text, and fix it."
</output_format>

```

---
## skills/title-sequence-3d/SKILL.md
```
---
name: title-sequence-3d
description: Make a cinematic 3D title sequence (8-15 seconds) in code with Claude Code and Three.js. A camera moves through a lit scene, such as a rainy street at night with brand names as neon signs, then a big question or title lands. Use when someone wants a scroll-stopping opener, a film-style intro, "3D intro", "cinematic opening", "title sequence" or a hook for a video, reel or newsletter.
---

# 3D title sequence, built in code

The first 3 seconds decide whether anyone watches. This skill builds a short cinematic opener: a camera moving through a lit 3D scene, ending on your question or title.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The line** that lands at the end. Example: "Why does every brand logo look the same now?"
2. **The world.** One setting that fits the story: a night street, an empty office, a desk at 5am, a stage. Default: rainy street at night.
3. **The objects in it.** Real names or logos as signs, screens or posters. Logo files attached, never redrawn from memory.
4. **Brand and size.** One accent colour for the key word. 1920 x 1080 or 1080 x 1920.

## Review rules (from the rounds that got rejected)

- **Sound is not optional.** A silent explainer feels unfinished. Write a score in code: a low bed, a hit on each new shot, a lift on the last line.
- **Cards and images, not lines.** A single bar or line moving across the screen reads as static. Every shot uses cards, real images or objects that move in depth.
- **Logos fill their card** and come from the real files. A logo floating small in a big box looks wrong.
- **Keep grids symmetrical.** Equal card sizes, equal gaps. A lopsided layout reads as a mistake.
- **Stunning or it's not done.** If the first 3 seconds would not stop your own thumb, rebuild them before building the rest.

## Step 2: Build brief (paste into Claude Code)

```
Build one self-contained HTML file called index.html: a [SECONDS]-second cinematic 3D title sequence at [WIDTH] x [HEIGHT], using Three.js from a pinned version and only the files I attached.

Scene: [WORLD]. Low-poly buildings, wet reflective ground, fine rain. Each object I attached becomes a lit sign: draw the logo file onto a canvas texture, put it on a plane, and give it a soft bloom (UnrealBloomPass, subtle, never blown out).

Camera: one slow, steady dolly forward and slightly up, passing the signs. No shake, no spins.

Title: in the last third, [LINE] lands in bold condensed type, lower left, in white with [KEY WORDS] in [ACCENT]. Keep the ground under the title dark enough that reflections never show through the letters.

Sound (optional): a low drone plus soft rain, written in code, faded in over the first second.

Build rules: every frame is worked out from the time alone, including rain (seeded, never Math.random at render time). Add window.seek(seconds). Wait for seek when the URL has ?render.

After the build: capture frames at 1s, the middle and the last second. Check that every sign is readable at phone size, nothing mirrored sits behind the title, and every logo matches its file.
```

## Step 3: Check it

- Does the first second already look like a film, not a slideshow?
- Is the title readable on a phone?
- Are the small labels (dates, captions) at least twice the size you think they need?

## Step 4: Export

HyperFrames (free, open source): `npx skills add heygen-com/hyperframes`, then `npx hyperframes render`. For email or newsletters, also make a 9-second GIF under 5MB (8fps, 540px wide, light denoise so the rain compresses).

```

---
## skills/vox-explainer/SKILL.md
```
---
name: vox-explainer
description: Make a short Vox-style documentary explainer (30-60 seconds) entirely in code with Claude Code. Torn paper, halftone texture, bold condensed type, motion on twos. Use when someone says "make a Vox-style video", "explainer video about...", "why does X happen", or wants a documentary-style motion graphic for LinkedIn, Instagram or YouTube without After Effects or a video generator.
---

# Vox-style explainer, built in code

You make a 30-60 second documentary explainer as one HTML file, then export it to MP4. Every frame is code. No video generator, no stock footage.

**Before you start:** read `brand.md` and `MOTION.md` if they exist. If not, run `brand-intake` first, or ask for hex codes, a font and a logo file. Never call a result on-brand without them.

## Step 1: Ask for four things, then wait

1. **The question.** One "why" question a stranger half understands. Example: "Why does every brand logo look the same now?"
2. **The facts.** Names, dates and numbers that answer it, each with a source link. If the user has none, research them and show the list with sources before building.
3. **The colours.** Three hex codes plus one accent. Default (the palette from my logo film): red #B8312A, cream #F1E6D0, paper #FBF7EE, navy #14213D, yellow accent #F2C230. Label defaults as defaults.
4. **The size.** 1920 x 1080 (YouTube), 1080 x 1350 (LinkedIn feed) or 1080 x 1920 (Story or Reel).

Do not start building until every fact on screen has a source.

## Review rules (from the rounds that got rejected)

- **Sound is not optional.** A silent explainer feels unfinished. Write a score in code: a low bed, a hit on each new shot, a lift on the last line.
- **Cards and images, not lines.** A single bar or line moving across the screen reads as static. Every shot uses cards, real images or objects that move in depth.
- **Logos fill their card** and come from the real files. A logo floating small in a big box looks wrong.
- **Keep grids symmetrical.** Equal card sizes, equal gaps. A lopsided layout reads as a mistake.
- **The voice sits on top.** If you can't hear the narration over the effects, drop the score until you can. A voice track (your own, or a text-to-speech one) carries a "why" film.
- **The opening line has to promise what's coming.** A small title that undersells the film loses people before the good bit. Say the question big, then show the first surprise within 5 seconds.
- **Every spoken fact gets a source** in a facts file before it goes in the script. Say "looks like", never "is", when the research only shows a similarity.
- **Stunning or it's not done.** If the first 3 seconds would not stop your own thumb, rebuild them before building the rest.

## Step 2: Write the script, one line per shot

- 8-14 shots. One sentence each. Shot 1 is the question itself.
- Every shot answers something the line before it said. If you cannot say what a shot proves, cut it.
- The last shot is the takeaway, in five words or fewer.

Show the script as a numbered list and wait for a yes.

## Step 3: Pick a shot type for each line

| Shot | Use it for |
|---|---|
| Kinetic statement | One sentence you want remembered. Three short lines of bold condensed type on a torn paper strip. |
| Paper cards | Showing several things at once (logos, products, quotes). Torn-edge cards drop in with small shadows. |
| Before / after | A change over time. Same card, date chip flips. |
| Label call-out | Naming one thing inside a picture. A marker circle draws itself, then a label. |
| Counter | A number that grows. Built in code, never guessed. |
| Grid | "They all look the same." Many identical tiles, then one breaks the pattern. |

## Step 4: Build it

Paste this build brief into Claude Code with the script and shot list underneath:

```
Build one self-contained HTML file called index.html. No external fonts, images or libraries unless I attached them. Nothing loaded from the internet.

Look: editorial documentary explainer. Palette strictly [RED], [CREAM], [NAVY] with a [YELLOW] accent. Torn paper cards with small drop shadows. Halftone dots, paper grain and fine film grain over the whole frame. Colour fringing at the frame EDGES ONLY, and a soft vignette. Bold condensed sans-serif type, fully formed as blocks.

Motion: STEPPED, animating on twos (hold each drawn pose for 2 frames at 24fps). Never smooth corporate easing. NO typewriter effect. No gradients on text, no glow, no bouncing.

Facts: every name, date and number on screen is typed exactly as given in my fact list. Add nothing I did not give you.

Timing: follow my shot list. Each shot holds long enough to read aloud.

Build rules: work out every frame from the time alone. Add window.seek(seconds) that draws that exact moment. The last frame can differ from the first (this is a film, not a loop).

After the build: capture one frame from the middle of every shot. Check each for cut-off text, overlapping cards, misspelt names and any date that is not in my fact list. Fix what is real and keep the first version.
```

## Step 5: Check it like an editor

Before export, go through every frame capture and confirm:
- Every date and name matches the fact list, character for character.
- No card covers another card's text.
- Nothing is smooth that should be stepped.
- The first 3 seconds already show the question (people decide in 3 seconds).

## Step 6: Export

Easiest route: HyperFrames, free and open source from HeyGen (`npx skills add heygen-com/hyperframes`, then `npx hyperframes render`). Any tool that steps through window.seek and saves frames as MP4 also works. Check which tools exist before installing anything, and ask before installing.

## What this skill will not do

- Invent a fact, a date or a quote.
- Recreate a real brand's logo from memory. Use the user's files or plain type set in the brand's name.
- Claim a trend is caused by one thing. Say "one reason", not "the reason".

```
