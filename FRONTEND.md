# FRONTEND.md

## 1. Frontend Purpose

This document defines the frontend implementation standards for Kang JunHyuk’s Astro-based personal research homepage.

The frontend should translate the product and design direction into maintainable Astro pages, reusable components, structured content, and responsive layouts.

The site should feel like a polished personal research portfolio: technically credible, calm, readable, and lightly personal.

## 2. Frontend Goals

The frontend implementation should achieve the following goals:

1. Make the homepage immediately communicate Kang JunHyuk’s research identity.
2. Present research, projects, publications, skills, and hobby content with clear hierarchy.
3. Keep the site static-first and fast.
4. Keep components reusable and easy to modify.
5. Separate content data from presentation logic.
6. Support future expansion into project detail pages, blog posts, and hobby notes.
7. Maintain good desktop and mobile readability.

## 3. Framework Standard

The site should use Astro as the core frontend framework.

Default implementation approach:

* Use `.astro` files for pages and components.
* Use TypeScript for structured data files.
* Use CSS variables and component-scoped CSS.
* Use Markdown or MDX only when long-form content is needed.
* Avoid adding React/Vue/Svelte unless a future feature clearly requires client-side interactivity.

The first version should not be a heavy SPA.

## 4. Route Structure

Initial routes should be:

```text
src/pages/index.astro
src/pages/research.astro
src/pages/projects.astro
src/pages/publications.astro
src/pages/blog.astro
src/pages/hobby.astro
src/pages/contact.astro
```

Optional future routes:

```text
src/pages/projects/[slug].astro
src/pages/blog/[slug].astro
src/pages/notes/[slug].astro
src/pages/hobby/[slug].astro
```

## 5. Page Responsibilities

### 5.1 `index.astro`

The homepage is the most important page.

Required sections:

1. Hero
2. Research Focus
3. Featured Projects
4. Publications / Outputs Preview
5. Technical Skills Preview
6. Hobby / Personal Preview
7. Contact CTA

The homepage should be concise. Long explanations should link to detail pages.

### 5.2 `research.astro`

This page explains the user’s research direction.

Recommended sections:

* Research overview
* Research areas
* Current interests
* Methodology map
* Research timeline or technical trajectory

### 5.3 `projects.astro`

This page presents selected projects as structured case studies.

Recommended sections:

* Project index
* Category filters if needed
* Project cards
* Link to project detail pages when available

### 5.4 `publications.astro`

This page lists formal outputs.

Recommended content types:

* Published papers
* Submitted manuscripts
* Manuscripts in preparation
* Conference presentations
* Posters
* Reports
* GitHub repositories if relevant

### 5.5 `blog.astro`

This page is optional in the first version.

It may be used for:

* Research notes
* Technical explanations
* Study notes
* Development logs
* Reflections on tools or methods

### 5.6 `hobby.astro`

This page presents selected personal interests.

Potential content:

* Music
* Singing
* Band music
* Concert experiences
* Personal notes

The tone should be warmer than research pages but still visually consistent.

### 5.7 `contact.astro`

This page provides clear contact paths.

Recommended links:

* Email
* GitHub
* LinkedIn
* Google Scholar
* ORCID
* CV PDF

## 6. Layout Components

### 6.1 `BaseLayout.astro`

Path:

```text
src/layouts/BaseLayout.astro
```

Responsibilities:

* Define HTML document structure
* Import global CSS
* Set title and description
* Provide metadata support
* Render shared page frame if appropriate

Recommended props:

```ts
interface Props {
  title: string;
  description?: string;
  image?: string;
  canonical?: string;
}
```

### 6.2 `ContentLayout.astro`

Optional future layout for long-form pages.

Responsibilities:

* Provide readable article width
* Render page title and metadata
* Support Markdown/MDX content

### 6.3 `ProjectLayout.astro`

Optional future layout for project detail pages.

Responsibilities:

* Render project title
* Render summary, tools, methods, and result
* Provide structured sections for problem, method, contribution, and output

## 7. Core Components

Recommended initial components:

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

## 8. Component Responsibilities

### 8.1 `Navbar.astro`

Responsibilities:

* Display site identity
* Display primary navigation links
* Provide clear mobile behavior
* Highlight active route if implemented

Navigation items:

```text
Home
Research
Projects
Publications
Blog
Hobby
Contact
```

If the navigation becomes crowded, `Blog` and `Hobby` may be visually secondary.

### 8.2 `Footer.astro`

Responsibilities:

* Show copyright
* Show minimal contact/social links
* Optionally show site built with Astro

### 8.3 `Hero.astro`

Responsibilities:

* Communicate identity immediately
* Show name and research direction
* Provide primary CTA and secondary CTA
* Optionally render profile/research image

Recommended props:

```ts
interface Props {
  eyebrow: string;
  title: string;
  description: string;
  primaryCta?: { label: string; href: string };
  secondaryCta?: { label: string; href: string };
  image?: string;
}
```

### 8.4 `SectionHeader.astro`

Responsibilities:

* Provide consistent section headings
* Support eyebrow, title, and description

Recommended props:

```ts
interface Props {
  eyebrow?: string;
  title: string;
  description?: string;
}
```

### 8.5 `ResearchCard.astro`

Responsibilities:

* Present a research area
* Show title, summary, and keywords

Recommended props:

```ts
interface Props {
  title: string;
  summary: string;
  keywords?: string[];
}
```

### 8.6 `ProjectCard.astro`

Responsibilities:

* Present a project as evidence of capability
* Show project title, summary, domain, tools, and optional result

Recommended props:

```ts
interface Props {
  title: string;
  summary: string;
  domain?: string;
  tools?: string[];
  result?: string;
  href?: string;
  image?: string;
}
```

### 8.7 `PublicationItem.astro`

Responsibilities:

* Present publication/output items compactly

Recommended props:

```ts
interface Props {
  title: string;
  authors: string;
  venue?: string;
  year?: string;
  status?: string;
  link?: string;
}
```

### 8.8 `SkillTag.astro`

Responsibilities:

* Display technical keywords consistently

Recommended props:

```ts
interface Props {
  label: string;
  tone?: 'default' | 'accent' | 'muted';
}
```

### 8.9 `HobbyPreview.astro`

Responsibilities:

* Show a small, controlled personal section
* Link to the hobby page

The component should not dominate the homepage.

### 8.10 `ContactCTA.astro`

Responsibilities:

* Provide a clear next step near the end of the page
* Link to contact page, email, and CV if available

## 9. Data Files

Structured content should be stored in `src/data/`.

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

## 10. Data File Standards

### 10.1 `site.ts`

Should contain global site metadata.

Example:

```ts
export const site = {
  name: 'Kang JunHyuk',
  title: 'Kang JunHyuk | Research Portfolio',
  description:
    'Personal research homepage covering materials simulation, AI-assisted process optimization, and quantum device fabrication.',
  email: '8408kjh@naver.com',
};
```

### 10.2 `navigation.ts`

Should contain primary navigation.

Example:

```ts
export const navigation = [
  { label: 'Home', href: '/' },
  { label: 'Research', href: '/research' },
  { label: 'Projects', href: '/projects' },
  { label: 'Publications', href: '/publications' },
  { label: 'Blog', href: '/blog' },
  { label: 'Hobby', href: '/hobby' },
  { label: 'Contact', href: '/contact' },
];
```

### 10.3 `researchAreas.ts`

Should contain 3 to 4 major research areas.

Recommended initial areas:

* Computational Materials & Multiscale Simulation
* AI-Assisted Process Optimization
* Semiconductor / Quantum Device Fabrication
* Scientific Software & Automation

### 10.4 `projects.ts`

Should contain selected projects.

Recommended initial featured projects:

* AI-assisted multiscale optimization of dry electrode PTFE fibrillation
* Quantum device layout and CPW resonator simulation
* Semiconductor dry etching optimization using GPR and Bayesian optimization

### 10.5 `publications.ts`

Should contain formal outputs.

Use status labels:

```ts
'published' | 'submitted' | 'manuscript' | 'in-preparation'
```

### 10.6 `skills.ts`

Should group skills by category.

Recommended categories:

* Simulation
* AI / Optimization
* Semiconductor / Quantum Device
* Software / Automation

### 10.7 `hobbies.ts`

Should contain selected personal interests.

Potential categories:

```ts
'music' | 'singing' | 'concert' | 'essay' | 'other'
```

## 11. Styling Standards

### 11.1 Global Styles

Global styles should be placed in:

```text
src/styles/global.css
```

Optional additional files:

```text
src/styles/tokens.css
src/styles/utilities.css
```

### 11.2 CSS Variables

Use CSS variables for all major design tokens.

Recommended baseline:

```css
:root {
  --color-bg: #f6f8fa;
  --color-surface: #ffffff;
  --color-surface-soft: #f1f5f9;
  --color-text: #111827;
  --color-text-soft: #374151;
  --color-muted: #6b7280;
  --color-border: #e5e7eb;
  --color-accent: #2563eb;
  --color-accent-deep: #1e3a8a;
  --color-accent-soft: #dbeafe;

  --font-sans: Inter, Pretendard, -apple-system, BlinkMacSystemFont,
    'Segoe UI', 'Noto Sans KR', sans-serif;

  --max-width: 1120px;
  --max-width-wide: 1280px;
  --page-padding: 24px;

  --radius-card: 20px;
  --radius-button: 999px;

  --shadow-soft: 0 16px 40px rgba(15, 23, 42, 0.06);
}
```

### 11.3 Component-Scoped CSS

Each Astro component may include a local `<style>` block.

Use component-scoped CSS for:

* Card layout
* Hero layout
* Section-specific styles
* Navigation layout
* CTA styles

Use global CSS only for:

* Reset
* Base typography
* CSS variables
* Reusable utility classes

## 12. Layout Rules

### 12.1 Page Container

Use a consistent page container.

Recommended CSS:

```css
.container {
  width: min(100% - 2rem, var(--max-width));
  margin-inline: auto;
}
```

### 12.2 Section Spacing

Recommended default:

```css
.section {
  padding-block: 80px;
}
```

Reduce spacing on mobile:

```css
@media (max-width: 640px) {
  .section {
    padding-block: 56px;
  }
}
```

### 12.3 Card Grid

Recommended grid:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

@media (max-width: 960px) {
  .card-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .card-grid {
    grid-template-columns: 1fr;
  }
}
```

## 13. Interaction Standards

The first version should use minimal interaction.

Allowed:

* Button hover states
* Card hover border or transform
* Link color transition
* Focus states

Avoid initially:

* Heavy scroll animations
* Parallax effects
* Autoplay videos
* Complex JavaScript interactions
* Unnecessary client-side state

## 14. Accessibility Standards

The frontend must follow these rules:

1. Use semantic HTML.
2. Use heading levels in order.
3. Use `<a>` for navigation and links.
4. Use `<button>` only for actions.
5. Add alt text to meaningful images.
6. Avoid empty decorative images unless marked appropriately.
7. Maintain visible focus styles.
8. Maintain sufficient contrast.
9. Ensure mobile tap targets are large enough.

## 15. SEO Standards

Each page should define:

* Title
* Description
* Canonical URL when site URL is known
* Open Graph title
* Open Graph description
* Open Graph image when available

`BaseLayout.astro` should centralize SEO metadata.

Example page usage:

```astro
<BaseLayout
  title="Projects | Kang JunHyuk"
  description="Selected research and engineering projects by Kang JunHyuk."
>
  ...
</BaseLayout>
```

## 16. Image Standards

### 16.1 Image Location

Store images under:

```text
public/images/
```

Recommended subfolders:

```text
public/images/profile/
public/images/research/
public/images/projects/
public/images/hobby/
```

### 16.2 Image Use

Use meaningful images.

Recommended image types:

* Profile image
* Simulation results
* Research schematics
* Qiskit Metal layout screenshots
* COMSOL field plots
* Bayesian optimization plots
* E-beam/process images if safe to publish
* Hobby/music images

### 16.3 Image Privacy

Do not publish:

* Confidential lab data
* Company-sensitive process information
* Unpublished figures that should remain private
* Images containing private personal information

## 17. Content Implementation Rules

### 17.1 Homepage Copy

Homepage copy should be concise.

Avoid long paragraphs. Use short, high-signal sentences.

### 17.2 Project Copy

Each project card should contain:

* Specific problem
* Specific method
* Specific tool or workflow
* Specific result or insight if available

### 17.3 Hobby Copy

Hobby copy should be warm but controlled.

It should not use the same tone as research descriptions.

## 18. Bilingual Strategy

The first version can be either Korean-first, English-first, or mixed depending on the user’s goal.

Recommended initial approach:

* Use English for global research/professional readability.
* Use Korean selectively for personal notes or local context.
* Keep navigation labels in English for simplicity.

Possible future approach:

```text
/en
/ko
```

Do not implement full multilingual routing until the initial homepage content is stable.

## 19. Error and Empty State Standards

For pages where content may be missing, provide clear empty states.

Example:

```text
More project case studies will be added soon.
```

Do not leave broken placeholder text such as:

```text
Lorem ipsum
TBD
TODO
```

## 20. Build Standards

Before considering a frontend change complete, run:

```bash
npm run build
```

Recommended local development commands:

```bash
npm install
npm run dev
npm run build
npm run preview
```

## 21. Deployment Readiness Checklist

Before deployment, confirm:

* [ ] Homepage loads correctly.
* [ ] All navigation links work.
* [ ] Mobile layout works.
* [ ] CV/document links work.
* [ ] Images load correctly.
* [ ] No placeholder text remains.
* [ ] Build succeeds.
* [ ] Page titles and descriptions exist.
* [ ] Contact links are correct.

## 22. Frontend Anti-Patterns

Avoid:

* Hardcoding repeated content directly inside many components
* Creating one giant homepage file with all markup and data mixed together
* Adding a CMS before content needs justify it
* Using heavy animation libraries for a mostly static site
* Using too many colors
* Making project cards visually identical but semantically vague
* Adding generic stock icons without meaning
* Letting hobby content dominate the homepage

## 23. Implementation Priority

Frontend implementation should proceed in this order:

1. Global styles and design tokens
2. BaseLayout
3. Navbar and Footer
4. Hero component
5. SectionHeader component
6. ResearchCard and research data
7. ProjectCard and project data
8. PublicationItem and publication data
9. Skills section
10. Hobby preview section
11. Contact CTA
12. Additional pages
13. Responsive refinement
14. SEO refinement
15. Deployment configuration

## 24. Definition of Done

A frontend implementation task is complete when:

* The code matches the documented design direction.
* Content is separated into data files where appropriate.
* Components are reusable.
* The page is responsive.
* Accessibility basics are satisfied.
* The build succeeds.
* No obvious placeholder content remains.

## 25. Next Document

After `FRONTEND.md`, the next recommended document is:

```text
docs/design-docs/information-architecture.md
```

This document should define the exact navigation, page hierarchy, and content placement for the homepage and subpages.