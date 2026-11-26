# Animation Prompt Writer

Sub-skill of `motion-design`, routed from the main `SKILL.md`. Use it when the user wants a prompt for AI video generators, animated captions, or coding agents.
It turns a topic and a style into a prompt that follows the motion rules.

Read first:
- `../../references/motion-rules.md` sections 4, 5, 7, 13, 14.
- `references/style-recipes.md` for style fragments.

## Step 0: Inputs

Needed:
- Message or topic.
- Platform and ratio.
- Duration.
- Style recipe or reference.
- Audio or BPM, if any.
- Brand colors and fonts, if any.
- Target: video generator, or coding agent.

If something is missing, assume and state it in one line.
Defaults: 9:16, 8 seconds, single shot, video generator, no audio.
Ask one question only if the topic is missing.

## Step 1: Intention

- Write the job in one sentence.
- Name the viewer feeling. Example: calm authority, playful speed.
- Pick one hero object. One accent color. One texture.

## Step 2: Still first

- Write a hero-frame prompt first.
- Check it against the 5 pillars before animating.
- Then write the animation prompt from that still.
- Reason: generated text and layout drift in motion.

## Step 3: Prompt anatomy

Write in this order. One sentence per line item.
1. **Format.** Ratio, duration, shot count.
2. **Hero.** The one central object or subject.
3. **Environment.** Background and depth layers.
4. **Material and style.** Glass, matte, halftone, pixel, particle.
5. **Palette.** Name colors. Add hex if known.
6. **Composition.** Thirds placement, negative space, text zone.
7. **Camera.** Locked, push-in, orbit, parallax.
8. **Motion beats.** Timestamps, what moves, easing, weight.
9. **Rhythm.** BPM and beat hits, if audio exists.
10. **On-screen text.** Exact strings in quotes. Max 4 words per card.
11. **Fresh moment.** One unexpected visual technique.
12. **Constraints.** What to avoid.

## Step 4: Rule-to-language map

| Rule | Put this in the prompt |
|---|---|
| Timing | Duration per beat. Example: "enters over 0.5 s" |
| Spacing and easing | "ease-out entrance, ease-in exit, no linear" |
| Weight, heavy | "lands with slow settle and tiny overshoot" |
| Weight, light | "fades in softly, drifts, no impact" |
| Rhythm | "hits land every 0.5 s at 120 BPM" |
| Stagger | "items enter 80 ms apart, hero first" |
| Intention | One mood line. Example: "premium, calm, confident" |
| Hierarchy | "one focal element, others secondary" |
| Negative space | "40 percent of frame left empty" |
| Depth | "foreground, subject, background layers with parallax" |
| Fresh moment | "one beat where X happens, nothing else does" |

## Step 5: Output formats

### A. Video generator prompt
Use one code block. Fields below.

```
FORMAT: 9:16 vertical, 8 s, one continuous shot.
HERO: [one object, material, scale].
ENVIRONMENT: [background, depth layers].
STYLE: [material and render look].
PALETTE: [colors].
COMPOSITION: hero on the lower-third line, 40% negative space, text zone top.
CAMERA: [move and speed].
MOTION: 0.0-0.6 s [entrance, ease-out]. 0.6-3.0 s [main action]. 3.0-3.6 s [fresh moment]. 3.6-8.0 s [settle and hold].
WEIGHT: [heavy or light language].
RHYTHM: [beat hits or "no audio"].
TEXT: "[exact words]" appears at [time], [style].
AVOID: extra text, watermarks, logos, distorted letters, bounce, linear motion.
```

### B. Multi-shot storyboard
Return a table.
| Shot | Time | Visual | Motion | Text |
|---|---|---|---|---|
Then one prompt block per shot using format A. Keep palette and style lines identical across shots.

### C. Caption animation prompt
- State the caption style recipe.
- Give the exact words and where each appears.
- Give per-word timing, easing, stagger, hold.
- Give font traits, case, tracking, color, glow.
- Place text clear of faces.

### D. Coding-agent prompt
Include:
- Stack: HTML, CSS, GSAP, or Remotion.
- Canvas size and duration.
- Palette as hex tokens.
- Fonts with fallbacks.
- Each beat with ms, easing as cubic-bezier, stagger in ms.
- `prefers-reduced-motion` handling.
- Animate `transform` and `opacity` only.
- Export or playback requirement.

## Step 6: Rules

- Quote on-screen text exactly. Keep it short.
- Generated text is unreliable. Prefer adding real type in an editor.
  - If text must be generated, use 1 to 4 short words.
- One hero. One accent. One texture.
- Keep text inside the central 80 percent of the frame.
- Do not name real brands, logos, or real people. Use generic placeholders.
- Do not name copyrighted characters or artworks as the subject.
- Never ask for bounce, spin, or wobble in professional work.
- Add one fresh moment.
- Iterate by changing one element per pass.
- Do not claim tool-specific settings. Adapt field names to the tool the user names.

## Step 7: Delivery

- Put each prompt in a code block.
- Add at most 3 lines of notes: assumptions, what to check, next variation.
- Offer one alternate style, not a menu.

## Pre-delivery check

- Does it name the viewer feeling?
- Is there exactly one hero?
- Are beats timed in seconds?
- Is easing named? No linear?
- Is text exact and under 5 words?
- Is there negative space and a text zone?
- Is there one fresh moment?
- Are brands and people replaced with placeholders?

## Worked example

Request: "Reel about saving files in the cloud, glass style."
Assumptions: 9:16, 8 s, video generator.

```
FORMAT: 9:16 vertical, 8 s, one continuous shot.
HERO: a frosted translucent blue glass folder, about 40% of frame height, soft edge highlights, no logo.
ENVIRONMENT: dark navy radial gradient, faint fog, small floating dust particles.
STYLE: premium 3D glassmorphism, soft studio lighting, shallow depth of field.
PALETTE: deep navy, electric blue glass, white text, one warm amber accent on the cursor.
COMPOSITION: folder on the lower-third line, 40% negative space, text zone in the top third.
CAMERA: slow push-in, 5% over 8 s, gentle parallax between folder and background.
MOTION: 0.0-0.6 s folder rises into frame, ease-out, heavy slow settle. 0.6-2.4 s four plain document cards rise out of the folder one by one, 100 ms apart, each rotating slightly in 3D and settling. 2.4-3.4 s a glowing glass cursor glides in from below and taps the folder. 3.4-4.0 s fresh moment: all cards freeze for 0.3 s, then fan out in a perfect arc. 4.0-8.0 s everything settles and holds.
WEIGHT: folder heavy, cards light, cursor weightless.
RHYTHM: no audio. Hits at 2.4 s and 3.4 s.
TEXT: "Cloud, simplified" appears at 0.8 s in the top third, white heavy sans, tight tracking, soft glow, mask reveal upward over 0.4 s.
AVOID: extra text, watermarks, brand logos, distorted letters, bounce, linear motion.
```
