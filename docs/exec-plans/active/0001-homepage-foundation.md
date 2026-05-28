# Execution Plan: 0001 Homepage Foundation

## 1. Plan Status

Status: Active

Target path:

```text
C:\Users\kanc\Desktop\homepage\docs\exec-plans\active\0001-homepage-foundation.md
```

## 2. Objective

Build the first implementation foundation for Kang JunHyuk’s Astro-based personal research homepage.

This execution plan covers the minimum structure required to create a working homepage that reflects the documented product, architecture, design, frontend, and information architecture decisions.

The goal is not to finish every final detail. The goal is to create a clean, extensible foundation that can later be refined with real research content, images, CV files, publications, and hobby content.

## 3. Source Documents

This plan is based on the following harness documents:

```text
AGENTS.md
PRODUCT_SENSE.md
ARCHITECTURE.md
DESIGN.md
FRONTEND.md
docs/design-docs/information-architecture.md
docs/product-specs/portfolio-content-requirements.md
```

Future agents and developers should follow these documents when implementing the first homepage version.

## 4. Product Scope

The first homepage foundation should support the following product identity:

```text
Personal research homepage
= research portfolio + light personal branding space
```

Primary content:

- Research identity
- Research areas
- Featured projects
- Publications or selected outputs
- Technical skills
- Contact links

Secondary content:

- Hobby or personal note preview

The homepage must remain research-centered. Hobby content should be present but visually and structurally secondary.

## 5. Implementation Scope

This plan includes:

1. Astro project structure verification
2. Global design tokens and base styles
3. Base layout
4. Navigation and footer
5. Homepage section components
6. Structured data files
7. Initial homepage assembly
8. Placeholder subpages
9. Build validation

This plan does not include:

- Final CV writing
- Final publication verification
- Full blog implementation
- Project detail pages
- CMS integration
- Backend server
- Contact form
- Database
- Full bilingual routing

## 6. Target File Structure

The implementation should create or confirm the following structure:

```text
C:\Users\kanc\Desktop\homepage
├── package.json
├── astro.config.mjs
├── tsconfig.json
├── src/
│   ├── components/
│   │   ├── Navbar.astro
│   │   ├── Footer.astro
│   │   ├── Hero.astro
│   │   ├── SectionHeader.astro
│   │   ├── ResearchCard.astro
│   │   ├── ProjectCard.astro
│   │   ├── PublicationItem.astro
│   │   ├── SkillGroup.astro
│   │   ├── HobbyPreview.astro
│   │   └── ContactCTA.astro
│   ├── data/
│   │   ├── site.ts
│   │   ├── navigation.ts
│   │   ├── hero.ts
│   │   ├── researchAreas.ts
│   │   ├── projects.ts
│   │   ├── publications.ts
│   │   ├── skills.ts
│   │   ├── hobbies.ts
│   │   └── socialLinks.ts
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── research.astro
│   │   ├── projects.astro
│   │   ├── publications.astro
│   │   ├── hobby.astro
│   │   ├── contact.astro
│   │   └── blog.astro
│   └── styles/
│       ├── global.css
│       └── tokens.css
└── public/
    ├── documents/
    ├── images/
    │   ├── profile/
    │   ├── research/
    │   ├── projects/
    │   └── hobby/
    └── favicon.svg
```

If some files already exist, update them instead of duplicating them.

## 7. Homepage Section Requirements

The homepage should be assembled in this order:

```text
Navbar
Hero
Research Focus
Featured Projects
Selected Publications / Outputs
Technical Skills
Hobby Preview
Contact CTA
Footer
```

## 8. Component Requirements

### 8.1 Navbar

File:

```text
src/components/Navbar.astro
```

Required behavior:

- Show the site name or initials.
- Show navigation links.
- Keep the layout simple and responsive.
- Use `src/data/navigation.ts` if possible.

Initial navigation:

```text
Home
Research
Projects
Publications
Hobby
Contact
```

Blog can be included if the page exists, but it may be visually secondary.

### 8.2 Footer

File:

```text
src/components/Footer.astro
```

Required behavior:

- Show name.
- Show minimal identity or copyright.
- Optionally show email or social links.

### 8.3 Hero

File:

```text
src/components/Hero.astro
```

Required content:

- Eyebrow
- Headline
- Description
- Primary CTA
- Secondary CTA
- Keyword tags
- Optional visual block

The hero should communicate the research identity within the first screen.

### 8.4 SectionHeader

File:

```text
src/components/SectionHeader.astro
```

Required behavior:

- Reusable section title structure.
- Support optional eyebrow and description.

### 8.5 ResearchCard

File:

```text
src/components/ResearchCard.astro
```

Required behavior:

- Show research area title.
- Show short summary.
- Show keyword tags.

### 8.6 ProjectCard

File:

```text
src/components/ProjectCard.astro
```

Required behavior:

- Show title.
- Show domain.
- Show summary.
- Show methods/tools.
- Show result or contribution if available.
- Link to project page or details if available.

### 8.7 PublicationItem

File:

```text
src/components/PublicationItem.astro
```

Required behavior:

- Show title.
- Show authors.
- Show venue/status/year.
- Show link if available.

### 8.8 SkillGroup

File:

```text
src/components/SkillGroup.astro
```

Required behavior:

- Show skill category.
- Show skill tags.

### 8.9 HobbyPreview

File:

```text
src/components/HobbyPreview.astro
```

Required behavior:

- Show a compact personal/hobby section.
- Keep it visually softer and smaller than research sections.
- Link to `/hobby`.

### 8.10 ContactCTA

File:

```text
src/components/ContactCTA.astro
```

Required behavior:

- Provide clear next step.
- Link to contact page, email, or CV if available.

## 9. Data Requirements

### 9.1 `site.ts`

Create site metadata:

```ts
export const site = {
  name: 'Kang JunHyuk',
  title: 'Kang JunHyuk | Research Portfolio',
  description:
    'Personal research homepage covering materials simulation, AI-assisted process optimization, and quantum device fabrication.',
  email: '8408kjh@naver.com',
  location: 'Seoul, Korea',
  role: 'Research Engineer',
};
```

### 9.2 `navigation.ts`

Create navigation data:

```ts
export const navigation = [
  { label: 'Home', href: '/' },
  { label: 'Research', href: '/research' },
  { label: 'Projects', href: '/projects' },
  { label: 'Publications', href: '/publications' },
  { label: 'Hobby', href: '/hobby' },
  { label: 'Contact', href: '/contact' },
];
```

### 9.3 `hero.ts`

Create hero content:

```ts
export const hero = {
  eyebrow: 'Materials · AI · Simulation · Quantum Device Fabrication',
  headline:
    'Research portfolio connecting materials simulation, AI optimization, and device process engineering.',
  description:
    'I introduce my current and past research across computational materials science, process optimization, and quantum device fabrication.',
  primaryCta: { label: 'View Research', href: '/research' },
  secondaryCta: { label: 'View Projects', href: '/projects' },
  keywords: ['DFT', 'MD', 'FEM', 'Bayesian Optimization', 'COMSOL', 'Qiskit Metal'],
};
```

### 9.4 `researchAreas.ts`

Create 3 to 4 research areas:

- Computational Materials & Multiscale Simulation
- AI-Assisted Process Optimization
- Semiconductor / Quantum Device Fabrication
- Scientific Software & Automation

### 9.5 `projects.ts`

Create 3 featured projects:

- AI-assisted multiscale optimization of PTFE fibrillation for dry electrodes
- Quantum device layout and CPW resonator simulation
- Small-data dry etching optimization with GPR and Bayesian optimization

### 9.6 `publications.ts`

Create at least 1 placeholder-safe output item.

Do not claim publication status unless confirmed.

Use status labels such as:

```text
manuscript
submitted
in-preparation
presentation
report
```

### 9.7 `skills.ts`

Create skill groups:

- Simulation
- AI / Optimization
- Semiconductor / Quantum Device
- Software / Automation

### 9.8 `hobbies.ts`

Create a minimal hobby preview item.

Example category:

```text
Music and Singing
```

### 9.9 `socialLinks.ts`

Create contact links:

- Email
- GitHub if confirmed
- CV only if file exists

Do not add fake or unconfirmed links.

## 10. Styling Requirements

### 10.1 Design Tokens

Create or update:

```text
src/styles/tokens.css
```

Use the light blue-gray technical palette:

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

### 10.2 Global Styles

Create or update:

```text
src/styles/global.css
```

Required global styles:

- Box sizing
- Body margin reset
- Font family
- Background color
- Text color
- Link defaults
- Container utility
- Section spacing utility
- Focus styles

### 10.3 Component Styles

Use component-scoped styles for layout-specific styling.

Avoid creating too many global classes unless they are truly reusable.

## 11. Placeholder Page Requirements

Create placeholder subpages for:

```text
/research
/projects
/publications
/hobby
/contact
/blog
```

Each placeholder page should:

- Use `BaseLayout`
- Use `Navbar` and `Footer`
- Have a clear page title
- Avoid `Lorem ipsum`
- Include a short meaningful placeholder sentence

Example:

```text
Detailed project case studies will be added here as the portfolio content is finalized.
```

## 12. Build Validation

After implementation, run:

```powershell
cd C:\Users\kanc\Desktop\homepage
npm install
npm run build
```

If build succeeds, optionally run:

```powershell
npm run dev
```

or

```powershell
npm run preview
```

## 13. Acceptance Criteria

This execution plan is complete when:

- [ ] Astro project runs locally.
- [ ] Homepage route `/` exists.
- [ ] Navbar and Footer are visible.
- [ ] Hero section communicates research identity.
- [ ] Research focus section exists.
- [ ] Featured projects section exists.
- [ ] Publication/output preview exists.
- [ ] Technical skills section exists.
- [ ] Hobby preview exists but remains secondary.
- [ ] Contact CTA exists.
- [ ] Main subpages exist as placeholders.
- [ ] Structured data files exist under `src/data/`.
- [ ] Global styles and tokens exist.
- [ ] Site is responsive at a basic level.
- [ ] `npm run build` succeeds.
- [ ] No fake publication status or fake links are included.

## 14. Out of Scope

Do not implement the following in this plan:

- Final publication verification
- Full project detail pages
- Full blog system
- Contact form backend
- CMS
- Database
- Authentication
- Admin dashboard
- Complex animations
- Full multilingual architecture

## 15. Risks and Mitigations

### Risk 1: Homepage becomes too dense

Mitigation:

Keep homepage content short. Move details to subpages.

### Risk 2: Placeholder content looks fake

Mitigation:

Use honest placeholder text. Avoid exaggerated claims.

### Risk 3: Hobby content weakens research identity

Mitigation:

Place hobby preview near the bottom and keep it compact.

### Risk 4: Too many dependencies are added

Mitigation:

Use Astro, TypeScript, and CSS only for the first version.

### Risk 5: Confidential research details are exposed

Mitigation:

Use safe high-level summaries until content is reviewed.

## 16. Implementation Notes for Codex

When using Codex or another coding agent, provide the following instruction:

```text
Implement the Astro homepage foundation according to docs/exec-plans/active/0001-homepage-foundation.md. Follow AGENTS.md, ARCHITECTURE.md, DESIGN.md, FRONTEND.md, docs/design-docs/information-architecture.md, and docs/product-specs/portfolio-content-requirements.md. Keep the site static-first, use structured data files under src/data, build reusable Astro components, and avoid backend dependencies. After implementation, run npm run build and report any errors.
```

## 17. Completion Procedure

After this plan is implemented and validated:

1. Move this file from:

```text
docs/exec-plans/active/0001-homepage-foundation.md
```

To:

```text
docs/exec-plans/completed/0001-homepage-foundation.md
```

2. Update:

```text
docs/exec-plans/tech-debt-tracker.md
QUALITY_SCORE.md
PLANS.md
```

3. Create the next execution plan for content refinement or visual refinement.

## 18. Next Recommended Plan

After completing this plan, create:

```text
docs/exec-plans/active/0002-content-refinement.md
```

This next plan should focus on replacing placeholder con