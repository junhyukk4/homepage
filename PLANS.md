# PLANS.md

## 1. Document Purpose

This document defines the project roadmap for Kang JunHyuk’s Astro-based personal research homepage.

The purpose of this document is to connect the product goal, design direction, technical architecture, content requirements, reliability rules, and security rules into a practical implementation roadmap.

This document should be used to decide:

* What to build first
* What to postpone
* What execution plan should be active
* What counts as done for each phase
* What should be reviewed before public release

## 2. Project Goal

Build a personal research homepage that introduces Kang JunHyuk’s current and past research, technical capabilities, selected outputs, and personal interests.

The homepage should function as:

```text
Research portfolio
+ Personal profile
+ Lightweight public archive
```

The main identity is research and engineering. Hobby and personal content should support authenticity but should not dominate the site.

## 3. Current Product Direction

The site should communicate:

* Materials simulation experience
* AI-assisted process optimization experience
* Semiconductor and quantum device fabrication interests
* FEM, DFT, MD, COMSOL, Qiskit Metal, GPR, and Bayesian optimization experience
* Selected research outputs and publications
* Personal interests such as music and singing

The site should feel:

* Calm
* Technical
* Research-oriented
* Personal
* Credible
* Easy to scan

## 4. Planning Principles

All planning should follow these principles:

1. Build the homepage foundation before deep detail pages.
2. Keep the first version static-first.
3. Separate content data from layout components.
4. Avoid backend features unless clearly necessary.
5. Use real, accurate, and public-safe content.
6. Keep hobby content secondary on the homepage.
7. Run build validation before deployment.
8. Prefer small execution plans over large unstructured work.

## 5. Roadmap Overview

The project roadmap is divided into phases:

```text
Phase 0: Harness Documentation Foundation
Phase 1: Astro Homepage Foundation
Phase 2: Content Refinement
Phase 3: Visual Refinement
Phase 4: Subpage Expansion
Phase 5: Deployment
Phase 6: Public Release Review
Phase 7: Future Enhancements
```

## 6. Phase 0 — Harness Documentation Foundation

### 6.1 Objective

Create the core harness engineering documents needed to guide future implementation.

### 6.2 Required Documents

```text
AGENTS.md
PRODUCT_SENSE.md
ARCHITECTURE.md
DESIGN.md
FRONTEND.md
docs/design-docs/information-architecture.md
docs/product-specs/portfolio-content-requirements.md
docs/exec-plans/active/0001-homepage-foundation.md
QUALITY_SCORE.md
RELIABILITY.md
SECURITY.md
PLANS.md
```

### 6.3 Status

Current status: In progress / near complete

### 6.4 Completion Criteria

Phase 0 is complete when:

* [ ] All core harness documents exist.
* [ ] Documents are consistent with the Astro static-first direction.
* [ ] The homepage purpose is clearly defined.
* [ ] The first execution plan exists.
* [ ] Security, reliability, and quality criteria are documented.

## 7. Phase 1 — Astro Homepage Foundation

### 7.1 Objective

Implement the first working Astro homepage foundation.

### 7.2 Active Execution Plan

```text
docs/exec-plans/active/0001-homepage-foundation.md
```

### 7.3 Scope

Implement:

```text
src/layouts/BaseLayout.astro
src/components/Navbar.astro
src/components/Footer.astro
src/components/Hero.astro
src/components/SectionHeader.astro
src/components/ResearchCard.astro
src/components/ProjectCard.astro
src/components/PublicationItem.astro
src/components/SkillGroup.astro
src/components/HobbyPreview.astro
src/components/ContactCTA.astro
src/data/*.ts
src/pages/index.astro
src/pages/research.astro
src/pages/projects.astro
src/pages/publications.astro
src/pages/hobby.astro
src/pages/contact.astro
src/pages/blog.astro
src/styles/global.css
src/styles/tokens.css
```

### 7.4 Completion Criteria

Phase 1 is complete when:

* [ ] Homepage route `/` works.
* [ ] Core components exist.
* [ ] Structured data files exist.
* [ ] Placeholder subpages exist.
* [ ] Homepage has all required sections.
* [ ] Hobby preview is present but secondary.
* [ ] `npm run build` succeeds.
* [ ] No backend dependency is introduced.

### 7.5 Codex Prompt

Use this prompt for implementation:

```text
Implement the Astro homepage foundation according to docs/exec-plans/active/0001-homepage-foundation.md. Follow AGENTS.md, ARCHITECTURE.md, DESIGN.md, FRONTEND.md, docs/design-docs/information-architecture.md, and docs/product-specs/portfolio-content-requirements.md. Keep the site static-first, use structured data files under src/data, build reusable Astro components, and avoid backend dependencies. After implementation, run npm run build and report any errors.
```

## 8. Phase 2 — Content Refinement

### 8.1 Objective

Replace placeholder content with accurate, public-safe, and useful portfolio content.

### 8.2 Planned Execution Plan

```text
docs/exec-plans/active/0002-content-refinement.md
```

### 8.3 Scope

Refine:

* Hero headline
* Short bio
* Research areas
* Featured projects
* Publications and manuscript statuses
* Technical skills
* Hobby preview
* Contact links
* CV link if ready

### 8.4 Content Priority

Content should be refined in this order:

```text
Hero identity
Research areas
Featured projects
Publications / outputs
Skills
Contact links
Hobby content
Blog content
```

### 8.5 Completion Criteria

Phase 2 is complete when:

* [ ] Hero copy is accurate and clear.
* [ ] At least 3 research areas are finalized.
* [ ] At least 3 featured projects are finalized.
* [ ] Publication/output statuses are accurate.
* [ ] Contact links are correct.
* [ ] Hobby section is intentionally written.
* [ ] No fake or exaggerated claims remain.
* [ ] No confidential content is exposed.

## 9. Phase 3 — Visual Refinement

### 9.1 Objective

Refine the visual design based on the selected reference direction while keeping the design original and research-centered.

### 9.2 Planned Execution Plan

```text
docs/exec-plans/active/0003-visual-refinement.md
```

### 9.3 Scope

Refine:

* Hero layout
* Vertical visual block
* Color palette
* Typography hierarchy
* Card layout
* Section spacing
* Buttons
* Tags
* Mobile layout
* Hover and focus states

### 9.4 Design Direction

The design should use:

```text
Light blue-gray technical palette
Large hero section
Personal-profile inspired layout
Clean cards
Minimal animation
Research-first hierarchy
Soft hobby section near the bottom
```

### 9.5 Completion Criteria

Phase 3 is complete when:

* [ ] Homepage feels visually coherent.
* [ ] Design matches `DESIGN.md`.
* [ ] Reference site is reinterpreted, not copied.
* [ ] Desktop and mobile layouts are polished.
* [ ] Cards, buttons, and tags are consistent.
* [ ] The site feels personal but technically credible.

## 10. Phase 4 — Subpage Expansion

### 10.1 Objective

Expand main subpages so they provide more depth than homepage previews.

### 10.2 Planned Execution Plan

```text
docs/exec-plans/active/0004-subpage-expansion.md
```

### 10.3 Scope

Improve:

```text
/research
/projects
/publications
/hobby
/contact
/blog
```

Possible future detail routes:

```text
/projects/[slug]
/blog/[slug]
/hobby/[slug]
```

### 10.4 Completion Criteria

Phase 4 is complete when:

* [ ] Research page explains technical direction in detail.
* [ ] Projects page shows structured project cards or case studies.
* [ ] Publications page lists outputs clearly.
* [ ] Hobby page provides controlled personal content.
* [ ] Contact page provides clear contact paths.
* [ ] Blog page is either meaningful or intentionally postponed.

## 11. Phase 5 — Deployment

### 11.1 Objective

Deploy the website through a GitHub-connected static hosting platform.

### 11.2 Recommended Platforms

Preferred order:

```text
1. Vercel
2. Netlify
3. GitHub Pages
```

### 11.3 Planned Execution Plan

```text
docs/exec-plans/active/0005-deployment.md
```

### 11.4 Deployment Requirements

Before deployment:

* [ ] Git repository exists.
* [ ] `npm run build` succeeds.
* [ ] `.gitignore` excludes `node_modules/`, `dist/`, `.env`, and `.astro/`.
* [ ] No private files are committed.
* [ ] Public documents are reviewed.

Deployment settings:

```text
Build command: npm run build
Output directory: dist
```

### 11.5 Completion Criteria

Phase 5 is complete when:

* [ ] Production URL loads.
* [ ] Navigation works on production.
* [ ] Images load on production.
* [ ] CV/document links work if present.
* [ ] Contact links work.
* [ ] HTTPS is active.

## 12. Phase 6 — Public Release Review

### 12.1 Objective

Evaluate whether the website is ready for public sharing.

### 12.2 Required Documents

Use:

```text
QUALITY_SCORE.md
RELIABILITY.md
SECURITY.md
```

### 12.3 Public Release Gate

The site can be publicly shared if:

* [ ] `npm run build` succeeds.
* [ ] Production deployment works.
* [ ] Quality score is at least 85.
* [ ] Contact information is correct.
* [ ] No sensitive content is exposed.
* [ ] Publication statuses are accurate.
* [ ] At least 3 featured projects exist.
* [ ] At least 1 publication/output item exists.
* [ ] Mobile layout is acceptable.

### 12.4 Completion Criteria

Phase 6 is complete when:

* [ ] Quality review is recorded.
* [ ] Security review is complete.
* [ ] Reliability review is complete.
* [ ] Release decision is documented.

## 13. Phase 7 — Future Enhancements

### 13.1 Objective

Add advanced features only after the core site is stable.

### 13.2 Possible Enhancements

Future features may include:

* Project detail pages
* Blog posts
* Research notes
* MDX content collections
* Bilingual Korean/English support
* Publication filtering
* Project category filtering
* Image gallery
* Custom domain
* Privacy-conscious analytics
* GitHub Actions build checks
* Open Graph preview image

### 13.3 Features to Avoid Initially

Do not add early:

* CMS
* Login system
* Contact form backend
* Database
* Comment system
* Heavy animation libraries
* Complex multilingual routing

These increase complexity before the core site proves useful.

## 14. Execution Plan Tracker

| Plan                            | Status  | Purpose                                              |
| ------------------------------- | ------- | ---------------------------------------------------- |
| `0001-homepage-foundation.md`   | Active  | Build first Astro homepage foundation                |
| `0002-content-refinement.md`    | Planned | Replace placeholders with accurate portfolio content |
| `0003-visual-refinement.md`     | Planned | Refine visual design and responsive layout           |
| `0004-subpage-expansion.md`     | Planned | Expand main subpages and optional detail pages       |
| `0005-deployment.md`            | Planned | Deploy to Vercel, Netlify, or GitHub Pages           |
| `0006-public-release-review.md` | Planned | Run final quality, reliability, and security checks  |

## 15. Immediate Next Steps

Current next steps:

1. Confirm all core harness documents are saved in the project folder.
2. Use Codex to implement `0001-homepage-foundation.md`.
3. Run `npm run build`.
4. Review the first local homepage.
5. Create `0002-content-refinement.md`.

## 16. Working Directory

Use this local project directory:

```powershell
C:\Users\kanc\Desktop\homepage
```

## 17. Recommended Development Workflow

Use this workflow for each phase:

```text
Read relevant harness documents
    ↓
Create or update active execution plan
    ↓
Implement small change set
    ↓
Run npm run build
    ↓
Review result
    ↓
Update quality/reliability/security notes if needed
    ↓
Commit to Git
```

## 18. Commit Strategy

Recommended commit style:

```text
docs: add homepage foundation plan
feat: implement homepage foundation
content: refine research project data
design: refine hero and card layout
fix: correct image paths and navigation links
chore: update deployment config
```

Avoid vague commit messages such as:

```text
update
fix
final
new
```

## 19. Planning Anti-Patterns

Avoid:

* Building detail pages before homepage identity is clear
* Adding CMS before content volume justifies it
* Adding animations before content is stable
* Publishing before checking CV and research confidentiality
* Treating hobby content as equal priority to research content on the homepage
* Creating too many execution plans without completing active ones
* Using fake publication or project claims as placeholders

## 20. Definition of Roadmap Success

The roadmap is successful if:

* The site is implemented in controlled phases.
* Each phase has clear acceptance criteria.
* The first version can be launched without overengineering.
* Future improvements are possible without rewriting the project.
* The site remains aligned with its core identity as a personal research homepage.

## 21. Related Documents

* `AGENTS.md`
* `PRODUCT_SENSE.md`
* `ARCHITECTURE.md`
* `DESIGN.md`
* `FRONTEND.md`
* `QUALITY_SCORE.md`
* `RELIABILITY.md`
* `SECURITY.md`
* `docs/design-docs/information-architecture.md`
* `docs/product-specs/portfolio-content-requirements.md`
* `docs/exec-plans/active/0001-homepage-foundation.md`

## 22. Next Recommended Document

After `PLANS.md`, the next recommended document is:

```text
docs/exec-plans/tech-debt-tracker.md
```

That document should track known compromises, future cleanup items, and postponed improvements.