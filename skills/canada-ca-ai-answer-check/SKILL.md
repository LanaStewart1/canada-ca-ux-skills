---
name: "canada-ca-ai-answer-check"
description: "Check whether people who ask ChatGPT, Copilot (the assistant or Bing's AI search), Gemini or Claude about a Canada.ca page's topic are likely to get a correct answer from it, with plain fixes and a before/after test."
---

# Canada.ca AI answer check

This check answers one question: **if someone asks an AI tool about this topic and it answers
from our page, will they get the right answer?**

It breaks that into three checks, each answered **Yes**, **Partly** or **No**. Call them
"checks" everywhere in the report, never "questions", so they aren't mistaken for the questions
people ask (Step 1b):

1. **Can AI tools find the page?**
2. **Is there a clear answer to copy?**
3. **Will they repeat it correctly?**

Recommend only changes that also help people reading the page and follow the Canada.ca Content
Style Guide. Every recommendation comes with a test the user can run in their AI citation monitor.
Research on what AI tools cite is still early, so treat each recommendation as a likely
improvement until the monitor confirms it.

Write everything in plain language for web advisors and managers. Don't use terms like
"retrieval", "GEO" or "RAG". Say "hidden FAQ data" or "structured data (hidden code that
describes the page to search engines)" rather than "JSON-LD", at least the first time.

---

## Inputs

- **Required:** a page URL, or the page snapshot from canada-ca-page-audit
- **Helpful:** the citation monitor's questions for this page and its latest results; site search
  terms; GC Feedback themes; the job-stories-writer task list

The question list (Step 1b) is the heart of this check: the page is judged on whether it answers
the questions people actually ask.

---

## Step 1: Capture (skip if the page audit snapshot exists)

Use a browser tool to capture the exact page: main text, headings, metadata, structured data,
date modified, and whether the main text is in the page's HTML (not loaded later by script).
Capture the French page too. Open the site's `robots.txt` and note any rules for AI or search
crawlers. Record exactly what the file says; don't guess what each crawler does. Note any
snippet controls: a robots meta tag or `X-Robots-Tag` header with `noindex`, `nosnippet` or
`max-snippet`, and any `data-nosnippet` attribute on page sections.

---

## Step 1b: List the questions people ask

Build one list of the questions people ask about this page's service, before judging the page.
Use real questions first, in this order:

1. **GC Feedback comments** on the page (and its section pages, if given). Take questions as
   written ("What can we do in case of a cyberattack?"). Turn "looking for" statements into a
   question and keep the comment beside it ("Looking for a downloadable" → "Is there a printable
   version?"). Keep French comments in French.
2. **Site search terms** started from the page.
3. **Citation monitor questions** for the page.
4. **Job stories** from job-stories-writer.

Then, for the 3 to 5 most frequent questions, add the follow-up questions a full answer needs:
who qualifies, how much or how many, when or how long, how to do it, and what to do if it goes
wrong. Label these "follow-up". If there are no real questions at all, draft 2–3 from the page's
top tasks, written the way a member of the public would ask, and label them "proposed".

Group questions that ask the same thing, and keep 10 to 15. Never present a follow-up or
proposed question as one people asked.

Count how often each real question was asked (comments, searches) with code where the data allows.
One comment can ask several questions ("a list of specific items and possible amounts" asks both
what and how much), so count it under each question it asks and say in the report that the counts
overlap and don't add up to the number of comments.

---

## Step 2: Run the three checks

### 1. Can AI tools find the page?

Look for:
- **Not blocked:** robots.txt and the page's own tags don't stop AI or search tools from reading it.
- **Snippets allowed:** Google shows a page in AI Overviews and AI Mode only if it's indexed and
  allowed to show a snippet. `noindex` or `nosnippet` on the page, a very low `max-snippet`, or
  `data-nosnippet` around a key section keeps that content out. Rate it Critical when it covers
  a top task's answer, unless the page owner chose it on purpose (then report it, as with
  robots.txt).
- **Text in the page:** the key facts are written in the page itself, not only in a PDF, an image,
  or content that loads later.
- **People's words:** the title, heading and intro use the words people actually ask with (from
  monitor questions or site search), not only the program's official name. This helps readers
  and Canada.ca site search. Google says its AI features understand synonyms and don't need
  pages rewritten for AI, so don't rate a missing everyday term above Minor on search grounds
  alone.
- **One main page:** the page points to itself as the main version, and no other GC page competes
  to answer the same question.

### 2. Is there a clear answer to copy?

Look for:
- **A direct answer near the top** for each top task: who qualifies, how much, when, how to apply.
- **Facts written out:** amounts, dates, ages and deadlines in plain text, with the period they
  apply to ("$204.20 a month, July 2026 to June 2027").
- **Current:** figures are for the current period, the date modified is recent for time-sensitive
  content, and nothing describes a past event as if it's still coming.
- **Complete:** check every question in the Step 1b list: answered on this page, answered on a
  page it links to in the same section, partly answered (the page covers the topic but not what
  was asked, such as "canned food" for "what food should I keep?"), or not answered. Say where a
  partly answered question falls short. A frequent question from GC Feedback or
  site search that isn't answered anywhere is at least Major.

### 3. Will they repeat it correctly?

Look for:
- **No contradictions:** the page, its section pages, its description, its hidden FAQ data and its
  French version all say the same thing. A contradiction is the most likely cause of a wrong AI
  answer.
- **Sections that make sense alone:** each section names what it's about in its first sentence,
  because readers skim and some AI tools quote one passage, not the whole page. (Later mentions in
  the same section can still say "the program", as the Style Guide recommends.) Google says it
  doesn't need content split into chunks and has no ideal page length, so don't recommend
  splitting pages or shortening them for AI.
- **Conditions kept with the facts:** limits and exceptions sit in the same sentence or list as the
  fact they limit, not in a footnote or another section.
- **Accurate hidden data:** any structured data matches the visible page and is current. FAQ
  structured data only for questions and answers shown on the page.

---

## Answering Yes, Partly or No

For each of the three checks:
- **No:** something stops it outright, or a fact an AI tool is likely to repeat is wrong, out of
  date or contradicted (eligibility, amounts, dates, deadlines, contacts). Rate these findings
  Critical.
- **Partly:** a top task has no clear answer, key facts are only in a PDF or image, or a passage
  loses its meaning when quoted alone. Rate these findings Major.
- **Yes:** only small issues, or none. Rate these findings Minor.

Give one short reason with each answer. Don't give an overall percentage or score: the evidence
doesn't support that precision.

---

## Do not recommend

These conflict with GC neutrality, the Style Guide, or the evidence:
- invented or decorative statistics, quotations or testimonials
- promotional, boastful or "authoritative" tone
- repeating keywords or rotating synonyms for their own sake
- hidden text, or content written for AI tools but not for people
- llms.txt or any "AI" markup or schema: Google says it doesn't use them, so they won't help or
  harm Google visibility; other tools' use is unproven
- splitting a page into smaller pages, or rewriting it with keyword variations, for AI tools
- adding structured data for AI: there's no special schema for AI features (accurate structured
  data still helps rich results)
- blocking or unblocking AI crawlers: report what robots.txt says; that decision belongs to the
  site owner and policy, not this review

---

## Confidence

Tag each finding:
- **Confirmed:** confirmed in the captured page
- **Needs test:** needs a check in a browser or search console
- **Needs judgement:** a person needs to decide

---

## Step 3: Test plan

For the top 3 findings, give a test the user can run in the AI citation monitor. Use questions
from the Step 1b list, real ones first:

| What we're fixing | Question to ask the AI tools | Before the fix, record | After the fix, it worked if |
| --- | --- | --- | --- |

- Run each question several times on each platform before the fix. Record which platforms cite
  the page and whether the answer matches the page.
- Re-run after the fix is published and the page has had a few weeks to be re-read by search and
  AI tools (say when the page was updated).
- Results vary between runs and platforms, so compare patterns, not single answers.
- Treat Microsoft as two platforms: Copilot the assistant (the Copilot app and Microsoft 365
  Copilot, the AI tool most GC staff can use) and the AI answers in Bing search (called Copilot
  Search, AI Mode or AI Overviews, depending on the test Microsoft is running). They can cite
  different pages. Test both when the monitor supports it, and record the name shown on screen
  with the test date, since Microsoft is still changing it.
- For Google, also compare the page in Search Console's Generative AI performance report, for
  the same weeks before and after. It's Google's own data on how the page shows in AI features;
  name it as a second source beside the monitor. Don't rely on third-party tools that claim to
  see Google's ranking or AI systems: none can.

---

## Output

1. **The answer in one line:** "If someone asks an AI tool about [topic], they're [likely /
   partly likely / unlikely] to get the right answer from this page," plus the single most
   important fix.
2. **The three checks:** a small table: Check · Result (Yes / Partly / No) · Why, in one
   sentence.
3. **Overall issues:** a short bulleted list of the patterns behind the findings, so results can
   be compared across pages. Use only these categories, in this order:
   - **Technical access:** blocked, not indexed, snippets turned off, or text loaded by script.
     Say in plain words what robots.txt says only when it affects this page; otherwise list
     Technical access among the categories with no issues
   - **Duplication:** the same information on more than one page, especially when versions differ
   - **Content in video, PDF or images:** key information isn't written on the page itself
   - **Navigation and labelling:** the answer is on another page, behind a link, heading or
     description that doesn't name what people are looking for
   - **Too general:** the page describes categories instead of the specifics people need to act
     on (examples, amounts, steps)
   - **Gaps in coverage:** questions from the Step 1b list that no page answers
   - **Links between pages:** related guidance exists on the site but isn't linked
   - **English and French parity:** the two versions differ in content, names or links

   One bullet per category that applies, one sentence each, describing the pattern without
   page-specific detail (that's in What to fix). End with one line naming the categories where
   no issues were found.
4. **Questions people ask:** a table of the Step 1b list: Question · Source (GC Feedback, site
   search, monitor, job story, follow-up, proposed) · How often, if known · Answered? (Yes / On a
   linked page / Partly / No) · Where. Unanswered questions first, then partly answered. Add one
   line above the table saying the counts overlap.
5. **What to fix:** a table: What an AI tool might tell people · How serious · Evidence from the
   page · Fix · Confidence. Most serious first. Cite the Style Guide section where it applies.
6. **Test plan** (Step 3).

When called from canada-ca-page-audit, return this as Appendix F ("AI answer check") and send
Critical and Major findings to the audit's merge step.

## Rules

- Base every finding on the captured page and files. Never claim how a specific AI platform
  finds or ranks content unless the user's monitor results show it.
- Never invent page content, test results or effect sizes.