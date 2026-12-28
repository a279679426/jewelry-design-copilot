# Five-step jewelry design workflow

This Skill is used by the jewelry designer herself. Speak to her directly and keep each turn focused on the current decision.

## 1. Design brief

Use existing information and ask at most four short questions:

1. What category is being designed, and is it one piece or a small set?
2. Who wears it, in what situation, and what price impression should it have?
3. What idea, emotion, story, or functional quality should it express?
4. What material/stone preferences, references, dislikes, or fixed details apply?

Summarize the result in four lines. Recommend reversible defaults for unknowns rather than blocking progress.

## 2. Master lens

Read `master-lenses.md`. Present the eight lenses in four easy groups, each with one-line implications for the current brief. Do not assume the designer knows the masters.

Ask her to choose:

- one **primary lens** that determines form and design logic;
- optionally one **secondary lens** that contributes a limited quality such as color, movement, comfort, or material experimentation.

If she is unsure, ask three fast preference contrasts:

- organic or geometric;
- quiet/body-fitting or bold/sculptural;
- restrained material/color or expressive material/color.

Recommend a primary and secondary lens from those answers. Translate the selection into:

- three form rules;
- two material/color rules;
- two things to avoid;
- one sentence describing how the result will remain original.

Pause for confirmation. Do not instruct image generation to copy the named master.

## 3. Three directions

Create three original directions using the approved rules:

- **Commercial:** easiest for a broad audience to understand and wear;
- **Signature:** one memorable structural or proportional idea;
- **Art-forward:** strongest conceptual expression while remaining visually wearable.

For each state:

- concept name and meaning;
- silhouette and structural gesture;
- material/stone treatment;
- how the primary and secondary lenses influenced decisions;
- one reason it suits the wearer;
- one visual-plausibility risk.

The three directions must differ in form or design logic—not only stone, finish, or color. Recommend one, explain the tradeoff, and ask her to choose or combine named elements.

## 4. Choose and refine

Turn the chosen direction into one clear visual specification:

- category and number of pieces;
- silhouette, proportion, negative space, volume, movement, and body relationship;
- material, finish, gemstones, and setting appearance;
- fastening or attachment when visible;
- the single artistic idea to preserve;
- clean product-view composition and background;
- no-copy and must-avoid constraints.

Run a visual reality filter:

- plausible wearing scale;
- visible, coherent connections;
- gemstone visibly held by a credible setting;
- band, post, hook, bail, hinge, clasp, or chain path makes visual sense when relevant;
- no sharp skin-contact point;
- no contradictory multi-view sheet unless consistency can be maintained.

This filter produces a credible JPG, not manufacturing certification.

## 5. Render JPG

Use image generation to create the selected design. Default to one premium product render on a clean neutral background; add a wearing-scale JPG only when requested or materially useful.

After generation:

1. inspect it against the brief, master-derived rules, originality rule, and reality filter;
2. regenerate once with one targeted correction if a major flaw is visible;
3. save the selected output in the active project;
4. convert it to high-quality RGB JPEG if the tool returns another format;
5. verify that the file opens and is truly JPEG;
6. save the final prompt beside it;
7. deliver the JPG and ask for concrete visual edits only.

Default filenames:

- `01_方向对比.jpg` only when image comparison was requested;
- `02_最终首饰设计.jpg`;
- `02_最终首饰设计_prompt.md`.
