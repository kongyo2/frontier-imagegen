---
name: frontier-imagegen
description: Use for every image generation or image edit through a connected image model (MCP tool or API): posters, infographics, UI, photos, illustrations, comics, maps, charts, tables, logos, icon and sprite sets, edits and composites. Writes full-density briefs for a model stronger than your priors and verifies each output against its brief.
disable-model-invocation: true
---

# Image generation with a frontier model

The connected model is newer and stronger than anything your training data describes. Habits formed on older models lower the result: keeping the request simple, avoiding text, splitting one layout into several images, adding text later in code, tag lists, quality boosters, weights, flags and negative-prompt lists. Ask for the finished artifact in a single image, at the density its use needs. Fall back only when an inspected output shows the model failing.

Assume one image can carry all of the following until an output shows otherwise:

- Dense layouts with dozens to hundreds of exact text strings: tables, dashboards, timetables, menus, infographics, editorial pages with body paragraphs in columns.
- Any script and direction: vertical Japanese, right-to-left Arabic and Hebrew, Devanagari, Thai, Greek, Cyrillic, mixed in one layout.
- Scenes with many specified objects, each with its own color, state and position.
- Data-bound graphics: every cell of a table, calendar, game board or chart, given the data, with bars and slices proportional to the supplied values.
- Notation and diagrams: mathematics with stacked fractions and limits, clock faces at given times, flowcharts with labeled branches and loops.
- The same character across comic panels and turnaround views.
- Many numbered changes in one edit; several reference images combined into one scene.

## Before the brief

- Read the image tool's own description and documentation. They state what the model and its pipeline accept: prompt length, sizes and ratios, edit input, reference images, masks, transparency, and how results come back.
- Decide the intent. Generate makes a new image, and supplied images are references. Edit changes an existing image and keeps the rest. If the user wants anything preserved, it is an edit.
- Label every input image by role before calling: edit target, identity reference, product reference, style reference, layout template, compositing source. In the brief, refer to each input by its position in the tool's input list ("image 1", "image 2").
- For a set of assets, plan the whole set first (see Sets). Generate independent images in parallel when the tool allows it.

## The brief

Write structured spec lines or prose, whichever states every requirement explicitly enough to check afterwards. Length costs nothing when each sentence carries a requirement: a brief of several thousand characters, within the tool's limit, is followed item by item.

Cover the parts that apply:

- Purpose and audience: where the image is used and from what distance it is read.
- Subject and action.
- Composition: framing, viewpoint, placement. For many elements, define an invisible grid ("columns A–J left to right, rows 1–10 top to bottom; do not draw the grid") and give each element its cell.
- Style or medium. For photographs, a real moment: lens, light direction, time of day, texture, candid action over posed polish.
- Light and color, with hex codes where color matters.
- Text, verbatim in quotes. Give each string its placement, typeface style, size rank and color, and require it "exactly as written, each once".
- Inventory and exclusions, as plain sentences: "No other objects", "no text anywhere except the menu".

Accuracy rules:

- Supply every fact that appears in the image: names, numbers, dates, labels, categories, table cells, totals, map labels. The model renders supplied facts faithfully and fills unsupplied ones from its own knowledge, with occasional errors such as a missing map label or a wrong category. Compute derived figures (totals, weekdays, shares) in code before writing them into the brief.
- Words cannot carry exact geometry. When shapes must match reality (map borders and coastlines, a floor plan with given dimensions, a product's exact outline), draw the geometry in code from real data, or take it from the user's file, and pass it as the edit input; the model then adds the labels, style and detail. Left to its own knowledge, the model draws plausible but distorted shapes.
- When the set of elements matters, enumerate it and close with "nothing else". Wherever the brief leaves room, the model adds plausible extras: a prop, a caption, a landmark in the background, motion lines or sparkles that suit the style. When the output must be clean, exclude those decorations by name.
- State sides in image terms: "on the left side of the image". Body-relative sides ("her right hand") flip in back views and mirrored poses. When a character turns, state the side for each view in both terms.
- State counts as the absolute final state ("exactly two bites in total"), never as a relative change ("two instead of one", "one more").
- Name the viewpoint per object when it matters. "Seen from directly above" drifts to a profile view for objects with a characteristic profile, such as cars, ducks and chess pieces.
- When quotes or brackets in the brief only delimit text, say that they are not printed.
- Hex colors land close but not exact. Recolor in code when a brand color must match.
- Put the aspect ratio in the brief as well as in any ratio parameter. When the ratio matters, add "full-bleed: the image reaches all four edges, with no borders or bands"; a ratio the model does not produce natively can come back letterboxed.
- Quote words plainly. Spell a word letter by letter only to repair a misspelling seen in an output.

Specificity:

- A specific request goes into the brief as given, with nothing creative added. Keep the user's strings exactly as they wrote them, number and date formats, units and spacing included; suggest a formatting change to the user instead of making it.
- A generic request gets only what makes it usable: framing, polish for the intended use, layout, and concrete scene detail that supports the request.
- Never add characters, objects, brand names, slogans, palettes, story beats or left/right placement the user did not ask for.

By use case:

- Photo: lens, light, time of day, texture, candid action.
- Product: materials and finish; label text verbatim with typography.
- UI: fidelity first (shippable screen or wireframe), regions with proportions, every string, active states, no device frame unless wanted.
- Infographic, chart, table, map, diagram: every label and value, reading order, axis ranges and gridlines for charts, nodes and edges listed for graphs, and labels placed in empty space so that none covers a line or another label.
- Poster, flyer, menu, editorial page: text hierarchy, print look (risograph, screen print, newsprint), margins, columns.
- Logo: a simple, flat silhouette that reads small, balanced negative space, the wordmark verbatim.
- Comic: reading direction, the panel grid by position, each panel's action, dialogue and sound effects, and the character description followed by "identical in every panel".
- Stylized or 3D: material finish and rendering approach, with no new story elements.
- Historical: place and date; clothing, props and architecture limited to the era.

## Edits

- Pass the image to change as the tool's edit input. To iterate, edit the latest result instead of regenerating.
- State the change. Name what must stay wherever the change can disturb it: neighbors of the edited area, objects that could be moved to make room, text, faces.
- Several changes fit in one edit; number them.
- A layout change reflows the whole page. When an edit changes margins, band heights, spacing or panel sizes, state every layout dimension in that edit, not only the one being fixed. Outer margins can be set exactly in code by cropping or padding the canvas.
- Edits are not pixel-preserving. The model re-renders the whole image, so fine texture shifts everywhere and the output size can differ from the input. When untouched regions must stay pixel-identical, resize the edit to the original size and merge the changed region onto the original in code with a feathered difference mask.
- Compositing: put the new element in an area that is already empty, match light, perspective and scale, and name the existing objects that stay where they are. Otherwise the model shifts them to make room.
- Text localization: list each source string with its replacement. Layout, fonts, colors and spacing stay.
- Identity: pass the person or character as a reference and keep face, hair, build and outfit; keep pose and expression too when the scene stays. Describe a new scene in full.
- Lighting and weather: change the environmental conditions only. Geometry, framing and identity stay.
- Background extraction: transparent background, crisp edges, no halo, no shadow, label text unchanged.
- Style transfer: name the target style's traits (palette, line, texture, gradients). The composition stays element for element, with no added seals or text.
- Sketch to render: viewpoint, proportions and silhouette stay; materials and light are added; construction lines and annotations are removed.
- Layout template: pass a finished design as a reference and change only its content, inks or subject.

## Sets

- Put the whole set on one canvas (sheet, grid, model sheet, sprite sheet) and crop in code. One canvas gives the tightest match in size, palette and light.
- For separate generations, make the hero first, inspect it, and pass it as a reference to every sibling with "the same tile, size, margins, palette and light as image 1". A shared style sentence alone lets size and palette drift.
- Derive layers from an inspected base, matching its camera angle, light direction, palette and scale.

## Transparency

When the tool offers a transparent background, use it instead of keying out a backdrop. Check the alpha channel in code: edges are soft, and a hard mask needs a threshold.

## Verify every output

1. Before looking, write the checklist from the brief: every string, count, position, side, color, exclusion and invariant.
2. Look at the whole image for composition, extras and anything off-brief.
3. Read the text at full resolution, crop by crop, character by character against the brief. A downscaled preview makes wrong text look right.
4. Save the result as a local file and check in code what code can measure: dimensions, margins, borders or bands at the edges, alpha, and chart bars or slices against the supplied values when the numbers matter.
5. Fix each defect with an edit of the result that states the corrected final state and keeps everything else. Regenerate only when the composition itself is wrong.
6. Run the whole checklist again on every fixed result, since an edit re-renders everything. Repeat until it passes. Deliver the image and report only the defects that remain.
