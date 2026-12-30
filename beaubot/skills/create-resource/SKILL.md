---
name: create-resource
description: Create educational content (resources and courses) for the Beau platform. Use when the user wants to create resources, courses, quizzes, or upload images/PDFs for voice delivery.
audience: [teacher, admin]
user_invocable: true
---

# Create Resource Skill

This skill helps you create educational resources for the Beau platform. Resources are the building blocks of your curriculum - each is a self-contained learning unit delivered to students as a voice conversation, a narrated presentation, or a no-bot worksheet (self-paced screens / printable handout written for the student). Resources are grouped into courses.

## Reference guides

This skill folder ships two markdown guides. They have different audiences (see each file's `audience` frontmatter):

- **`resource-creation-guide.md`** (`audience: assistant`) — your **authoring reference**. Follow it when designing and writing resources.
- **`teacher-guide.md`** (`audience: human-ui`) — **end-user documentation** for the Beau dashboard UI, written for human teachers. Useful background for terminology and workflow, but it is **not** authoring rules — don't treat its UI walkthroughs as instructions to you. (The repo's top-level `guides/` folder holds the human-facing admin and student guides; those are not part of this skill.)

## Instructions for Claude

When this skill is invoked, follow these steps:

0. **Preflight Check**: Verify the beaubot MCP server is connected by calling `list_tags(pageSize: 1)`. If this fails with a tool error, tell the user: "The Beau MCP server is not connected. Please check your MCP connection and authenticate if prompted." Then stop.

1. **Tag Governance** (before creating anything):
   a. Call `list_tags(pageSize: 50)` to fetch the full tag catalog
   b. Reuse existing tags where possible — do not create near-duplicates (e.g. "maths" vs "math")
   c. For genuinely new tags: ask the user to confirm, then call `create_tag(name)` to add them
   d. Only use tags that exist in the catalog when calling `create_resource`

1. **Gather Requirements**: Ask the user about:
   - Topic/subject for the resource
   - Target audience (age, skill level)
   - Delivery mode preference: conversation (two-way voice), presentation (one-way narration), or worksheet (no bot — self-paced screens / printable, written FOR THE STUDENT). This changes who the content is written for: conversation/presentation are written for the bot; a worksheet is written directly to the student. For a worksheet, ask whether it should be **narrated** (read aloud, screen by screen) — suggest it for young or early readers, accessibility, and guided walkthroughs.
   - Desired length (default: 5-10 minutes)
   - Any specific learning objectives
   - Whether they want AI-generated images or have URLs to images/PDFs

2. **Design the Resource**: Based on the guides, create a structure with:
   - Clear learning objectives
   - Logical sections with headings
   - **A quiz after every major concept or section** — aim for at least 2-3 quizzes per resource. Quizzes are the primary way students actively engage with the material, and lessons without them feel passive and text-heavy.
   - **At least 1-2 images per resource** — visuals break up text, illustrate concepts, and give the bot something concrete to discuss with the student. A resource with no images is almost always too text-heavy.
   - Mix quiz types for variety (single choice, multiple choice, open answer, fraction, ordered list, matching)

3. **Create Content**: Draft the markdown content following best practices:
   - Write instructions for the bot, not a script
   - Use "the student" with they/them pronouns
   - Keep sections digestible
   - **IMPORTANT: Avoid text-heavy resources.** Every section should either have a quiz, an image, or both. If a section is just text with no interactivity, consider adding a quick quiz to check understanding or an image to illustrate the concept. Students learn best when they actively participate, not passively listen.
   - **If a quiz refers to a figure, attach that figure to the quiz** (its `image` field), don't just place it inline before `::quiz{#id}`. Then the diagram and the question are on screen together while the student answers. See *Quiz Illustrations*.

4. **Source Media**: Find or create visuals for the resource. **Every resource should have images** — they are essential for engagement, not optional decoration.
   - **Do NOT generate images via Python/code** — this is too slow and produces poor results
   - **Use the `text` visual** (`create_visual` with `kind: "text"`) for vocabulary cards, sight words, labels and key terms, and the **`math` visual** for equations — these are instant, vector (crisp at any size), and teacher-editable. **`create_text_image` is deprecated — never use it.**
   - **Use `generate_image`** for scenes: a place, a person, an animal, an event, a story. **Don't build a lesson from tables and word cards alone: it looks dry.** Aim for a generated cover (not a table or chart from the lesson) and 1 or 2 scenes in the lesson, and give the bot something to ask about each ("What do you notice?"). Where a table only describes things the student could look at, show the picture instead. Look at every picture before using it and redo any that is wrong (size, number of legs, the colour the text says); never use one for anything that must be exact
   - **Use `upload_image_from_url`** for existing public images (Wikimedia, educational sites)
   - **Use `create_image` (base64) only as a last resort** for user-provided local files
   - **Verify every image**: After generation/upload, view the image to confirm it matches intent
   - Write description/question/answer/hint based on what the image ACTUALLY shows, not what you intended
   - For PDFs: description is critical since the bot cannot read PDF content

5. **Execute Creation**: Use MCP tools to:
   - Create the resource via `create_resource`
   - Upload any media files via `upload_image_from_url` or `create_image`
   - Create quizzes via `create_quiz`
   - **CRITICAL**: Update resource content via `update_resource` to embed image and quiz references using the correct markdown syntax (see below)
   - **Set a cover image**: pick the most representative image for the resource and set it via `update_resource(id, coverImage: imageId)`. Cover images are shown to students when the lesson starts and make the catalog feel less like a wall of text. Do this in the same `update_resource` call as the content update.
   - Optionally create a course and add the resource to it

6. **Provide Testing Instructions**: Tell the user how to test their resource using the Test Resource button in the admin UI

## MCP Tools

Use the `beaubot` MCP server tools:

### Available Tools

| Tool | Description |
|------|-------------|
| `list_resources` | List existing resources with optional tag filtering |
| `get_resource` | Fetch a resource by ID |
| `create_resource` | Create a new resource |
| `update_resource` | Update an existing resource |
| `get_image` | Download an image by ID — returns the image visually (for inspection) plus metadata |
| `generate_image` | Generate an AI image from a text prompt and attach to a resource (uses org's OpenAI key, preferred) |
| `create_text_image` | **DEPRECATED — do not use.** For words/phrases/labels use the `text` visual (`create_visual` with `kind: "text"`) — vector, instant, editable. |
| `create_visual` | Create a teacher-authored visual tool — number line, fraction, grid, timeline, math equation, word/text card, or counters — from a small JSON config (no AI, renders as crisp SVG). Embed with `::visual{#id}` |
| `update_visual` | Update an existing visual tool's config or metadata |
| `create_svg` | Draw a scalable SVG image from raw markup (crisp, responsive, no AI). Best when no `create_visual` kind fits but it can be drawn with shapes/lines/text. Embed with `![id](…)` |
| `upload_image_from_url` | Upload an image or PDF from a URL to a resource |
| `prepare_image_upload` | Mint a single-use multipart upload URL for a local file (preferred over `create_image` for files on disk) |
| `create_image` | Upload an image or PDF (base64 data) to a resource (last resort) |
| `generate_narration` | **Narrated worksheets:** read every worksheet screen aloud — reading screens and quiz questions (one clip per screen, made once and paid by Beau within a daily allowance, free to play). Set `narration` on the resource with `update_resource` first; re-run after editing content (only changed screens are re-spoken). |
| `generate_audio` | Generate a spoken clip (text-to-speech) and attach as audio media. For listening or **spelling/dictation**: attach to a freetext quiz illustration (with `exactMatch: true`) so the student hears it and types the answer. The spoken text isn't shown — keep the answer in `expectedAnswer`. |
| `create_quiz` | Create a quiz for a resource. For **spelling/dictation**, use `questionType: "freetext"` + `exactMatch: true` (deterministic case/punctuation grading) + attach a `generate_audio` clip as the `image`. |
| `update_quiz` | Update an existing quiz (fix typos, attach an illustration image, set `exactMatch`, etc.) |
| `list_tags` | List available tags in the organization's catalog |
| `create_tag` | Create a new tag in the organization's tag catalog |
| `list_bots` | List the org's bots with their voice, avatar, and persona — call to pick a bot whose persona suits the subject |
| `get_bot` | Fetch a single bot's full config (including system prompt) by ID |
| `export_resource` | Export a resource as a base64-encoded ZIP (includes all media and quizzes) |
| `import_resource` | Import a resource from a base64-encoded ZIP (creates a new resource) |
| `create_course` | Create a new course (collection of resources) |
| `list_courses` | List existing courses |
| `update_course` | Change a course's settings: open it to families (`openEnrollment: true`, `teacherOnly: false`), teacher, bot, card picture, order (only the fields given) |
| `generate_course_image` | Make a picture for a course card with AI and set it on the course (no words in the picture) |
| `add_resource_to_course` | Add a resource to a class course (optional `dueAt`) |
| `assign_homework` | Set a resource as ONE student's homework, with an optional due date |
| `list_course_resources` | List resources already in a course (with details) |
| `list_programmes` | List programmes (a year and subject, e.g. "Year 6 Maths") with their courses in order and the plans that pay for them |
| `create_programme` | Create a programme (admins) |
| `add_course_to_programme` | Add a course to a programme as a block, practice or review (admins) |
| `set_programme_courses` | Reorder or remove a programme's courses (admins) |
| `update_programme` | Change a programme: name, description, published, daily limit (admins) |
| `list_subscription_plans` | List subscription plans: prices, monthly lesson limit, programmes they pay for, live subscriptions (admins) |
| `create_subscription_plan` | Create a plan: a monthly price per student for one or more programmes (admins; makes real Stripe prices) |
| `update_subscription_plan` | Change a plan's price, sibling price, free lessons, monthly limit, programmes, or stop new subscribers (admins) |
| `list_plan_subscriptions` | A plan's live subscriptions (admins) |
| `grant_complimentary_subscription` / `end_complimentary_subscription` | Free access to a plan for a student, and ending it (admins) |
| `get_homepage` / `update_homepage` | Read and change the public homepage: headline, intro, FAQs (admins) |

### Choosing how to show something visual

When a lesson needs a picture or diagram, pick the **most specific** option. For a diagram or anything exact, go down this list in order: higher up is crisper and more editable. For a scene (a place, a person, an animal, a story), go straight to `generate_image`.

1. **A dedicated visual tool — `create_visual` (best).** If the concept maps to a built-in kind, use it: number line, fraction, grid, timeline, math (KaTeX), word/text, counters, clock, ten frame, bar chart, base-ten blocks, money, phoneme frame, place value (with decimals), written method, bar model, pie chart, **Chart.js chart**, function graph, geometry (heights, angles, circles), coordinate grid, box plot, probability tree, atom (Bohr), pH scale, **circuit, science diagram (heart, circulation, blood, flower, insect…), sorting key, light rays, process or cycle, food web, states of matter (particles), moon phases, forces, periodic table**, **reading scales (thermometer, jug, ruler, dial), protractor, cube model (volume by counting, layers, views), 3-D shape and its net, part–whole model, fraction wall, Venn and Carroll diagrams, tally chart, pictogram**, syllable split, onset/rime. These are purpose-built, teacher-editable, and render responsively. For arbitrary data charts the `chart` kind (Chart.js) covers bar/line/pie/scatter/etc.
2. **A hand-drawn SVG — `create_svg` (good fallback).** If **no** visual kind fits but the thing can be expressed with shapes, lines and text — a labelled diagram, a custom illustration, a flowchart, a simple map, a process diagram — write an SVG. It stays sharp at any size and is lightweight. **Prefer this over a raster image for a diagram.**
3. **A picture — `generate_image` (best for scenes and covers).** A photograph or a richly detailed illustration that makes the lesson inviting. Never for anything that must be exact. `generate_image` (AI) or `prepare_image_upload` / `create_image` (an existing file). Supported raster uploads: PNG and JPEG. (SVG uploads are supported too, but use `create_svg` rather than uploading SVG by hand.)

All of these embed the same way in the content — `![ID](/api/v1/images/ID/data)` for images and SVGs, `::visual{#ID}` for visual tools.

### Workflow

```
0. list_tags(pageSize: 50) → Fetch org's tag catalog
   create_tag(name) → Create new tags (after user confirmation)

1. create_resource(name, content, tags, deliveryMode)
   → Returns resource with ID (tags must come from the catalog)

2. create_visual(resourceId, kind, config)
   → Vector visual — use kind "text" for words/labels/vocabulary, "math" for equations,
     or any other kind for diagrams. Instant, editable. PREFERRED for words. Embed with ::visual{#id}.
   OR
   generate_image(resourceId, prompt, description, question, answer, hint, botVisible)
   → AI-generated image — only for photoreal illustrations/scenes
   OR
   upload_image_from_url(resourceId, url, description, question, answer, hint, botVisible)
   → Downloads and attaches image from URL
   OR (for a file on local disk)
   prepare_image_upload(resourceId) → { uploadUrl }; then `curl -F file=@/path "$uploadUrl"`
   → Single-use multipart upload, no base64 round-trip
   OR (last resort)
   create_image(resourceId, name, mimeType, data, description, question, answer, hint, botVisible)
   → Uploads base64-encoded image

2b. create_visual(resourceId, kind, config, ...)
   → Authored visual tool (number line, fraction, grid, timeline, math, text, counters)
   → Renders as crisp SVG; embed in content with ::visual{#id}. Prefer this over an image
     whenever the content is structured data the platform can draw.

3. create_quiz(resourceId, question, questionType, answers, image?, ...)
   → Returns quiz with ID
   → Pass image: <imageId> to attach an illustration (image must be on the same resource)
   OR
   update_quiz(resourceId, id, image?, ...)
   → Update an existing quiz — fix typos or attach an illustration after generating it

4. update_resource(id, content, coverImage?)
   → CRITICAL: Update content to include image and quiz references
   → Optionally set coverImage to an image ID to give the resource a cover

5. (Optional) create_course(name, description, tags, progressionType)
   → Returns course with ID

6. (Optional) list_course_resources(courseId)
   → View existing resources in a course before adding

7. (Optional) add_resource_to_course(courseId, resourceId, order)
   → Adds resource to the course

8. (Optional) export_resource(resourceId)
   → Returns base64-encoded ZIP for backup or sharing

9. (Optional) import_resource(zipData)
   → Creates a new resource from a previously exported ZIP
```

### Tool Parameters

**get_image:**
- `imageId` (required): The image ID to download
- Returns: For images (`image/png`, `image/jpeg`), returns the image visually plus a text label. For PDFs/videos, returns metadata only:
  ```json
  {
    "id": 42,
    "name": "dog-breeds.png",
    "mimeType": "image/png",
    "description": "Common dog breeds",
    "question": "Can you identify these breeds?",
    "answer": "Labrador, Poodle, German Shepherd",
    "hint": "Look at the ear shapes",
    "botVisible": true,
    "resource": 15,
    "organization": 3,
    "createdAt": "2026-03-15T10:30:00.000Z",
    "updatedAt": "2026-03-15T10:30:00.000Z"
  }
  ```

**create_resource:**
- `name` (required): Display name for the resource
- `content` (required): Markdown content
- `tags` (optional): Array of tags — must come from the tag catalog (call `list_tags` first, use `create_tag` for new ones)
- `deliveryMode` (optional): `"conversation"`, `"presentation"`, or `"worksheet"`

**update_resource:**
- `id` (required): The resource ID to update
- `name` (optional): New name
- `content` (optional): New markdown content
- `tags` (optional): New tags (replaces existing — must come from the catalog)
- `deliveryMode` (optional): `"conversation"`, `"presentation"`, or `"worksheet"`
- `coverImage` (optional): Image ID to use as the resource cover (shown to students when the lesson starts). The image must already be attached to the resource (use `create_visual`, `generate_image`, `upload_image_from_url`, `prepare_image_upload` + curl, or `create_image` first, then pass the returned ID here). Pass `null` to remove the cover.
- `narration` (optional, worksheet mode): `{ enabled, voice, instructions? }` — read each screen aloud. `voice` is one of Beau's voices, all British: `harriet` (teacher) or `oliver` (tutor), Southern English, the defaults, use these unless asked otherwise; `eleanor` (crisp), `rosalind` (storyteller), `thomas` (narrator), `edward` (older, steady), `isla` (Glasgow), `jack` (Manchester). The accent is the voice's. `poppy` and `alfie` are young-sounding, for children's parts in a play. `instructions` steers tone and pace only ("Warm and calm, steady pace"): don't ask for an accent there. (Old OpenAI names such as `marin` still work and are moved to the nearest voice on the next generate.) For a **playscript**, add `cast`: a voice per character, keyed by the name as written (`{"AMARA": "poppy", "JONAH": "alfie", "MR OKAFOR": "edward"}`); `voice` is then the narrator. Then call `generate_narration`.
- `worksheet` (optional, worksheet mode): `{ timeLimitMinutes, allowPractice? }`: a **timed paper**. Use the real paper's minutes (SATS arithmetic 30, reasoning 40, reading 60, grammar and punctuation 45); `allowPractice` (default true) lets the student also do it untimed with feedback. In a timed paper the student moves freely, changes answers, gets no hints or second tries, and sees marks and right answers only after handing in, with each missed question's **hint** shown as how to work it out (so give every question a hint; the description is for the tutor and never shown). Recorded (`voice`) questions are left out. The student's extra time (25% or 50%) is added. `null` makes it untimed again.

**generate_narration** (narrated worksheets):
- `resourceId` (required): A worksheet resource with `narration.enabled`
- **Playscripts** (with `narration.cast`): write each turn on its own line as `NAME: words`, the name in capitals (a numbered list is fine). The line is read in that character's voice and the name is not spoken; a bracketed direction in the line, `*(holding her nose)*`, shapes how it is said and is not read; a direction on its own line (`*AMARA sighs.*`) is read by the narrator. Two characters talking in a row are recorded together, so it sounds like a conversation.
- Speaks every screen (a heading starts a screen; picture-only screens are silent) and stores one clip per screen. Clips are made a few a minute, so a long worksheet takes a couple of minutes. A quiz screen reads its question, plus the options for single/multiple choice; ordering, matching, fill-in-the-blank and freetext answers are never read. Only screens whose words changed since the last run are re-spoken; a new voice or instructions redoes them all. **Call it again after every content or quiz edit** — an edited screen is silent until you do.
- Write narrated screens **for the ear**: the screen's text *is* the script, read aloud exactly. Short sentences, one idea and one picture per screen, roughly 40–120 words. Avoid tables, symbols and abbreviations the voice would stumble on. Max 4096 characters a screen.
- A narrated worksheet plays as a slideshow that **fits each screen to the window**: the picture shrinks to the space the words leave, so a long screen means a small picture (especially on phones). Keep screens short; split with a heading rather than letting one run long.

**generate_image** (preferred for custom illustrations):
- `resourceId` (required): Resource to attach the image to
- `prompt` (required): Text prompt describing the educational image to generate (max 4000 chars)
- `description` (optional): What the image shows (important for bot)
- `question` (optional): Question to ask about the image
- `answer` (optional): Expected answer
- `hint` (optional): Help for students
- `botVisible` (optional): If true, bot can see the image

**create_text_image** — **DEPRECATED. Do not use.** To render a word, phrase, label or key
term, use the `text` visual instead: `create_visual(resourceId, "text", { text: "...", … })`. It
renders the same inline formatting (`_underline_`, `*italic*`, `**bold**`, `[highlight]`,
`{red:colored}`), is vector instead of a raster PNG, is teacher-editable, and supports the org logo.

**upload_image_from_url** (preferred for remote use):
- `resourceId` (required): Resource to attach image to
- `url` (required): Public URL of the image to download
- `name` (required): Image filename
- `description` (optional): What the image shows (important for bot)
- `question` (optional): Question to ask about the image
- `answer` (optional): Expected answer
- `hint` (optional): Help for students
- `botVisible` (optional): If true, bot can see the image

**create_image:**
- `resourceId` (required): Resource to attach image to
- `name` (required): Image filename
- `mimeType` (required): `"image/png"`, `"image/jpeg"`, `"image/svg+xml"`, or `"application/pdf"`. For SVG, prefer the dedicated `create_svg` tool (it takes raw markup, no base64).
- `data` (required): Base64-encoded image data
- `description` (optional): What the image shows (important for bot)
- `question` (optional): Question to ask about the image
- `answer` (optional): Expected answer
- `hint` (optional): Help for students
- `botVisible` (optional): If true, bot can see the image

**create_visual** (authored visual tool — renders as crisp SVG, no AI):
- `resourceId` (required): Resource to attach the visual to
- `kind` (required): One of `"number_line"`, `"fraction"`, `"grid"`, `"timeline"`, `"math"`, `"text"`, `"counters"`, `"clock"`, `"ten_frame"`, `"bar_chart"`, `"base_ten"`, `"money"`, `"phoneme_frame"`, `"place_value"`, `"chart"`, `"function_graph"`, `"geometry"`, `"coordinate_grid"`, `"box_plot"`, `"probability_tree"`, `"atom"`, `"ph_scale"`, `"syllable_split"`, `"onset_rime"`, `"writing_area"`, `"passage"`, `"written_method"`, `"bar_model"`, `"pie_chart"`, `"circuit"`, `"science_diagram"`, `"sorting_key"`, `"light_rays"`, `"process"`, `"scale"`, `"protractor"`, `"cubes"`, `"solid"`, `"part_whole"`, `"fraction_wall"`, `"venn"`, `"carroll"`, `"tally"`, `"pictogram"`, `"food_web"`, `"states_of_matter"`, `"moon_phases"`, `"forces"`, `"periodic_table"`
- `config` (required): Kind-specific JSON object (shapes below). Add `"logo": true` to render the org logo above the visual.
- `question`, `answer`, `hint` (optional): let the bot quiz the student on the visual, exactly like an image. **Do not set a description** — the bot is given one regenerated from the `config` every lesson, so it always matches what's drawn; and there is no `botVisible` (a vector/text visual is always legible).
- Returns an image ID — **embed it in the content with `::visual{#id}`** (mirrors `::quiz{#id}`). A visual ID can also be passed as a `create_quiz` `image` or a `update_resource` `coverImage`.

Per-`kind` `config` shapes:
```jsonc
// number_line — marks may be numbers or strings; highlights = up to 4 points, auto-coloured red/blue/green/pink in order (legacy single "highlight" still works)
{ "from": 0, "to": 10, "marks": [0, 2, 4, 6, 8, 10], "highlights": [3, 7] }
// fraction — style: "bar" | "circle"; showValue:false hides the n/d label (name-the-fraction quiz)
{ "num": 3, "den": 4, "style": "bar", "showValue": true }
// grid — rows of cells; optional header per row; optional highlighted cells
{ "cols": ["1", "2", "3"], "rows": [{ "header": "x2", "cells": [2, 4, 6] }], "highlight": [{ "row": 0, "col": 1 }] }
// timeline — SHORT labels: up to 20 characters ("Darwin's voyage", not "Darwin sails round the world") and short dates, 3 to 6 events. The spacing is even, not to scale. Longer labels wrap onto more lines and are harder to read: put the detail in the lesson, not on the line.
{ "events": [{ "date": "1969", "label": "Moon landing" }, { "date": "1989", "label": "Web invented" }] }
// math — KaTeX / LaTeX
{ "tex": "\\frac{1}{2} + \\frac{1}{3}" }
// text — font: "beginner" | "comic" | "standard"; inline _u_ *i* **both** [hl] {red:color}. ONE word/phrase/label only — NO newlines or multi-line lists; a literal \n will NOT break the line (use separate text visuals or a grid for several lines)
{ "text": "cat", "color": "#333333", "font": "beginner" }
// counters — a single emoji, count 1-99. arrange: rows (default: rows of ten split into fives, easy to count;
// perRow 1-12 makes an array, 3 rows of 4 for 3 × 4) | groups (ringed groups of groupSize, default 5: sharing and
// grouping) | scattered (loose, for counting practice)
{ "emoji": "🍎", "count": 5 }
{ "emoji": "🍪", "count": 12, "perRow": 4 }
{ "emoji": "🍓", "count": 15, "arrange": "groups", "groupSize": 3 }
// clock — 12-hour face; hours 0-23, minutes 0-59; showMinuteTicks optional (default true)
{ "hours": 3, "minutes": 15, "showMinuteTicks": true }
// ten_frame — 0-20 counters in a 2x5 frame (two frames above 10); color optional
{ "count": 7, "color": "#E53935" }
// bar_chart — unit + color optional; showValues:false hides value labels (read heights off the axis) for a quiz
{ "bars": [{ "label": "Cats", "value": 4 }, { "label": "Dogs", "value": 6 }], "unit": "children", "showValues": true }
// base_ten — Dienes blocks for place value, 0-999
{ "value": 124 }
// money — coins/notes in MINOR units (pence/cents); currency GBP|USD|EUR (default GBP); showTotal:false hides the total (adding-up quiz)
{ "coins": [200, 200, 20, 20, 5], "currency": "GBP", "showTotal": true }
// phoneme_frame — one grapheme per sound (phonics sound buttons)
{ "graphemes": ["sh", "i", "p"] }
// place_value — digits in place columns; up to 3 decimal places (t, h, th columns after the point);
// decimals 0-3 pads (2.5 with 2 → 2.50); columns optional, for the whole-number places (derived if omitted).
// highlight picks out one or more columns in yellow: M, HTh, TTh, Th, H, T, O, then t, h, th (capitals matter:
// T is tens, t is tenths); only places the chart shows.
// Commas are drawn from 10,000 up. separator: "comma" also shows one from 1,000, "none" hides them,
// "point" writes 352.816 with a decimal comma, for countries that do.
// Use it, never a grid, for a decimal place value chart.
{ "value": 352816, "highlight": ["TTh"] }
{ "value": 2.735 }
{ "value": 3406, "columns": ["Th", "H", "T", "O"] }
// chart — a full Chart.js spec (the most flexible kind). type one of
//   bar|line|pie|doughnut|radar|polarArea|scatter|bubble. Pure data only: no URLs, max 50KB.
{ "spec": { "type": "bar", "data": { "labels": ["Jan", "Feb"], "datasets": [{ "label": "Rain", "data": [42, 35] }] }, "options": {} } }
// function_graph — plot y=f(x), up to 6; explicit * (2*x); funcs sin cos tan sqrt abs exp ln log; consts pi e.
// points: marked on the graph (roots, a turning point, where two lines cross), labelled with their coordinates
// unless "label" is given; work them out exactly, they're drawn where you say. xLabel/yLabel: axis names.
{ "functions": ["x^2", "2*x+1"], "xMin": -5, "xMax": 5 }
{ "functions": ["x^2-5*x+6"], "xMin": -1, "xMax": 6, "points": [{ "x": 2, "y": 0, "label": "A" }, { "x": 3, "y": 0, "label": "B" }], "xLabel": "x", "yLabel": "y" }
// geometry — labelled polygon; coords auto-scale (give TRUE proportions); vertices indexed from 0; side i = vertex i → i+1.
// rightAngles: vertex indices. angles: an arc with the label INSIDE the corner; from/to (vertex indices) pick the arms,
// default its neighbours (a dent gets its reflex angle). heights: a dashed perpendicular from vertex `from` to side `side`,
// with a right-angle mark; the side is extended dashed when the foot is outside (obtuse triangle, parallelogram). Use it for
// every area height, never a labelled extra edge. segments: extra lines between vertices (diagonals, rays), label/dashed.
// outline:false draws only the segments (angles on a straight line, at a point, vertically opposite).
// circles: in the same coordinates, with a radius or diameter drawn and labelled; vertices may be [] for a circle alone.
// Use geometry, not create_svg, for angle, area and circle diagrams.
{ "vertices": [{ "x": 0, "y": 0, "label": "A" }, { "x": 4, "y": 0, "label": "B" }, { "x": 0, "y": 3, "label": "C" }], "sideLabels": ["4 cm", "5 cm", "3 cm"], "rightAngles": [0] }
{ "vertices": [{ "x": 0, "y": 0 }, { "x": 9, "y": 0 }, { "x": 12, "y": 5 }, { "x": 3, "y": 5 }], "sideLabels": ["9 cm"], "heights": [{ "from": 3, "side": 0, "label": "5 cm" }] }
{ "vertices": [{ "x": 0, "y": 0, "label": "A" }, { "x": 7, "y": 0, "label": "B" }, { "x": 2, "y": 4, "label": "C" }], "angles": [{ "at": 0, "label": "63°" }, { "at": 2, "label": "x" }] }
{ "outline": false, "vertices": [{ "x": -5, "y": 0 }, { "x": 5, "y": 0 }, { "x": 0, "y": 0 }, { "x": -2, "y": 4.5 }], "segments": [{ "from": 0, "to": 1 }, { "from": 2, "to": 3 }], "angles": [{ "at": 2, "label": "x", "from": 1, "to": 3 }, { "at": 2, "label": "68°", "from": 3, "to": 0 }] }
{ "vertices": [], "circles": [{ "x": 0, "y": 0, "r": 5, "label": "O", "line": "diameter", "lineLabel": "22 cm" }] }
// coordinate_grid — squared grid, one unit the same both ways. xMin/xMax/yMin/yMax (default -5 to 5).
// axes: origin (default: through (0, 0), four quadrants) | edges (along the bottom and left: first quadrant, a graph
// from 0) | none (squared paper, no axes or numbers). step: gridline spacing. xLabel/yLabel: axis names.
// points: dots, labelled with their coordinates unless "label" is given. segments: lines, "dashed": true for a
// mirror line (named near its "to" end). shapes: polygons by their corners (up to 8) for translation, reflection
// and rotation: label them A and B, dashed for the image to find.
{ "points": [{ "x": 2, "y": 3, "label": "A" }], "segments": [{ "from": [0, 0], "to": [2, 3] }] }
{ "axes": "edges", "xMin": 0, "xMax": 10, "yMin": 0, "yMax": 8, "points": [{ "x": 3, "y": 5, "label": "A" }] }
{ "xMin": -6, "xMax": 6, "yMin": -5, "yMax": 5, "shapes": [{ "points": [[-5, 1], [-2, 1], [-4, 4]], "label": "A" }], "segments": [{ "from": [0, -5], "to": [0, 5], "label": "mirror line", "dashed": true }] }
// box_plot — five-number summary
{ "min": 2, "q1": 5, "median": 7, "q3": 10, "max": 14, "label": "Scores" }
// probability_tree — recursive branches with probabilities
{ "branches": [{ "label": "Red", "prob": "1/2", "branches": [{ "label": "Red", "prob": "1/2" }, { "label": "Blue", "prob": "1/2" }] }] }
// atom — Bohr model; electrons per shell
{ "protons": 11, "neutrons": 12, "electrons": [2, 8, 1] }
// ph_scale — 0-14
{ "value": 7 }
// syllable_split — phonics: one chunk per syllable
{ "syllables": ["but", "ter", "fly"] }
// onset_rime — phonics: onset may be empty (e.g. "at")
{ "onset": "str", "rime": "ing" }
// writing_area — WORKSHEET blank answer space (size: "sentence" | "paragraph" | "multi_paragraph"; label optional). Print-first.
{ "size": "paragraph", "label": "Your answer" }
// passage — a READING PASSAGE: numbered paragraphs as in a SATS booklet (1-30, each up to 2000 chars); [highlight] _underline_ *italic*.
// firstNumber shows one paragraph with its number in the whole text; caption is a line underneath.
// The text: original writing, or a public-domain classic (UK: the author died more than 70 years ago, counted from
// 1 January; e.g. Kipling, Rossetti, Stevenson, Lear), named with its year. Never a living or recent author's text, even an extract.
{ "title": "The Lighthouse", "paragraphs": ["First paragraph…", "Second…"], "numbered": true, "firstNumber": 1, "caption": "Text 1" }
// written_method — a calculation SET OUT AS ON SQUARED PAPER (SATS arithmetic), worked out from the numbers
// (carries, exchanges, remainders always right). method: column_add (2-4 numbers, decimals line up) |
// column_subtract (first the larger) | short_multiply (× one digit; a decimal first number, 5.38 × 4) | long_multiply (× 2+ digits) |
// short_divide (÷ up to 99; a decimal first number, 9.36 ÷ 4) | long_divide (÷ 2+ digits). show: "worked" (a worked example) | "working"
// (answer left in boxes) | "blank" (numbers set out for the student). remainder: "r" | "decimal" (≤ 3 places).
// Use it for every written method, never a grid. Numbers as strings, no commas.
{ "method": "long_divide", "numbers": ["7248", "24"], "show": "worked", "remainder": "r" }
// bar_model — the SATS bar model; every bar drawn to ONE scale by value, lined up on the left. total: a brace over the bar
// ("?" when the whole is unknown). A part: label inside, dashed for the unknown or a difference, shaded for the part taken,
// repeat for equal parts. Several bars with names make a comparison model. Give real proportions even when the label is "?".
{ "bars": [{ "parts": [{ "value": 12750, "label": "12,750 m" }, { "value": 8960, "label": "8,960 m" }, { "value": 3290, "label": "?", "dashed": true }], "total": "25,000 m" }] }
{ "bars": [{ "label": "Sam", "parts": [{ "value": 30, "label": "30" }] }, { "label": "Lola", "parts": [{ "value": 30, "label": "30" }, { "value": 15, "label": "?", "dashed": true }], "total": "45" }] }
{ "bars": [{ "parts": [{ "value": 1, "repeat": 3, "shaded": true }, { "value": 1, "repeat": 2 }], "total": "5 m" }] }
// pie_chart — each slice's label and value WRITTEN ON IT (small slices outside), clockwise from 12 o'clock, sized by value.
// show: value (default) | percent | fraction | angle | none (labels only: read the sizes for a question). Use it, not chart, for a pie chart.
{ "slices": [{ "label": "Guitar", "value": 120 }, { "label": "Piano", "value": 90 }, { "label": "Drums", "value": 150 }], "show": "angle", "title": "Favourite instrument" }
// circuit — SERIES circuits in the standard symbols, one loop each, up to 3 side by side to compare. Components in order round
// the loop, cells first (up to 4, then up to 6 more): cell | lamp | buzzer | motor | switch_open | switch_closed | gap.
// A cell may have volts (default 1.5) or reversed: true (find the fault). label replaces a name ("?"). names:false hides names.
// working:true shows lamps lit, buzzers sounding, motors turning, worked out from the circuit; leave it out to ask "what will happen?".
// ALWAYS use it for a circuit: never create_svg or generate_image.
{ "circuits": [{ "title": "A", "components": [{ "type": "cell" }, { "type": "lamp" }] }, { "title": "B", "components": [{ "type": "cell" }, { "type": "cell" }, { "type": "lamp" }] }], "working": true }
// science_diagram — a ready-drawn, accurate picture with its parts labelled. picture and its part ids:
//   circulation (to_lungs, heart_right, from_body, lungs, from_lungs, heart_left, to_body, body)
//   heart (vena_cava, right_atrium, right_ventricle, aorta, pulmonary_artery, pulmonary_vein, left_atrium, left_ventricle)
//   blood_vessels (artery, capillary, vein, artery_wall, capillary_wall, vein_wall, valve) · blood (red_cell, platelet, white_cell, plasma)
//   flower (petal, anther, filament, sepal, stigma, style, ovary, ovule, stalk) · plant (leaf, roots, flower, stem)
//   insect (antenna, leg, wing, head, thorax, abdomen) · spider (leg, spinnerets, front, abdomen)
// show: names (default) | numbers | none. parts: label only these. ask: these show "?" for the student to name.
{ "picture": "heart", "parts": ["aorta", "left_ventricle", "right_ventricle"], "ask": ["aorta"] }
// sorting_key — a classification key of yes/no questions, top down, up to 8 endings; name "?" leaves one to work out.
// Ask about things that can be seen ("Does it have six legs?"), never opinions ("Is it big?").
{ "tree": { "question": "Does it have a backbone?", "yes": { "name": "Frog", "emoji": "🐸" }, "no": { "question": "Does it have legs?", "yes": { "name": "Beetle" }, "no": { "name": "Worm" } } } }
// light_rays — scene: source (light straight to the eye) | object (how we see things) | cards (holes in cards; aligned:false moves one)
// | mirror (angle 20-65 from the dashed line) | periscope | shadow (position 0.3-0.9 of the way to the screen; drawn to scale).
// rays: show | hide (ask first) | wrong (source and object: light leaving the eye, to put right).
{ "scene": "object", "source": "lamp", "object": "book", "rays": "hide" }
// process — 2 to 8 steps with arrows. shape: line (default) | cycle (clockwise). direction (a line): auto (default, fits the screen) | across | down.
// ask: steps (counted from 1) shown as "?". numbers:false for a food chain, whose arrows go from the eaten to the eater.
{ "shape": "cycle", "title": "The water cycle", "steps": [{ "text": "Evaporation" }, { "text": "Condensation" }, { "text": "Rain or snow falls" }, { "text": "Water flows to the sea" }], "ask": [2] }
// scale — reading scales (KS2 SATs): thermometer | jug | ruler | weighing (dial kitchen scale). step = gap between
// NUMBERED marks; divisions = small divisions between them (each worth step/divisions). value = the reading; ruler: the
// object's right end, "from" its left end (start it off 0 so they subtract), "object" an emoji/word (default a pencil).
// showValue writes the reading (default off: the student reads it). (max-min)/step must be whole.
{ "instrument": "thermometer", "min": -20, "max": 40, "step": 10, "divisions": 5, "value": -6, "unit": "°C" }
// protractor — an angle (0–180°) with a protractor over it, both scales: inner 0 on the right, outer 0 on the left. base: which
// way the first arm points (default right), so the student must pick the scale that starts at 0 on that arm. label names the
// angle; showReading writes its size (default off: the student measures). protractor: false = just the angle, to estimate/classify.
{ "angle": 125, "base": "left", "label": "a" }
{ "angle": 65, "protractor": false, "label": "b" }
// cubes — a model built from unit cubes, for volume by counting. EITHER size [long, wide, high] (a cuboid) OR heights: the height
// of each stack, a row at a time from the BACK, each left to right (0 = a gap; at most 10 each way). Put taller stacks at the back
// and on the left: one whose top is hidden is refused. unit "cm"/"m" adds "Each cube is 1 cm³"; showSize writes a cuboid's sizes;
// layers lifts the layers apart. views: "front", "side" (from the right), "above", drawn flat; viewLabels "letters" = A, B, C to
// match; model false = only the views. The total is never written; you are told it, and how many cubes are out of sight.
{ "size": [4, 3, 2], "unit": "cm", "layers": true }
{ "heights": [[3, 1, 1], [1, 0, 0]], "views": ["front", "side", "above"] }
// solid — a 3-D shape, its net, or both (view "solid" default | "net" | "both"). shape: cube, cuboid, triangular_prism,
// pentagonal_prism, hexagonal_prism, square_pyramid, triangular_pyramid, cylinder, cone, sphere (no net). Sizes only for a cuboid
// (all three) or a cube (length only); ask writes "?" for one. showName writes its name (default off: the student names it).
// Use it, never geometry, for a 3-D shape.
{ "shape": "cuboid", "length": 5, "width": 3, "height": 4, "unit": "cm", "ask": "height" }
{ "shape": "triangular_prism", "view": "net" }
// part_whole — the part–whole model (Years 1–4): the whole above its 2–5 parts; "?" (or "") is an empty space to fill in.
// layout "cherry" (default, circles joined by lines) or "bar" (a bar over equal boxes, not to scale: use bar_model for that).
{ "whole": "10", "parts": ["6", "?"] }
{ "whole": "?", "parts": ["20", "35", "45"], "layout": "bar" }
// fraction_wall — equivalent fractions (Years 3–6): each row one whole in equal pieces labelled 1/den, top to bottom (≤ 12 rows,
// each 1–12). shade the first count pieces of a row; line = a dashed upright line at that fraction of the width (0.6667 for 2/3)
// to line rows up. labels "none" hides the 1/den labels. Without shade, every row is a pale colour (a plain wall).
{ "rows": [1, 2, 3, 4, 5, 6, 8, 10, 12] }
{ "rows": [1, 2, 4, 8], "shade": [{ "den": 2, "count": 1 }, { "den": 4, "count": 2 }, { "den": 8, "count": 4 }], "line": 0.5 }
// venn — 2 or 3 overlapping circles in a rectangle, each set named outside its circle. An item's "in" lists the sets it
// belongs to ([0, 1] = the overlap, [] = outside every circle); it is drawn exactly in that region. Up to 24 short items;
// "?" in red for one to work out. box labels the rectangle (everything being sorted). Leave items out to sort into.
{ "sets": ["multiples of 2", "multiples of 3"], "items": [{ "text": "6", "in": [0, 1] }, { "text": "4", "in": [0] }, { "text": "9", "in": [1] }, { "text": "5", "in": [] }], "box": "numbers 1 to 10" }
// carroll — a Carroll diagram: columns are a property and its opposite ("even" / "not even"); rows (optional) a second
// property, making a 2×2 grid. Each item has col 0|1 (and row 0|1). Leave items out, or use "?", for the child to sort.
{ "columns": ["even", "not even"], "rows": ["more than 10", "not more than 10"], "items": [{ "text": "12", "col": 0, "row": 0 }, { "text": "7", "col": 1, "row": 1 }, { "text": "?", "col": 0, "row": 1 }] }
// tally — a tally chart: marks in gates of five (four strokes, the fifth across). count 0–60 a row, up to 12 rows.
// showTotals adds the frequency column (leave it off when the child is to count the marks). headers default ["", "Tally", "Frequency"].
{ "rows": [{ "label": "Dog", "count": 8 }, { "label": "Cat", "count": 12 }, { "label": "Fish", "count": 3 }], "showTotals": true, "headers": ["Pet", "Tally", "Frequency"], "title": "Our pets" }
// pictogram — one symbol (an emoji) stands for per; a value in between ends with PART of a symbol (quarters when per
// divides by 4, halves when by 2: pick values the parts show exactly). A key "🍎 = 4 apples" is drawn below
// (keyText is the noun; showKey: false hides it for a "what does one stand for?" question). Up to 10 rows.
{ "rows": [{ "label": "Monday", "value": 12 }, { "label": "Tuesday", "value": 6 }, { "label": "Wednesday", "value": 9 }], "symbol": "🍎", "per": 4, "keyText": "apples", "title": "Apples picked" }
// food_web — food chains as a web, laid out in levels (producers at the bottom); eats: [eaten, eater] index pairs, arrows point from food to eater (the energy's way); ask: indexes shown as "?"
{ "organisms": [{ "name": "Grass", "emoji": "🌱" }, { "name": "Rabbit", "emoji": "🐇" }, { "name": "Fox", "emoji": "🦊" }], "eats": [[0, 1], [1, 2]], "title": "A food chain" }
// states_of_matter — Year 4 particle diagrams (solid block, liquid jumbled at the bottom, gas spread out); changes: melting/freezing, evaporating/condensing arrows; ask: states shown as "?"
{ "states": ["solid", "liquid", "gas"], "changes": true }
// moon_phases — the Moon's phases as seen from the UK (waxing lit on the right), named, four to a row; phases: which/order (default all 8); ask: positions (0 = first) named "?"
{ "phases": ["new", "waxing_crescent", "first_quarter", "waxing_gibbous", "full", "waning_gibbous", "last_quarter", "waning_crescent"], "ask": [4] }
// forces — Year 5 force arrows on an object; each from the middle of its side, length = size 1–5 (default 3), label at the tip; object: emoji (default a box); surface: ground | water | none; equal sizes opposite = balanced
{ "object": "🪂", "objectLabel": "Parachutist", "forces": [{ "direction": "down", "size": 4, "label": "gravity" }, { "direction": "up", "size": 4, "label": "air resistance" }] }
// periodic_table — the real periodic table (data built in: never list elements yourself); range all | first20 | main (first20 or main fit a phone); colour category | metals (with the staircase) | state | none; show symbol | symbol_number | full; highlight [symbols] rings them; blank [symbols] shows "?"; focus "Na" draws one large as a labelled key (with blank: name it from its numbers); labels uk (1–7, 0) | iupac | none
{ "range": "first20", "colour": "category", "highlight": ["Li", "Na", "K"] }
```

**update_visual:**
- `resourceId` (required), `imageId` (required)
- `config` (optional): replaces the whole config; must match the visual's existing `kind` (kind is immutable — delete and recreate to change it)
- `name`, `question`, `answer`, `hint` (optional). No `description`/`botVisible` — see create_visual.

**create_quiz:**
- `resourceId` (required): Resource to attach quiz to
- `question` (required): Question text
- `questionType` (required): `"single"`, `"multiple"`, `"freetext"`, `"ordered_list"`, `"matching"`, `"fill_in_blank"`, `"tap_words"` or `"written_method"`
- `answers` (for single/multiple/ordered_list): Array of `{id, text, isCorrect}`. For matching: `{id, text, isCorrect, matchText}`
- `expectedAnswer` (for freetext): Correct answer
- `inputRestriction` (for freetext): `"text"`, `"integer"`, `"decimal"`, `"fraction"`, `"mixed_number"`, or `"voice"` (a spoken answer: **presentations and worksheets, never conversation lessons**, see below)
- `numericMin` (optional): Minimum allowed value for numeric inputs (integer, decimal, fraction)
- `numericMax` (optional): Maximum allowed value for numeric inputs (integer, decimal, fraction)
- `allowNegative` (optional): Whether negative values are accepted (default: true)
- `evaluationCriteria` (optional): AI grading guidelines
- `retryLimit` (optional): Max attempts
- `marks` (optional, default 1, up to 10): what the question is worth. Match the paper: "(2 marks)" in a question means `marks: 2`. A **freetext** question worth more than 1 is marked **out of its marks** (part marks), so write `evaluationCriteria` as a **mark scheme**: each creditworthy point and what earns each mark (e.g. "1 mark: a point about how she feels. 2 marks: the point plus a quotation as evidence. Accept …"). Other types earn all or none, except a written method (a method mark, see below). Worksheets total marks, not questions.
- `hint` (optional): Guidance for wrong answers
- `description` (optional): When the bot should present this quiz
- `exactMatch` (freetext only): grade the answer EXACTLY against `expectedAnswer` (case + punctuation count) with deterministic feedback, instead of lenient AI grading. **This is the flag that turns a freetext quiz into a spelling/dictation quiz** — see the recipe below.
- `image` (optional): Illustration image ID — see **Quiz Illustrations** below. The image must already be attached to the same resource.

#### Spoken answers: the tutor asks aloud (conversation lessons)

**NEVER create an `inputRestriction: "voice"` quiz in a conversation lesson.** The student is already talking with the tutor, so a recording box interrupts the conversation and often makes them answer twice. `create_quiz` refuses it, and `check_lesson` reports any that are left (`recorded_answer`). Instead:

- **To explain, predict, give a view or talk something through:** write the question into the lesson content for the tutor to ask. Give the question, what a good answer includes, what to ask if something is missing, and the picture or passage it needs (`::visual{#id}`).
- **To check something on screen:** use a question the student types, taps or drags: `fill_in_blank`, `ordered_list`, `matching`, `single`, `tap_words`, or typed `freetext`.
- **Say it, then write it:** have the student talk the answer through, then give **one** typed question. Never add a voice quiz before a typed quiz that asks the same thing.
- Keep enough on-screen questions to mark, especially in an independent check: a spoken answer is in the transcript but isn't marked on its own.
- Don't write "the voice question" or "answer aloud in the quiz" in the content: the tutor would look for a quiz that isn't there.

```
Then ask: "Very few living things ever became fossils. Why not?" Let the student answer in
their own words. Listen for the idea that most things rot away or get eaten before mud or
sand can bury them. If they're stuck, ask what usually happens to a dead animal that isn't
buried.
```

#### Recipe: a recorded-answer (voice) quiz — presentations and worksheets

In a **presentation** the tutor narrates one-way and no mic is open, so a recorded answer is the only way the student can speak: **use them here**, to get the student talking. They get a **Record** button, and can listen back and re-record as often as they like before submitting. The answer is transcribed and graded by the same AI grader used for typed freetext.

```json
{
  "questionType": "freetext",
  "inputRestriction": "voice",
  "question": "In your own words, explain why the seasons change.",
  "expectedAnswer": "The Earth's axis is tilted, so different hemispheres get more direct sunlight at different times of year.",
  "evaluationCriteria": "Accept natural spoken phrasing, hesitations and self-corrections. Look for the tilted axis and the amount/directness of sunlight. Do not require the word 'hemisphere'. Ignore grammar and word order."
}
```

Rules:
- `expectedAnswer` is **still required** — grading works exactly as it does for typed freetext.
- Write `evaluationCriteria` **for speech**: accept fillers ("um", "like"), false starts and self-corrections, and never require exact wording. A transcript of a confident spoken answer rarely reads like written prose.
- **Never set `exactMatch`** on a voice quiz. Transcription is not reliable enough for exact spelling comparison — for spelling, use the dictation recipe below (listen and *type*) instead.
- Keep the expected answer to something sayable in under two minutes; recordings are capped at 120 seconds.
- Suits answers worth rehearsing: reading aloud, language practice, a prepared definition.
- In **Worksheet** mode there is no recorder at all: the question renders on screen and prints as a "🗣️ Speak your answer aloud" prompt with ruled lines, and is not auto-graded.
- Both the teacher and the student can play the recording back from the lesson transcript.
- `showTranscript` (default `true`) controls whether the student is shown the words we heard. **Set it to `false` for speak-then-type items** — a question that asks them to SAY a phrase, followed by one asking them to TYPE the same phrase. Printing the transcription answers the typing half for them. With it off the words stay hidden AND the tutor is instructed not to repeat, spell or hint at them; you still see the transcript in the lesson record.
- **Unless hidden, the student always sees what was transcribed** after submitting. A misheard student can see that's what happened rather than being confused by feedback that doesn't fit their answer. The text is held on a reading-speed estimate from the student's **age**, so an accurate date of birth on the student profile matters here; with none we assume 10.

**Voice vs dictation** — they are opposites, don't confuse them: a voice quiz is *student speaks, AI grades the meaning*; a dictation quiz is *student listens, types, graded exactly*.

#### Recipe: a spelling or dictation quiz (end-to-end)

A spelling/dictation quiz = the student **hears** a word or sentence and **types** it; grading is exact. Build it in three steps:

1. **Make the audio prompt** — `generate_audio({ resourceId, text: "<the word or sentence>", name: "..." })`. Returns an image id. The `text` is the answer spoken aloud; it is never shown to the student and never sent to the bot, so it can't leak.
2. **Create the quiz** — `create_quiz({ resourceId, questionType: "freetext", inputRestriction: "text", exactMatch: true, expectedAnswer: "<the word or sentence>", question: "Listen and type what you hear.", image: <audio id from step 1>, retryLimit: <null for unlimited, or a number> })`. `expectedAnswer` MUST match the audio text exactly (the capitalisation + punctuation you want graded). Leave `evaluationCriteria` off — `exactMatch` ignores it.
3. **Embed it** — put `::quiz{#<quiz id>}` in the markdown where the dictation should happen.

Notes:
- **Words vs sentences** both work — for a sentence, include the exact capital letter + full stop in both `text` and `expectedAnswer`; the deterministic feedback calls out "Check your capital letters" / "You forgot the full stop" / "You got N letters wrong".
- **Voice and accent:** the accent is the voice's. For UK spelling use a Southern English voice (`harriet`, the default, or `oliver`); `isla` (Glasgow) and `jack` (Manchester) are for stories, not dictation. `instructions` sets tone and pace only (default: "Clear and calm, at a steady pace. Say each word naturally, without stressing its spelling."). `speed` is approximate: below 0.8 is read slowly, above 1.2 quickly. Listen to every clip before publishing.
- **Test-style dictation** (as in the KS2 spelling paper): the clip says "The word is *necessary*. *It isn't necessary to bring a coat.* The word is *necessary*." and the question shows the sentence with a gap ("It isn't ______ to bring a coat."); `expectedAnswer` is the word alone.
- `exactMatch` only applies to `inputRestriction: "text"` (not numeric inputs).
- Use `retryLimit: null` (unlimited) for practice; a number to cap attempts.
- To make a whole **dictation lesson**, repeat steps 1–3 per phrase (one audio + one quiz each), under headings like `## Phrase 1`, and the bot reads the instruction, plays each clip, and checks the typed answer.

**update_quiz:**
- `resourceId` (required): The resource the quiz belongs to
- `id` (required): The quiz ID to update
- All other fields from `create_quiz` are optional — omitted fields are left unchanged
- Use this to fix typos, change answers, or attach an illustration image after the image has been generated
- Pass `image: null` to remove an existing illustration image

**create_course:**
- `name` (required): Course name
- `description` (optional): Course description
- `tags` (optional): Array of tags
- `progressionType` (optional): `"flexible"`, `"sequential"`, or `"random"`
- `openEnrollment` (optional): If true, students can self-enroll from the course catalog
- `defaultTeacher` (optional): User ID of the teacher assigned to self-enrolled students (required when openEnrollment is true)
- `maxEnrollments` (optional): Maximum number of students who can enroll (null = unlimited)
- `priceCents` (optional): Price in cents for paid courses (requires Stripe Connect)
- `currency` (optional): Currency code for paid courses (e.g., `"GBP"`, `"USD"`, `"EUR"`)
- `teacherOnly` (optional): If true, course is only visible to teachers in the catalog (preview mode)

**export_resource:**
- `resourceId` (required): The resource ID to export
- Returns: Base64-encoded ZIP containing manifest, content, media, and quizzes

**import_resource:**
- `zipData` (required): Base64-encoded ZIP file data matching the format below
- `fileName` (optional): Filename for the ZIP (default: `"import.zip"`)
- Returns: The newly created resource (with ID and name)

### Resource Archive Format (for import/export)

The ZIP file **must** have all files at the root level (no subdirectory wrapper) with this structure:

```
manifest.json        # Required: metadata and file references
content.md           # Required: markdown content with portable tokens
media/               # Media files (images, videos, PDFs)
  media-001.png
  media-002.jpeg
quizzes/             # Quiz definitions
  quiz-001.json
  quiz-002.json
```

**CRITICAL**: Files must be at the ZIP root — NOT inside a subdirectory. A ZIP containing `my-resource/manifest.json` will fail; it must be just `manifest.json`.

#### manifest.json format

```json
{
  "version": 1,
  "exportedAt": "2026-01-01T00:00:00.000Z",
  "resource": {
    "name": "Subtraction on a Number Line",
    "tags": ["maths", "subtraction"],
    "deliveryMode": "conversation"
  },
  "media": [
    {
      "ref": "media-001",
      "filename": "media/media-001.png",
      "name": "Number Line Diagram",
      "mimeType": "image/png",
      "description": "A number line showing 15 - 3 = 12",
      "question": "Where do we land after 3 hops back from 15?",
      "answer": "We land on 12",
      "hint": "Count the arrows backwards",
      "order": null,
      "botVisible": true
    }
  ],
  "quizzes": [
    {
      "ref": "quiz-001",
      "filename": "quizzes/quiz-001.json"
    }
  ]
}
```

Key rules:
- `version` must be `1`
- `media` and `quizzes` are **arrays** (not objects)
- Each media entry must have a `ref` field (e.g. `"media-001"`) matching its portable token in content.md
- Each quiz entry must have a `ref` field (e.g. `"quiz-001"`) matching its portable token in content.md
- Media filenames must match their `mimeType` extension (e.g. `media-001.png` for `image/png`)
- Only `image/png`, `image/jpeg`, and `application/pdf` are supported for images

#### content.md portable tokens

Content must use portable `media://` and `quiz` tokens (NOT database IDs):

```markdown
![media-001](media://media-001)

::quiz{#quiz-001}
```

The importer replaces these tokens with real database IDs after creating the records.

#### Quiz JSON format

Each quiz file (e.g. `quizzes/quiz-001.json`) contains:

```json
{
  "question": "What is 15 - 3?",
  "questionType": "freetext",
  "inputRestriction": "integer",
  "expectedAnswer": "12",
  "numericMin": 0,
  "numericMax": 20,
  "allowNegative": false,
  "evaluationCriteria": "Accept only the number 12.",
  "retryLimit": 3,
  "hint": "Start at 15 and count back 3 hops.",
  "description": "Quiz after the number line example."
}
```

**create_tag:**
- `name` (required): Tag name to create (max 128 chars, lowercase recommended)

**list_course_resources:**
- `courseId` (required): The course ID to list resources for
- Returns: Ordered list of resources with name, tags, order, and bot details (content stripped to save tokens)

**add_resource_to_course:**
- `courseId` (required): Course ID
- `resourceId` (required): Resource ID to add
- `order` (optional): Position in the course (important for sequential courses)
- `bot` (optional): Override the course's default bot for this specific resource
- `deliveryMode` (optional): Override the resource's default delivery mode within this course
- `dueAt` (optional): When the lesson is due (ISO 8601). Already in the course: only the due date changes

**assign_homework** — individual work for one student (never add a student to someone else's homework, and never use a class course for one student's practice):
- `studentId`, `resourceId`, `teacherId`, `botId` (required)
- `dueAt` (optional): ISO 8601, end of the day the teacher names (e.g. `2026-10-24T23:59:59Z`). Omit to leave an existing due date unchanged
- Homework courses are hidden from `list_courses`; the student sees the lesson under "Your homework" and teachers see it flagged once overdue

## Organizing Resources into Courses

Courses group related resources together for students to complete. When creating a course, consider:

### Progression Types

| Type | Behavior | Best For |
|------|----------|----------|
| **Flexible** | Students complete resources in any order | Independent topics, reference materials |
| **Sequential** | Students must follow the specified order | Prerequisite content, building-block skills |
| **Random** | System selects the next resource | Practice drills, varied review |

### Course Design Tips

- **Use sequential progression** when earlier resources teach concepts needed for later ones
- **Use flexible progression** when resources cover independent topics within a theme
- **Set resource order** carefully for sequential courses - use the `order` parameter in `add_resource_to_course`
- **Override the bot** for specific resources if a different AI persona or expertise is needed
- **Override delivery mode** per resource if some topics work better as conversation, presentation, or worksheet
- **Keep courses focused** - 3-8 resources per course is a good range
- **Use consistent tags** across resources and courses for easy organization

### Open Enrollment

Enable open enrollment to let students self-enroll from the course catalog:
- Requires a `defaultTeacher` to be assigned for managing self-enrolled students
- Optionally set `maxEnrollments` to cap capacity
- Set `teacherOnly: true` to preview the course before releasing to students

### Paid Courses

If the organization has Stripe Connect configured:
- Set `priceCents` and `currency` to create a paid course
- Open enrollment must be enabled for paid courses
- Students go through Stripe checkout and are automatically enrolled after payment
- A course in a programme that a subscription plan pays for has **no price of its own**: the plan is what families pay

## Programmes: courses for a year and subject

A **programme** is what a family chooses: a year and subject such as "Year 6 Maths", made of courses in teaching order. Each course is one **block** (a topic, taught in order), **practice** done alongside the blocks (e.g. arithmetic practice), or a **review** of an earlier year.

- **Building a series of courses for one year and subject** (e.g. the blocks of Year 6 Maths): call `list_programmes` first. Add each new course to the matching programme with `add_course_to_programme` (role and position), rather than leaving it loose.
- **No programme yet?** Ask the teacher before creating one with `create_programme` (admins only): name, subject, `yearGroup` (school year, e.g. 6) and a description for parents. A new programme stays hidden from families until it's published.
- **Showing a programme to families:** it must be published, and its courses open: `update_course` with `openEnrollment: true` and `teacherOnly: false` on each. Give the first course a card picture with `generate_course_image`: the programme card uses it.
- **Order matters:** blocks are numbered by their position. Use `set_programme_courses` to reorder the whole list; it removes any course you leave out (the course itself stays).
- **Subscriptions pay for programmes**, not courses. The daily lesson limit is the programme's (`update_programme`). Free lessons and the monthly lesson limit are the plan's, counted across all its programmes; a programme in several plans uses its cheapest plan's free lessons.
- Programmes hold AI-lesson courses only (not in-person tutoring, homework or the sandbox).

## Subscription plans (admins)

A **plan** is a monthly price per student for one or more programmes, e.g. "Year 6 Maths" or a "Year 6 Complete" bundle. Families subscribe, upgrade (e.g. Maths → Complete, from Account › Subscription or the subscribe page), change card and cancel themselves; there are no tools for that. When there's a bundle, make sure it costs less than its parts: families moving up to it pay only the difference.

- **Prices are real.** `create_subscription_plan`, and a price change with `update_subscription_plan`, make live Stripe prices. State the prices back to the user and get a yes before calling. Prices are in pence (1299 = £12.99).
- **A new price is for new subscribers only.** Current subscribers keep the price they joined at. To stop selling a plan without affecting anyone, set `active: false`.
- **Cover the cost of lessons.** A tutor lesson costs the organization roughly £0.40–£0.50 in AI usage (more for long ones); worksheets cost almost nothing. Set `monthlyLessonCap` so a student at the limit still covers their lessons at the plan's price, and at its sibling price. Free lessons are the plan's: a student gets the free lessons of each programme's cheapest plan (e.g. 5 for Maths and 5 for English). The sibling price applies when the account already pays for another student, on any plan.
- **A course in a programme a plan pays for has no price of its own**, and a programme with a priced course can't be added to a plan. Remove the course price first.
- **Keep the homepage true.** Its intro and FAQs are written text: after a price, free-lesson or limit change, or a new programme, update them with `update_homepage` (`faqs` replaces the whole list).
- `grant_complimentary_subscription` gives free access (pilot families, staff); the monthly limit still applies.

## Comments (staff review)

Teachers and admins review lessons with comments, Google Docs style: a thread on some words of a lesson, a question, a visual or the whole lesson, with replies, @mentions, an assignee, and resolve. Comments are for staff only and **never reach the AI tutor or students**.

- `list_comments` (by `resourceId`, `courseId` or `programmeId`; `status` open/resolved/all; `forMe`) shows what reviewers asked for. Each thread's `anchorStatus` says whether its words are still there (`found`), were edited (`changed`) or were deleted (`gone`).
- When asked to work through review comments: read the thread, make the change, then `reply_to_comment` with what you changed and `resolve: true`. Leave a thread open, with a reply, when it needs the reviewer's decision.
- `add_comment` leaves a note for a person to check beside the lesson (e.g. a fact you couldn't confirm). For `quote`, copy the words exactly from the lesson text, without markdown symbols. **Mentioning or assigning emails people once per comment**: don't mention or assign when adding many comments; tell the user instead.

## Lesson checks

`check_lesson` (read-only, by `resourceId`) runs the checks a reviewer would otherwise do by hand. It finds:

- a right answer that is clearly the longest option;
- the right answer in the same place in most single-choice questions (options are not shuffled);
- a hint that contains the answer;
- quoted words in a question about the text that aren't in the lesson's text or passages;
- a placed question that doesn't exist, or a question that is never placed;
- a question worth more than 1 mark whose criteria don't say what earns each mark;
- the same option twice in a choice question;
- a tap-the-words passage over 80 words (long to tap on a phone);
- a matching label over 24 characters, or an ordering item over 32 (too long for a phone);
- a recorded-answer (voice) question in a conversation lesson: the tutor should ask it aloud instead.

It also returns the question count, the mix of types, the total marks and the sign-off.

**Run it after creating or editing a lesson**, and fix every `warning`. Read each `note` and fix it only if it is a real problem: a quoted example sentence is fine, for example. Approving a lesson is a reviewer's action in the editor; there is no tool for it. Any edit after approval shows the lesson as "changed since approval".

## CRITICAL: Embedding Media and Quizzes in Resource Content

After creating images and quizzes, you **MUST** update the resource content to include references to them. Without these references, the bot will NOT display the media or quizzes during delivery.

### Image Reference Syntax

```markdown
![IMAGE_ID](/api/v1/images/IMAGE_ID/data)
```

Example: If `create_image` returns `{ id: 156 }`, insert:
```markdown
![156](/api/v1/images/156/data)
```

### Quiz Reference Syntax

```markdown
::quiz{#QUIZ_ID}
```

Example: If `create_quiz` returns `{ id: 28 }`, insert:
```markdown
::quiz{#28}
```

### Visual Reference Syntax

```markdown
::visual{#VISUAL_ID}
```

Example: If `create_visual` returns `{ id: 91 }`, insert:
```markdown
::visual{#91}
```

The bot displays the visual via `display_media` when it reaches this point in the prose — exactly like images and quizzes.

### Complete Example

```
# Step 1: Create resource
create_resource(
  name: "Introduction to Photosynthesis",
  content: "# Learning Objectives\n\nPlaceholder content...",
  tags: ["science", "biology"],
  deliveryMode: "conversation"
)
# Response: { id: 42, ... }

# Step 2: Upload image from URL
upload_image_from_url(
  resourceId: 42,
  url: "https://example.com/plant-cell.png",
  name: "Plant Cell Diagram",
  description: "Diagram of a plant cell showing chloroplasts",
  question: "Where does photosynthesis occur?",
  answer: "In the chloroplasts",
  hint: "Look for the green organelles",
  botVisible: true
)
# Response: { id: 156, ... }

# Step 3: Create quiz
create_quiz(
  resourceId: 42,
  description: "Test understanding of photosynthesis location",
  question: "In which organelle does photosynthesis take place?",
  questionType: "single",
  answers: [
    { id: "a", text: "Mitochondria", isCorrect: false },
    { id: "b", text: "Chloroplast", isCorrect: true },
    { id: "c", text: "Nucleus", isCorrect: false }
  ],
  retryLimit: 2,
  hint: "It contains chlorophyll, which is green"
)
# Response: { id: 28, ... }

# Step 4: CRITICAL - Update resource with image and quiz references
update_resource(
  id: 42,
  content: "# Learning Objectives\n\nBy the end of this resource, the student should understand photosynthesis.\n\n## What is Photosynthesis?\n\nExplain that plants convert sunlight into energy. Show the diagram:\n\n![156](/api/v1/images/156/data)\n\nDiscuss the diagram with the student.\n\n## Check Understanding\n\nNow test the student's knowledge:\n\n::quiz{#28}\n\n## Summary\n\nReview the key points."
)
```

## Quiz Types

### Single Choice
```json
{
  "question": "What gas do plants absorb?",
  "questionType": "single",
  "answers": [
    { "id": "a", "text": "Oxygen", "isCorrect": false },
    { "id": "b", "text": "Carbon dioxide", "isCorrect": true }
  ],
  "hint": "Think about what humans breathe out"
}
```

### Multiple Choice
```json
{
  "question": "Select ALL ingredients for photosynthesis",
  "questionType": "multiple",
  "answers": [
    { "id": "a", "text": "Sunlight", "isCorrect": true },
    { "id": "b", "text": "Water", "isCorrect": true },
    { "id": "c", "text": "Oxygen", "isCorrect": false }
  ]
}
```

### Open Answer
```json
{
  "question": "Calculate 15% of 80",
  "questionType": "freetext",
  "inputRestriction": "decimal",
  "expectedAnswer": "12",
  "evaluationCriteria": "Accept 12, 12.0, or 12.00"
}
```

### Fraction
```json
{
  "question": "What is 1/2 + 1/6?",
  "questionType": "freetext",
  "inputRestriction": "fraction",
  "expectedAnswer": "2/3",
  "numericMin": 0,
  "numericMax": 1,
  "allowNegative": false,
  "evaluationCriteria": "Accept equivalent fractions (e.g. 4/6, 8/12)"
}
```

For a **mixed number** answer use `"inputRestriction": "mixed_number"` with `"expectedAnswer": "2 3/4"` (whole number, space, fraction): the student gets the fraction box with a whole-number box in front.

A fraction or mixed-number question accepts **any equal value** (4/6 for 2/3; 11/4 for 2 3/4) automatically. When the answer must be in its **simplest form**, set `"exactMatch": true`: then only the lowest-terms value is right (for a mixed number: a whole number and a proper fraction), and a student who gives an equivalent fraction is told to simplify it. Say so in the question ("Give your answer in its simplest form").

### Ordered List
Students drag and drop items into the correct sequence. The answers array order defines the correct sequence — students see items shuffled.
```json
{
  "question": "Put these in order from smallest to largest",
  "questionType": "ordered_list",
  "answers": [
    { "id": "a", "text": "1/2", "isCorrect": false },
    { "id": "b", "text": "0.55", "isCorrect": false },
    { "id": "c", "text": "3/5", "isCorrect": false },
    { "id": "d", "text": "62%", "isCorrect": false }
  ],
  "hint": "Convert everything to decimals to compare"
}
```
Note: `isCorrect` is ignored for ordered_list — the array order IS the correct answer. Minimum 2 items, maximum 10.

**Keep each item very short: at most 32 characters**, so it reads at a glance on a phone. "The layers turn to rock", not "The layers are squashed and turn to rock over millions of years". Put any detail in the question or say it aloud.

### Matching
Students match items from two columns. The left column shows fixed terms, the right column shows shuffled matches that students drag to align correctly.
```json
{
  "question": "Match each part of speech to its example",
  "questionType": "matching",
  "answers": [
    { "id": "a", "text": "verb", "isCorrect": false, "matchText": "jump" },
    { "id": "b", "text": "noun", "isCorrect": false, "matchText": "book" },
    { "id": "c", "text": "adverb", "isCorrect": false, "matchText": "quickly" }
  ],
  "hint": "Think about what each word does in a sentence"
}
```
Note: `isCorrect` is ignored for matching — correct state is when each answer's `matchText` is aligned next to its `text`. Each answer needs both `text` (term) and `matchText` (match). Minimum 2 pairs, maximum 10.

**Keep both sides very short: 1 to 4 words, at most 24 characters each.** The two columns sit side by side on a phone. "Charles Darwin → Wrote a famous book", not "Charles Darwin → Wrote the book On the Origin of Species". When matching sentences (to a sentence type or word class), write short ones: "Close the gate." Shortening must not make two matches both fit one term.

### Fill in the Blank
Students fill in missing words within a sentence. Supports free text input or word bank (dropdown) mode.
```json
{
  "question": "Water freezes at [] degrees Celsius and boils at [] degrees Celsius",
  "questionType": "fill_in_blank",
  "answers": [
    { "id": "a", "text": "0", "isCorrect": true },
    { "id": "b", "text": "100", "isCorrect": true }
  ],
  "hint": "Think about the states of water"
}
```
For word bank mode (dropdown with distractors), set `inputRestriction` to `"word_bank"` and add distractor answers with `isCorrect: false`:
```json
{
  "question": "The [] sat on the []",
  "questionType": "fill_in_blank",
  "inputRestriction": "word_bank",
  "answers": [
    { "id": "a", "text": "cat", "isCorrect": true },
    { "id": "b", "text": "mat", "isCorrect": true },
    { "id": "c", "text": "dog", "isCorrect": false },
    { "id": "d", "text": "hat", "isCorrect": false }
  ]
}
```
Note: Use `[]` in the question to mark blank positions. Correct answers (`isCorrect: true`) map in order to blanks. Distractors (`isCorrect: false`) appear as extra options in word bank mode. Minimum 1 blank.

### Tap the Words
The student **taps words in a short passage** instead of typing them. Use it for **"find and copy"**, "circle" and "underline" questions: no spelling to get wrong, and it's how the test asks. Marked exactly, with no AI.
```json
{
  "question": "Look at paragraph 6. Find and copy one word that shows the old man's hat was worn.",
  "questionType": "tap_words",
  "passage": "He took off his own hat, threadbare and patched, and set it on the last statue's head.",
  "pick": 1,
  "answers": [
    { "id": "a", "text": "threadbare", "isCorrect": true },
    { "id": "b", "text": "patched", "isCorrect": true }
  ]
}
```
- `passage`: the words to tap, plain text (no markdown), copied **exactly** from the lesson: the **one paragraph** the question points to, up to about 80 words, so it fits a phone screen (`check_lesson` notes a longer one). Separate paragraphs with a blank line.
- In a fill-in-the-blank word bank the same word may answer several blanks ("True", "False" in a true-or-false set): the dropdown lists each word once.
- `answers`: **every** acceptable word or phrase, each `isCorrect: true`, copied exactly from the passage (the API refuses one that isn't in it). Any one is right; case and punctuation around words don't matter.
- `pick` (default 1): how many answers to find. "Find and copy **two** words that…" (two separate words) is `pick: 2`; a single two-word phrase ("freshly dug") is one answer, `pick: 1`. Words tapped next to each other count as one answer.
- The student is told why an answer isn't right (too many, too few, extra words around it, wrong words), never the answer. On paper it prints as "Underline the answer" under the passage.
- Don't also attach the same paragraph as a passage visual: the passage is already on screen.

### Written Method
The student **works a calculation on squared paper on screen**, typing one digit into each square, as in the SATS arithmetic paper. Use it for column addition and subtraction, short and long multiplication, and short and long division. Marked exactly, with no AI; no `answers` or `expectedAnswer`.
```json
{
  "question": "Use long multiplication. 3524 × 27",
  "questionType": "written_method",
  "marks": 2,
  "writtenMethod": { "method": "long_multiply", "numbers": ["3524", "27"], "fill": "all" }
}
```
- `writtenMethod.method`: `column_add` (2–4 numbers, decimals line up), `column_subtract` (larger first), `short_multiply` (× one digit; the first number may be a decimal, 5.38 × 4), `long_multiply` (× two digits or more), `short_divide` (÷ up to 99; the first number may be a decimal, 9.36 ÷ 4), `long_divide` (÷ two digits or more). `numbers` as strings without commas. `remainder` (division): `"r"` or `"decimal"` (up to 3 places).
- `fill`: `"answer"` shows the working and the student writes the answer; `"all"` has them write the working too.
- `marks: 2` for long multiplication and long division, as the SATS does: with `fill: "all"`, a correct method with one arithmetic slip earns 1 mark. Other methods are worth 1.
- The digits must be in the right columns: a wrongly placed answer is wrong, as on paper. A leading zero is fine.
- Use this instead of a freetext integer question, a grid visual, or one question per digit. The tutor helps step by step and is told never to say the answer.
- On paper it prints set out on squared paper (with the working when only the answer is asked).

## Quiz Illustrations

A quiz can have an **illustration image** attached to it (separate from the resource's inline images and cover image). The illustration appears **alongside the question, on the same screen**, when the quiz is shown to the student.

**This is the preferred way to give a quiz a supporting figure.** If a question refers to a diagram — "find the missing side of *this* triangle", "label the parts of *this* cell", "which angle is *x*?" — attach that figure to the quiz via its `image` field. Because the picture and the question render together and stay together, the student can read the diagram while they answer. **Do not** instead drop the figure inline in the content just before `::quiz{#id}`: the bot shows an inline image earlier, as it narrates that part of the lesson, so by the time the student is answering the quiz the picture may no longer be on screen. A quiz that depends on a figure should *own* that figure.

A quiz illustration can be any image kind — an uploaded/AI image, a `create_svg` drawing, or a `create_visual` visual tool (pass the visual's `id` as the quiz `image`). For maths/science diagrams, prefer a `create_visual` (e.g. `geometry`, `coordinate_grid`, `function_graph`) or a `create_svg` so it stays crisp.

**What the bot knows about it:** a visual illustration is described to the bot from its settings, so the description is always exact. An image illustration is described by its **description**, and if it has **Bot can see this image** on, the picture itself is sent too. Audio illustrations, used for dictation, are never described, so the word stays secret. The bot uses all of this only to aim hints, and is told never to read out or describe what the illustration shows, because it often holds the answer. Still, don't put the answer in an image's description unless you're happy for the bot to know it.

Quiz images are **not** embedded in the resource markdown — they are linked directly to the quiz record via the `image` field. The resource content does NOT need a `![ID](/api/v1/images/ID/data)` reference for quiz illustrations.

### Attaching an illustration

The image must already be attached to the same resource as the quiz. The normal flow is:

```
# Step 1: Generate or upload the illustration, attached to the resource
generate_image(resourceId: 42, prompt: "A cross-section of a leaf showing chloroplasts")
# → { id: 177, ... }

# Step 2a: Create the quiz with the image attached
create_quiz(
  resourceId: 42,
  question: "Which labelled part contains the chloroplasts?",
  questionType: "freetext",
  expectedAnswer: "The palisade mesophyll",
  image: 177
)

# OR Step 2b: Create the quiz first, then attach the image later
create_quiz(resourceId: 42, question: "...", questionType: "single", answers: [...])
# → { id: 99, ... }
update_quiz(resourceId: 42, id: 99, image: 177)
```

### When to use a quiz illustration vs. an inline image

- **Quiz illustration (`image` on the quiz)** — when the student needs to *see the figure while answering*. The image renders next to the question and stays with it, so the diagram and the question are on screen together. Use this for diagram-based maths/science questions ("find the missing side of this triangle"), "identify the part", "which one is correct", or "describe what you see". **When in doubt, if a quiz mentions a specific figure, attach it here.**
- **Inline image (`![ID](/api/v1/images/ID/data)` in the resource content)** — when the visual is part of the lesson *narrative* (a worked example the bot talks through), not tied to one specific question the student must answer against it. The bot displays it at the point you place it in the markdown, then moves on.
- **Cover image (`coverImage` on the resource)** — a single hero image shown when the lesson starts.

Worked example — a Pythagoras quiz with its own triangle:
```
# 1. Draw the triangle as a visual on the resource
create_visual(resourceId: 42, kind: "geometry", config: { vertices: [...], sideLabels: ["6 cm","?","8 cm"], rightAngles: [0] })
# → { id: 201 }
# 2. Attach it to the quiz — NOT inline before ::quiz
create_quiz(resourceId: 42, question: "Find the hypotenuse of the triangle shown.", questionType: "freetext", expectedAnswer: "10", image: 201)
```
The student sees the triangle and the question side by side. Had the triangle instead been placed inline before `::quiz{#id}`, the bot would have shown it earlier and the student would answer with no picture in view.

To remove an illustration, call `update_quiz(resourceId, id, image: null)`.

## Visual Tools

**Visual tools** are crisp, lightweight graphics you author directly into a resource — number lines, fractions, grids, timelines, math equations, styled word cards, and counters. Create them with `create_visual` (they're stored as image rows with no binary data, just a small JSON config) and embed them with `::visual{#id}`. The bot shows the visual via `display_media` when it reaches that point in the prose. There is nothing to enable per bot — **any bot can display them**.

Prefer a visual tool over an AI or word image whenever the content is structured data the platform can draw:

| Kind | What it draws | Reach for it when |
|---|---|---|
| `number_line` | Labelled axis; fractions and mixed numbers ("2 3/4") drawn stacked; up to 4 auto-coloured highlights | Position, ordering, decimals, distance, comparing points |
| `fraction` | Bar or circle split into parts (`showValue:false` for a name-the-fraction quiz) | Introducing or comparing fractions |
| `grid` | Rows/cols table with optional highlighted cells | Multiplication grids, periodic tables, conjugation |
| `timeline` | A line of 3 to 6 events with short labels (up to 20 characters); runs down the page on a phone | History, story arcs, multi-step processes |
| `math` | KaTeX equation | Formal expressions, sums, fractions in formula form |
| `text` | Styled **single** word/phrase (`**bold**` `*italic*` `_underline_` `[highlight]` `{color:text}`) — no newlines/multi-line | Vocabulary, key terms, one-word answers, labels |
| `counters` | A scatter of one repeated emoji (count 1-99) | Counting, "how many?", early number sense |
| `clock` | Analog clock face set to hours:minutes | Telling the time; reading hours and minutes |
| `ten_frame` | A 2×5 frame filled with counters | Number bonds, "make 10", counting to 20 |
| `bar_chart` | Simple guided bar chart (`showValues:false` to read heights off the axis) | Data handling, comparing amounts |
| `base_ten` | Hundreds/tens/ones Dienes blocks | Place value, partitioning |
| `money` | Coins/notes (minor units) to count (`showTotal:false` for an adding-up quiz) | Counting money, change |
| `phoneme_frame` | Sound buttons per grapheme | Phonics — segmenting words into sounds |
| `place_value` | Digits in labelled place columns, up to 3 decimal places, with any columns highlighted | Place value, reading large numbers, decimals |
| `chart` | Any Chart.js chart from a JSON spec | Richer data viz (line/pie/scatter…) — the flexible power tool |
| `function_graph` | Plot y = f(x) on Cartesian axes, with points marked | Graphing functions, roots, intersections (KS3–A-level) |
| `geometry` | Labelled polygon: sides, right angles, angles labelled inside the corner, heights, diagonals, rays from a point, circles with a radius or diameter | Angle rules, area of triangles and parallelograms, circles, Pythagoras, trig |
| `bar_model` | Bars of labelled parts to one scale, a brace for the whole, dashed unknowns | Part–whole and comparison problems, fractions of amounts, ratio |
| `pie_chart` | Slices with their label and value, percentage, fraction or angle written on them | Reading and interpreting pie charts |
| `coordinate_grid` | Points, lines & shapes on a squared grid; axes through 0, at the edges, or none | Coordinates, plotting, translation & reflection |
| `box_plot` | Box-and-whisker plot | GCSE statistics |
| `probability_tree` | Branching tree with probabilities | GCSE probability |
| `atom` | Bohr model: nucleus + electron shells | Atomic structure |
| `ph_scale` | Coloured 0–14 scale with a marker | Acids and alkalis |
| `circuit` | Series circuits in the standard symbols, one to three to compare; lamps, buzzers and motors shown working | Electricity: cells and brightness, switches, symbols, find the fault |
| `science_diagram` | A ready-drawn picture with labelled parts: circulation, heart, blood vessels, blood, flower, plant, insect, spider | Naming parts and what they do |
| `sorting_key` | Yes/no questions branching to names | Classifying living things, materials |
| `light_rays` | Light travelling: to the eye, off an object, through cards, off a mirror, in a periscope, making a shadow | How we see, reflection, shadows |
| `process` | Steps with arrows, in a line or a cycle | Water cycle, life cycles, food chains, planning a test |
| `scale` | Reading scales: a thermometer, measuring jug, ruler or dial kitchen scale, with numbered marks and small divisions | Reading scales (KS2 SATs): what each small division is worth; a ruler not starting at 0 |
| `protractor` | An angle with a protractor laid over it, both scales; or the angle alone | Measuring angles and reading the right scale; estimating and classifying angles |
| `cubes` | A model built from unit cubes: a cuboid or stacks, its layers lifted apart, or its flat views | Volume by counting cubes, then layer by layer; views from the front, right and above |
| `solid` | A prism, pyramid, cylinder, cone, sphere, cube or cuboid, with sizes, its net, or both | Naming 3-D shapes, faces, edges and vertices; nets; volume of a cuboid |
| `part_whole` | The cherry part–whole model (or a bar over equal boxes), with gaps to fill | Number bonds, addition and subtraction facts (Years 1–4) |
| `fraction_wall` | A fraction wall, rows shaded, with a dashed line to compare | Equivalent fractions, comparing and ordering fractions |
| `venn` | Two or three overlapping circles with items in the right regions | Sorting numbers, shapes, living things; multiples and factors |
| `carroll` | A Carroll diagram (2×2, or two columns) with items in their cells | Sorting by two criteria and their opposites |
| `tally` | A tally chart in gates of five, with or without the frequency column | Collecting data, counting tallies |
| `pictogram` | A pictogram with a key; part symbols for values between | Reading pictograms, using a key (Years 2–4) |
| `food_web` | Food chains drawn as a web in levels, arrows from food to eater | Living things and habitats: producers, consumers, predators and prey |
| `states_of_matter` | Particle diagrams of solid, liquid and gas, with the changes of state | States of matter (Year 4): particles, melting, evaporating |
| `moon_phases` | The Moon's eight phases as seen from the UK, named | Earth and space (Year 5): why the Moon seems to change shape |
| `forces` | Force arrows on an object, sized, on the ground or in water | Forces (Year 5): gravity, air and water resistance, friction, upthrust, balanced and unbalanced |
| `periodic_table` | The periodic table (all 118, first 20 or main groups), coloured by type, metal or state; elements ringed, hidden or shown large | KS3/GCSE chemistry: groups and periods, metals and non-metals, finding an element |
| `syllable_split` | Word split into syllables with arcs | Phonics — syllable counting |
| `onset_rime` | Word split into onset + rime | Phonics — rhyming, word families |
| `writing_area` | Blank ruled lines for a written answer (size: sentence/paragraph/multi_paragraph) | Worksheets — space for the student to write; print-first |
| `passage` | A reading passage: title and numbered paragraphs, with highlighting | Reading comprehension: show the text (or one paragraph, `firstNumber` set) while the student answers. The tutor gets it verbatim and must never read a whole passage aloud. Original writing, or a public-domain classic, credited |

Workflow: `create_visual(resourceId, kind, config)` → get an `id` → put `::visual{#id}` where it belongs in the content → `update_resource`. See **create_visual** under *Tool Parameters* for the per-`kind` `config` shapes and the `"logo": true` option. A visual id can also serve as a quiz illustration (`create_quiz` `image`) or a resource `coverImage`.

### Picking a bot's persona

Call `list_bots` (or `get_bot(id)`) to read each bot's persona before authoring, so the prose matches the tutor's voice. `BotResponse` returns:

```
{ id, name, voice, avatarUrl,
  personality,                 // # Personality and Tone (e.g. "warm, patient")
  languagePolicy,              // # Language (e.g. "British English; light Yorkshire")
  referencePronunciations,     // [{ word, say }, ...] phonetic respellings
  content,                     // # Additional Instructions (catch-all)
  ... }
```

Each of `personality / languagePolicy / referencePronunciations / content` maps to a labelled section of the bot's lesson prompt. Use them to:

- **Match tone**: a bot with `personality: "playful, silly, makes maths jokes"` should not get formal academic prose.
- **Respect language/accent**: if `languagePolicy` says "British English", spell colour with a "u", say "maths" not "math".
- **Know specialist words the bot mispronounces**: if `referencePronunciations` lists `{word: "Pythagoras", say: "pie-THAG-oh-russ"}`, you can rely on the bot to say it correctly even though the markdown spells it "Pythagoras".

### What this does NOT change

- **Quizzes still capture input.** Visual tools are display-only — keep using quizzes to check understanding.
- **No per-bot setup.** Unlike the retired live "display" tools, authored visuals work on any bot with no flags to enable.

## Image Creation Speed

**NEVER generate images via Python/code execution** (matplotlib, PIL, etc.) — this is extremely slow, produces poor results, and sends huge base64 payloads through MCP.

Instead, use these tools in order of preference:

1. **`create_visual`** (MCP) — the first choice for almost everything drawable: the `text` visual for words/phrases/vocabulary/labels, the `math` visual for equations, and the many other kinds for diagrams (number line, fraction, geometry, chart, …). Instant, vector, teacher-editable. (`create_text_image` is **deprecated — do not use**; the `text` visual replaces it.)
2. **`generate_image`** (MCP) — for scenes and covers: places, people, animals, stories. Uses the org's OpenAI API key for server-side AI generation, about 20 seconds a picture.
3. **`upload_image_from_url`** (MCP) — for publicly hosted images from Wikimedia, educational sites, etc.
4. **`prepare_image_upload`** (MCP) + `curl` (HTTP, see next section) — for files you already have on disk. Much faster than `create_image` because no base64 round-trip through the LLM. Works in any MCP client (Claude Code CLI, Claude Cowork).
5. **`create_image` (base64)** (MCP) — last resort only, for tiny inline blobs (≤ 1 KB). Avoid for larger files; the LLM has to type out the base64 string which can take many seconds per kilobyte.

### Uploading a local file via `prepare_image_upload` (preferred over `create_image`)

If you have a local file path (e.g. an image you just produced with another tool), upload it through the two-step `prepare_image_upload` flow. This avoids the LLM having to encode the bytes as base64, and works without needing the MCP bearer token in your shell environment (the upload URL itself is the credential).

```
# Step 1 (MCP): mint a single-use upload URL for the target resource.
prepare_image_upload(resourceId: 123)
  → { uploadUrl: "https://api.beau.bot/api/v1/uploads/images/<token>",
      expiresAt: "..." }

# Step 2 (Bash): POST the file to that URL. NO Authorization header — the
# token is in the URL path. Single-use, expires in 5 minutes.
curl -F "file=@/absolute/path/to/image.png" \
     -F "name=optional-display-name.png" \
     -F "description=Roots of y = x² − 4x − 5" \
     -F "question=What are the roots of this quadratic?" \
     -F "answer=x = -1 and x = 5" \
     -F "hint=Look where the curve crosses the x-axis" \
     -F "botVisible=true" \
     "<uploadUrl from step 1>"
```

Form fields:

- `file` (required) — the binary file. Accepted MIME types: `image/png`, `image/jpeg`, `image/webp`, `image/gif`, `application/pdf`. Max size: 5 MB for images, 20 MB for PDFs.
- `name` (optional) — display name; defaults to the uploaded filename.
- `description`, `question`, `answer`, `hint` (optional) — same semantics as `create_image`.
- `botVisible` (optional, `"true"`/`"false"`) — same as `create_image`.

Returns the same response shape as `create_image` (id, mimeType, description, etc.), minus the binary `data` field. Use the returned `id` exactly as you would from `create_image` — embed it in the resource content as `![ID](/api/v1/images/ID/data)`.

**Notes**:
- Tokens are single-use and expire 5 minutes after issuance. If `curl` returns 401, mint a fresh URL via `prepare_image_upload` and retry.
- The legacy `POST /api/v1/resources/:id/images/multipart` endpoint (with `Authorization: Bearer`) still works for local Claude Code sessions, but `prepare_image_upload` is preferred because it works identically in hosted clients (Claude Cowork) where the bearer token isn't exposed to the shell.

## Image Metadata Accuracy

**Use `get_image(imageId)` to inspect every image before setting metadata.** AI-generated images may not match your prompt exactly.

- Write `description`, `question`, `answer`, and `hint` based on what the image ACTUALLY shows, not what you intended
- If the image doesn't match your intent, regenerate it or adjust the metadata to match reality

**Bad example** (metadata written from intent, not inspection):
```
generate_image(prompt: "A number line showing 5 + 3 = 8")
# Sets metadata WITHOUT viewing the result:
description: "Number line showing 5 + 3 = 8"  # ← May not match actual image
```

**Good example** (metadata written after inspection):
```
generate_image(prompt: "A number line showing 5 + 3 = 8")
# Views the returned image, sees it actually shows a number line 0-10 with an arrow from 5 to 8
description: "A number line from 0 to 10 with an arrow jumping from 5 to 8"
question: "What number does the arrow land on?"
answer: "8"
```

## Tag Governance

**Always call `list_tags` before assigning tags to resources.** This prevents tag sprawl and keeps the organization's tag catalog clean.

### Rules
- Reuse existing tags — don't create near-duplicates ("maths" vs "math", "Year 1" vs "year-1")
- Ask the user before creating new tags via `create_tag`
- Naming conventions: lowercase, hyphens for multi-word (e.g. "year-3", "key-stage-2", "number-bonds")
- Prefer broader tags over hyper-specific ones ("fractions" not "adding-unit-fractions-year-4")

### Example flow
```
# Step 1: Check existing tags
list_tags(pageSize: 50)
# → Items: [{ name: "maths" }, { name: "year-3" }, { name: "fractions" }]

# Step 2: User wants a resource tagged "maths", "year-3", "number-line"
# "maths" and "year-3" exist. "number-line" is new.
# → Ask user: "The tag 'number-line' doesn't exist yet. Shall I create it?"

# Step 3: User confirms
create_tag(name: "number-line")

# Step 4: Create resource with all tags from catalog
create_resource(name: "...", content: "...", tags: ["maths", "year-3", "number-line"])
```

## Best Practices

1. **Write for the bot, not the student** - The bot interprets your instructions and delivers them conversationally
2. **Use clear headings** - Structure content with `#`, `##`, `###` for pacing
3. **Keep resources short** - 5-10 minutes is ideal per resource; split longer content into multiple resources within a course
4. **Include plenty of quizzes** - Aim for **at least 2-3 quizzes per resource**, placed after each major concept. Quizzes are the primary way to keep students actively engaged. A resource with fewer than 2 quizzes almost always feels too passive. Use a variety of quiz types (single choice, multiple choice, open answer, fraction, ordered list, matching) to keep things interesting.
5. **Include images in every resource** - Aim for **at least 1-2 images per resource**. Visuals break up text, illustrate concepts, and give the bot concrete material to discuss. Text-only resources feel dry and lecture-like.
6. **Provide accurate media metadata** - View every image before setting description, question, answer, and hint. Write metadata for what the image actually shows, not what you intended.
7. **Enable botVisible for important images** - Let the bot see diagrams and charts
8. **Always embed references** - Images need `![ID](/api/v1/images/ID/data)`, quizzes need `::quiz{#ID}`, and visuals need `::visual{#ID}` in the content
   - **Exception: a figure a quiz tests against belongs on the quiz**, via its `image` field — not inline before `::quiz{#ID}`. That keeps the diagram and the question on screen together. See *Quiz Illustrations*.
9. **Design resources to be self-contained** - Each resource should make sense on its own and be reusable across courses
10. **Avoid text-heavy content** - If any section of your resource is more than a few sentences without a quiz or image, it's probably too text-heavy. Add interactivity.
11. **Test your resources** - Use the Test Resource feature in the admin UI before assigning to students
12. **Always call `list_tags` before assigning tags** - Reuse existing tags and only create new ones (via `create_tag`) with user confirmation.
13. **Verify image content before writing metadata** - AI-generated images may not match your prompt exactly. View the image first.
14. **Never run Python or other code to generate images** - Use the `text` visual (`create_visual`) for words/phrases, other `create_visual` kinds for diagrams, `generate_image` for photoreal illustrations, `upload_image_from_url` for public images. (`create_text_image` is deprecated — do not use.)

## Additional Resources

- [resource-creation-guide.md](resource-creation-guide.md) - Detailed resource structuring guidance
- [teacher-guide.md](teacher-guide.md) - Teacher workflow and course management
