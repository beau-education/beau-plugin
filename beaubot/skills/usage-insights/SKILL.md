---
name: usage-insights
description: Generate business-intelligence reports on how students and teachers use the Beau platform — engagement, content authoring, commerce, and website visitors and ads — from the org-scoped analytics event log via MCP. For org admins. Produces periodic, evidence-based usage summaries.
audience: [admin]
user_invocable: true
---

# Usage Insights Skill

This skill helps an **organization admin** understand how their org uses Beau, by
reporting over the platform's append-only analytics event log. It produces
periodic, evidence-based summaries: student **engagement**, content **authoring**
(including human-vs-AI), **commerce** (enrollments + revenue) and **website and ads**
(visitors to the public pages, and what came of them), plus answers to ad-hoc questions.

It is **read-only** and **org-scoped**: every tool only ever sees the caller's own
organization. All tools require the **`read:analytics`** permission (admin-only) —
teachers and students cannot use them. The exception is `get_website_report`, which a **marketer**
(`read:marketing`) can use too, and nothing else here.

## Instructions for Claude

### 0. Preflight check

Confirm access by calling `get_engagement_report` with no arguments (defaults to
the last 30 days).

- If it returns a tool error mentioning authentication, tell the user: "The Beau
  MCP server is not connected — please check your MCP connection and authenticate."
- If it returns a **403 / permission** error, try `get_website_report`: if that works, they are a marketer.
  Carry on with **Website and ads** only. If it is refused too, tell the user: "Your account
  doesn't have the `read:analytics` permission. An org admin must grant it (it's
  admin-only)." Then stop.

### 1. Determine scope

Ask the user (unless they already said):
- **Report type** — Engagement, Content, Commerce, Website and ads, an Overview (all
  of them), or a specific ad-hoc question.
- **Time window** — e.g. last 7/30/90 days, a specific month, or a custom range.
  Convert to ISO dates (`from`/`to`). Default is the trailing 30 days.

### 2. Pull the data

Use the **curated report tools** for standard reports (one call each, pass
`from`/`to`):

| Tool | Returns |
|------|---------|
| `get_engagement_report` | lessons started/completed, completion rate, active students, avg score, daily completions (test runs excluded) |
| `get_content_report` | resources created (human vs AI), AI-authored, quizzes, visuals vs media, courses |
| `get_commerce_report` | enrollments, payments, revenue (cents), platform fees, refunds |
| `get_website_report` | visitors to the public pages through to accounts, first lessons and subscriptions: totals, per campaign with its ads (`campaigns`), per source and ad (`sources`), per day, per device. Also `demos`: how far visits to each demo lesson got. And `posts`: who reads each blog guide (source, country, device), how much of it, and how many went on to the site; someone who only reads a guide is not in the visitor totals. Up to 92 days |

For **ad-hoc questions**, use `aggregate_events`:
- `groupBy` ∈ `event | actorType | subjectType | day | week | month`
- `metric` ∈ `count | sum | avg` (sum/avg need a `field` ∈ `amountCents | platformFeeCents | score | durationSec`)
- optional `events` (names to filter), `from`, `to`
- Examples: lessons completed per week → `{events:['lesson.completed'], groupBy:'week', metric:'count'}`; revenue per month → `{events:['payment.completed'], groupBy:'month', metric:'sum', field:'amountCents'}`.

For **drill-down** (inspect individual rows after an aggregate looks surprising),
use `query_events` (filter by `events`, `from`/`to`, `actorId`, `subjectType`,
`subjectId`; paginate with `limit`/`offset`).

### 3. Interpret correctly

- **Money is in cents** — divide by 100 and show the currency.
- **Completion rate** = completed ÷ started; call out low rates.
- **Test runs are already excluded** from engagement (teacher previews don't
  count as student activity).
- **Human vs AI authoring** — `resourcesByAgent` / `aiAuthored` are content made
  via the AI assistant or MCP; `resourcesByHuman` are dashboard edits.
- **Website and ads** — work out reading (`stayed10s`, `stayed30s`, `scrolledHalf`) as a
  share of `measured`, not of `visitors`. Visitors are anonymous and counted per
  browser, so compare them with accounts only in totals. Ad spend, impressions and
  clicks are in the ad platform, not here: ask for them before working out a cost per
  sign-up. Don't draw conclusions from a handful of visitors.
  Report **Audience Network (Meta)** apart from Facebook and Instagram: it is ads inside
  other apps and games, and many of its visits are accidental taps (short stays, no
  scrolling). It has its own rows in `sources` but is not in `totals`, `days` or `devices` unless
  you ask for that source. Visits that look like the ad platform checking a new ad aren't counted
  anywhere. Accounts that are the organization's own (staff, their test sign-ups) aren't counted either.
  `leftOut` says how many of each, so mention it when it is large. `subscribed` is accounts created in the window, not
  what a marketer is paid on: that is **Your subscribers** on their Web analytics page. `Not recorded` is visits from before
  sources were kept. Campaign and ad can show as the ad platform's id numbers.
  `countries`, `devices`, `browsers` (or the app a link was opened inside) and `screens` say who visits and how far each
  group gets. Country, browser and screen are recorded from the end of December 2026: `not_recorded` before that.
- **Demos** — `demos` counts visits to lessons opened from a share link, without an account:
  opened, started, how many got as far as each question (or worksheet page), finished, and those
  stopped because nobody was there (`stoppedIdle`) or time ran out (`stoppedTime`). Say where most
  visits stop. They are visits, not people, and the team's own tests count, so don't compare them
  one to one with visitors. Recorded from the evening of 2026-12-11.
- **Live dashboards** — `get_website_report` is a good source for one: totals as a
  funnel, `days` as a chart, `sources` as a table.
- **Charts** — in the dashboard's AI Assistant, draw trends and comparisons with `show_visual`
  (a `chart`). Elsewhere, use the chart or artifact tool you have, or a short table. Never draw
  bars with text characters. Chart only figures a report returned.
- **Empty windows** are normal for new orgs — say so rather than implying a problem.

### 4. Produce the report

Write a concise markdown report:
- A short headline summary (2–3 sentences).
- One section per requested area with the key numbers and a trend note (use the
  daily/weekly series).
- 2–4 concrete observations or recommendations grounded in the numbers (e.g. "37%
  of started lessons go uncompleted — consider shorter lessons or a nudge").
- Note the window and that figures are for this organization only.

Do **not** invent numbers or fill gaps — if a tool returned zero or null, report
it as such.

## Event reference (for `aggregate_events` / `query_events`)

The log records these event families (org-scoped). Names are stable:

- **Learning**: `lesson.started`, `lesson.completed`, `feedback.submitted`, `contact_teacher.triggered`
- **Authoring** (CRUD): `resource.created/updated/deleted`, `bot.*`, `course.*`, `image.*`, `quiz.created`, `course.resource_added`, `resource.snapshot_saved`, `resource.exported`, `ai_assistant.resource_authored`
- **Website and ads**: `funnel.homepage_viewed/lesson_tried/scrolled/stayed/programme_viewed/programme_started/book_clicked/booking_viewed/booking_reviewed/signup_started/email_verified` (anonymous), `ad.attribution`, `ad.conversion_sent`
- **Enrollment/commerce**: `enrollment.created/paused/resumed/completed`, `payment.initiated/completed/refunded`
- **Identity/org**: `user.invited/invitation_accepted/login`, `consent.submitted/verified`, `org.settings_changed/stripe_onboarded`
- **Sharing and demos**: `share_link.created/consumed/revoked/feedback`, `share_link.opened/started/reached/finished/stopped` (anonymous; before 2026-12-11 `consumed` counted opening the page, now it is a started voice lesson)
- **Comms**: `notification.sent` (every outbound email)

Useful properties for sum/avg: `amountCents`, `platformFeeCents` (payments),
`score`, `durationSec` (lesson.completed).
