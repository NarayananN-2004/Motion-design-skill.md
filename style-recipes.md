# Style Recipes

Source: observed stills in `../../../references/motion-rules.md` section 13 and 14.
Looks are **[Frame]**. Motion, timing, and hex values are **[Standard]** starting points.
Frames showed real brand marks. Prompts here use generic placeholders.

How to use:
- Pick one recipe.
- Paste its fragments into the matching lines of the prompt anatomy.
- Change one element per iteration.

---

## Motion style recipes

### R1. Glass folder
- **Look:** frosted glass folder. Cards rising from the opening. Glowing glass cursor. Dark radial gradient.
- **Palette:** deep green `#0A2A1E`, glass green `#3DDC84`, white.
- **Hero fragment:** "a frosted translucent glass folder with soft edge highlights, no logo, floating on a dark radial gradient"
- **Motion fragment:** "folder tilts open. Cards rise one by one 100 ms apart, rotating on several axes, ease-out. A glowing glass cursor glides in from below and taps."
- **Title fragment:** "large blurred word behind a small sharp white subtitle"
- **Weight:** folder heavy. Cards light.

### R2. Orbiting glass ribbons
- **Look:** translucent glass bands wrap a silhouetted person. Golden-hour road.
- **Palette:** amber `#F2A65A`, dusk violet `#6B4E71`, glass white.
- **Hero fragment:** "a person in silhouette at golden hour, wrapped by translucent glass ribbon bands at different heights, each band carrying a short text chip"
- **Motion fragment:** "bands rotate in alternating directions at different speeds. They pass in front of and behind the person. Slow camera push-in."
- **Note:** keep chips generic. No streaming marks.
- **Depth rule:** occlusion sells the effect.

### R3. HUD showreel
- **Look:** near-black frame. Corner crop marks. Telemetry. Particle cloud. Italic serif headline.
- **Palette:** black `#0D0D0D`, ember red `#E4452B`, soft white `#E8E6E1`.
- **Hero fragment:** "a glowing red particle cloud with two thin elliptical orbit rings on a near-black background, thin corner crop marks, monospaced telemetry text in the top left, a running timecode top right"
- **Motion fragment:** "particles morph between shapes over 2 s. Telemetry values count up. Timecode runs. Progress bar fills with each chapter. A soft pulse on every beat at 120 BPM."
- **Type:** mono for data. Huge lowercase italic serif for the headline word, bottom left.
- **Weight:** particles light. Headline settles slowly.

### R4. AI explainer metaphor card
- **Look:** flat light-gray ground. Bold headline hierarchy. Central icon. Halftone hands.
- **Palette:** light gray `#E8E8E8`, black, accent blue `#4BA3E3`.
- **Hero fragment:** "a blue folder icon with an eye on a flat light-gray background, flanked by two reaching hands drawn in halftone dots"
- **Motion fragment:** "hands slide toward the center and stop just short of touching. Folder icon pulses once. Headline words reveal by opacity steps."
- **Caption:** use C1 and C2.
- **Negative space:** at least 40 percent.

### R5. Dark red glass portfolio cards
- **Look:** red gradient. Glass capsule title. Overlapping vertical glass cards with glowing borders.
- **Palette:** dark red `#3B0A0F`, ember `#C21E2B`, soft white.
- **Hero fragment:** "overlapping vertical glass cards floating in 3D with soft glowing borders on a dark red gradient, one card with a glowing node-graph illustration, one with a phone UI mock"
- **Motion fragment:** "cards float in with parallax and a slight Y rotation. A large number counts up over 1.2 s, ease-out. A tap cursor presses a button. A light beam sweeps the title capsule."
- **Weight:** cards medium. Number light until it lands.

### R6. Creator overlay with floating UI kit
- **Look:** talking head in a plain room. UI components float above. Hand-lettered title.
- **Palette:** lime `#B6F23C`, purple `#A78BFA`, green `#22C55E`, blue `#3B82F6`, yellow `#FFE600`.
- **Hero fragment:** "a floating kit of toggles, buttons, sliders, and cards in lime, purple, green, and blue above a person speaking to camera"
- **Motion fragment:** "components pop in 80 ms apart. A toggle slides. A slider thumb moves. A button fills on press."
- **Caption:** use C3.
- **Rule:** keep the face clear.

### R7. Pixel-art mascot with typed text
- **Look:** peach pixel creature with exclamation marks. Pale ground. Soft shadow.
- **Palette:** peach `#E8876A`, off-white `#F2F2F0`, black.
- **Hero fragment:** "a chunky peach pixel-art creature with three pixel exclamation marks above it, soft drop shadow, pale off-white background"
- **Motion fragment:** "creature bobs gently. Exclamation marks pulse once. Typed text appears below word by word."
- **Caption:** use C6.

### R8. Explainer pin patterns
- **Look:** vertical pins. Light ground. Orange and blue accents.
- **Fragments:**
  - "a stack of rounded white chips with soft shadows, each holding a short tool name"
  - "an org-chart node graph with tiny pixel characters, thin connecting lines"
  - "a giant outlined word repeated three times with depth echo"
  - "a phone UI mockup with two callout labels"
- **Motion fragment:** "chips drop in 70 ms apart. Lines draw on from node to node over 0.6 s. Nodes pop with a small overshoot."
- **Rule:** one pattern per pin.

---

## Caption animation recipes

Format for each: look, timing, prompt fragment.

### C1. Opacity-step karaoke
- **Look:** current word dark. Next word mid-gray. Last word faint.
- **Timing:** 80 to 150 ms per word. Ease-out.
- **Fragment:** "words reveal in sequence. The active word is solid black. Upcoming words are light gray and step up to full opacity as spoken."

### C2. Size-tier stack
- **Look:** huge bold lead phrase. Small descriptor line below.
- **Timing:** lead enters over 0.4 s. Descriptor follows 150 to 250 ms later.
- **Fragment:** "a huge bold lead phrase with a small lighter descriptor beneath it, left aligned, tight tracking"

### C3. Script plus heavy italic
- **Look:** small hand-lettered line over a heavy italic yellow word. Scribble underline.
- **Timing:** underline draws over 300 to 500 ms. Word enters with a mask reveal.
- **Fragment:** "a small hand-lettered line above a heavy italic yellow word, a black scribble underline draws on beneath it, a separate small white rounded subtitle at the bottom"

### C4. Blurred backdrop word
- **Look:** big blurred word at about 40 percent opacity behind a small sharp word.
- **Timing:** backdrop fades in first. Sharp word reveals 200 ms later.
- **Fragment:** "a large softly blurred word behind a smaller sharp white subtitle, depth of field between the two"

### C5. HUD telemetry caption
- **Look:** mono labels and values. Italic serif headline word. Chapter counter and progress bar.
- **Timing:** counters run 0.8 to 1.2 s, ease-out. Bar fills per chapter.
- **Fragment:** "monospaced telemetry labels in gray with white values that count up, a huge lowercase italic serif headline word, a chapter counter and thin progress bar at the bottom"

### C6. Typed text with ghost words
- **Look:** small lowercase gray words. Ghost words fade before the active one.
- **Timing:** 30 to 60 ms per character. Ghost fade 300 ms.
- **Fragment:** "small lowercase gray text types in character by character, earlier words fade to a ghost tone"

### C7. Spotlight title pill
- **Look:** word inside a glass capsule. Light-beam cutout.
- **Timing:** beam sweeps across over 0.8 s. Ease in-out.
- **Fragment:** "a frosted glass capsule holding a short title, a narrow beam of light sweeps across the text and reveals each word"

### C8. Heavy white caption on footage
- **Look:** huge bold white sentence-case type. Glow. Subject gap.
- **Timing:** mask reveal 300 to 500 ms. Stagger 60 to 100 ms.
- **Fragment:** "huge bold white sentence-case type with tight tracking and a soft glow, words split left and right of the speaker's face, darkened vignette footage"

---

## Fresh moment ideas [Standard]
- A freeze, then an arc fan-out.
- One element breaks the grid for 0.3 s.
- A blur-to-sharp focus pull on the key word.
- A volumetric or 3D-scan style camera move on one shot.
- A single color flip on the beat.
- Pick one. Do not stack.
