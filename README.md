# Canada.ca UX skills

A suite of Claude skills for auditing Canada.ca and Government of Canada web pages. One
command audits a single page, or a section of related pages such as a report in chapters, and
produces a shareable report: an at-a-glance panel, the top 5 fixes with severity and effort,
and a section for each review.

> **Disclaimer:** This is a personal project. It isn't affiliated with, endorsed by or
> sponsored by the Government of Canada. The skills draw on publicly available Government of
> Canada policies, standards and guidance, listed in [REFERENCES.md](REFERENCES.md). Reports
> they produce are a starting point for review by a person, not an official assessment.
>
> **Avis :** Ce projet est personnel. Il n'est ni affilié au gouvernement du Canada, ni
> approuvé ou commandité par celui-ci. Les compétences s'appuient sur des politiques, des
> normes et des lignes directrices du gouvernement du Canada accessibles au public, énumérées
> dans [REFERENCES.md](REFERENCES.md). Les rapports produits sont un point de départ pour un
> examen par une personne, et non une évaluation officielle.

## What's in the suite

| Skill | What it does |
| --- | --- |
| `canada-ca-page-audit` | Runs the skills below in order on one capture of the page, or of every page in a section, and merges them into one report. Start here. |
| `job-stories-writer` | Writes the user tasks the audit measures everything against (audit mode). |
| `ux-reviewer` | UX review with a journey map and grading rules. |
| `canada-ca-service-experience` | Follows each service task (learn, sign in, apply, update, check status, contact) to where it starts, and shows where the friction is, with page fixes and service fixes. |
| `canada-ca-writer` | Content review against the Canada.ca Content Style Guide, with measured sentence lengths. |
| `canada-ca-seo` | Title, description, keywords and structured data, or one table of proposed descriptions for a whole section. |
| `canada-ca-bilingual-audit` | English and French parity, link language, the language toggle and active offer, outdated content, French clarity, page by page or across a section. |
| `canada-ca-ai-answer-check` | Whether people asking AI tools about the topic are likely to get a correct answer from the page. |
| `canada-ca-accessibility` | WCAG 2.1 AA, with the new WCAG 2.2 criteria flagged as not yet required: automated scan, contrast and code checks, and a hands-on test script. |
| `canada-ca-feedback-analyst` | Measured theme analysis of GC Feedback comments, when an export is provided, with topics by page for a section. |

All skills share one severity scale (Critical, Major, Minor) and confidence tags
([Confirmed], [Needs test], [Needs judgement]).

## Background

How and why this suite came together: [One prompt wasn't enough: what I learned building a
page audit suite with AI](docs/one-prompt-wasnt-enough.md).

How the feedback analyst's codebook was built and tested: [Counting feedback you can trust:
building a codebook for Canada.ca comments](docs/counting-feedback-you-can-trust.md).

## Install

1. Download the latest zip from **Releases** (right side of this page).
2. Unzip it. Inside is one zip per skill.
3. In Claude, open **Settings**, find the **Skills** section, and upload each skill zip.
4. Start a chat and type `audit this page: <Canada.ca URL>`, or for a set of pages,
   `audit this section: <URL of its table of contents or landing page>`. Add a GC Feedback
   export to ground the audit in what people asked for.

The audit works best in the Claude desktop app with the built-in browser, which captures the
exact English and French pages. Without it, the skills ask you to paste the page HTML.

## Acknowledgements

Thanks to [page-builder](https://github.com/quidampepin/page-builder) by
[quidampepin](https://github.com/quidampepin). Ideas from that project shaped this suite. Chelsey Donohue contributed the bilingual audit skill.

The feedback analyst's measured counting and validation status follow the
[validation-first thematic measurement](https://github.com/codydodd/validation-first-thematic-measurement)
framework by [Dr. Cody Dodd](https://github.com/codydodd): measurement follows validation.

## Suggest a change

Open an **Issue** describing what the audit got wrong or what you'd like it to do, with the
page URL if you can. Changes are listed in [CHANGELOG.md](CHANGELOG.md).
