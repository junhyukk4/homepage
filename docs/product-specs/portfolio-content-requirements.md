# Portfolio Content Requirements

## 1. Document Purpose

This document defines the content requirements for Kang JunHyuk’s personal research homepage.

The goal is to make the website easy to build, easy to maintain, and easy to update by defining the required content fields for each major content type.

This document does not fix the final wording of the website. Instead, it defines what information must be collected and how that information should be structured.

## 2. Product Context

The homepage is a research-centered personal portfolio with a secondary personal/hobby layer.

The content should support the following goals:

1. Introduce Kang JunHyuk’s research identity.
2. Present current and past research activities.
3. Show concrete project evidence.
4. List publications, manuscripts, and outputs.
5. Communicate technical skills clearly.
6. Add selected personal interests without weakening professional credibility.
7. Provide clear contact and CV access.

## 3. Content Priority

The first version should prioritize content in this order:

```text
1. Hero identity
2. Research areas
3. Featured projects
4. Publications / outputs
5. Technical skills
6. Contact links
7. Hobby / personal content
8. Blog / notes
```

Hobby content is important for personal branding, but research content should remain the main identity of the website.

## 4. Content Storage Strategy

Recommended storage locations:

```text
src/data/site.ts
src/data/navigation.ts
src/data/researchAreas.ts
src/data/projects.ts
src/data/publications.ts
src/data/skills.ts
src/data/hobbies.ts
src/data/socialLinks.ts
src/content/blog/
src/content/projects/
src/content/hobby/
public/documents/
public/images/
```

Short structured content should be stored in `src/data/`.

Long-form content should be stored in `src/content/` as Markdown or MDX.

Downloadable files should be stored in `public/documents/`.

Images should be stored in `public/images/`.

## 5. Global Site Content Requirements

File:

```text
src/data/site.ts
```

Purpose:

Define global website metadata and identity information.

Required fields:

```ts
export type SiteInfo = {
  name: string;
  title: string;
  description: string;
  email?: string;
  location?: string;
  role?: string;
  cvPath?: string;
};
```

Example:

```ts
export const site = {
  name: 'Kang JunHyuk',
  title: 'Kang JunHyuk | Research Portfolio',
  description:
    'Personal research homepage covering materials simulation, AI-assisted process optimization, and quantum device fabrication.',
  email: '8408kjh@naver.com',
  location: 'Seoul, Korea',
  role: 'Research Engineer',
  cvPath: '/documents/cv.pdf',
};
```

Notes:

* Do not include private address.
* Email can be included if the user wants public contact access.
* CV path should only be used after a public-safe CV file is prepared.

## 6. Navigation Content Requirements

File:

```text
src/data/navigation.ts
```

Required fields:

```ts
export type NavigationItem = {
  label: string;
  href: string;
  priority?: 'primary' | 'secondary';
};
```

Recommended initial navigation:

```ts
export const navigation = [
  { label: 'Home', href: '/', priority: 'primary' },
  { label: 'Research', href: '/research', priority: 'primary' },
  { label: 'Projects', href: '/projects', priority: 'primary' },
  { label: 'Publications', href: '/publications', priority: 'primary' },
  { label: 'Blog', href: '/blog', priority: 'secondary' },
  { label: 'Hobby', href: '/hobby', priority: 'secondary' },
  { label: 'Contact', href: '/contact', priority: 'primary' },
];
```

Rules:

* Research and project pages should be more prominent than hobby pages.
* Blog can be added later if content is not ready.
* Navigation labels should remain short.

## 7. Hero Content Requirements

The hero section appears on the homepage and must communicate the user’s identity quickly.

Recommended file:

```text
src/data/site.ts
```

or

```text
src/data/home.ts
```

Required fields:

```ts
export type HeroContent = {
  eyebrow: string;
  headline: string;
  description: string;
  primaryCta: {
    label: string;
    href: string;
  };
  secondaryCta?: {
    label: string;
    href: string;
  };
  keywords?: string[];
  image?: string;
};
```

Recommended content direction:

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
  image: '/images/profile/hero.jpg',
};
```

Rules:

* The headline should be clear, not exaggerated.
* The description should be 1 to 2 sentences.
* The hero should not contain too many technical details.

## 8. Research Area Content Requirements

File:

```text
src/data/researchAreas.ts
```

Purpose:

Summarize the main research domains.

Required fields:

```ts
export type ResearchArea = {
  title: string;
  summary: string;
  keywords: string[];
  href?: string;
};
```

Recommended initial research areas:

```ts
export const researchAreas = [
  {
    title: 'Computational Materials & Multiscale Simulation',
    summary:
      'Atomistic and continuum-level simulation workflows for understanding materials behavior and process-driven property changes.',
    keywords: ['DFT', 'MD', 'FEM', 'VASP', 'CHGNet', 'COMSOL'],
    href: '/research#computational-materials',
  },
  {
    title: 'AI-Assisted Process Optimization',
    summary:
      'Small-data surrogate modeling and Bayesian optimization for process design, inverse design, and experimental decision support.',
    keywords: ['GPR', 'Bayesian Optimization', 'scikit-learn', 'Python'],
    href: '/research#ai-process-optimization',
  },
  {
    title: 'Semiconductor & Quantum Device Fabrication',
    summary:
      'Process and simulation studies related to semiconductor fabrication, e-beam lithography, CPW resonators, and transmon device layouts.',
    keywords: ['EBL', 'CPW', 'Transmon', 'Qiskit Metal', 'COMSOL'],
    href: '/research#quantum-device',
  },
  {
    title: 'Scientific Software & Automation',
    summary:
      'Python-based workflows and tools for research data processing, simulation automation, and engineering productivity.',
    keywords: ['Python', 'Git', 'Data Processing', 'Desktop Tools'],
    href: '/research#scientific-software',
  },
];
```

Rules:

* Use 3 to 4 research areas on the homepage.
* Keep each summary short.
* Use keywords to support quick scanning.

## 9. Project Content Requirements

File:

```text
src/data/projects.ts
```

Purpose:

Represent actual work as evidence of research and engineering capability.

Required fields:

```ts
export type Project = {
  title: string;
  slug: string;
  summary: string;
  domain: string;
  problem: string;
  motivation?: string;
  methods: string[];
  tools: string[];
  result?: string;
  contribution: string;
  status?: 'completed' | 'ongoing' | 'manuscript' | 'prototype';
  featured?: boolean;
  image?: string;
  links?: {
    label: string;
    href: string;
  }[];
};
```

Recommended initial projects:

```ts
export const projects = [
  {
    title: 'AI-Assisted Multiscale Optimization of PTFE Fibrillation for Dry Electrodes',
    slug: 'dry-electrode-ptfe-fibrillation',
    summary:
      'A multiscale workflow combining FEM, Gaussian Process Regression, and Bayesian optimization to understand and optimize PTFE fibrillation in dry electrode fabrication.',
    domain: 'Battery Manufacturing / Process Optimization',
    problem:
      'PTFE fibrillation is critical for dry electrode fabrication, but its process sensitivity makes it difficult to control systematically.',
    methods: ['Finite Element Method', 'Gaussian Process Regression', 'Bayesian Optimization'],
    tools: ['COMSOL', 'Python', 'scikit-learn'],
    result:
      'Identified particle-size and process-condition trends for efficient fibrillation and process inverse design.',
    contribution:
      'Built the simulation and optimization framework connecting particle-level behavior to process-level decision making.',
    status: 'manuscript',
    featured: true,
    image: '/images/projects/dry-electrode-ptfe.jpg',
  },
  {
    title: 'Quantum Device Layout and CPW Resonator Simulation',
    slug: 'quantum-device-layout-cpw-resonator',
    summary:
      'Design and simulation workflow for transmon-style layouts, CPW feedlines, resonators, and microwave characteristics.',
    domain: 'Quantum Device / Microwave Simulation',
    problem:
      'Quantum device layouts require careful control of resonator geometry, coupling, impedance, and electromagnetic modes.',
    methods: ['Layout Design', 'Eigenfrequency Analysis', 'S-Parameter Simulation'],
    tools: ['Qiskit Metal', 'COMSOL', 'Python'],
    contribution:
      'Explored layout generation, resonator geometry, port setup, and simulation interpretation for quantum device design.',
    status: 'ongoing',
    featured: true,
    image: '/images/projects/quantum-device-layout.jpg',
  },
  {
    title: 'Small-Data Dry Etching Optimization with GPR and Bayesian Optimization',
    slug: 'dry-etching-gpr-bayesian-optimization',
    summary:
      'A Gaussian Process surrogate modeling workflow for optimizing semiconductor dry etching conditions under small experimental datasets.',
    domain: 'Semiconductor Process / AI Optimization',
    problem:
      'Dry etching optimization often has limited data, multiple objectives, and process constraints.',
    methods: ['Gaussian Process Regression', 'Bayesian Optimization', 'Active Learning'],
    tools: ['Python', 'scikit-learn', 'NumPy', 'pandas'],
    contribution:
      'Designed a constrained optimization workflow for balancing etching depth targets and Si surface roughness.',
    status: 'prototype',
    featured: true,
    image: '/images/projects/dry-etching-optimization.jpg',
  },
];
```

Rules:

* Each project should be specific.
* Avoid technology-only descriptions.
* Each featured project should show problem, method, tools, and contribution.
* If exact results are confidential or unpublished, use safe high-level descriptions.

## 10. Publication / Output Content Requirements

File:

```text
src/data/publications.ts
```

Purpose:

List formal research outputs and credibility signals.

Required fields:

```ts
export type Publication = {
  title: string;
  authors: string;
  venue?: string;
  year?: string;
  status: 'published' | 'submitted' | 'manuscript' | 'in-preparation' | 'presentation' | 'poster' | 'report';
  description?: string;
  link?: string;
  pdf?: string;
};
```

Example:

```ts
export const publications = [
  {
    title: 'AI-Assisted Multiscale Optimization of Fibrillation for Dry Electrodes',
    authors: 'Kang JunHyuk et al.',
    venue: 'Manuscript',
    year: '2026',
    status: 'manuscript',
    description:
      'Research on FEM, GPR, and Bayesian optimization for PTFE fibrillation and dry electrode process design.',
  },
];
```

Rules:

* Use accurate status labels.
* Do not claim accepted or published status unless true.
* Use `submitted`, `manuscript`, or `in-preparation` when appropriate.
* PDF links should only be added if public sharing is allowed.

## 11. Skill Content Requirements

File:

```text
src/data/skills.ts
```

Purpose:

Make technical capabilities easy to scan.

Required fields:

```ts
export type SkillGroup = {
  category: string;
  items: string[];
};
```

Recommended initial content:

```ts
export const skillGroups = [
  {
    category: 'Simulation',
    items: ['DFT', 'MD', 'FEM', 'VASP', 'CHGNet', 'COMSOL'],
  },
  {
    category: 'AI / Optimization',
    items: ['Gaussian Process Regression', 'Bayesian Optimization', 'scikit-learn', 'Python'],
  },
  {
    category: 'Semiconductor / Quantum Device',
    items: ['E-beam Lithography', 'CPW Resonator', 'Transmon Layout', 'Qiskit Metal'],
  },
  {
    category: 'Software / Automation',
    items: ['Python', 'Git', 'Data Processing', 'Desktop Tooling'],
  },
];
```

Rules:

* Group skills by meaning.
* Avoid extremely long skill lists.
* Skills should be connected to projects where possible.

## 12. Hobby Content Requirements

File:

```text
src/data/hobbies.ts
```

Purpose:

Add personal warmth and authenticity.

Required fields:

```ts
export type HobbyItem = {
  title: string;
  summary: string;
  category: 'music' | 'singing' | 'concert' | 'essay' | 'other';
  featured?: boolean;
  image?: string;
  href?: string;
};
```

Example:

```ts
export const hobbies = [
  {
    title: 'Music and Singing',
    summary:
      'Outside research, I enjoy singing and listening to band music. Music gives me energy and balance beyond technical work.',
    category: 'music',
    featured: true,
    image: '/images/hobby/music.jpg',
    href: '/hobby',
  },
];
```

Rules:

* Hobby content should be concise on the homepage.
* Hobby content should not appear before research sections.
* Avoid overly private details.
* Keep the tone warm but not overly casual.

## 13. Social / Contact Link Requirements

File:

```text
src/data/socialLinks.ts
```

Purpose:

Provide clear contact and external profile links.

Required fields:

```ts
export type SocialLink = {
  label: string;
  href: string;
  type: 'email' | 'github' | 'linkedin' | 'scholar' | 'orcid' | 'cv' | 'other';
  priority?: 'primary' | 'secondary';
};
```

Example:

```ts
export const socialLinks = [
  {
    label: 'Email',
    href: 'mailto:8408kjh@naver.com',
    type: 'email',
    priority: 'primary',
  },
  {
    label: 'GitHub',
    href: 'https://github.com/jun-hyuk98',
    type: 'github',
    priority: 'primary',
  },
  {
    label: 'CV',
    href: '/documents/cv.pdf',
    type: 'cv',
    priority: 'primary',
  },
];
```

Rules:

* Only include links that are accurate and public.
* Do not include private phone numbers by default.
* CV should only be linked after reviewing public-safe content.

## 14. Blog / Notes Content Requirements

Folder:

```text
src/content/blog/
```

Purpose:

Support optional long-form writing.

Recommended frontmatter:

```md
---
title: 'Post Title'
description: 'Short description of the post.'
date: '2026-05-28'
tags: ['simulation', 'AI', 'research']
draft: false
---
```

Recommended categories:

* Research notes
* Simulation notes
* AI / optimization notes
* Quantum device notes
* Personal reflections

Rules:

* Blog is optional for the first release.
* Do not create empty blog pages with fake content.
* Draft posts should not be displayed publicly unless intentionally enabled.

## 15. Project Detail Content Requirements

Folder:

```text
src/content/projects/
```

Purpose:

Support deeper case studies when project cards become insufficient.

Recommended frontmatter:

```md
---
title: 'Project Title'
summary: 'Short summary.'
domain: 'Research domain'
methods: ['Method 1', 'Method 2']
tools: ['Tool 1', 'Tool 2']
status: 'ongoing'
featured: true
image: '/images/projects/example.jpg'
---
```

Recommended body structure:

```md
## Problem

## Motivation

## Method

## Tools

## Result or Insight

## My Contribution

## Output
```

Rules:

* Use detail pages only for projects with enough content.
* Do not force every project to have a detail page initially.

## 16. Image Content Requirements

Folder:

```text
public/images/
```

Recommended structure:

```text
public/images/profile/
public/images/research/
public/images/projects/
public/images/hobby/
```

Image requirements:

* Use meaningful images.
* Compress large images before publishing.
* Avoid confidential or unpublished sensitive data.
* Provide alt text in components.

Recommended image types:

* Profile photo
* Research schematic
* Simulation result
* COMSOL field plot
* Qiskit Metal layout screenshot
* Bayesian optimization plot
* Music/hobby image

## 17. Document Content Requirements

Folder:

```text
public/documents/
```

Possible files:

```text
cv.pdf
portfolio.pdf
selected-publication.pdf
```

Rules:

* Documents must be safe for public sharing.
* Do not include private phone numbers or home address unless intentionally public.
* Check unpublished research confidentiality before uploading.

## 18. Homepage Content Requirements

The homepage must include the following minimum content:

```text
Hero identity
Research focus cards
Featured project cards
Publication/output preview
Skill groups
Hobby preview
Contact CTA
```

Recommended content limits:

```text
Research focus cards: 3–4
Featured projects: 3
Publication/output preview: 3–5
Skill groups: 4
Hobby preview: 1
CTA block: 1
```

## 19. Content Quality Rules

### 19.1 Be Specific

Bad:

```text
I worked on simulation and AI optimization.
```

Good:

```text
I built a Gaussian Process Regression surrogate model and Bayesian optimization workflow for small-data semiconductor dry etching optimization.
```

### 19.2 Show Evidence

Where possible, include:

* Method
* Tool
* Result
* Figure
* Manuscript
* Code link
* Presentation
* Report

### 19.3 Avoid Overclaiming

Do not use phrases like:

```text
World-class
Revolutionary
Perfect optimization
Guaranteed result
Expert in all fields
```

Prefer precise, grounded language.

### 19.4 Protect Confidentiality

If content is unpublished, company-sensitive, or lab-sensitive, describe it at a safe abstraction level.

## 20. Content Readiness Checklist

Before implementation, collect or confirm:

* [ ] Preferred public name
* [ ] Hero headline
* [ ] Short bio
* [ ] Research areas
* [ ] 3 featured projects
* [ ] Publication/manuscript list
* [ ] Technical skill groups
* [ ] Contact links
* [ ] CV PDF
* [ ] Profile or hero image
* [ ] Project images
* [ ] Hobby content

## 21. Minimum Viable Content

If not all content is ready, the first version can launch with:

* Hero identity
* 3 research areas
* 3 featured projects
* 1 manuscript/output item
* 4 skill groups
* Email and GitHub link
* 1 hobby preview

Do not delay the first version just because blog posts or detail pages are not ready.

## 22. Future Content Expansion

Future additions may include:

* Full project case studies
* Research notes
* Blog posts
* Korean/English bilingual content
* Image gallery
* Timeline
* Downloadable portfolio PDF
* Publication filtering
* Project category filtering

These should be added only after the core site is stable.

## 23. Acceptance Criteria

This document is complete when it enables a developer or agent to create the website content structure without guessing:

* What data files are needed
* What fields each content type requires
* What belongs on the homepage
* What belongs on subpages
* How research and hobby content should be balanced
* What content must be reviewed before public release

## 24. Next Document

After this document, the next recommended document is:

```text
docs/exec-plans/active/0001-homepage-foundation.md
```

That document should define the first implementation plan for building the Astro homepage foundation.