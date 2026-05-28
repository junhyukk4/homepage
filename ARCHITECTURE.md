# ARCHITECTURE.md

## 1\. Architecture Purpose

This document defines the technical architecture for Kang JunHyuk’s personal research homepage.

The site should be built as a static-first Astro website that is easy to maintain, easy to deploy, and suitable for presenting research, projects, publications, and selected personal content.

The architecture should support the following product goals:

1. Present research and technical work clearly.
2. Maintain content with minimal operational burden.
3. Deploy through Git-based workflows.
4. Keep the site fast, secure, and reliable.
5. Allow future expansion into blog posts, project case studies, and hobby content.

## 2\. Architecture Summary

The recommended architecture is:

```text
Astro static site
    ↓
Structured content files
    ↓
Reusable Astro components
    ↓
Static HTML/CSS/JS build
    ↓
GitHub-connected deployment
```

The site should not require a backend server, database, authentication system, or PHP-style CMS for the initial version.

## 3\. Technical Stack

### 3.1 Core Framework

* Framework: Astro
* Language: TypeScript where useful
* Styling: CSS variables, global CSS, and component-scoped CSS
* Content: Markdown, MDX, and TypeScript data files
* Package manager: npm by default
* Deployment: Vercel, Netlify, or GitHub Pages

### 3.2 Why Astro

Astro is appropriate for this project because:

1. The homepage is mostly content-driven.
2. Most pages can be statically generated.
3. It produces fast pages with minimal client-side JavaScript.
4. It supports Markdown/MDX content well.
5. It can be deployed easily from GitHub.
6. It allows future use of React/Vue/Svelte components if needed without requiring them from the beginning.

## 4\. Architectural Principles

### 4.1 Static-First

The website should be statically generated whenever possible.

This means:

* No runtime database is required.
* No server-side rendering is required in the initial version.
* No login/admin page is required.
* Pages are generated at build time.
* Content updates are made through files and Git commits.

### 4.2 Content-as-Data

Portfolio content should be separated from layout code.

Use structured data files for repeated content such as:

* Projects
* Publications
* Skills
* Research areas
* Social links
* Navigation links

Use Markdown or MDX for long-form content such as:

* Research notes
* Blog posts
* Project case studies
* Hobby essays

### 4.3 Component-Based UI

Repeated UI patterns should be implemented as reusable Astro components.

Examples:

* Navbar
* Footer
* Hero section
* Research area card
* Project card
* Publication item
* Skill tag
* Section header
* Hobby card
* Contact link block

### 4.4 Minimal Dependency Policy

Avoid unnecessary dependencies.

Do not add large UI libraries or animation libraries unless there is a strong design reason.

The first version should be maintainable with:

* Astro
* TypeScript
* CSS
* Markdown/MDX if needed

## 5\. Recommended Repository Structure

The repository should use the following structure:

```text
C:\\\\Users\\\\kanc\\\\Desktop\\\\homepage
├── AGENTS.md
├── ARCHITECTURE.md
├── DESIGN.md
├── FRONTEND.md
├── PLANS.md
├── PRODUCT\\\_SENSE.md
├── QUALITY\\\_SCORE.md
├── RELIABILITY.md
├── SECURITY.md
├── README.md
├── package.json
├── astro.config.mjs
├── tsconfig.json
├── public/
│   ├── documents/
│   ├── images/
│   └── favicon.svg
├── src/
│   ├── components/
│   ├── content/
│   ├── data/
│   ├── layouts/
│   ├── pages/
│   └── styles/
└── docs/
    ├── design-docs/
    ├── exec-plans/
    ├── generated/
    ├── product-specs/
    └── references/
```

## 6\. Source Folder Roles

### 6.1 `src/pages/`

This folder defines routes.

Recommended initial routes:

```text
src/pages/index.astro
src/pages/research.astro
src/pages/projects.astro
src/pages/publications.astro
src/pages/blog.astro
src/pages/hobby.astro
src/pages/contact.astro
```

Optional future dynamic routes:

```text
src/pages/projects/\\\[slug].astro
src/pages/blog/\\\[slug].astro
src/pages/notes/\\\[slug].astro
```

### 6.2 `src/components/`

This folder contains reusable UI components.

Recommended components:

```text
src/components/Navbar.astro
src/components/Footer.astro
src/components/Hero.astro
src/components/SectionHeader.astro
src/components/ResearchCard.astro
src/components/ProjectCard.astro
src/components/PublicationItem.astro
src/components/SkillTag.astro
src/components/HobbyPreview.astro
src/components/ContactCTA.astro
```

### 6.3 `src/layouts/`

This folder contains page-level layouts.

Recommended layouts:

```text
src/layouts/BaseLayout.astro
src/layouts/ContentLayout.astro
src/layouts/ProjectLayout.astro
```

`BaseLayout.astro` should provide:

* HTML structure
* Metadata slots or props
* Global CSS import
* SEO defaults
* Optional Open Graph metadata

### 6.4 `src/data/`

This folder stores structured data.

Recommended files:

```text
src/data/site.ts
src/data/navigation.ts
src/data/researchAreas.ts
src/data/projects.ts
src/data/publications.ts
src/data/skills.ts
src/data/socialLinks.ts
src/data/hobbies.ts
```

This allows content to be updated without editing many UI components.

### 6.5 `src/content/`

This folder stores Markdown or MDX content collections.

Recommended future collections:

```text
src/content/projects/
src/content/blog/
src/content/notes/
src/content/hobby/
```

Use this folder when content becomes too long for simple TypeScript data files.

### 6.6 `src/styles/`

This folder stores global styles and design tokens.

Recommended files:

```text
src/styles/global.css
src/styles/tokens.css
src/styles/utilities.css
```

Design tokens should define:

* Colors
* Typography
* Spacing
* Border radius
* Shadow values
* Layout widths

## 7\. Public Asset Structure

The `public/` folder should contain static files served directly from the site root.

Recommended structure:

```text
public/
├── documents/
│   ├── cv.pdf
│   └── portfolio.pdf
├── images/
│   ├── profile/
│   ├── research/
│   ├── projects/
│   └── hobby/
└── favicon.svg
```

Rules:

1. Store public CV files in `public/documents/`.
2. Store profile or hero images in `public/images/profile/`.
3. Store research/project images in `public/images/research/` or `public/images/projects/`.
4. Do not store private or confidential research data in `public/`.

## 8\. Data Model

### 8.1 Site Metadata

Recommended file:

```text
src/data/site.ts
```

Example structure:

```ts
export const site = {
  name: 'Kang JunHyuk',
  title: 'Kang JunHyuk | Research Portfolio',
  description:
    'Personal research homepage covering materials simulation, AI-assisted process optimization, and quantum device fabrication.',
  email: '8408kjh@naver.com',
};
```

### 8.2 Research Area

Recommended structure:

```ts
export type ResearchArea = {
  title: string;
  summary: string;
  keywords: string\\\[];
};
```

### 8.3 Project

Recommended structure:

```ts
export type Project = {
  title: string;
  slug: string;
  summary: string;
  domain: string;
  problem: string;
  methods: string\\\[];
  tools: string\\\[];
  result?: string;
  contribution: string;
  image?: string;
  links?: {
    label: string;
    href: string;
  }\\\[];
};
```

### 8.4 Publication

Recommended structure:

```ts
export type Publication = {
  title: string;
  authors: string;
  venue?: string;
  year?: string;
  status: 'published' | 'submitted' | 'manuscript' | 'in-preparation';
  link?: string;
};
```

### 8.5 Hobby Item

Recommended structure:

```ts
export type HobbyItem = {
  title: string;
  summary: string;
  category: 'music' | 'singing' | 'concert' | 'essay' | 'other';
  image?: string;
  link?: string;
};
```

## 9\. Page Architecture

### 9.1 Home Page

File:

```text
src/pages/index.astro
```

Role:

The homepage is the central overview of the user’s research identity and personal profile.

Recommended sections:

1. Hero
2. Research Focus
3. Featured Projects
4. Publications / Outputs
5. Technical Skills
6. Personal Note / Hobby Preview
7. Contact CTA

### 9.2 Research Page

File:

```text
src/pages/research.astro
```

Role:

Explain the user’s research direction in more detail.

Recommended content:

* Research overview
* Current research interests
* Major technical domains
* Methodology map
* Research timeline if needed

### 9.3 Projects Page

File:

```text
src/pages/projects.astro
```

Role:

Show selected projects as structured case studies.

Recommended filters:

* Simulation
* AI optimization
* Semiconductor process
* Quantum device
* Software/tooling

### 9.4 Publications Page

File:

```text
src/pages/publications.astro
```

Role:

List publications, manuscripts, presentations, and selected formal outputs.

### 9.5 Blog Page

File:

```text
src/pages/blog.astro
```

Role:

Optional space for research notes, technical explanations, and reflections.

### 9.6 Hobby Page

File:

```text
src/pages/hobby.astro
```

Role:

Share personal interests such as music, singing, band music, and concerts.

The tone should be warmer than the research pages but still clean and restrained.

### 9.7 Contact Page

File:

```text
src/pages/contact.astro
```

Role:

Provide contact paths and external profile links.

Recommended links:

* Email
* GitHub
* LinkedIn
* Google Scholar
* ORCID
* CV PDF

## 10\. Styling Architecture

### 10.1 Design Tokens

Use CSS variables for design consistency.

Example:

```css
:root {
  --color-bg: #f6f8fa;
  --color-surface: #ffffff;
  --color-text: #111827;
  --color-muted: #6b7280;
  --color-accent: #2563eb;
  --color-border: #e5e7eb;

  --radius-card: 20px;
  --radius-pill: 999px;
  --max-width: 1120px;
}
```

### 10.2 Component Styling

Prefer component-scoped styles inside `.astro` files for local UI patterns.

Use global CSS for:

* Reset styles
* Typography defaults
* Root variables
* Reusable utility classes

### 10.3 Responsive Strategy

The site should be designed mobile-first or with clear responsive breakpoints.

Recommended breakpoints:

```css
@media (max-width: 960px) {}
@media (max-width: 720px) {}
@media (max-width: 480px) {}
```

## 11\. Content Flow

The content flow should be:

```text
src/data/\\\*.ts or src/content/\\\*
        ↓
Astro page imports content
        ↓
Page maps content into components
        ↓
Astro builds static HTML
        ↓
Deployment platform serves static assets
```

This flow keeps content, layout, and deployment cleanly separated.

## 12\. Build and Deployment Architecture

### 12.1 Local Development

Expected commands:

```bash
npm install
npm run dev
```

### 12.2 Production Build

Expected command:

```bash
npm run build
```

Astro should generate a static site into:

```text
dist/
```

### 12.3 Preview

Expected command:

```bash
npm run preview
```

### 12.4 Deployment

Recommended deployment order:

1. Vercel
2. Netlify
3. GitHub Pages

Preferred workflow:

```text
Local edit
    ↓
Git commit
    ↓
GitHub push
    ↓
Automatic deployment
```

## 13\. SEO and Metadata Architecture

The site should support basic SEO from the beginning.

`BaseLayout.astro` should include:

* Title
* Description
* Viewport
* Canonical URL if site URL is known
* Open Graph title
* Open Graph description
* Open Graph image if available
* Favicon

Recommended metadata source:

```text
src/data/site.ts
```

## 14\. Accessibility Architecture

The frontend structure should support accessibility by default.

Rules:

1. Use semantic HTML.
2. Use real links and buttons correctly.
3. Provide alt text for meaningful images.
4. Do not rely only on color to communicate meaning.
5. Maintain keyboard navigability.
6. Maintain sufficient color contrast.

## 15\. Performance Architecture

The site should remain lightweight.

Performance principles:

* Use static generation.
* Minimize client-side JavaScript.
* Optimize images.
* Avoid heavy animation libraries initially.
* Use system fonts or carefully selected web fonts.
* Avoid large third-party scripts.

The initial version should not need analytics, chat widgets, or tracking scripts.

## 16\. Security Architecture

The architecture should minimize attack surface.

Because the initial site is static:

* No database credentials are needed.
* No backend secrets are needed.
* No login system is needed.
* No server-side input handling is needed.

Rules:

1. Do not commit `.env` files.
2. Do not expose private phone number, home address, or confidential research data.
3. Do not upload unpublished sensitive figures unless they are safe for public sharing.
4. Avoid third-party scripts unless explicitly justified.

## 17\. Future Expansion Paths

The architecture should allow future expansion without requiring a rewrite.

Possible future additions:

* MDX-based research notes
* Project detail pages
* Bilingual Korean/English support
* Publication filtering
* Tag-based blog navigation
* Image gallery
* Custom domain
* Analytics with privacy-conscious settings

Possible future but not initial additions:

* Headless CMS
* Search index
* Contact form
* Newsletter

These should only be added if the user actually needs them.

## 18\. Explicit Non-Goals

The initial architecture should not include:

* PHP backend
* WordPress
* Database
* Admin dashboard
* User authentication
* Comment system
* E-commerce features
* Complex CMS
* Heavy SPA-only architecture

These are unnecessary for the current product goal.

## 19\. Architecture Decision Record

### Decision 1: Use Astro Instead of PHP/CMS

Reason:

The site is a personal research homepage, not a multi-user posting system. Static-first Astro is simpler, faster, easier to deploy, and easier to manage through Git.

### Decision 2: Use Structured Data for Portfolio Items

Reason:

Projects, publications, and skills are repeated content types. Keeping them in `src/data/` improves maintainability and prevents duplication.

### Decision 3: Keep Hobby Content Separate from Research Content

Reason:

Personal content is valuable for authenticity, but research credibility should remain the central identity. A separate `hobby` route and homepage preview section preserve balance.

### Decision 4: Avoid Backend Features in the First Version

Reason:

Backend features increase security and maintenance burden without solving an immediate product need.

## 20\. Architecture Success Criteria

The architecture is successful if:

* The site can be developed locally with standard npm commands.
* The site can be deployed as a static build.
* Portfolio content can be updated without editing multiple components.
* Research and hobby content remain structurally separated.
* The repository is understandable to future agents and developers.
* The site can grow into project detail pages and blog posts without a major rewrite.

## 21\. Next Architecture Tasks

After this document is created, the next implementation-related tasks are:

1. Create or refine `DESIGN.md`.
2. Create `FRONTEND.md`.
3. Create `docs/design-docs/information-architecture.md`.
4. Create `docs/product-specs/portfolio-content-requirements.md`.
5. Create an execution plan for the first homepage implementation.

