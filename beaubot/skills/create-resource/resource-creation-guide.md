---
audience: [teacher, admin, agent]
title: Resource Guide
note: >-
  Primarily human documentation for teachers/admins (shown in the dashboard
  help) on how to author resources the bot delivers — and also useful context
  for the AI agent / create-resource skill. Keep accurate for both.
---

# Resource Guide

This guide explains how to create effective resources for delivery by AI bots. Understanding how the bot interprets your content is essential for creating engaging, educational lessons.

## Understanding the Delivery Model

When you create a resource, you're writing instructions for an AI bot that will deliver the lesson on your behalf. The bot reads your content and uses it to guide a conversation with the student.

### Key Terms

- **Student**: The person taking the lesson
- **Teacher**: You, the person creating the resource
- **Bot**: The AI that delivers your lesson to students
- **Resource**: A single learning unit containing content for the bot to deliver
- **Course**: A collection of resources organized for students to complete
- **Quiz**: A structured question with automatic correctness checking (supports single choice, multiple choice, open answer, ordered list, and matching)
- **Assessment**: The AI-generated summary and grading of a completed resource
- **Delivery Mode**: How the resource reaches the student - a two-way voice conversation, a one-way narrated presentation, or a no-bot worksheet of self-paced screens
- **Cover Image**: An optional image displayed automatically when the lesson starts, before the bot begins speaking. Use it to set the scene or introduce the topic visually.

### Resources and Courses

Resources are the building blocks of your curriculum. Each resource is a self-contained learning unit focused on a specific topic or skill.

**Courses** group related resources together:
- A course can contain multiple resources
- Resources can be reused across different courses
- Course progression can be flexible (any order), sequential (fixed order), or random
- Students are enrolled in courses, which gives them access to all resources in that course

**Programmes** group courses for a year and subject, such as "Year 6 Maths": its courses in teaching order, each a block (a topic), practice done alongside, or a review of an earlier year. Families choose a programme, and subscriptions pay for programmes. A course built as one block of a series belongs in its programme.

When creating resources, design them to be:
- **Self-contained**: Each resource should make sense on its own
- **Focused**: Cover one topic or concept per resource
- **Reusable**: Write content that could fit into multiple courses if needed

### Delivery Modes

Resources can be delivered in three modes, which you select when creating the resource. **The mode changes who you are writing for** — this is the most important thing to get right.

**Conversation Mode** (default) — *written for the bot*:
- Two-way voice interaction between the student and AI tutor
- The student speaks to the bot and receives spoken responses
- Requires microphone access
- Write **instructions for the bot** (what to teach and how), referring to "the student" in the third person
- **Spoken questions belong in the text, not in a quiz.** The student is already talking with the tutor, so never add a question with a recorded (Voice) answer. Have the tutor ask it; see [Asking questions aloud](#asking-questions-aloud-conversation-lessons)
- Ideal for: Interactive lessons, Q&A, discussion-based learning, personalized tutoring

**Presentation Mode** — *written for the bot to narrate*:
- One-way narration where the AI reads your content aloud
- No microphone required from the student
- Students click "Next" to advance through sections
- Organize content into clear sections using headings — each heading becomes a "slide" the student advances through; the bot narrates the content under each heading; quizzes pause until the student answers; keep sections concise for pacing
- Ideal for: Lecture-style content, information delivery, accessibility (students who can't use a microphone), passive learning

**Worksheet Mode** — *written for the student*:
- **There is no bot.** The student reads the content themselves as a self-paced sequence of screens (each heading is a screen), then works through the quizzes; their answers and score are recorded just like a lesson.
- Write the content **directly to the student** (e.g. "Read the passage below, then answer the questions") — not as instructions to a bot. Make instructions and questions self-explanatory, since no tutor is there to clarify.
- The same resource can be **printed** as a take-home worksheet — by you from the editor toolbar (**Print**), or by the **student from the worksheet screen** (a **Print** button in the header) if they'd rather work on paper. (Email-as-PDF is planned.)
- Ideal for: independent practice, homework, printable handouts, assessments, and any time you want a written record without a voice session.
- **Narrated worksheets:** turn on **Narration** (the button beside the delivery mode) and each page is read aloud while the student sees it — a slideshow with a voice. Choose the voice (all British; the accent comes from the voice) and, if you like, the tone and pace, then **Generate narration** (a long worksheet takes a couple of minutes). A **playscript** can be read in several voices: write each line as `NAME: words` (the name in capitals), then in Narration turn on **Read the playscript in different voices** and pick a voice for each character (Poppy and Alfie sound young, for children's parts). The names aren't read out, words in brackets like *(holding her nose)* change how a line is said instead of being read, and stage directions on a line of their own are read by the narrator. Questions are read too, with their choices for multiple-choice questions; answers are never read out. After you edit the worksheet or a question, press **Update narration**: only changed pages are recorded again (a changed page is silent until you do). Students get play/pause, replay, **Auto-play** (turns the page when the reading ends; it waits on questions) and **Sound off**. Write narrated pages for the ear: the words are read exactly, so keep to short sentences, one idea and one picture per page. Each page fits the student's screen — the picture shrinks to the space the words leave — so keep pages short (split long ones with a heading) to keep pictures large, especially on phones. Great for young or early readers, accessibility, and guided walkthroughs.
- **Timed papers:** click **Timed** beside the delivery mode to make a worksheet a practice paper against the clock, as in a test: set the minutes the real paper allows (SATS arithmetic 30, reasoning 40, reading 60, grammar and punctuation 45). The student chooses **Practise** (untimed, with feedback as they go) or **Timed paper** on the first page, unless you turn practice off. In a timed paper the clock starts when they press Start and keeps going if they leave; they can move between questions with the numbered boxes, change answers and mark one to **come back to**; hints are hidden and nothing is marked until they hand it in or the time runs out. Then they see their marks and the right answers, and for each question they missed, its **hint** as how to work it out: give every question a hint. A student who gets extra time in tests (25% or 50%, set by the family on the student's details, or by a teacher or admin on the student's page) gets it added. Recorded-answer questions are left out of a timed paper. Lesson checks warn about what doesn't suit one.

### How the Bot Works

When a student starts a resource, the bot receives context that helps it personalize the delivery:

| Context | Source | Purpose |
|---------|--------|---------|
| **Bot description** | System prompt configured by admin | Defines the bot's personality, teaching style, and expertise |
| **Teacher description** | Your user profile | Allows the bot to represent you and your teaching approach |
| **Student description** | Student's user profile | Helps the bot personalize explanations to the student |
| **Resource content** | The document you create | The actual lesson material to deliver |

**Important**: Because the bot uses these descriptions to personalize delivery, it's essential that profile information is accurate and complete:
- Ensure your teacher profile describes your teaching style and expertise
- When adding students, include relevant information about their background and learning needs
- Work with your admin to select bots whose descriptions match your content

**Example teacher profile:**
```
Mrs Johnson is a professional and kind teacher. She has a
degree in education and is an expert primary school teacher.
She lives in Boston, Massachusetts.

If the pupil disengages or interacts in an unsafe or confused
manner please say, "If you do not engage with the lesson I
will contact Mrs Johnson."
```

Notice how this profile includes:
- Professional background and qualifications
- Teaching style (professional, kind)
- Location context
- Instructions for handling difficult situations

**Example student profile:**
```
Lily is 11 years old. She loves dinosaurs, swimming and
drawing. She has a pet hamster named Biscuit.
```

Student profiles help the bot personalize examples and make connections to the student's interests during lessons.

The bot combines all of this context to deliver a personalized lesson. This means:

- **Write for the bot, not to the student**: The bot will adapt your instructions based on who the student is
- **Don't repeat bot personality**: The bot already knows its teaching style from its system prompt
- **Focus on content**: Your resource should contain the learning material and objectives, not delivery instructions that duplicate the bot's configuration
- **Trust the personalization**: The bot will adjust its language and pace based on the student

The bot is knowledgeable and can draw on general knowledge to support your lesson. However, it follows your resource content as the primary guide. Your job is to:

1. Define what the student should learn
2. Structure the lesson into logical steps
3. Provide guidance on how to assess understanding
4. Add media with clear descriptions and questions

## Writing for AI Delivery

### Perspective and Tone

Write your content as instructions for the bot, not as a script to read verbatim. The bot will interpret your guidance and deliver it conversationally.

**Good approach:**
```
Explain the concept of photosynthesis to the student.
Make sure they understand that plants convert sunlight
into energy. Ask them to describe what would happen
if a plant received no sunlight.
```

**Avoid:**
```
Hello! Today we're going to learn about photosynthesis.
Photosynthesis is how plants make food...
```

### Language Guidelines

- Refer to "the student" and use they/them pronouns
- Keep sentences clear and concise
- Be specific about what the student should learn
- Avoid ambiguous instructions
- The bot is knowledgeable, so keep guidance high-level

### Explicit Learning Objectives

Start each resource with clear objectives so the bot understands the goal:

```
# Learning Objectives

By the end of this lesson, the student should be able to:
- Explain the basic process of photosynthesis
- Identify the inputs and outputs of photosynthesis
- Describe why photosynthesis is important for life on Earth
```

## Structuring Your Lesson

### Using Headings

Use markdown headings (#, ##, ###) to organize your content into steps. The bot uses these to pace the lesson appropriately.

```
# Introduction

Introduce the topic of photosynthesis and why it matters.
Show the diagram of a plant in sunlight:

![156](/api/v1/images/156/data)

## Step 1: What is Photosynthesis?

Explain that photosynthesis is the process plants use to
convert sunlight into food. Check that the student
understands this basic definition before moving on.

::quiz{#28}

## Step 2: The Ingredients

Show the diagram of the photosynthesis inputs:

![157](/api/v1/images/157/data)

Discuss the inputs: sunlight, water, and carbon dioxide.

::quiz{#29}

## Step 3: The Products

Explain that plants produce glucose and oxygen.

::quiz{#30}

# Summary

Review the key points and congratulate the student
on completing the lesson.
```

Notice how this example includes an image or quiz (or both) in **every section**. This is essential for keeping students engaged. A section that is only text with no interactivity will feel like a lecture.

> **Tip:** your headings also power the editor's **Outline view** (the list icon at the left of the editor) — click any heading to jump straight to it. You can also **Print** a resource (toolbar button) as a clean take-home worksheet, with quizzes rendered as blank questions; see the Teacher Guide for details.

### Lesson Flow

A well-structured lesson typically includes:

1. **Introduction**: Engage the student with a visual and preview what they'll learn
2. **Content Steps**: Break the material into digestible sections, **each with at least a quiz or image**
3. **Check Points**: Include quizzes to verify understanding — aim for **at least 2-3 quizzes per resource**
4. **Summary**: Recap key takeaways

### Keeping Lessons Interactive

**The most common mistake is creating text-heavy resources with too few quizzes and images.** Resources that are mostly text feel passive and lecture-like, even when delivered by an engaging AI tutor.

Follow these density guidelines:

| Element | Minimum per resource | Purpose |
|---------|---------------------|---------|
| **Quizzes** | 2-3 | Check understanding, keep students actively thinking |
| **Images** | 1-2 | Illustrate concepts, break up text, give the bot material to discuss |

**Signs your resource is too text-heavy:**
- A section has more than 3-4 sentences with no quiz or image
- The resource has fewer than 2 quizzes total
- The resource has no images at all
- The student would spend most of the lesson just listening

**How to fix text-heavy content:**
- Add a quick quiz after each concept to check understanding
- Add an image or diagram to illustrate the key idea in each section
- Split long explanatory sections into shorter ones with interactivity between them
- Use a variety of quiz types (single choice for quick checks, open answer for calculations, fraction for math) to keep things fresh

### Recommended Length

Keep lessons short and focused. **5-10 minutes is ideal** for maintaining student engagement. If you have more content, consider splitting it into multiple resources within a course.

## Working with Images

Images enhance your lessons. By default, the bot relies on the metadata you provide (description, question, answer, hint). However, you can enable **Bot Vision** on individual images to let the bot actually see the image content.

### How Image Metadata Works

When you add an image, you must fill in four fields:

| Field | Purpose |
|-------|---------|
| **Description** | Tells the bot what the image shows |
| **Question** | What the bot should ask about the image |
| **Answer** | The expected correct response |
| **Hint** | Help for students who are struggling |

### Adding an Image

Click the image button in the toolbar to open the media dialog. You have three ways to add images:

**Upload File** (first tab):
1. Click **Choose Image, Video, or PDF**
2. Select a file — **PNG**, **JPEG**, or **SVG** images (max 5 MB), videos (max 100 MB), or PDFs (max 20 MB). SVG is great for crisp diagrams and logos; for charts and standard diagrams, a **visual tool** is usually the better choice (see *Working with Visual Tools*).
3. The file is uploaded and inserted into your content

**AI Image** (second tab):
1. Enter a text prompt describing the image you want (e.g. "A simple diagram showing the water cycle, suitable for primary school students")
2. Click **Generate** — the image is created using AI and inserted into your content
3. This uses your organization's OpenAI API key
4. Best for: covers and scenes (a place, a person, an animal, a story). Check the picture before you use it, as details can be wrong. For a diagram or anything exact, use a **Visual**

To render a **word, phrase, label or key term**, don't use an image — add a **Visual** and choose the
**Word / text** kind (see *Visual Tools* below). It renders the same inline formatting (`_underline_`,
`*italic*`, `**bold**`, `[highlight]`, `{red:colored}`) as crisp vector, is editable later, and
supports the org logo.

After inserting any image:
1. Click the image in the editor to open the settings panel
2. Fill in all four metadata fields (description, question, answer, hint)
3. Click **Save** to store the metadata

### Writing Effective Image Metadata

**Description**: Be specific about what the image contains. The bot will describe this to the student or reference it during discussion.

```
Description: A diagram showing a plant cell with labeled
chloroplasts. Arrows indicate sunlight entering the leaf
and oxygen being released.
```

**Question**: Write a clear question that tests understanding of what the image shows.

```
Question: Looking at the diagram, where does
photosynthesis take place within the plant cell?
```

**Answer**: Provide the expected response. Be specific enough that the bot can assess correctness, but allow for reasonable variations.

```
Answer: Photosynthesis takes place in the chloroplasts.
The student might also mention that chloroplasts contain
chlorophyll, which captures sunlight.
```

**Hint**: Guide students toward the answer without giving it away.

```
Hint: Look for the green structures inside the cell.
What are they called?
```

### Bot Vision: Letting the Bot See Images

By default, the bot relies entirely on your text descriptions. However, you can optionally enable **Bot Vision** for individual images, which sends the actual image data to the AI when it's displayed to the student.

**To enable Bot Vision:**
1. Click an image to open the settings panel
2. Toggle on **"Bot can see this image"**
3. Save the image settings

**When to enable Bot Vision:**
- **Diagrams and charts** where details matter
- **Photos** the bot should describe or discuss in detail
- **Complex visuals** where your text description might miss nuances

**When to leave it off:**
- **Decorative images** that don't need discussion
- **Simple visuals** where your description is sufficient
- **When lesson speed matters** (sending images adds processing time)

**Note**: Bot Vision only works for images, not videos or PDFs. Videos and PDFs always rely on your text descriptions.

Even with Bot Vision enabled, you should still provide a good description, question, answer, and hint. The text metadata helps structure the conversation, while the actual image allows the bot to notice and discuss details you might not have described.

### Image Best Practices

- **Include at least 1-2 images per resource** — every resource should have visuals. Text-only resources feel dry and lecture-like.
- **Use the right tool for the job**: Use a **Visual** — the **Word / text** kind for vocabulary, labels and key terms, **Math** for equations, and other kinds for diagrams (all vector and editable). Use **AI Image** only for photoreal illustrations a vector can't express. Use **Upload** for existing files.
- **Use clear, simple images** that focus on one concept
- **Write detailed descriptions** even if Bot Vision is enabled
- **Enable Bot Vision** for images where visual details matter
- **Make questions specific** to what the image shows
- **Provide helpful hints** that scaffold learning
- **Test your lesson** to ensure the image discussion flows naturally
- **Don't rely on tables and word cards alone** — a lesson made only of those looks dry. Give it an illustrated cover and a scene or two to talk about
- **Don't skip images** — even if the topic seems abstract, a diagram, chart, or illustration almost always helps

## Working with Visual Tools

**Visual tools** are sharp, lightweight graphics you author directly into a lesson — number lines, fractions, grids, timelines, math equations, styled word cards, and counters. Unlike uploaded or AI images, they're drawn from a few values (no file, no API key) and render as crisp vector graphics at any size in the player and the editor.

### The forty-nine kinds

| Kind | What it shows | Typical use |
|------|---------------|-------------|
| **Number line** | A labelled axis; fractions and mixed numbers (2 3/4) are written stacked, as in the SATS; highlight up to 4 points (auto-coloured red, blue, green, pink) | Position, ordering, decimals, distance, comparing points |
| **Fraction** | A bar or pie split into parts; turn off the value label to make a "name the fraction" quiz | Introducing or comparing fractions |
| **Grid / table** | Rows and columns with optional highlighted cells | Multiplication grids, periodic tables, conjugation |
| **Timeline** | 3 to 6 events along a line. Keep each label short, up to about 20 characters: longer ones wrap and are harder to read | History, story arcs, chronology |
| **Math equation** | A formatted equation rendered with KaTeX | Fractions, expressions, sums |
| **Word / text** | A styled single word or phrase (bold, italic, underline, highlight, color) — one line, no line breaks | Vocabulary, key terms, labels |
| **Counters** | A repeated emoji in tidy rows of ten (split into fives), in an array, in ringed groups, or scattered | Counting, "how many?", arrays and groups for multiplication and sharing |
| **Clock** | An analog clock face set to a time | Telling the time; reading hours and minutes |
| **Ten frame** | A 2×5 frame filled with counters | Number bonds, "make 10", counting to 20 |
| **Bar chart** | Simple bars comparing quantities; hide the value labels so students read heights off the axis for a quiz | Data handling, comparing amounts |
| **Base ten blocks** | Hundreds/tens/ones Dienes blocks | Place value, partitioning |
| **Money** | Coins and notes to count; hide the total for an adding-up quiz | Counting money, change, money problems |
| **Phoneme frame** | Sound buttons under each grapheme | Phonics — segmenting words into sounds |
| **Place value chart** | Digits in labelled place columns, with up to 3 decimal places after the point; you can highlight one or more columns. Commas show from 10,000 up; **Thousands separator** changes them to a point (3.406,5) or none | Place value, reading large numbers, decimals |
| **Written method** | A calculation set out on squared paper: column addition and subtraction, short and long multiplication, short and long division, with the carries, exchanges and remainders worked out for you | Show a method fully worked as an example, then the same method with the answer left in boxes, or just the numbers set out for the student to do |
| **Chart (advanced)** | Any chart from a pasted Chart.js JSON spec | Richer data viz (line/pie/scatter…), for power users & AI |
| **Function graph** | Plot y = f(x) on Cartesian axes, with points such as the roots marked | Graphing functions, roots, where lines cross (KS3–A-level) |
| **Geometry** | A labelled shape: sides, right angles, angles labelled inside the corner, heights drawn dashed at right angles to a side, diagonals, rays from a point, and circles with a radius or diameter | Angles on a line and at a point, area of triangles and parallelograms, circles, Pythagoras |
| **Bar model** | Bars split into labelled parts, all to one scale, with a brace for the whole and dashed parts for what is unknown | Part–whole and comparison problems, fractions of amounts, ratio |
| **Pie chart** | Slices with their label and their value, percentage, fraction or angle written on them (or just the labels, for a question) | Reading and interpreting pie charts |
| **Coordinate grid** | Points, lines and shapes on squared paper; axes through (0, 0), along the bottom and left, or none | Coordinates, plotting, translation and reflection |
| **Box plot** | Box-and-whisker on a number scale | GCSE statistics |
| **Probability tree** | Branching tree with probabilities | GCSE probability |
| **Atom (Bohr)** | Nucleus + electron shells | Atomic structure (chemistry/physics) |
| **pH scale** | Coloured 0–14 scale with a marker | Acids and alkalis |
| **Circuit** | One to three series circuits in the standard symbols: cells, lamps, buzzers, motors, switches and gaps. Turn on **Show it working** to light the lamps and sound the buzzers, worked out from the circuit | Comparing brightness, naming symbols, finding the fault. Leave it not working to ask "what will happen?" |
| **Science diagram** | A ready-drawn picture with its parts labelled: the circulatory system, heart, blood vessels, blood, flower, plant, insect or spider. Choose which parts to label, and which show **?** | Naming parts and saying what they do |
| **Sorting key** | Yes/no questions that branch to the names of living things or materials (up to 8) | Classifying. Ask about things that can be seen |
| **Light rays** | Light going to the eye, off an object, through cards, off a mirror, through a periscope, or making a shadow. Hide the light to ask first, or draw it wrong on purpose | How we see things, reflection, why shadows change size |
| **Process or cycle** | 2 to 8 steps with arrows, in a line or a circle. A line runs across or down to fit the screen, or choose which | The water cycle, life cycles, food chains, planning an investigation |
| **Reading scales** | A thermometer, measuring jug, ruler or dial kitchen scale with numbered marks and small divisions; the reading hidden or shown. A ruler can measure from a start that isn't 0 | Reading scales: what each small division is worth |
| **Protractor** | An angle with a protractor over it, both scales (or the angle alone). Point the first arm left or right so students must choose the scale that starts at 0 | Measuring angles; acute, obtuse and right angles |
| **Cube Model** | A model built from cubes: a cuboid, or stacks of different heights. Lift its layers apart, write its sizes, or add flat views from the front, right and above. Put taller stacks at the back so every stack can be counted | Volume by counting cubes; layers; views of a model |
| **3-D Shape** | A cube, cuboid, prism, pyramid, cylinder, cone or sphere, its net, or both. Write a cuboid's sizes, with a ? for one to find | Naming 3-D shapes; faces, edges and vertices; nets; volume of a cuboid |
| **Part–whole model** | The cherry model (or a bar over equal boxes), with **?** or a blank for the missing number | Number bonds, addition and subtraction facts |
| **Fraction wall** | Rows of halves, thirds, quarters… with pieces shaded and a dashed line to compare | Equivalent fractions, comparing fractions |
| **Venn diagram** | Two or three overlapping circles with the items placed in their regions (or **?**) | Sorting numbers, shapes and living things |
| **Carroll diagram** | A grid that sorts by two things and their opposites (or one thing, in two columns) | Sorting, properties of numbers and shapes |
| **Tally chart** | Tally marks in gates of five; show the frequency column or leave the counting to the student | Collecting and counting data |
| **Pictogram** | Rows of symbols with a key; part symbols for values between (half, quarter) | Reading pictograms and keys |
| **Food web** | Living things in levels with arrows from food to eater; plants at the bottom | Food chains and webs, producers, predators and prey |
| **States of matter** | Solid, liquid and gas as particles in boxes, with melting, freezing, evaporating and condensing arrows | States of matter |
| **Moon phases** | The Moon's phases as seen from the UK, named (or **?**) | Earth and space: the phases of the Moon |
| **Forces** | Arrows on an object, their length its size, labelled (gravity, upthrust, 10 N); on the ground or in water | Balanced and unbalanced forces |
| **Periodic table** | All 118 elements, the first 20 or the main groups, coloured by type, metal or state; elements ringed, hidden behind **?** or shown large as a key | Chemistry: groups, periods, metals and non-metals |
| **Syllable split** | A word split into syllables with arcs | Phonics — clapping/counting syllables |
| **Onset & rime** | A word split into onset + rime | Phonics — rhyming, word families |
| **Student writing area** | Blank ruled lines for a written answer (size: sentence / paragraph / multiple paragraphs) | Worksheets — space for the student to write; prints as a take-home |
| **Reading passage** | A title and numbered paragraphs, with words highlighted, as in a reading test booklet | Reading comprehension: keep the text (or just the paragraph being asked about) on screen while the student answers. The tutor quotes it exactly and doesn't read it all aloud. Use your own writing, or a classic that's free to use (in the UK, by an author who died more than 70 years ago), with the author and year. Not a recent book, even a short extract |

### Adding a visual

1. In the editor, open the **Insert** menu and pick a kind under **Visual**. The visual is inserted as a `::visual{#id}` block and selected.
2. Its settings open in the right-hand panel. Fill in the values for that kind (for example a number line's range and marks) — changes **autosave** and the inline preview updates live.
3. Toggle **Show logo** to render your organization's logo above the visual (off by default).
4. *(Body visuals only)* Optionally add a **Question**, **Answer**, and **Hint**. Just like an image, these let the bot quiz the student on the visual. You don't write a description — the bot is given one generated from the visual's own settings, so it always matches what's on screen and can never go stale. (Cover images and quiz illustrations show only the settings, not these fields.)

Because a visual is referenced by the `::visual{#id}` directive, the bot displays it exactly where it sits in your prose — the same way images and quizzes appear.

### Using a visual as a cover image or quiz illustration

A visual can also be a resource's **cover image** or a **quiz's illustration**:

- **Cover**: in the cover-image picker choose the **Visual** tab and pick a kind; click the cover afterwards to edit it in the sidebar.
- **Quiz**: in a quiz's illustration control choose the **Visual** tab; edit it inline in the quiz panel.

### Visual tools vs. images

- Use a **visual tool** when the content is structured data the platform can draw (a fraction, a number line, an equation, a labelled word, a count of objects). They stay crisp at any size and need no upload or API key.
- Use an **image** (Upload / AI Image) for photos, rich illustrations, or anything outside the forty-nine kinds. For words, labels and key terms use the **Word / text** visual (vector, editable) rather than a raster image.

## Working with Videos

Videos work similarly to images: **the bot cannot watch videos**. It relies entirely on your metadata.

### Adding a Video

1. Click the image button in the toolbar (videos use the same upload flow)
2. Select a video file (maximum 100 MB)
3. A video thumbnail appears in your content (with a blue border)
4. Click the thumbnail to open the settings panel
5. Fill in the description, question, answer, and hint
6. Click **Save**

### Video Metadata Strategy

Since the bot cannot watch the video, your description must capture everything the student sees:

```
Description: A 2-minute video showing the process of
photosynthesis. The animation shows sunlight hitting a leaf,
water traveling up from roots, and CO2 entering through
stomata. It then shows glucose molecules being created
inside chloroplasts and oxygen being released.
```

**Question** should relate to specific content in the video:

```
Question: According to the video, what three things
does a plant need for photosynthesis?
```

### When to Use Video

Videos are most effective when:
- Showing processes or animations
- Demonstrating real-world examples
- Providing visual context for complex concepts

Remember that you must describe everything important in the video's description field for the bot to discuss it meaningfully.

## Working with PDFs

PDFs allow you to attach downloadable documents to your lessons — worksheets, reference materials, supplementary reading, or any document the student may need.

### How to Upload

Upload PDFs through the media dialog (same as images and videos):

1. Click the image button in the toolbar, then use the **Upload** tab
2. Click **Choose Image, Video, or PDF** and select a PDF file (maximum 20 MB)
3. The PDF will appear in the editor with a distinctive red border and PDF icon
4. Click on it to open the side panel and configure metadata

### Metadata Guidance

Since the bot **cannot read PDFs**, the **Description** field is critical. Without a description, the bot has no idea what the PDF contains and cannot discuss it with the student.

Write a thorough description that covers:
- What the document is (worksheet, reference sheet, reading passage, etc.)
- Key content or topics covered
- How the student should use it

```
Description: A two-page worksheet on long division with 10
practice problems. Problems start with simple single-digit
divisors and progress to two-digit divisors. An answer key
is included on the second page.
```

The **Question**, **Answer**, and **Hint** fields work the same as for images — use them to have the bot discuss or quiz the student about the PDF content.

### Student Experience

When the bot displays a PDF during a lesson, the student sees a download card with the filename and a download button. Clicking the button saves the PDF to their device. The bot will briefly describe what the PDF contains and encourage the student to download it.

### When to Use PDFs

PDFs are most effective for:
- Worksheets and practice exercises
- Reference materials and cheat sheets
- Supplementary reading passages
- Printed activities to complete offline

## Working with Quizzes

Quizzes provide structured assessment with automatic correctness checking. The platform supports six question types: single choice, multiple choice, open answer, ordered list, matching, and fill in the blank.

### When to Use Quizzes

**Use quizzes liberally.** Quizzes are the primary way students actively engage with the material. A resource without enough quizzes feels passive and lecture-like. Aim for **at least 2-3 quizzes per resource**, and consider adding more for longer or more complex topics.

**Use quizzes for:**
- Testing specific factual knowledge
- Checking understanding **after every major concept** before moving to the next topic
- Providing structured practice with clear feedback
- Assessments where you want consistent, objective evaluation
- Keeping the student actively thinking and participating (not just listening)
- Breaking up text-heavy sections with interactive checkpoints

**Use conversational questions for:**
- Open-ended discussion and exploration
- Questions with many valid answers
- Building on student responses dynamically
- More natural dialogue flow

**Tip:** When in doubt, add a quiz. It's better to have slightly too many interactive checkpoints than to have a passive, text-heavy lesson.

### Quiz Question Types

**Single Choice**: One correct answer from a list of options
- Best for: Clear-cut facts, definitions, identifying correct statements
- Example: "What is the capital of France?" (Paris)

**Multiple Choice**: Students select all correct answers from a list
- Best for: "Select all that apply" questions, identifying multiple correct items
- Example: "Which are prime numbers?" (2, 3, 5, 7)

**Open Answer**: Students type their answer, which is evaluated by AI
- Best for: Numerical answers, short written responses, calculations
- The AI compares the student's answer against your expected answer
- Provides intelligent feedback even for partially correct answers
- **Exact match (spelling & dictation)**: toggle **Exact match** on an open-answer question to grade it *deterministically* — capitalisation and punctuation count — with specific feedback ("Check your capital letters", "You forgot the full stop", "You got 2 letters wrong"). Skips AI grading. Pair it with an **audio prompt** (the question illustration's **Audio** tab, or `generate_audio` then attach as the quiz `image`) so the student hears a word/sentence and types it. The spoken text is never shown — keep the answer in the expected answer.

#### Building a spelling or dictation quiz (step by step)

The student **hears** a word or sentence and **types** it; grading is exact. In the editor:

1. Add an **Open Answer** question and set its input type to **Text**.
2. Turn on **Exact match**, and type the word or sentence — with exactly the capital letters and punctuation you want graded — as the expected answer.
3. On the question's illustration, open the **Audio** tab, type the same word or sentence, choose a voice, and **preview** it (regenerate if a tricky word like "read" or "lead" sounds wrong).

The student then hears the clip with a play button and types what they hear — the text itself is never shown. Exact-match feedback says exactly what was wrong ("Check your capital letters", "You forgot the full stop", "You got 2 letters wrong"). Use **Attempts** (under the question's settings) to control retries; leave it unlimited for practice. For a full **dictation lesson**, repeat per phrase — one audio question each — under headings like "Phrase 1", "Phrase 2", …

**Ordered List**: Students drag and drop items into the correct sequence
- Best for: Ordering events, ranking items, sequencing steps, comparing values
- Example: "Put these in order from smallest to largest: 3/5, 0.55, 62%, 1/2"
- Items are shuffled for the student; they must arrange them in the correct order
- Keep each item very short: up to 32 characters, so it reads at a glance on a phone
- Partial credit: score based on how many items are in the correct position

**Matching**: Students match items from two columns by dragging right-side items to align with left-side terms
- Best for: Vocabulary pairing, definitions, cause-and-effect, categorization
- Example: "Match each part of speech to its example: verb → jump, noun → book, adverb → quickly"
- Left column shows fixed terms; right column shows shuffled matches that students drag to reorder
- Keep both sides very short: 1 to 4 words, up to 24 characters each. The two columns sit side by side on a phone
- Partial credit: score based on how many pairs are correctly matched

**Fill in the Blank**: Students fill in missing words within a sentence
- Best for: Vocabulary in context, grammar, reading comprehension, factual recall
- Use [] in the question to mark blank positions (e.g., "The capital of [] is []")
- Two input modes: **Free text** (student types answers) or **Word bank** (student selects from a dropdown including distractors)
- Example: "Water freezes at [] degrees Celsius and boils at [] degrees Celsius"
- Partial credit: score based on how many blanks are filled correctly

**Tap the Words**: Students tap the answer in a short passage instead of typing it
- Best for: "Find and copy", "circle" and "underline" questions in reading
- Paste the one paragraph the question is about into **Passage** (up to about 80 words, so it fits a phone screen), set **How many to find**, and add every acceptable word or phrase. An answer shown in red isn't in the passage as written, so it can't be tapped
- No spelling to get wrong: any acceptable answer is right, in any case. Words tapped next to each other count as one answer ("freshly dug")
- If the answer isn't right, the student is told why (too many words, the words around it as well, …), never the answer

**Written Method**: Students work a calculation on squared paper, typing one digit in each square
- Best for: the arithmetic paper's written methods: column addition and subtraction, short and long multiplication, short and long division (short multiplication and division also take a decimal, like 5.38 × 4 or 9.36 ÷ 4)
- Choose the **Method**, enter the numbers, and choose what **The student writes**: the answer (the working is shown) or the working and the answer. The preview shows the squares they fill in
- Marked exactly: every digit in its column, as on paper. Long multiplication and division worth 2 marks earn 1 for the working with one slip, as in the SATS

### Adding a Quiz

1. Position your cursor where you want the quiz in the lesson flow
2. Click the **Quiz** button in the toolbar
3. Fill in the quiz fields:
   - **Description**: When the bot should use this quiz
   - **Question**: The question text shown to students
   - **Question Type**: Single choice, Multiple choice, Open answer, Ordered list, Matching, Fill in the Blank, Tap the Words, or Written Method
   - **Answers** (for choice questions): The answer options
   - **Expected Answer** (for open answer): The correct answer to evaluate against
   - **Input Restriction** (for open answer): Text, Integer, Decimal, Fraction, Mixed number, or Voice
   - **Min/Max Value** (for numeric types): Optional range constraints
   - **Allow Negative** (for numeric types): Whether negative values are accepted
   - **Evaluation Criteria** (for open answer): Optional guidance for AI grading
   - **Retry Limit**: Number of attempts allowed
   - **Hint**: Guidance for incorrect attempts
   - **Illustration** (optional): An image shown to the student above the question. Use this whenever the student needs to *see a figure while answering* — a diagram to measure, a shape to label, a chart to read. The illustration and the question stay on screen together. **Prefer this over placing the figure inline in the lesson body before the quiz**: an inline image is shown earlier as the bot narrates, so by the time the student answers it may be off screen. Click **Add image** on the quiz block in the editor (or in the quiz panel) to upload one (a visual tool works too, via the Visual tab), and the **×** button on the thumbnail to remove it. **What the bot knows about it:** a visual illustration is described to the bot from its settings, so the description is always exact. An image illustration is described by its **description**, and if it has **Bot can see this image** on, the picture itself is sent too. Audio illustrations, used for dictation, are never described, so the word stays secret. The bot uses all of this only to aim hints, and is told never to read out or describe what the illustration shows, because it often holds the answer. Still, don't put the answer in an image's description unless you're happy for the bot to know it.
4. Click **Save**

The quiz appears as a directive in your content (e.g., `::quiz{#123}`). Don't edit this text directly.

### Quiz Fields Explained

| Field | Purpose |
|-------|---------|
| **Description** | Tells the bot when and why to present this quiz. The bot uses this to decide the right moment. |
| **Question** | The actual question text the student sees. Keep it clear and unambiguous. |
| **Question Type** | "Single" for one answer, "Multiple" for selecting all correct answers, "Open answer" for typed responses, "Ordered list" for drag-and-drop sequencing, "Matching" for pairing items. |
| **Answers** | List of options with correct answers marked. (Single/Multiple choice only) |
| **Expected Answer** | The correct answer the AI evaluates against. (Open answer only) |
| **Input Restriction** | What type of input is allowed: "Text" (any text), "Integer" (whole numbers), "Decimal" (numbers with decimals), "Fraction" (e.g. 1/3), "Mixed number" (e.g. 2 3/4), or "Voice" (the student says their answer; presentations and worksheets, never conversation lessons). (Open answer only) |
| **Min/Max Value** | Optional range constraints for numeric input types (Integer, Decimal, Fraction). For fractions, the range applies to the evaluated decimal value. (Open answer only) |
| **Allow Negative** | Whether negative values are accepted. Default: yes. (Open answer with numeric input types only) |
| **Evaluation Criteria** | Optional guidance for the AI on how strictly to evaluate answers. (Open answer only) |
| **Retry Limit** | How many attempts before moving on. Leave empty for unlimited retries. |
| **Hint** | What the bot tells students after an incorrect answer to guide them. |
| **Marks** | What the question is worth (default 1), as a test paper marks it. An open answer worth 2 or more earns **part marks**: write the evaluation criteria as a mark scheme, one mark per point (e.g. "1 mark: says she is nervous; 2 marks: also quotes evidence from the text"), and the student is told what earned marks and what would earn the next one. Any other question earns all its marks or none. A worksheet scores by marks ("31 of 50 marks") when any question is worth more than 1. |
| **Illustration** | Optional image shown above the question in the player (e.g. a diagram, chart, or photo that the student should look at while answering). The bot is told what it shows, from a visual's settings or an image's description, plus the picture itself for a bot-visible image. It uses this for hints only and never reads it out. |

### Open Answer Input Restrictions

When creating open answer questions, choose the appropriate input restriction:

| Restriction | Use Case | Examples |
|-------------|----------|----------|
| **Text** | Written answers, explanations, names | "photosynthesis", "The mitochondria" |
| **Integer** | Whole number calculations, counts | "42", "100", "-5" |
| **Decimal** | Calculations with decimals, measurements | "3.14", "98.6", "0.5" |
| **Fraction** | Fraction answers, ratios, proportions | "1/3", "2/5", "-3/4" |
| **Mixed number** | A whole number and a fraction: the fraction box with a whole-number box in front | "2 3/4", "1 1/2" |
| **Voice** | **Presentations and worksheets, never conversation lessons.** A spoken answer: reading aloud, language practice, a prepared definition | The student *says* "because the Earth's axis is tilted" |

The input restriction affects:
- What the student can type (numbers only for Integer/Decimal, fraction format for Fraction)
- How the AI evaluates the answer (fractions are checked for equivalence, e.g. 2/6 = 1/3, unless **Simplest form only** is on)
- The placeholder text shown to students
- Whether an on-screen keypad or fraction input is displayed

For numeric types (Integer, Decimal, Fraction), you can also set:
- **Min/Max Value**: Constrain the acceptable range. For fractions, this applies to the evaluated decimal value (e.g. min=0, max=1 means 1/3 is valid but 5/3 is not)
- **Allow Negative**: Toggle whether negative values are accepted (default: yes)

#### Asking questions aloud (conversation lessons)

In a conversation lesson the student and the tutor are already talking. **Never use a Voice question there**: a box that records one answer interrupts the conversation, and the student often ends up answering the same thing twice. The editor doesn't offer Voice in a conversation lesson, and **Lesson checks** flags any that are left.

Instead, use each kind of question for what it does best:

| You want the student to… | Use |
|---|---|
| Explain, predict, give an opinion, talk something through | **Ask it aloud**: write the question into the lesson's text for the tutor |
| Recall a key word or complete a rule | **Fill in the Blank** |
| Put steps or events in order | **Ordered List** |
| Link terms to their meanings | **Matching** |
| Find words in a text | **Tap the Words** |
| Write an answer as they would in a test | **Open answer** (Text), after talking it through |

**To ask aloud, give the tutor four things:** the question, what a good answer includes, what to ask if something is missing, and the picture or passage the student needs in front of them.

```
Then ask: "A cat tore its ear on a fence. Later it had kittens. Will the kittens be
born with torn ears? Why?" Let the student answer in their own words. Listen for "no",
with a reason: the cat was not born with a torn ear, it happened during its life.
If they only say "no", ask why.

::visual{#4062}
```

- **Say it, then write it** works well for longer answers. Have the student talk the answer through with the tutor, then give **one** typed question. Don't add a second question just to capture what they said.
- **Keep some on-screen questions.** A spoken answer is part of the conversation and the transcript, but it isn't marked on its own. Use on-screen questions for what you want marked, especially in an independent check.
- **Don't write "in the quiz" or "the voice question"** about something the tutor asks aloud. The tutor would look for a question that isn't there.

#### Voice: recorded answers (presentations and worksheets)

In a **presentation** the tutor talks and the student listens, so a recorded answer is the student's only way to speak. They press **Record**, say their answer (up to 2 minutes), and can **listen back** and **record again** as often as they like. Nothing is sent until they submit. Their words are then transcribed and graded against your Expected Answer and Evaluation Criteria, exactly like a typed open answer. It suits answers worth rehearsing: reading a passage aloud, practising pronunciation, giving a prepared definition.

| Mode | Voice questions |
|------|----------------------|
| **Presentation** | **Yes, encouraged.** It gets the student speaking: they have a **Record** button. |
| **Conversation** | **No.** Have the tutor ask aloud (above). |
| **Worksheet** | **Yes**, for speaking practice. There is no recorder: the question shows and prints as "🗣️ Speak your answer aloud" with ruled lines, and it isn't marked automatically. |

Writing voice questions well:
- **Write Evaluation Criteria for speech.** Spoken answers contain fillers ("um", "you know"), false starts and self-corrections. Say explicitly that these are fine and that exact wording isn't required.
- **Ask for meaning, not spelling.** Don't use Voice for spelling — transcription can't judge it. Use a dictation quiz (listen and *type*) instead. The **Exact match (spelling)** switch is hidden for voice questions for this reason.
- **Keep it sayable.** If the expected answer takes more than a minute or two to say, split it into two questions.
- **Both of you can listen back.** The recording is saved with the lesson transcript, so you can hear how the student actually said it — and so can they. That makes voice questions genuinely useful for pronunciation and fluency review even though the grade is based on meaning.
- **"Show the student what they said" (on by default).** Turn this **off** for a speak-then-type exercise — where the student says a phrase and then has to type that same phrase. Leaving it on prints the phrase on screen and answers the typing question for them. With it off, the words stay hidden and the tutor is told not to say, spell or hint at them; the transcript is still in the lesson record for you.
- **Unless you hide it, the student sees the transcription** after submitting. A student who was misheard can tell that's what happened instead of being confused by feedback that doesn't match their answer. It's held on a reading-speed estimate from the student's age — a one-sentence answer sits on screen for about 15 seconds for a 10-year-old and around 30 for a 6-year-old, since they're reading while the tutor talks — so **fill in the student's date of birth** on their profile. Without it we assume age 10.

### Open Answer Evaluation

For open answer questions, an AI evaluates student responses by comparing them to your expected answer. The AI:
- Understands equivalent answers (e.g., "8" and "eight" can both be correct)
- Provides a correctness score (0-100%)
- Generates brief, encouraging feedback
- Considers your evaluation criteria if provided

**Evaluation Criteria Examples:**

For exact matches:
```
Accept only the exact numerical value. No units required.
```

For flexible answers:
```
Accept any response that mentions both chloroplasts and sunlight.
Allow for spelling variations.
```

For calculations:
```
Accept answers within 0.1 of the correct value.
The student should show their work is correct even if rounding differs.
```

### Writing Effective Quiz Questions

**Good single/multiple choice question:**
```
Question: What are the three inputs needed for photosynthesis?
Type: Multiple choice
Answers:
  ✓ Sunlight
  ✓ Water
  ✓ Carbon dioxide
  ✗ Oxygen
  ✗ Glucose
```

**Good open answer question (decimal):**
```
Question: Calculate 15% of 80.
Type: Open answer
Input Restriction: Decimal
Expected Answer: 12
Evaluation Criteria: Accept 12, 12.0, or 12.00
```

**Good open answer question (fraction):**
```
Question: What is 1/2 + 1/6?
Type: Open answer
Input Restriction: Fraction
Expected Answer: 2/3
Min Value: 0
Max Value: 1
Allow Negative: No
Evaluation Criteria: Accept equivalent fractions (e.g. 4/6, 8/12)
```

**Tips for choice questions:**
- Be specific and unambiguous
- Avoid "all of the above" or "none of the above"
- Make incorrect options plausible but clearly wrong
- Test understanding, not trick questions

**Tips for open answer questions:**
- Use Integer restriction for whole number answers
- Use Decimal restriction for calculations that may have decimals
- Use Fraction restriction for fraction answers (e.g. 1/3, 2/5) - the system checks equivalence automatically. When the answer must be in its simplest form, turn on **Simplest form only** (MCP: `exactMatch: true`): 2/6 is then marked wrong for 1/3, and the student is asked to simplify
- Set Min/Max values to constrain numeric ranges when appropriate
- Disable "Allow Negative" for questions where negative answers don't make sense
- Write expected answers that capture the core correct response
- Use evaluation criteria to specify acceptable variations

### Writing Good Descriptions

The description tells the bot when to use the quiz. Be specific:

**Good description:**
```
Use this quiz after explaining the three inputs of photosynthesis
to verify the student can identify them.
```

**Weak description:**
```
Quiz about photosynthesis.
```

### Setting Retry Limits

- **No limit (empty)**: Good for practice and learning
- **1 attempt**: Good for final assessments
- **2-3 attempts**: Balanced approach - allows learning from mistakes

### Writing Helpful Hints

Hints should guide students toward the correct answer without giving it away:

**Good hint:**
```
Think about what the plant needs from its environment.
What does it get from the sun, the soil, and the air?
```

**Poor hint (gives away answer):**
```
The answers are sunlight, water, and carbon dioxide.
```

### Quiz Flow in Lessons

When the bot displays a quiz:

1. The quiz UI appears with the question and answer options
2. The student selects their answer(s) and clicks Submit
3. The system checks correctness automatically
4. The bot receives the result and responds:
   - If correct: Congratulates the student and continues
   - If incorrect with retries left: Uses your hint to encourage another try
   - If incorrect with no retries: Acknowledges and moves on

### Quiz Best Practices

- **Include quizzes generously** — aim for at least 2-3 per resource, one after each major concept
- **Place quizzes after teaching** the relevant content, not before
- **Start with easier questions** and progress to harder ones
- **Vary quiz types** for engagement — mix single choice, multiple choice, open answer, ordered list, matching, and fraction questions
- **Provide meaningful hints** that teach, not just hint
- **Test your quizzes** to ensure the flow feels natural
- **Match question type to content** — use single choice for quick fact checks, open answer for calculations, ordered list for sequencing, matching for pairing concepts, fraction for math

## Assessment and Questions

### Crafting Good Questions

Questions help the bot assess understanding. Write questions that:
- Test comprehension, not just recall
- Have clear, unambiguous answers
- Build on the content just covered

**Good question:**
```
Why is photosynthesis important for animals,
even though animals don't perform photosynthesis?
```

**Weaker question:**
```
What is photosynthesis?
```

### Using Hints Effectively

Hints should guide thinking without revealing answers:

**Good hint:**
```
Think about what plants produce that animals need to survive.
```

**Poor hint (gives away answer):**
```
Animals breathe oxygen, which plants produce.
```

### Answer Flexibility

Write answers that allow for reasonable variations in student responses:

```
Answer: Animals depend on photosynthesis because plants
produce oxygen that animals breathe, and plants are the
base of the food chain. Accept any response that mentions
oxygen production or food/energy from plants.
```

## Testing Your Resources

Always test your resources before assigning them to real students. Testing lets you experience the lesson exactly as a student would.

### Quick Test (Direct)

The fastest way to test a resource:

1. Open the resource in the editor
2. Click **Test Resource** in the toolbar (right panel)
3. Select which **Bot** to use (if your organization has multiple bots)
4. Optionally select a **Student** profile to simulate (if not selected, you act as the student)
5. Click **Start Test** to open the player

This opens the lesson in a new tab where you can interact with the AI tutor via voice. Direct tests are lightweight and don't create any courses or enrollments.

**Note:** Direct tests don't save transcripts or progress. Use this for quick content verification.

### Test with Transcript Capture

If you want to review the full transcript of your test session:

1. Create an enrollment by assigning the resource to yourself as a student
2. Go to the course and open the **Enrollments** tab
3. Click the actions menu and select **Test Course**
4. Complete the lesson - the transcript will be saved
5. View the transcript in the student's Activity Log

Test sessions created this way are marked with a "Test" badge and hidden by default in the activity log (use "Hide tests" toggle to show them).

### What to Check

When testing, verify that:

- **The bot introduces the topic clearly** and engages the student
- **Images are displayed at the right moments** in the lesson flow
- **The bot asks appropriate questions** based on your content
- **Questions flow naturally** after each section
- **The difficulty level is appropriate** for your target audience
- **The lesson length** is appropriate (5-10 minutes)
- **Transitions between sections** are smooth

### Common Issues to Fix

- **Image/video descriptions** need more detail for the bot to discuss them effectively
- **Questions** don't make sense in context - reword or reposition them
- **Hints** give away the answer - make them more subtle
- **Sections are too long** - break them into smaller steps
- **Learning objectives** aren't being met - restructure the content

## Exporting and Importing Resources

Resources can be exported as self-contained ZIP files and imported to create new resources. This enables sharing between organizations, backing up content, and migrating resources between environments.

### What's in the ZIP

An exported ZIP contains everything needed to recreate the resource:
- `manifest.json` — resource metadata (name, tags, delivery mode) and media/quiz mappings
- `content.md` — the markdown content with portable placeholder tokens
- `media/` — all image, video, and PDF files
- `quizzes/` — all quiz definitions as JSON files

### Portable Tokens

During export, database-specific IDs are replaced with portable tokens:
- Image references like `![42](/api/v1/images/42/data)` become `![media-001](media://media-001)`
- Quiz references like `::quiz{#28}` become `::quiz{#quiz-001}`

During import, these tokens are mapped to newly created database IDs.

### How to Export

**From the resource editor:** Click **Download ZIP** in the right panel.

**From the resource list:** Click the actions menu and select **Download ZIP**.

**Via MCP:** Use the `export_resource` tool with the resource ID. Returns a base64-encoded ZIP.

### How to Import

**From the resource list:** Click **Import Resource** and select a `.zip` file.

**Via MCP:** Use the `import_resource` tool with base64-encoded ZIP data.

### Cross-Organization Portability

Exported ZIPs are fully self-contained. Videos are stored as binary files in the ZIP and re-uploaded to the target organization's cloud storage on import. Image and quiz references are remapped to new IDs, so the imported resource is completely independent of the original.

## Quick Reference

### Resource Checklist

- [ ] Clear learning objectives stated
- [ ] Content organized with headings
- [ ] Steps are digestible (not too long)
- [ ] **At least 2-3 quizzes** included (one after each major concept)
- [ ] **At least 1-2 images or visual tools** included (no text-only resources)
- [ ] Visual tools (number line, fraction, grid, etc.) used where structured data beats prose
- [ ] No section is more than a few sentences without a quiz, image, or visual
- [ ] All images have complete metadata
- [ ] All videos have complete metadata
- [ ] Quizzes placed at appropriate checkpoints
- [ ] Questions test understanding
- [ ] Hints guide without revealing answers
- [ ] Total length is 5-10 minutes
- [ ] Tested using the **Test Resource** button

### Media Metadata Checklist

For each image or video:
- [ ] Description explains what it shows
- [ ] Question relates to the visual content
- [ ] Answer is specific but allows variation
- [ ] Hint scaffolds without revealing
- [ ] "Bot can see this image" enabled for complex visuals (images only)

### Quiz Checklist

For each quiz:
- [ ] Description tells bot when to use it
- [ ] Question is clear and unambiguous
- [ ] Question type matches the content (single, multiple, open answer, ordered list, matching, or fill in the blank)
- [ ] **No recorded answers in a conversation lesson:** the tutor asks spoken questions aloud, from the lesson's text ([how](#asking-questions-aloud-conversation-lessons))
- [ ] The same thing isn't asked twice: talked through once, then at most one question on screen

For choice questions:
- [ ] Correct answer(s) marked appropriately
- [ ] Wrong answers are plausible but clearly incorrect

For open answer questions:
- [ ] Expected answer captures the correct response
- [ ] Input restriction matches the expected answer type (text/integer/decimal/fraction, or voice in a presentation or worksheet)
- [ ] Min/Max values set if a numeric range is appropriate
- [ ] Allow Negative set correctly for numeric types
- [ ] Evaluation criteria added if flexibility is needed

For all quizzes:
- [ ] Retry limit set appropriately for the context
- [ ] Hint guides without revealing the answer

### Writing Style Checklist

- [ ] Instructions for the bot, not a script
- [ ] "The student" with they/them pronouns
- [ ] Clear, concise sentences
- [ ] Explicit about what to teach
- [ ] High-level guidance (bot is knowledgeable)
