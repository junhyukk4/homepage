# Kang JunHyuk Personal Research Homepage

Astro-based personal research homepage for Kang JunHyuk.

This website is designed as a research-centered personal portfolio that introduces current and past research, technical projects, selected outputs, and a small amount of personal/hobby content.

The site is built with a harness-engineering workflow so that product direction, architecture, design, frontend implementation, reliability, security, and execution plans remain documented and aligned.

## 1. Project Purpose

The purpose of this homepage is to present:

* Research identity
* Current and past research topics
* Featured research and engineering projects
* Publications, manuscripts, and selected outputs
* Technical skills and tools
* Contact information
* Selected hobbies and personal interests

The main identity of the site is research and engineering. Hobby content is included only as a secondary layer to make the homepage more personal and authentic.

## 2. Tech Stack

Recommended stack:

```text
Framework: Astro
Language: TypeScript where useful
Styling: CSS variables + Astro component-scoped CSS
Content: TypeScript data files, Markdown, or MDX
Deployment: Vercel, Netlify, or GitHub Pages
Version control: GitHub
```

The first version should remain static-first.

Do not add backend features unless there is a clear future requirement.

## 3. Local Project Path

Expected local working directory:

```powershell
C:\Users\kanc\Desktop\homepage
```

Run commands from this directory.

## 4. Getting Started

Open PowerShell and move to the project folder:

```powershell
cd C:\Users\kanc\Desktop\homepage
```

Install dependencies:

```powershell
npm install
```

Start local development server:

```powershell
npm run dev
```

Astro will show a local URL, usually similar to:

```text
http://localhost:4321
```

Open that URL in a browser to preview the site.

## 5. Build

Before deployment or major review, run:

```powershell
npm run build
```

Expected result:

* Astro builds successfully.
* Static output is generated in `dist/`.
* No fatal errors remain.

Preview the production build locally:

```powershell
npm run preview
```

## 6. Recommended Scripts

The project should include these scripts in `package.json`:

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  }
}
```

## 7. Project Structure

Recommended structure:

```text
homepage/
├── AGENTS.md
├── ARCHITECTURE.md
├── DESIGN.md
├── FRONTEND.md
├── PLANS.md
├── PRODUCT_SENSE.md
├── QUALITY_SCORE.md
├── RELIABILITY.md
├── SECURITY.md
├── README.md
├── package.json
├── astro.config.mjs
├── tsconfig.json
├── public/
│   ├── documents/
│   ├── images/
│   │   ├── profile/
│   │   ├── research/
│   │   ├── projects/
│   │   └── hobby/
│   └── favicon.svg
├── src/
│   ├── components/
│   ├── data/
│   ├── layouts/
│   ├── pages/
│   └── styles/
└── docs/
    ├── design-docs/
    ├── exec-plans/
    │   ├── active/
    │   ├── completed/
    │   └── tech-debt-tracker.md
    ├── generated/
    ├── product-specs/
    └── references/
```

## 8. Important Harness Documents

The project is guided by these documents:

| Document                                               | Purpose                                                                                      |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `AGENTS.md`                                            | Top-level operating rules for Codex/LLM agents and developers                                |
| `PRODUCT_SENSE.md`                                     | Product purpose, audience, positioning, and success criteria                                 |
| `ARCHITECTURE.md`                                      | Technical architecture and static-first Astro structure                                      |
| `DESIGN.md`                                            | Visual design direction, color system, typography, layout rules                              |
| `FRONTEND.md`                                          | Astro pages, components, data files, styling, and frontend implementation rules              |
| `PLANS.md`                                             | Roadmap and phase-based implementation strategy                                              |
| `QUALITY_SCORE.md`                                     | 100-point quality score and release readiness criteria                                       |
| `RELIABILITY.md`                                       | Build, link, asset, deployment, and operational validation rules                             |
| `SECURITY.md`                                          | Privacy, public content safety, secrets, and dependency security rules                       |
| `docs/design-docs/information-architecture.md`         | Site map, navigation, section hierarchy, visitor journeys                                    |
| `docs/product-specs/portfolio-content-requirements.md` | Required content fields for research, projects, publications, skills, hobbies, contact links |
| `docs/exec-plans/active/0001-homepage-foundation.md`   | First implementation plan for homepage foundation                                            |
| `docs/exec-plans/tech-debt-tracker.md`                 | Tracks postponed work, known issues, and future improvements                                 |

## 9. First Implementation Plan

The first implementation should follow:

```text
docs/exec-plans/active/0001-homepage-foundation.md
```

Codex prompt:

```text
Implement the Astro homepage foundation according to docs/exec-plans/active/0001-homepage-foundation.md. Follow AGENTS.md, ARCHITECTURE.md, DESIGN.md, FRONTEND.md, docs/design-docs/information-architecture.md, and docs/product-specs/portfolio-content-requirements.md. Keep the site static-first, use structured data files under src/data, build reusable Astro components, and avoid backend dependencies. After implementation, run npm run build and report any errors.
```

## 10. Initial Routes

The first version should include:

```text
/
/research
/projects
/publications
/hobby
/contact
/blog
```

The `/blog` page may remain a meaningful placeholder until real posts exist.

## 11. Homepage Sections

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

Research content should dominate the homepage. Hobby content should appear later and remain secondary.

## 12. Content Data Files

Structured content should be stored in:

```text
src/data/site.ts
src/data/navigation.ts
src/data/hero.ts
src/data/researchAreas.ts
src/data/projects.ts
src/data/publications.ts
src/data/skills.ts
src/data/hobbies.ts
src/data/socialLinks.ts
```

This makes it easier to update content without editing many components.

## 13. Public Assets

Public files are stored in:

```text
public/
```

Recommended folders:

```text
public/documents/
public/images/profile/
public/images/research/
public/images/projects/
public/images/hobby/
```

Important rule:

Files in `public/` are publicly accessible. Do not place private or confidential files there.

Example path rule:

```text
public/images/projects/example.jpg
```

Should be referenced in code as:

```text
/images/projects/example.jpg
```

Not:

```text
/public/images/projects/example.jpg
```

## 14. CV Handling

If a CV is added, the recommended path is:

```text
public/documents/cv.pdf
```

Public link:

```text
/documents/cv.pdf
```

Before adding a CV link, check that the CV does not include:

* Private home address
* Private phone number unless intentionally public
* Confidential research information
* Company-sensitive information
* Outdated or inaccurate content

If the CV is not reviewed yet, do not add a public CV button.

## 15. Security Rules

Do not commit:

```text
.env
.env.*
node_modules/
dist/
.astro/
private-documents/
raw-data/
confidential/
```

Do not publish:

* Private address
* Private phone number unless intentionally public
* Confidential research data
* Unpublished sensitive figures
* Company-sensitive process data
* API keys or tokens

Review `SECURITY.md` before deployment.

## 16. Reliability Check

Before internal review or deployment, run:

```powershell
npm run build
```

Then check:

* Homepage loads
* Main navigation works
* Images load
* CV/document links work if present
* Contact links work
* Mobile layout works
* No fake or sensitive content appears

See `RELIABILITY.md` for the full checklist.

## 17. Quality Gate

Use `QUALITY_SCORE.md` to evaluate readiness.

Public release requires:

```text
Quality score >= 85
npm run build succeeds
No sensitive information exposed
Publication statuses accurate
At least 3 featured projects
At least 1 publication/output item
Mobile layout acceptable
Contact links correct
```

## 18. Git Workflow

Recommended workflow:

```powershell
git status
git add .
git status
git commit -m "docs: add homepage harness documentation"
git push
```

Recommended commit message patterns:

```text
docs: add homepage foundation plan
feat: implement homepage foundation
content: refine research project data
design: refine hero and card layout
fix: correct navigation links
chore: update deployment config
```

Avoid vague commit messages such as:

```text
update
fix
final
new
```

## 19. Deployment

Recommended deployment platforms:

```text
1. Vercel
2. Netlify
3. GitHub Pages
```

Typical deployment settings:

```text
Build command: npm run build
Output directory: dist
```

Before deployment:

```powershell
npm run build
git status
```

After deployment:

* Check production URL
* Check navigation
* Check images
* Check CV/document links if present
* Check contact links
* Check mobile view

## 20. Development Roadmap

Current roadmap:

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

See `PLANS.md` for details.

## 21. Current Next Step

The next recommended action is:

```text
Implement docs/exec-plans/active/0001-homepage-foundation.md
```

After implementation:

```powershell
cd C:\Users\kanc\Desktop\homepage
npm run build
```

Then update:

```text
docs/exec-plans/tech-debt-tracker.md
QUALITY_SCORE.md
```

## 22. Project Status

Current status:

```text
Harness documentation foundation in progress.
Homepage foundation implementation pending.
```

## 23. License

License has not been selected yet.

If this repository becomes public, choose a license intentionally.

Recommended options:

* MIT License for open-source code
* No license if the repository is public but reuse is not explicitly allowed

## 24. Maintainer

Kang JunHyuk

Public contact should be defined in:

```text
src/data/site.ts
src/data/socialLinks.ts
```

Do not add private contact details unless intentionally public.