# QUALITY_SCORE.md

## 1. Document Purpose

This document defines the quality evaluation criteria for Kang JunHyuk’s personal research homepage.

The purpose of this document is to help future agents, developers, and the user evaluate whether the website is ready to publish, needs revision, or requires deeper content/design refinement.

The score should evaluate both:

1. Product quality as a personal research homepage
2. Engineering quality as an Astro-based static website

## 2. Quality Philosophy

This website should not be judged only by whether it looks visually attractive.

A high-quality homepage must be:

* Clear in research identity
* Credible in technical claims
* Easy to navigate
* Visually polished
* Maintainable in code
* Safe to publish
* Fast and responsive
* Personal without becoming unfocused

The design should support the content. The content should support the user's research identity.

## 3. Scoring Method

Use a 100-point quality score.

Recommended categories:

```text
1. Product Clarity: 20 points
2. Research Content Quality: 20 points
3. Design and User Experience: 20 points
4. Frontend Engineering Quality: 20 points
5. Reliability, Security, and Deployment Readiness: 20 points
```

A score above 85 means the website is likely ready for public release.

A score between 70 and 84 means the website is usable but should be improved before being shared widely.

A score below 70 means the website needs significant refinement before publication.

## 4. Quality Score Summary Table

| Category                                        | Points | Score | Notes                                                              |
| ----------------------------------------------- | -----: | ----: | ------------------------------------------------------------------ |
| Product Clarity                                 |     20 |   TBD | Does the site clearly explain who the user is and what he does?    |
| Research Content Quality                        |     20 |   TBD | Are research/projects specific, evidence-based, and credible?      |
| Design and User Experience                      |     20 |   TBD | Is the site visually polished, readable, and easy to navigate?     |
| Frontend Engineering Quality                    |     20 |   TBD | Is the Astro implementation clean, maintainable, and static-first? |
| Reliability, Security, and Deployment Readiness |     20 |   TBD | Does the site build, deploy, load, and avoid sensitive exposure?   |
| Total                                           |    100 |   TBD | Overall readiness score                                            |

## 5. Product Clarity — 20 Points

This category evaluates whether the website communicates its purpose clearly.

### 5.1 Hero Identity — 5 Points

Score 5 if:

* The first screen clearly shows the user's name.
* The hero headline communicates the research-engineering identity.
* The description is concise and understandable.
* Visitors can understand the site’s purpose within 10 seconds.

Score lower if:

* The hero is vague.
* The site feels like a generic template.
* The headline is too broad or inflated.
* The research identity is hidden below the fold.

### 5.2 Audience Fit — 4 Points

Score 4 if the site works for:

* Recruiters
* R&D engineers
* Research collaborators
* Professors or technical reviewers
* General visitors

Score lower if the site only works for one audience or is too technical for non-specialists.

### 5.3 Content Hierarchy — 4 Points

Score 4 if the information order is clear:

```text
Research identity
↓
Research areas
↓
Projects
↓
Outputs
↓
Skills
↓
Hobby
↓
Contact
```

Score lower if hobby content appears too early, contact information is hidden, or the homepage becomes a long resume dump.

### 5.4 Call-to-Action Clarity — 3 Points

Score 3 if the site clearly guides visitors to:

* View research
* View projects
* Contact the user
* Download CV if available

Score lower if visitors do not know what to do next.

### 5.5 Personal Balance — 4 Points

Score 4 if the site feels personally authentic while staying research-centered.

Score lower if:

* It feels too cold and impersonal.
* Hobby content overwhelms research content.
* Personal content feels disconnected from the overall site tone.

## 6. Research Content Quality — 20 Points

This category evaluates the quality of research, project, publication, and skill content.

### 6.1 Research Area Specificity — 4 Points

Score 4 if research areas are specific and meaningful.

Good examples:

* Computational Materials & Multiscale Simulation
* AI-Assisted Process Optimization
* Semiconductor / Quantum Device Fabrication
* Scientific Software & Automation

Score lower if the research areas are vague, redundant, or too generic.

### 6.2 Project Evidence Quality — 6 Points

Score 6 if featured projects include:

* Problem
* Method
* Tools
* Result or insight
* User contribution

Score lower if projects only list tools without explaining what was done.

### 6.3 Publication / Output Accuracy — 4 Points

Score 4 if publications and outputs use accurate status labels.

Allowed status labels:

```text
published
submitted
manuscript
in-preparation
presentation
poster
report
```

Score lower if the site overclaims publication status or includes unverified claims.

### 6.4 Skill Relevance — 3 Points

Score 3 if skills are grouped clearly and connected to actual experience.

Recommended groups:

* Simulation
* AI / Optimization
* Semiconductor / Quantum Device
* Software / Automation

Score lower if skills appear as a long unstructured keyword wall.

### 6.5 Confidentiality and Public Safety — 3 Points

Score 3 if unpublished or sensitive research is described at a safe abstraction level.

Score lower if the site exposes:

* Confidential lab data
* Company-sensitive information
* Unpublished figures that should not be public
* Private personal information

## 7. Design and User Experience — 20 Points

This category evaluates visual design, layout, readability, and interaction quality.

### 7.1 Visual Identity — 4 Points

Score 4 if the design feels:

* Calm
* Technical
* Research-oriented
* Modern
* Personal

Score lower if the design feels generic, overdecorated, or inconsistent.

### 7.2 Layout and Spacing — 4 Points

Score 4 if:

* The layout uses strong whitespace.
* Sections are clearly separated.
* Cards are easy to scan.
* The hero layout is visually strong.

Score lower if sections feel cramped, scattered, or unbalanced.

### 7.3 Typography and Readability — 4 Points

Score 4 if:

* Headings are clear.
* Paragraphs are short.
* Text hierarchy is obvious.
* Korean and English render cleanly.

Score lower if the page feels text-heavy or hard to scan.

### 7.4 Navigation Usability — 3 Points

Score 3 if:

* Navigation is simple.
* Links are predictable.
* The user can easily move between major pages.
* Contact is easy to find.

Score lower if navigation is crowded or unclear.

### 7.5 Mobile Responsiveness — 3 Points

Score 3 if:

* Hero stacks correctly on mobile.
* Cards stack cleanly.
* Text remains readable.
* Buttons are easy to tap.

Score lower if the mobile layout breaks or overflows.

### 7.6 Interaction Discipline — 2 Points

Score 2 if:

* Hover states are subtle.
* Focus states are visible.
* Animation does not distract from content.

Score lower if motion is excessive or interactions feel inconsistent.

## 8. Frontend Engineering Quality — 20 Points

This category evaluates the Astro implementation.

### 8.1 Astro Structure — 4 Points

Score 4 if the project uses a clear Astro structure:

```text
src/pages/
src/components/
src/layouts/
src/data/
src/styles/
public/
```

Score lower if files are scattered or implementation is hard to follow.

### 8.2 Component Reusability — 4 Points

Score 4 if reusable components exist for:

* Navbar
* Footer
* Hero
* SectionHeader
* ResearchCard
* ProjectCard
* PublicationItem
* SkillGroup
* HobbyPreview
* ContactCTA

Score lower if the homepage is one large file with repeated markup.

### 8.3 Content/Data Separation — 4 Points

Score 4 if repeated content is stored in `src/data/` rather than hardcoded throughout pages.

Expected files:

```text
site.ts
navigation.ts
hero.ts
researchAreas.ts
projects.ts
publications.ts
skills.ts
hobbies.ts
socialLinks.ts
```

Score lower if content and layout are tightly mixed.

### 8.4 Styling Maintainability — 3 Points

Score 3 if:

* CSS variables are used.
* Global styles are minimal and intentional.
* Component-scoped styles are used where appropriate.
* Colors and spacing are not hardcoded everywhere.

Score lower if styling is duplicated or difficult to modify.

### 8.5 Minimal Dependency Use — 2 Points

Score 2 if the site avoids unnecessary heavy dependencies.

Score lower if it adds large UI or animation libraries without need.

### 8.6 Accessibility Implementation — 3 Points

Score 3 if:

* Semantic HTML is used.
* Images have alt text where needed.
* Links and buttons are used correctly.
* Focus states are visible.
* Heading order is logical.

Score lower if accessibility basics are missing.

## 9. Reliability, Security, and Deployment Readiness — 20 Points

This category evaluates whether the site can be safely built and published.

### 9.1 Build Reliability — 5 Points

Score 5 if:

```bash
npm install
npm run build
npm run preview
```

all work successfully.

Score lower if the build fails or requires undocumented manual steps.

### 9.2 Link and Asset Reliability — 4 Points

Score 4 if:

* Navigation links work.
* Image paths work.
* CV/document links work if present.
* External links are correct.

Score lower if links are broken or assets are missing.

### 9.3 Static-First Security — 4 Points

Score 4 if:

* No unnecessary backend is added.
* No secrets are committed.
* No `.env` files are exposed.
* No database or authentication is introduced without need.

Score lower if unnecessary attack surface is added.

### 9.4 Public Content Safety — 4 Points

Score 4 if:

* Personal information is safe for publication.
* CV is reviewed before upload.
* Research figures are safe to publish.
* Contact information is intentionally public.

Score lower if sensitive or private information appears unintentionally.

### 9.5 Deployment Readiness — 3 Points

Score 3 if:

* Deployment platform is selected.
* Build output works.
* Site URL is configured or ready to configure.
* README includes basic run/build instructions.

Score lower if deployment steps are unclear.

## 10. Release Readiness Levels

Use the following readiness levels:

### 10.1 Draft — Below 60

The site is not ready for sharing.

Typical issues:

* Missing core content
* Broken layout
* No clear research identity
* Build failure

### 10.2 Internal Review — 60 to 69

The site can be reviewed privately but should not be shared broadly.

Typical issues:

* Placeholder content remains
* Design is incomplete
* Some pages are empty
* Project evidence is weak

### 10.3 Soft Launch — 70 to 84

The site can be shared selectively.

Typical issues:

* Content is mostly clear
* Design is acceptable
* Some polish or detail pages are missing
* CV or publication links may still need refinement

### 10.4 Public Release — 85 to 94

The site is ready for public sharing.

Expected quality:

* Clear identity
* Good design
* Working build
* Safe public content
* Strong project evidence

### 10.5 Excellent — 95 to 100

The site is highly polished and ready for professional use.

Expected quality:

* Strong research narrative
* Excellent design consistency
* Project detail pages are well written
* SEO and metadata are polished
* Responsive behavior is excellent
* No obvious content or technical issues

## 11. Homepage Quality Checklist

Before release, confirm:

* [ ] The hero clearly states the user’s research identity.
* [ ] The homepage explains the site purpose within 10 seconds.
* [ ] Research focus cards are specific.
* [ ] Featured projects show evidence, not just keywords.
* [ ] Publication/output statuses are accurate.
* [ ] Skills are grouped logically.
* [ ] Hobby preview is present but secondary.
* [ ] Contact CTA is easy to find.
* [ ] Navigation is clear.
* [ ] Mobile layout works.
* [ ] No fake or exaggerated claims remain.

## 12. Content Quality Checklist

Confirm:

* [ ] Project descriptions include problem, method, tools, and contribution.
* [ ] Publication statuses are verified.
* [ ] CV file is public-safe before linking.
* [ ] Sensitive research details are not exposed.
* [ ] Hobby content does not reveal overly private information.
* [ ] English/Korean wording is consistent where mixed.
* [ ] Placeholder text has been removed or clearly marked as temporary.

## 13. Engineering Quality Checklist

Confirm:

* [ ] `npm install` succeeds.
* [ ] `npm run build` succeeds.
* [ ] `npm run preview` works.
* [ ] `src/data/` contains structured data.
* [ ] Reusable components exist.
* [ ] Global styles and tokens are organized.
* [ ] No unnecessary heavy dependencies are installed.
* [ ] No secrets or private files are committed.
* [ ] `.gitignore` excludes build outputs and environment files.

## 14. Design Quality Checklist

Confirm:

* [ ] Color palette is consistent.
* [ ] Typography hierarchy is clear.
* [ ] Section spacing is balanced.
* [ ] Cards are readable.
* [ ] Buttons are visually clear.
* [ ] Hover and focus states are consistent.
* [ ] Hero visual supports the research identity.
* [ ] The layout is not a direct copy of the reference site.

## 15. Accessibility Checklist

Confirm:

* [ ] Semantic heading order is used.
* [ ] Images have meaningful alt text.
* [ ] Links and buttons are used correctly.
* [ ] Keyboard focus is visible.
* [ ] Color contrast is sufficient.
* [ ] Mobile tap targets are usable.
* [ ] Page does not rely only on color to convey meaning.

## 16. Scoring Template

Use this template after each major implementation milestone:

```text
Quality Review Date:
Reviewer:
Branch / Commit:

1. Product Clarity: __ / 20
2. Research Content Quality: __ / 20
3. Design and User Experience: __ / 20
4. Frontend Engineering Quality: __ / 20
5. Reliability, Security, and Deployment Readiness: __ / 20

Total: __ / 100

Readiness Level:
Main Strengths:
Main Issues:
Required Fixes Before Release:
Optional Improvements:
```

## 17. Quality Gate for First Release

The first public release should not happen unless the site meets all of the following:

* Total quality score is at least 85.
* `npm run build` succeeds.
* Contact information is correct.
* No sensitive/private information is unintentionally exposed.
* Hero identity is clear.
* At least 3 featured projects exist.
* At least 1 publication/output item exists, with accurate status.
* Mobile layout is acceptable.

## 18. Quality Gate for Internal Review

The site can be reviewed internally if:

* Total quality score is at least 60.
* Homepage exists.
* Main navigation works.
* Build succeeds.
* Placeholder content is clearly marked.

## 19. Common Fix Priorities

If the score is low, fix issues in this order:

1. Build errors
2. Broken navigation or asset paths
3. Unclear hero identity
4. Fake or unsafe content
5. Missing project evidence
6. Mobile layout issues
7. Visual polish
8. SEO metadata
9. Animation or micro-interaction polish

## 20. Next Document

After `QUALITY_SCORE.md`, the next recommended document is:

```text
RELIABILITY.md
```

That document should define how to validate build stability, links, assets, deployment behavior, and operational reliability for the static Astro site.