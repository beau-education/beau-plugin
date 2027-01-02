---
audience: [admin]
title: Admin Guide
note: >-
  Human UI documentation for the Beau admin dashboard, for administrators.
  NOT authoring instructions for the agent.
---

# Admin Guide

This guide covers administrative functions including organization settings, user management, bot configuration, and tag management. Admins also have access to all teacher capabilities.

## Organization Settings

Navigate to **Admin > Settings** to configure your organization. The tabs follow the order you set things up in:

| Tab | Contents |
|-----|----------|
| **General** | Organization details, logo, contact info, business address, who you teach, safeguarding lead, time zone |
| **Homepage** | Your public homepage: words, colour, banner, featured worksheets and videos, teachers |
| **Policies** | Your terms, privacy, refund and AI privacy policies, each on its own public page |
| **Families** | Letting families sign up themselves (with your sign-up link), and parental consent |
| **In-person lessons** | Half terms, and recording in-person lessons |
| **Payments** | Stripe connection status and platform fee (read-only) |
| **AI** | The three OpenAI API keys (primary, share links, AI assistant) |
| **Share links** | Share-link kill switch and revoke-all panic button |
| **Help** | The tour on each home page's Getting started tile |

If the primary OpenAI API key is not configured, a warning banner appears across all tabs linking to the AI tab.

### General Tab

#### Organization Details

**Organization Name** is displayed throughout the platform and cannot be changed directly. Contact support if you need to update it.

**URL Slug** determines your organization's custom dashboard URL. For example, if your slug is `bright-minds`, your dashboard URL will be:

```
https://beau.bot/bright-minds/dashboard
```

**Slug requirements:**
- 3-64 characters
- Lowercase letters, numbers, and hyphens only
- Must start and end with a letter or number
- Cannot contain consecutive hyphens
- Certain slugs are reserved (auth, api, admin, etc.)

The system validates slug availability in real-time as you type. If you change the slug, you'll be redirected to the new URL after saving.

#### Organization Logo

Upload your organization's logo to brand the platform. The logo appears:
- At the top of student and teacher dashboards
- Under **Join a course** on the student home page
- On the Auth0 login and signup pages for your organization

When you upload or change the logo, it is automatically synced to Auth0 so your login page displays your organization's branding. This sync requires the API to be served over HTTPS (production environments).

**Logo requirements:**
- Square image (1:1 aspect ratio)
- Minimum: 200×200 pixels
- Maximum: 512×512 pixels
- Only PNG and JPEG formats are supported (PNG recommended for transparency)
- Maximum file size: 500KB

To upload a logo:
1. Click or drag an image into the upload area
2. The image is validated against the requirements
3. If valid, the logo uploads and displays immediately

#### Contact Information

| Field | Description |
|-------|-------------|
| **Website URL** | Your organization's public website. Appears in course listings and on the consent form. |
| **Contact email** | Shown on your homepage and the consent form. Replies to the emails Beau sends for you go here, and so do new consent forms. Use a shared address (such as support@…), not a personal one. Families asking for help use the Help dialog, not this address. |
| **Phone Number** | Select a country code from the dropdown and enter the number in national format. Shown on the consent form. |

The country code dropdown automatically suggests a code when you select a country in the address section.

**Tip**: Contact information (website, email, phone) is displayed in a "Contact Us" section at the bottom of the parental consent form when consent is enabled. Make sure these details are filled in so parents know how to reach you.

#### Business Address

Enter your organization's physical address. All fields are optional but help establish trust with potential students:

| Field | Description |
|-------|-------------|
| **Address Line 1** | Street address, P.O. box, company name |
| **Address Line 2** | Apartment, suite, unit, building, floor (optional) |
| **City** | City or locality |
| **State/Province/Region** | State, province, county, or region |
| **Postal Code** | ZIP or postal code |
| **Country** | Select from the dropdown (ISO country codes) |

#### Who Do You Teach?

Choose **Children**, **Adults** or **Both**. It decides whether accounts have a parent or guardian, and the words your students and families see. It's saved as soon as you choose it, and it's **Children** unless you change it.

- **Children**: a parent or guardian holds each account. They book and pay, give consent, and get your lesson notes. Booking asks for their name and the student's.
- **Adults**: students hold their own accounts, and nothing mentions parents. Booking asks for the student's own name and date of birth; consent (if you ask for it) and lesson notes are theirs.
- **Both**: booking asks "Me" or "Someone I look after", and a parent or guardian's name is optional on the account.

Safeguarding is the same for every choice: your safeguarding lead, welfare alerts and the Safeguarding register cover adult students too.

#### Safeguarding Lead

Choose the person responsible for keeping children safe in your organisation, from your admins (they need to be an admin to open **Admin ▸ Safeguarding**). It's saved as soon as you choose. Your safeguarding lead:
- is emailed straight away about anything **urgent**: a worrying comment in an AI lesson (the student's teacher is told too), or an urgent concern a teacher raises;
- is emailed every **Safeguarding concern** sent from **Ask for help** (see **Support**);
- is emailed about any concern in an AI lesson that has no teacher;
- is named to parents in **Keeping your child safe** on your homepage and booking pages.

Until you choose one, urgent concerns teachers raise go to your organisation's email, and AI lesson alerts go only to the student's teacher. **Name your safeguarding lead** stays on your Quick Start list until it's set. A sole tutor chooses themselves.

#### Time Zone

Calendars, lesson times, enrolment dates and booking emails all use your organization's time zone. It defaults to Europe/London; summer time is handled for you. It's saved as soon as you choose it.

### Homepage Tab

Your organization can have a public homepage at **beau.bot/your-slug** that anyone can visit. It shows who you are and lists every course with open enrollment (teacher previews are left out). A visitor picks a course, signs up (or signs in) and goes straight on: to the booking page for in-person lessons, or to **Join a course** on their home page for AI lessons, where they enrol or pay.

The homepage needs **Let families sign up themselves** on (Families tab), since every course on it leads to sign-up. Turning it off takes the page down too.

- **Publish the homepage**: the on/off switch. **View page** opens it once it's on.
- **Headline** and **Introduction**: the words across the top of the page. With no headline, it reads "Learn with" and your organization's name.
- **Brand colour**: the buttons and, with no banner photo, the background behind the headline. It also colours the **Pay** button at checkout.
- **Banner photo** (optional): a wide photo behind the headline, at least 1200×400px.
- **A lesson to try** (optional): one lesson shown at the top of the page with its title image. Visitors open it without an account, through its share link, so create one first (the lesson's **Share** button) and keep **Allow share links** on. A lesson with the tutor uses your OpenAI credit each time a visitor plays it; a worksheet costs nothing to play.
- **Get to know us**: up to 6 narrated worksheets or videos that introduce your organization. Visitors play them without an account. A worksheet is featured through its share link, so create one first (the worksheet's **Share** button) and keep **Allow share links** on (Share links tab). Videos are the ones uploaded to your media library.
- **Show our teachers**: lists the teachers of your in-person courses with their photo, subjects and bio from their teaching profile (Account › Teacher). Teachers with no bio or subjects are left out. The section is headed **Our teachers**, or **Taught by** when only one teacher is shown.
  Under each teacher's name are the background check and memberships you've recorded on their user page (see **Editing Users**), e.g. "Enhanced DBS checked · Mar 2026 · on the DBS Update Service". When every teacher has a check recorded, a badge under your headline says so: "Enhanced DBS checked" when they all have the same check, "Background checked" when their checks differ. It links to **Keeping your child safe**.
  Each teacher has a **Contact** button. It opens a short form (name, email, optional phone, message), and the message is emailed to the teacher with reply-to the parent, so the teacher's own email address stays private until they reply.
- **What parents say** (optional):
  - **Google reviews**: paste two links from your free Google Business Profile (business.google.com): the "Ask for reviews" link (the **Leave a review** button opens Google's star-rating box) and your Google Maps link (**Read our reviews on Google**).
  - **Testimonials**: up to 6, shown as a carousel that moves on by itself, each with the parent's words, a name and an optional description ("Mum to a little girl, age 7"). Use parents' real words, unedited, and only with their permission: UK law treats fake or edited reviews as misleading.
- **Questions parents ask** (optional): up to 12 questions and answers, shown as a list parents open one at a time.
- **Keeping your child safe** (shown automatically when there's something to say): your safeguarding lead's name, that every teacher has a background check (when you've recorded one for each), and, if you have AI lessons, how they're kept safe. It links to Beau's **Safety** page (beau.bot/safety). The same panel appears on your booking pages.
- **Find us**: your address (with an **Open in Google Maps** button), phone and email, taken from the General tab, so there's nothing to type twice. Switch it off if you'd rather not show your address, for example if you teach from home.
- **Social media** (optional): links to your Facebook, Instagram, YouTube, TikTok, LinkedIn and X pages, shown as icons at the bottom of the page. Paste the link to your page; leave one empty to leave it out.

Your logo, website and privacy policy (General tab) appear on the page too.

### Policies Tab

Write your **Terms of Service**, **Privacy Policy**, **Refund Policy** and **AI Privacy Policy** here, in Markdown (`# Heading`, `**bold**`, `- list item`). Use **Preview** to check how one looks. Each one you write gets its own public page (beau.bot/your-slug/policies/…), linked from the bottom of your homepage; leave one empty to leave it out. **View page** opens a saved policy.

The homepage, the consent form and the students' Help links all link to the policies you write here: the AI Privacy Policy first, otherwise the Privacy Policy.

### Families Tab

#### Sign-up

Turn on **Let families sign up themselves** so parents and students can create an account with your organization's sign-up link, without an invitation. The link is shown on this tab: click it (or its copy button) to copy it, and share it with parents and students.

#### Parental Consent

For organizations that require explicit consent before students have AI lessons (e.g., parental consent for minors), enable the built-in consent form.

##### How Consent Works

1. Toggle **Require parental consent for students** to on
2. Configure the consent form (introduction text, custom questions)
3. Students can use the dashboard straight away. Until consent is given, **Give consent for AI lessons** is a step in the **Setup** tile on their home page, and every Start lesson button takes them to the form first
4. A parent or guardian completes the form on the student's device
5. On submission, consent is **automatically verified** and AI lessons can start

The consent form is built into the platform — no external forms or manual verification needed.

**No lesson can start without it.** Beau enforces consent on the server, not just in the dashboard: a student whose consent is outstanding is refused every lesson, and if they open a lesson link in the student player they see a screen asking a parent or guardian to complete the form, with a link to it. Teachers, administrators and anonymous share-link visitors are never asked. If you switch consent on when you already have students, each of them is asked before their next AI lesson, whatever their status was before.

A **verified email** is required before a student's first AI lesson too, in the same way: a Setup step until it's done, and lessons refuse to start without it. Teachers and administrators must verify their email before using the dashboard at all.

**Withdrawing consent.** A parent can see what they agreed to, and withdraw it, under **Account › Parent or guardian**. You are emailed when they do. AI lessons stop until consent is given again; in-person lessons are not affected. Revoking consent from the student list does the same. Either way the record of what was agreed, and when it was withdrawn, is kept (**View Withdrawn Consent**).

##### Configuring the Consent Form

When consent is enabled, a two-column layout appears with configuration on the left and a live preview on the right:

**Introduction Text** (optional): Custom text displayed at the top of the consent form, above the checkboxes. Use this to explain what the platform does and why consent is needed.

**Built-in fields** (always shown when consent is enabled):
- Parent/Guardian Full Name (required)
- "I consent to the student having AI tutoring lessons: spoken lessons with Beau, an AI tutor (not a person)" checkbox (required)
- "I have read and agree to the Privacy Policy and the AI Privacy Policy" checkbox, linking each policy you have written under **Settings › Policies**. Shown, and required, when you have either policy. A new parent's one-form setup (see **What Parents See**) links the policies beside the consent box instead of asking for this second one, and the consent record says they were shown rather than accepted

**Custom Questions**: Add up to 10 custom questions to gather additional information from parents. Each question has:

| Setting | Description |
|---------|-------------|
| **Question text** | The label shown to parents |
| **Type** | Text (single line), Textarea (multi-line), or Checkbox |
| **Required** | Whether the parent must answer to submit the form |

##### Consent Form Preview

The right side of the Families tab shows a live preview that updates as you configure the form. This shows exactly what parents will see, including:
- Introduction text
- Parent name field
- Consent checkboxes
- Privacy policy checkbox (if configured)
- Custom questions
- Contact Us section (populated from your contact info on the General tab)

##### What Parents See

Setup asks only what the first lesson needs, and in an organization that teaches children it opens by itself right after sign-up (naming the course the parent chose on your homepage, which starts as soon as they add their child).

When a new parent has nothing else to answer, setup is **one form**: the course, their child's name and date of birth, their own name, and the consent box (when consent is on), with links to your privacy policies. Its button opens the child's first lesson; an unverified email is confirmed on the way. When that first lesson ends (or is left partway), the parent gets one email, once per child, with a link back to the dashboard.

If you have an in-person course, record in-person lessons, or added custom questions to the consent form, parents get the step-by-step setup instead:

1. **Who's learning**: each child's name and date of birth
2. **The parent's name**, only if sign-up didn't give it (the address is optional)
3. **Consent for AI lessons** (when consent is on): the parent fills in their name, checks the required boxes, answers any custom questions, and submits
4. With an in-person course only: **allergies and medical needs** (teachers and admins see the answer at the top of the student's page; it is never shared with the AI tutor) and the answer on **recording**
5. **Verify your email** (required before AI lessons)

Interests, learning goals, school and a photo are optional, offered at the end as **Tell us more**. An adult student (an organization that teaches adults) has no parent steps: they go straight to their courses, and the first lesson asks for anything still missing. Anything left undone stays in the **Setup** tile on their home page, and reminder emails follow after 2, 9 and 23 days.

The consent form displays your organization's logo and name, and includes a "Contact Us" section at the bottom showing your website, email, and phone number (if configured on the General tab).

##### Consent Statuses

Students have one of these consent statuses:

| Status | Description |
|--------|-------------|
| **N/A** | Consent not required (consent not enabled, or non-student role) |
| **Pending** | Consent required but not yet submitted |
| **Submitted** | Parent has submitted the consent form (auto-verified) |
| **Verified** | Consent verified — student has full access |

**Note**: Consent is automatically verified on submission. The Submitted and Verified statuses are functionally equivalent for access purposes. Admins can manually verify or revoke consent from the student list if needed.

##### Viewing Consent Responses

After a student's consent has been submitted, you can review the response:

1. Go to **Teaching > Students**
2. Find the student with **Verified** consent status
3. Click the action menu (three dots)
4. Select **View Consent**

The dialog shows the complete consent response including parent name, all checkbox answers, custom question responses, and the submission timestamp.

##### Managing Consent After Submission

From the student list action menu:

- **Verify Consent**: Manually verify consent for students showing Pending or N/A status (useful for paper-based consent received outside the platform)
- **View Consent**: View the submitted consent response details
- **Resend Welcome Email**: Re-send the welcome email to a verified student
- **Revoke Consent**: Block a student's access by resetting their consent to Pending. The student will need to re-submit the consent form to regain access.

### In-person lessons Tab

Set up in-person tutoring (see **In-Person Tutoring** below):

- **Half terms**: add each half term parents can buy, with its first and last day and any days off in it (bank holidays, INSET days). A half term with bookings keeps its dates (only its name can change) and can't be deleted.
- **Recording in-person lessons**: let teachers record lessons for AI notes (see **Recording in-person lessons** below).

### Payments Tab

Displays your Stripe Connect account status and platform fee percentage (read-only). Manage your Stripe connection from the **Admin > Payments** page.

For detailed Stripe setup instructions, see the **Payments and Stripe Integration** section below.

### AI Tab

Beau uses OpenAI for three separate workloads. You can use **one key for everything**, or set a **dedicated key per workload** so you can monitor usage and apply separate spend limits in the OpenAI dashboard. The tab shows a status table — what each key powers and whether it's configured — with a pencil **edit** action per row that opens a dialog to set, replace, or clear the key. Keys are masked after saving and never shown again.

| Key | What it powers | Required? |
|-----|----------------|-----------|
| **Primary** | Student lessons (voice), freetext grading, image generation | Yes |
| **Share links** | Public / anonymous shared lessons | Optional — falls back to the primary key |
| **AI assistant** | Teachers authoring resources with the in-dashboard AI assistant | Optional — falls back to the primary key |

Audio clips and worksheet narration don't use your key: Beau records them, up to an hour of audio a day per organisation.

Setting the optional keys lets you meter and cap share-link and content-authoring spend independently of student lesson traffic. Clearing an optional key (via its edit dialog) makes that workload fall back to the primary key.

**Important**: Without a primary OpenAI API key, resource testing and student lessons will not work.

### Share links Tab

Public lesson URLs let anyone — including people without an account on your platform — take a specific lesson by clicking a link. Teachers create the links from the resource editor; this tab is where you manage them at the organization level. (The dedicated share-link OpenAI key lives on the **OpenAI** tab.)

**Allow share links**: master kill switch (saves immediately). When off, every public share URL returns 404 immediately, regardless of how recently it was created. Use this if you suspect a link has leaked or to disable the feature outright.

**Revoke all share links** (panic button): soft-deletes every active share link across the organization in one click. Confirmation required. After revoking, teachers can create new links any time — only the existing ones become invalid.

**What share-link traffic does not record**:
- No enrollment, no transcript, no quiz scores
- No student profile, no user row
- The visitor's interaction is in-memory only and disappears when they close the tab

### Help Tab

Every home page has a **Getting started** tile with the user guides and a **tour** (the ▶ button). By default it plays Beau's own tour for that audience: the parents and students tour, the teachers tour, and for admins the tutoring company tour. To play your own instead, choose one of your narrated worksheets for students and parents, teachers or admins (share the worksheet first, from its **Share** button).

## In-Person Tutoring

**Recording in-person lessons.** Turn on **Allow recording in-person lessons** (Settings › In-person lessons) to
let teachers record a lesson on its page, to have AI transcribe it and draft notes for the teacher and
the parent. A lesson can only be recorded if the student's parent has said yes under **Account ›
Parent or guardian › Lesson recordings**. The recording is never kept, only the transcript, which only
teachers and admins see. It uses your organisation's OpenAI key.

**Moving lessons you already run into Beau?** On the calendar, **Add an existing booking** enters one
by hand: the student, course, teacher, half term, lesson length and lessons a week (and, if the half
term has already started, how many lessons are left). It's for lessons paid for outside Beau, so the
family isn't charged or emailed, and it doesn't count in Earnings. Then set its times under **To
schedule** as usual. Invite the students first if they aren't on Beau yet.

When you add an existing booking, choose the family's account, then **Who are the lessons for?**: the account itself, a child already on it, or **A child** (type their name). A new child is added to the family's account, with no sign-in of their own, and their name is what appears on the calendar.

Your organization can sell in-person lessons a half term at a time, alongside AI lessons. A parent signs in as the student (the student's account uses the parent's email), chooses a half term, a teacher, a lesson length and lessons a week, adds a note on the times that suit them, and pays at checkout. The teacher then arranges times with the family and schedules the lessons.

**Setting it up**
1. Add your half terms (Settings › In-person lessons).
2. Each teacher fills in **Account › Teacher**: bio, subjects, a **price for each lesson length** they offer (30, 45 or 60 minutes) and how many days' notice they need to reschedule a lesson (14 by default). Only the teacher can set their prices; you can see them. A teacher without a price for one of the course's lengths isn't offered to parents.
3. A teacher creates a course with **Course type: In-person lessons** (it can also have AI lessons on its Resources tab, for students to do between sessions), chooses the lesson lengths, the most lessons a week, the teachers and the half terms, and turns on **Open Enrollment** so parents can book it.
4. **Course prices** (optional): to charge differently on one course, for example less per student for a small group than for one-to-one lessons, turn on **This course has its own prices** in the course's in-person section and set a price for each lesson length. Every teacher on that course then charges those prices instead of their own.

**Prices and fees**: a booking is the whole half term: every teaching week × lessons a week, at the course's price for that length if it has its own, otherwise the teacher's. It's the full price whenever it's bought (it can be bought until the start of the half term's last week). A week with a bank holiday still counts; the teacher schedules around it. In-person bookings carry their own platform fee (shown on the Payments tab), separate from the fee on AI courses. Payments go to your organization's Stripe account; **Payments** shows in-person income per teacher so you can pay your teachers.

**Scheduling**: a paid booking appears under **Calendar › To schedule** with the family's note and contact details. The teacher agrees times with the family, then clicks **Schedule**: they see their week, click the agreed times, and Beau creates every lesson of the half term, leaving out any week that clashes (for a single lesson instead). If the half term can't hold every lesson owed (for example, a booking made or entered in its last week), the rest carry on into your next half terms, skipping their days off and the holidays between them (or into the following weeks, if no later half term is set up); the preview says which lessons fall after the half term. The family is emailed every date. A lesson cancelled later puts the booking back under To schedule, to rearrange.

**Setup reminders to families**: an account with Setup steps still to do (the student profile, allergies and medical needs if you have an in-person course, consent, the parent's details, the recording answer) is emailed what's missing and why it matters for the student's lessons, with a link to each. At most three emails: 2 days after signing up, a week later, then two weeks after that. They stop once Setup is done, and go only to accounts that have signed in.

**Families with more than one child**: a parent can book for another child on the same account ("Someone new" on the booking page). The child appears in **Families** with the parent's name and email; they have no sign-in of their own, and every email about them goes to the parent. A support case a parent opens about one of their children says so ("from Sarah, about Tom") and goes to that child's teacher.

**Reminders to teachers**: when a lesson finishes it's marked **Attended** unless the teacher has said otherwise, and they're emailed a link straight to the lesson to change that and add notes. Each morning, a teacher with bookings to schedule or lessons still to mark gets one email listing them, each with its link (bookings for a half term more than two weeks away are only counted). Nothing to do, no email.

**Cancelling a booking**: **Cancel booking** under To schedule cancels a booking's lessons still to come and takes it off the list; lessons already given stay, and you choose whether the family is emailed. No money moves: use it for a booking paid for outside Beau, or refund the payment from **Payments** instead (which can cancel the booking too). A booking whose half term is over with lessons never scheduled is marked **Half term over**: schedule the rest later, or cancel it.

**Adding lessons**: a family can't book the same half term twice. If they need more lessons a week, they add them to their booking (from **My lessons**, or by choosing that half term on the booking page again) and pay for the extra lessons at the price per lesson they booked at, for the weeks left. The booking comes back under **To schedule** with the extra lessons, and the teacher is emailed with the family's note.

**Calendar**: shows every teacher's lessons, bookings to schedule and blocked-out time. With more than one teacher, each teacher's lessons are in their colour; with one teacher (or one chosen), each student's are. Filter by **Teacher** or **Student** above it. Choose a teacher to schedule for them, block out time for them (e.g. sick leave), or move one of their lessons. Blocking out time with booked lessons in it cancels those lessons after you confirm; they then wait to be rearranged, or refund the family from **Payments**.

**Not yet available**: parents moving or cancelling a lesson themselves, paid extra lessons, automatic refunds for cancelled lessons, and reminders before each lesson.

## Reviewing lessons with comments

Before a course goes to families, a reviewer (an admin or teacher) can check each lesson and leave **comments**, as in Google Docs: on some words, a question, a visual or the whole lesson. Comments are only for staff and never reach the AI tutor or students. **Comments** in the menu lists every open comment by programme and course, so a reviewer can work through a course, and a mention or assignment emails the person asked. See the teacher guide, "Comments: reviewing a resource with colleagues".

## Lesson checks and approval

In the resource editor, **Lesson checks** finds common mistakes in a lesson's questions: a right answer that is always the longest or always option A, a hint that gives the answer away, quotes that aren't in the text, multi-mark questions without a mark scheme, the same option twice, tap-the-words passages or matching and ordering labels too long for a phone, and recorded answers in a conversation lesson (the tutor asks aloud instead). A teacher or admin who has reviewed a lesson clicks **Approve this lesson**, which records who approved it and when. An edit afterwards shows the lesson as changed since approval. See the teacher guide for details.

## User Management

Navigate to **Admin > Users** to manage all users in your organization.

### User List

The user list displays:
- Name and email
- Role (admin, teacher, or student)
- Tags assigned to the user
- Invitation status
- Consent status (if consent forms are configured)

Use search and filtering to find specific users.

### Managing Student Consent

If parental consent is enabled (see the **Settings › Families** tab), consent is automatically verified when the parent submits the built-in form. No manual verification is needed for the normal flow.

However, you can manage consent manually from the student list:

- **Verify Consent**: Grant access to students showing "N/A" or "Pending" — useful when you've received consent through other means (e.g., paper forms)
- **View Consent**: Review the submitted consent response (parent name, checkbox answers, custom questions)
- **Resend Welcome Email**: Re-send the sign-in link to a verified student
- **Revoke Consent**: Block access by resetting consent to Pending. The student must re-submit the form to regain access.

### Creating Users

1. Click **Invite staff**
2. Enter their name and email address
3. Select their role (teacher or marketer)
4. The system sends an invitation email

### Invitation Status

Users display one of these statuses:
- **Pending**: Invitation sent, awaiting acceptance
- **Accepted**: User has activated their account
- **Legacy**: Pre-existing user from before the invitation system

You can resend invitations to users with Legacy status.

### Editing Users

Click on any user to change what only an admin can:
- Their **roles** (admin, teacher, marketer, student)
- Their **tags**
- **Delete user** (after a confirmation): their sign-in is deleted, so they lose access straight away; their lessons, transcripts and other records are kept
- For a teacher, **Background check and memberships**, shown to parents on your homepage and booking page:
  - Tick that you've seen their criminal record or background check certificate, then say **which check** it is, as your country names it (in England, **Enhanced DBS**; in Scotland, **PVG**), and the date it was **issued**. The suggestions follow your organization's country (General tab), and you can type any check. Tick **Kept up to date by a monitoring service** if it's on one (in England and Wales, the DBS Update Service: parents then see "on the DBS Update Service").
  - It's saved with **Save Changes**, along with their roles and tags.
  - **Professional memberships**, e.g. The Tutors' Association.
  - Record only what you've seen on the certificate. Don't store the certificate or its number in Beau. Beau doesn't carry out checks itself.

Everything else about a person is theirs to edit, on their own **Account** pages: their name, photo and, for teachers, the **Teacher** tab with two separate texts:
- **Your bio, for parents**: shown to parents choosing a teacher and on your public homepage
- **How you teach**: read by the AI tutor in lessons, never shown to parents or students

### Managing User Roles

When editing an existing user, admins can manage their roles using the **Roles** multi-select field. The available roles are:

| Role | Access |
|------|--------|
| **Student** | View enrolled courses, complete resources, track own progress |
| **Teacher** | Create resources and courses, manage enrollments, invite students, monitor student progress |
| **Marketer** | Web analytics only: visitors, sign-ups and subscriptions, as totals. No names, students, lessons, payments or settings |
| **Admin** | All teacher capabilities plus user management, bot management, and tag management |

**How role changes work:**

- **Users** lists staff. Someone with only the Student role is listed under **Families** (or Students) instead: to give them a staff role, open the menu on their row there and choose **Change roles**
- Select one or more roles from the dropdown (Admin, Teacher, Marketer, Student). Someone with several gets a view for each on their home page, with a switch at the top
- Click **Save Changes** to apply
- For users who have accepted their invitation, role changes are synced to Auth0 immediately
- For pending or legacy users, roles are stored locally and synced when they accept their invitation
- Non-manageable roles (e.g., superadmin) are preserved and cannot be changed through this interface

**Safety guards:**

- **Only admins** can modify user roles (server-enforced)
- **Last admin protection**: You cannot remove the admin role from the only admin in the organization
- **Self-role change**: If you change your own roles, the page will reload automatically to apply the new permissions. You may need to log in again if your access level changed significantly.

**Note**: Only admins can invite teachers. Teachers can invite students but cannot create other teacher accounts.

### Why Profile Information Matters

When the AI bot delivers a lesson, it receives context that includes:
- The bot's system prompt
- The teacher's "How you teach" text
- The student's profile description
- The resource content

This allows the bot to personalize delivery based on teaching style and student background. As an admin:
- Encourage teachers to fill in **How you teach** (Account › Teacher) with their expertise and approach
- Encourage parents to fill in **About the student** (Account › Student)
- Create bot descriptions that complement your teachers' styles

**Example student profile:**
```
Lily is 11 years old. She loves dinosaurs, swimming and
drawing. She has a pet hamster named Biscuit.
```

This simple profile helps the bot personalize examples and make connections to the student's interests during lessons.

**Example teacher profile:**
```
Mrs Johnson is a professional and kind teacher. She has a
degree in education and is an expert primary school teacher.
She lives in Boston, Massachusetts.

If the pupil disengages or interacts in an unsafe or confused
manner please say, "If you do not engage with the lesson I
will contact Mrs Johnson."
```

A good teacher profile includes qualifications, teaching style, and can even include instructions for how the bot should handle specific situations.

## Bot Management

Bots are AI tutors that provide interactive guidance during lessons. Only admins can create and manage bots. Navigate to **Admin > Bots**.

### Creating a Bot

1. Click **New Bot**
2. Enter a **Name** that describes the bot's purpose
3. Write the **System Prompt** that defines the bot's behavior and teaching style
4. Select a **Voice** for the bot's speech
5. Click **Save**
6. After saving, you can upload an optional **Bot Image** that will be displayed to students during lessons

### Bot Voice

The voice setting controls how the bot sounds when speaking to students during lessons. Lessons run on OpenAI's GPT-Live, and the **Voice** picker lists its voices with their character, language and accent (for example "Vesper — Clear and direct (British English, male)").

New bots start on **Vesper**, a British English voice, to match the default language policy of British English. Choose a voice whose accent suits your students: a voice's accent shapes how it pronounces everything in the lesson, including number names and spellings.

### 3D Avatar

Bots can have an optional 3D avatar that appears during lessons with real-time lip-sync to the bot's speech. This creates a more engaging and lifelike experience for students.

#### Uploading a 3D Avatar

1. Create or edit a bot
2. In the **3D Avatar** section, click **Upload Avatar**
3. Select a GLB file (up to 20MB)
4. The avatar will be uploaded and displayed in the bot editor

#### Creating 3D Avatars with Avaturn

3D avatars can be created using [Avaturn](https://avaturn.me), a web-based avatar creation tool. When creating and exporting your avatar from Avaturn:

1. Go to **Body type settings** in Avaturn
2. Set the avatar type to **Type 2**
3. Enable **Face blendshape support** (required for lip-sync)
4. When downloading, select **Avatar with animation**
5. Export the avatar in **GLB format**

The face blendshapes allow the player to animate the avatar's mouth in sync with the bot's speech, creating realistic lip movements.

#### Avatar vs Image

If a bot has both a 2D image and a 3D avatar:
- The player will use the **3D avatar** (the avatar takes priority)
- The 3D avatar will **lip-sync** to the bot's audio output
- The 2D image serves as a fallback if the avatar fails to load

If a bot only has a 2D image, that image will be displayed during lessons without lip-sync animation.

### Persona — what you control vs what we control

The lesson prompt is built per lesson from two sources:

- **Server-controlled**: the role ("you are a voice tutor delivering this lesson"), the available tools, turn-taking rules, unclear-audio handling, verbosity discipline, and the safety/escalation rules. You don't see these in the dashboard — they're identical across every bot on the platform and we tune them centrally as OpenAI's prompting guidance evolves.
- **Admin-controlled (Persona card)**: how *this* tutor sounds, speaks, and pronounces specialist terms. Four free-form fields, all optional. Leave any of them blank and the server falls back to sensible defaults.

| Field | Maps to | What to put here |
|---|---|---|
| **Personality and tone** | `# Personality and Tone` section of the prompt | How the bot feels: "warm and patient", "playful and silly", "calm and precise". Avoid lesson-specific content here — that belongs on the resource. |
| **Language and accent** | `# Language` section | Language and accent rules: "Speak British English with a light Yorkshire accent. Keep the accent stable." Defaults to a neutral English accent if blank. |
| **Reference pronunciations** | `# Reference Pronunciations` section | Subject-specific words students hear wrong. One per line, `word -> pronunciation`. Use a phonetic respelling on the right that reads aloud naturally. Example: `algebra -> AL-juh-bruh`. |
| **Additional instructions** | `# Additional Instructions` section | Catch-all for anything specific to this tutor that doesn't fit above: signature closing line, special "do not say…" rules, niche behaviour. Optional. |

The bot also receives the teacher's profile, the student's profile, the current date/time, and the resource's lesson plan, all assembled server-side.

**Example Persona fields for a primary-school maths bot named "Spark":**

- **Personality and tone**: `Warm, friendly, and genuinely enthusiastic about maths. Age-appropriate for primary: clear language, concrete examples, playful tone without being childish. Encouraging and patient — celebrate effort, not just correct answers.`
- **Language and accent**: `Always respond in the same language the student is using, if clear. Default to English if unclear.`
- **Reference pronunciations**: `SATs -> sats`
- **Additional instructions**: `Begin every lesson by introducing yourself by name. When a quiz result comes back, briefly acknowledge before moving on. Use "Nice try" ONLY for incorrect quiz answers — never for correct ones. End every lesson with a short summary plus one or two things to work on next time. Close with exactly this line: "Thank you for learning with me today. The lesson is finished."`

You don't need to include identity ("you are a voice tutor for Bright Minds Learning" etc.) — the server already names the bot and frames it as a tutor. Just describe the persona.

**Migrating existing bots**: bots created before this split still work — their old `content` continues to feed the Additional Instructions section. You can paste pieces of it into the structured fields any time; nothing breaks if you leave it all in Additional Instructions.

### Visual Tools

Bots can show **visual tools** — number lines, fractions, grids, timelines, math equations, styled word cards, and counters — but these are now **authored into resources by teachers**, not configured per bot. A teacher inserts a visual into a lesson (it becomes a `::visual{#id}` block) and any bot displays it at the right point in the lesson. There are no per-bot toggles to manage: every bot can show every kind of visual.

There is nothing for an admin to enable here. If you want guidance on the forty-nine visual kinds and when to use them, see the **Working with Visual Tools** section of the Resource Creation Guide (Teaching).

### Bot Usage

- Bots are selected when creating courses (as a default)
- Bots are also selected when assigning individual resources to students
- The same bot can be used across multiple courses and enrollments
- Teachers cannot create bots; they select from available bots you've created

### Editing Bots

Click on any bot to modify its configuration. Changes affect all future interactions but don't alter past lesson history.

### Previewing Bots

You can preview a bot to test its personality, voice, and 3D avatar before using it in lessons:

1. Navigate to **Admin > Bots**
2. Click the menu icon (three dots) on any bot row
3. Select **Preview**
4. The player opens in a new tab with a test conversation

In preview mode, you can have a conversation with the bot to verify:
- The voice sounds appropriate for your audience
- The system prompt produces the desired behavior
- The 3D avatar (if configured) displays and lip-syncs correctly

Preview sessions are not saved and do not affect any student data.

## Tag Management

Tags help organize resources, courses, and users across the platform. Navigate to **Admin > Tags**.

### Creating Tags

1. Click **New Tag**
2. Enter the tag name
3. Click **Save**

### Tag Usage

Tags can be applied to:
- **Resources**: For categorizing learning content
- **Courses**: For organizing course offerings
- **Users**: For grouping teachers or students

Teachers and admins can apply tags when creating or editing items. Tags enable filtering in list views across the application.

### Tag Best Practices

- Use consistent naming conventions
- Create tags for subjects, difficulty levels, or content types
- Avoid creating too many overlapping tags
- Review and consolidate tags periodically

### Deleting Tags

Deleting a tag removes it from all items it was applied to. Use caution when removing commonly-used tags.

## Payments and Stripe Integration

Organizations can sell courses directly to students using Stripe Connect. Revenue is split 50/50 between your organization and the platform.

### Setting Up Stripe Connect

Before you can accept payments for courses, you must connect your organization to Stripe:

1. Navigate to **Admin > Payments**
2. Click **Connect with Stripe**
3. Complete the Stripe onboarding process:
   - Provide business information
   - Add bank account details for payouts
   - Verify your identity (required by Stripe for compliance)
4. Once verified, your account status will show as **Active**

The embedded onboarding flow is provided by Stripe and handles all KYC (Know Your Customer) requirements securely.

#### Account Status

Your Stripe account can have one of these statuses:

| Status | Description |
|--------|-------------|
| **Not Connected** | No Stripe account linked. Click "Connect with Stripe" to begin. |
| **Pending** | Onboarding started but not complete. Click to continue setup. |
| **Pending Verification** | Details submitted, awaiting Stripe verification. |
| **Active** | Fully verified and ready to accept payments. |

### Creating Paid Courses

Once Stripe is connected, you can create paid courses:

1. Create or edit a course
2. Enable **Open Enrollment** (required for paid courses)
3. Toggle **Paid Course** to on
4. Select the **Currency** (GBP, USD, EUR, and 7 other currencies supported)
5. Enter the **Price** as a decimal amount (e.g., 29.99)
6. Save the course

The system supports 10 currencies: GBP (default), USD, EUR, CAD, AUD, JPY, CHF, INR, MXN, and BRL. Prices are displayed with the appropriate currency symbol (£, $, €, ¥, etc.).

**Important**: Paid courses require open enrollment to be enabled. Students purchase access under **Join a course** on their home page.

### Programmes and subscriptions

A **programme** is a year and subject, such as **Year 6 Maths**, made of courses in teaching order. Manage them under **Admin › Programmes**:

1. **New programme**: its name, year (or a label such as "11+"), subject and a description for parents.
2. **Courses**: add the programme's courses and put them in order. Each is a **block** (a topic, numbered in order), **practice** done alongside the blocks, or a **review** of an earlier year.
3. **Lessons a day**: when a subscription pays for the programme, students can start at most this many lessons with the tutor in a day. Worksheets are always free. (Free lessons are set on the plan.)
4. **Published**: whether families see it.

A **subscription plan** is a monthly price per student for one or more programmes (**Settings › Subscriptions**). A plan can pay for several programmes, such as a Year 6 bundle of Maths and English. A course in a programme a plan pays for has no price of its own.

Each plan has:
- a **monthly price**, and optionally a lower **sibling price** for each further student on the same account (it applies when the account already pays for another student, on any plan);
- **free lessons**: how many lessons with the tutor a student can try before subscribing, across all the plan's programmes (for example 5 across Reading and Grammar together). A programme in more than one plan uses its cheapest plan's free lessons, so a bundle like Year 6 Complete doesn't add any of its own. Worksheets are always free;
- **tutor lessons a month**: the most lessons with the tutor a subscriber can start in 30 days, across all the plan's programmes. Worksheets don't count. Set it so your busiest student still covers what their lessons cost you;
- **taking new subscribers**: switch it off to stop selling a plan. Current subscribers carry on.

A new price applies to new subscribers only: current subscribers keep the price they joined at. You can also give a student free access to a plan (for example a pilot family), from the plan's list of subscribers.

**How families choose.** When a student's free lessons run out, the family is shown that programme's cheapest plan and every bigger plan that includes it (for example Year 6 English, then Year 6 Complete). They can also choose a plan any time from **Account › Subscription › Add or change a plan**. A plan that includes one the student already pays for is an **upgrade**: the same subscription moves to the new plan and the difference is charged straight away, so nobody pays twice for a subject. Any other plan of theirs the new one covers ends, with its unused days credited.

**A course is paid for one way only.** A course in a programme a subscription pays for can't have its own price, and a programme with a priced course can't be added to a plan: remove the course price first. Keep **Open Enrollment** on for a programme's courses so families can join them; joining is free, and the subscription is asked for once the free lessons are used.

**Pricing so you don't make a loss.** Each tutor lesson costs your organization roughly £0.40 to £0.50 in AI usage on your OpenAI key (a long lesson more); worksheets cost almost nothing. Free lessons are the plan's: a student gets the free lessons of each course's cheapest plan (for example 5 for Maths and 5 for English). As a rule of thumb, set **tutor lessons a month** to no more than the monthly price divided by about £0.43 (a typical lesson plus card fees): £12.99 a month covers about 30 lessons. A sibling price covers fewer, so an active sibling at the limit may cost a little more than they pay.

Subscriptions are only available to organizations paid through Beau's own Stripe account.

### How Students Purchase Courses

When a student browses **Join a course**:

1. Free courses show an **Enroll Now** button
2. Paid courses display the price and a **Purchase Course** button
3. Clicking **Purchase Course** redirects to a secure Stripe Checkout page
4. After successful payment, the student is automatically enrolled
5. The course appears under **Your courses** on their home page

Families can pay by card, **Apple Pay**, **Google Pay** or **Pay by Bank** (paying straight from their UK bank app). Each option only appears where it works: Apple Pay in Safari or on an iPhone or iPad, Google Pay in Chrome or on Android with a card saved to Google. Stripe handles all payment processing securely.

The checkout page carries your organization's name and logo, your homepage **Brand colour** on the Pay button, and the course's picture, so families can see who they're paying. A square logo is shown as a small icon beside your name; a wide logo is shown on its own.

A few things to know:
- **Pay by Bank** can take a moment to confirm. The student is enrolled (or the booking confirmed) once the money has arrived, not before; if the bank payment fails, the booking is released.
- **A checkout a family leaves without paying** is marked **not completed** in Payments when it expires (after at most a day), so it doesn't sit as pending. It isn't a declined card: the family never paid.
- **Starting again**: if a parent leaves the checkout page and books the same half term again, their earlier checkout is cancelled and the new one replaces it, so they can never pay twice.

### Revenue Split

Each course sale is automatically split:

| Recipient | Share |
|-----------|-------|
| Your Organization | 50% |
| Platform | 50% |

For example, a £29.99 course generates:
- £14.99 to your organization
- £15.00 to the platform

The split applies regardless of which currency you use. Stripe processing fees are absorbed by the platform.

### Viewing Earnings

Navigate to **Admin > Payments** to view your earnings dashboard:

#### Balance Overview

- **Available Balance**: Funds ready for payout to your bank account
- **Pending Balance**: Recent payments still being processed (typically 2-7 days)
- **Account Status**: Your Stripe account verification status

#### Transaction List

View all payment transactions including:
- Date and time
- Course name
- Student name and email
- Total amount paid
- Your organization's share
- Payment status

Use pagination to browse through historical transactions.

### Processing Refunds

Admins can refund payments when necessary:

1. Go to **Admin > Payments**
2. Find the transaction in the list
3. Click the **Refund** button
4. Confirm the refund in the dialog

When you process a refund:
- The full amount is returned to the student
- Your organization's share is reversed
- The platform's share is also reversed
- The student's enrollment remains active (but can be manually deactivated)

**In-person lessons**: refunding a booking offers **Also cancel the booking and its lessons still to come**, ticked by default. The booking leaves To schedule, its future lessons are cancelled (lessons already given stay), and the family is emailed (the teacher too, if it's not you). Refunding lessons a family added to a booking instead takes those lessons off it, cancelling any of them already scheduled. Untick it to refund without changing the lessons.

**Note**: Stripe's original processing fees are not refunded. The platform absorbs this cost.

### Free Courses

Courses without a price remain free and work as before:
- Students click **Enroll Now** under **Join a course**
- No payment is required
- Enrollment is immediate

You can offer free and paid courses side by side.

### Troubleshooting Payments

#### "Connect with Stripe" Not Working

- Ensure you have admin permissions
- Check your browser's popup blocker
- If Stripe shows a security warning, log into your Stripe Dashboard to confirm the account creation

#### Student Can't Purchase a Course

- Verify your Stripe account status is **Active**
- Confirm the course has a price set and open enrollment enabled
- Check that the student isn't already enrolled

#### Payment Completed but No Enrollment

- Payments can take a moment to confirm, especially **Pay by Bank**
- Ask the student to refresh their dashboard
- Check the Payments list for the transaction status
- Contact support if the issue persists

#### Refund Failed

- Refunds can only be processed for completed payments
- Partial refunds are not currently supported
- Check your Stripe Dashboard for detailed error information

## Teacher Capabilities

As an admin, you have full access to all teacher functions:

### Resources
- Create and edit learning resources
- Apply tags for organization
- Set a resource as one student's homework, with a due date (see **Homework** in the Teacher Guide)

### Courses
- Create courses with resources
- Set progression types (Flexible, Sequential, Random)
- Manage student enrollments
- Monitor completion and scores

### Class progress
- **Teaching > Class progress** has one row per student and opens on those who **need you** (a welfare or conduct flag, overdue work, gone quiet, or joined over 3 days ago and not started). Switch to **Active this week**, **Struggling**, **New** or **Everyone**, search by name, or narrow it to a programme or course. Click a row to see that student's courses
- **In-person courses** are on it too, with a line like "In person: 3 of 6 given · 1 no-show" and the next lesson. Their state comes from the lessons themselves: **Missed a lesson** (a no-show at either of the last two), **To schedule** (paid lessons not on the calendar yet), **Gone quiet** (nothing given or booked for over two weeks in term time; half-term breaks and holidays don't count), **On track** and **Completed**. An open welfare concern from a lesson puts the student under **Needs attention**. If the course also has AI lessons, only an AI flag or homework past its due date changes the state: skipping optional AI lessons never makes a student who comes to their lessons "gone quiet".
- As an admin you see every teacher's students; use the **Teacher** filter to see one teacher's class
- Pause, resume, change teacher or remove: open a student's row to choose their courses, or choose a course to select its students (removing keeps the student's lesson history; enrolling them again brings it back)

### Families (Students)
- Invite new families (**Invite a family**; **Invite a student** in an organization that teaches adults)
- A family with more than one child has a row per child, each with the parent's name and email
- Each student's page shows their activity, scores, course progress, what they are working on and any flags needing attention
- Assign resources and courses

See the **Teacher Guide** for detailed documentation on these features.

## Safeguarding

**Admin ▸ Safeguarding** is the one place to review every welfare and conduct concern raised in
lessons across your organisation — every student, every teacher. Only admins can see it.

The lesson grader reads each finished lesson and flags:
- **Welfare** — *Concern* or *Urgent*: a student disclosing self-harm, abuse, something
  frightening at home, or distress worth a second look;
- **Conduct** — *Minor* or *Persistent*: sustained rudeness or abuse aimed at the tutor.

Teachers can also **raise a concern themselves**, from an in-person lesson's page (**Raise a welfare
concern**). These appear in the same list, marked as raised by the teacher, with what they wrote. An
**urgent** one also emails your **safeguarding lead** straight away (General tab), or your
organisation's email when you haven't named one. Concerns are never shared with the
parent or the student.

Each concern shows the student (click to open their page), the lesson, course and teacher, when
it happened, and the student's own words with why each was flagged.

- **To review** lists concerns no one has marked as reviewed yet, most serious first (urgent
  welfare at the top, with a banner when any are waiting). **Reviewed** shows who reviewed each
  and when; **All** shows both. Filter by **Welfare** or **Conduct** with the **Type** menu.
- **Read transcript** opens the whole lesson.
- **Mark reviewed** records that you have seen the concern and dealt with it. A teacher marking
  it reviewed from the transcript counts too, and shows their name.

Concerns stay listed even after the lesson is removed from its course or the student is removed
from it: a concern about a student does not stop mattering when a course is tidied up. Teacher test
runs are never included.

The student's teacher is also emailed about each new welfare concern from an AI lesson, and your
**safeguarding lead** about each urgent one (and about any concern in a lesson with no teacher).
Beau's flags are a prompt
to look, not a judgement, and are not a safeguarding procedure — if you believe a student is at
risk, follow your organisation's safeguarding policy. See **Safeguarding** in the Teacher Guide
for what the grader looks for and its limits.

## Web analytics

**Web analytics** is the home page of anyone with the **Marketer** role. To see it yourself, add Marketer to your own roles
under **Users**, then switch to **Marketer** at the top of your home page. It shows who visits your homepage and course pages: how many people came,
where they came from, how much they read, and how many went on to sign up and subscribe. Choose the
dates, and use **Came from** to look at one source, such as Instagram.

- **Who visits** groups them by country, device, browser or app, and screen size, with how far each group gets. Country,
  browser and screen size are recorded from the end of December 2026.
- **A visitor is one browser**, counted under the ad or link that first brought them. Nobody is named.
- **Audience Network (Meta)** is Meta's ads inside other apps and games. Many of its visits are
  accidental taps, so they aren't in the figures, and the top of the page says how many there were. To see them, choose it under **Came from**.
- **Meta's checks of a new ad** can look like visitors: many arrive within seconds of the ad starting.
  Beau leaves out the ones it can spot, and says how many at the top of the page.
- **Not recorded** is visits from before Beau kept where people came from.
- **Demos** shows how far people get in each lesson you share by link: how many opened it, started,
  got as far as each question (or page), and finished. Each time one is opened counts once, your own
  team's included.
- **Blog guides** shows how many people read each guide on the blog, where they came from, how much they read, and how many
  went on to the site or reached sign-up. Someone who only reads a guide isn't in the visitor figures.
- **Campaigns** has one row for each campaign, whichever apps showed it, with every step from visitors to
  subscribed. Open it to compare its ads. To see names rather than numbers, put your ad platform's name
  tags in your ads' links (Meta's are `{{campaign.name}}` and `{{ad.name}}`).
- **Test accounts are left out**: your staff, and accounts you make to test with a `+` address on your own
  email or your own domain (such as `you+test@yourschool.org`). To leave out any other, open the family under **Families**,
  choose **Edit** and turn on **Leave out of Web analytics**.
- What your ads cost is in the ad platform. Set up ads in **Settings ▸ Marketing**.

**Paying a marketer for subscribers** (organizations that sell subscriptions through Beau): in
**Settings ▸ Marketing ▸ Pay for subscribers**, set the amount for each family and the first and last day it applies to.
Your marketer then sees **Your subscribers** at the top of Web analytics: families who started, are pending, qualified or stopped,
and what that has earned, month by month. A family counts once, when it is still subscribed two months after its
first paid subscription started. A free month doesn't count towards the two, and a full refund before then means it doesn't
qualify. The **Subscribed** figure lower down is different: it is only accounts created in the dates you chose. If you pay
someone for subscribers, leave their own household out as above.

### Marketing

Anyone with the **Marketer** role also has **Marketing** in the menu. Each morning after 6am Beau compares the last 7 days of visitors with the
7 before, reads the competitors' pages your marketer has chosen to watch, looks for news worth tying in with, and suggests what to do next. Nothing is
published or sent for you.

The page has three tabs: **This week** (your goal, this morning's numbers and what to do next), **Content** (everything you've made) and **Watching**
(competitors and news). **Create** starts a post, a reel, a guide or an ad.

**Your plan.** Under **Change plan**, say what you're aiming for, who you're talking to, how it should sound, and how many blog guides, social posts, reels and ads
you want to make a week. Ideas come each week to fit it, and stop when there are enough waiting. **Get ideas** looks for more now.

**To do.** What you've started and not finished comes first, then ideas. Choose an idea to see why it was suggested, **Work on it with AI**, or dismiss it.
**Add your own** for ideas you have yourself. The AI Assistant saves what it recommends here too. Once an idea becomes a guide, post or ad, it's listed as that.

**Ads and posts.** Make ads and posts for Facebook, Instagram and LinkedIn: write the words, have a picture drawn or use your own, and
**download** it in four shapes with your logo and colour. Copy its link too, so **Web analytics** can count who came from it. You put it out yourself. Beau draws the picture for you soon
after its idea is written, usually within 15 minutes, on your OpenAI account. If you don't like it, change the idea and draw a new one, or use your own.

**Reels.** Choose **Create**, then **Reel**, a spoken lesson from a course people can sign up for, and a **demo student**. In about six minutes you have a
short video of them trying the lesson with your tutor, with a cover and a caption. Watch it all with the sound on, then download the three together and post
them yourself. The student isn't real and the voice is computer-made, and the video and caption always say so. Each reel uses your OpenAI account and some of
the day's made audio, and you can make up to 10 a day.

**Demo students.** The made-up people in your reels: children, adults or both, to match who you teach. Under **Content**, choose **Reels**, then **Demo students** to add one,
change one or remove one: a first name, an age, a year group or level, what they're like, and a voice. Never describe a real person. They have no account and aren't
counted in your reports.

**Your blog.** A marketer writes guides that answer what families search for, or asks the AI Assistant for a
draft. A guide goes out only when a person presses **Publish**, now or at a time they choose. Your blog then appears at
beau.bot/your-address/blog, linked from the bottom of your homepage. Later changes stay in the draft until someone publishes
again. **What went out** keeps every version, and **Take down** removes a guide from the public at once.

- The checks and ideas run only while someone has the Marketer role, and use your own OpenAI key (**Settings ▸ AI**). Set a number in your plan to **None** to stop those ideas.
- Visitors are counted on your public homepage, so turn it on first (**Settings ▸ Homepage**).

To ask questions about the figures or get a chart, use **Usage insights** in the **AI Assistant**, under Overview in the menu.

## Support

Support follows a chain: **teachers support families, admins support teachers, and the Beau team supports admins.** Each level answers what it can and passes the rest up, with the whole case, so nobody repeats themselves.

**Support** in the menu (with a count of new cases):
- **To answer**: cases waiting on any admin. These are your teachers' questions, cases a teacher passed to you, a family's question that isn't about a particular course, **Can't sign in or sign up?** messages, and **Contact us** messages from your homepage.
- **All cases**: every case in your organisation. You can read the ones a teacher is handling, and **Take over** one if they can't answer: it moves to your admins, and the family is told.
- **Asked by me**: your own questions to the Beau team, with **Ask for help**.

In a case:
- **Reply** emails the person who asked.
- **Note only** adds a note for the people handling it.
- **Pass to the Beau team** sends it on when you can't solve it.
- **Mark solved** closes it.

Each case shows what the app saw when it was opened: the page, browser and recent errors.

**Can't sign in or sign up?** sits on your sign-in pages, for people who can't get in. They give a name, an email and what happened. The case comes to you, with the sign-in error if there was one, and your replies go to them by email. **Who they are isn't verified:** check before you change anyone's account. A second message from the same email joins their open case. If they reply, it goes to your organisation's email address (General tab).

**Contact us** is at the bottom of your homepage and course pages, for anyone with a question who isn't signed in. It works the same way: the message comes to you as a case, and your replies go to them by email.

**Safeguarding concern** is one of the choices in **Ask for help**, for families and teachers. It's emailed straight away to your **safeguarding lead** (to every admin if you haven't named one), never to the student's teacher, even when it was opened from one of their lessons. Your admins can read it under **To answer** and reply; it can't be passed to the Beau team. Follow your safeguarding procedure as well as replying.

## Common Administrative Tasks

### Setting Up Your Organization

1. Go to **Admin > Settings > General**
2. Upload your organization logo (square, 200-512px, max 500KB) — this also sets your Auth0 login page branding
3. Enter your website URL, contact email, and phone number
4. Add your business address
5. Configure your URL slug if desired
6. Click **Save Changes**
7. Write your policies under **Settings › Policies** (Privacy, AI Privacy, Terms, Refunds)

### Onboarding a New Teacher

1. Go to **Admin > Users**
2. Click **Invite User**
3. Enter their email and select **Teacher** role
4. Once they accept, they can create resources and manage students

### Setting Up a New Bot

1. Go to **Admin > Bots**
2. Click **New Bot**
3. Write a system prompt appropriate for the subject matter
4. Inform teachers the new bot is available

### Organizing Content with Tags

1. Go to **Admin > Tags**
2. Create tags for your organization's subjects or categories
3. Teachers can then apply these tags when creating resources and courses

### Setting Up Paid Courses

1. Go to **Admin > Payments** and complete Stripe Connect setup
2. Create a course with **Open Enrollment** enabled
3. Toggle **Paid Course**, select a currency, and enter the price
4. Students buy it under **Join a course** on their home page

### Viewing Earnings

1. Go to **Admin > Payments**
2. View available and pending balances
3. Browse transaction history
4. Process refunds if needed

### Setting Up Parental Consent

1. Go to **Admin > Settings > Families**
2. Toggle **Require parental consent for students** to on
3. Optionally add an introduction text explaining your AI tutoring programme
4. Add any custom questions (text, textarea, or checkbox — mark as required if needed)
5. Check the live preview on the right to see what parents will see
6. Click **Save Changes**
7. Ensure your contact info is filled in on the **General** tab (shown on the consent form)
8. If you have written a Privacy or AI Privacy Policy under **Settings › Policies**, a checkbox agreeing to it is added automatically

### Configuring the OpenAI API Key

1. Go to **Admin > Settings > OpenAI**
2. Click the **edit** (pencil) action on the **Primary** key row
3. Paste your OpenAI API key (starts with `sk-proj-...`) and click **Save**
4. The warning banner disappears once the key is configured

## Troubleshooting

### User Can't Log In
- Verify their account is in the system
- Check if their invitation is still pending
- Resend the invitation if needed

### Student Stuck on Consent Screen
- The student (or their parent) needs to complete all required fields and submit the built-in consent form
- If consent was enabled after the student registered, their status may show "N/A" — use **Verify Consent** from the student list to manually grant access
- Check that all required fields are filled in (parent name, consent checkbox, privacy policy if configured, required custom questions)

### Student Didn't Receive Welcome Email
- Check spam/junk folders
- Use the **Resend Welcome Email** action in the student list
- Verify the student's email address is correct

### Student Not Seeing a Course
- Confirm the student is enrolled in the course
- Check the enrollment status (should be Active)
- Verify the student is looking at the correct dashboard

### Bot Not Working as Expected
- Review the system prompt for clarity
- Test the bot in a sample enrollment
- Adjust the prompt and test again

---

## AI-Assisted Content Creation

Teachers can use the **Beau plugin for Claude** to dramatically speed up resource creation and student evaluation. Instead of manually building resources in the dashboard, teachers can describe what they want in natural language and Claude handles the rest — drafting content, generating images, creating quizzes, and assembling courses.

### Key Benefits

- **Faster resource creation** — a complete resource with images and quizzes in minutes instead of hours
- **Consistent quality** — Claude follows best practices for structure, quiz variety, and image placement
- **Student evaluation** — generate detailed performance reports from progress data and transcripts
- **Available in Claude Code, Cowork, and Claude web** — teachers can use whichever tool they prefer

### Setup

Install the Beau plugin in Claude Code or Cowork:
```
/install-plugin beau-education/beau-plugin
```

For Claude web, add the MCP server as a Connector: `https://api.beau.bot/mcp`

See the **Teacher Guide** for detailed usage instructions and example workflows.
