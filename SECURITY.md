# SECURITY.md

## 1. Document Purpose

This document defines the security and privacy rules for Kang JunHyuk’s Astro-based personal research homepage.

The website is designed as a static-first personal research portfolio. Because the first version does not use a backend server, database, login system, payment system, or CMS, the main security concerns are:

1. Public exposure of private personal information
2. Public exposure of confidential or unpublished research content
3. Accidental commit of secrets or private files
4. Unsafe third-party scripts or dependencies
5. Broken deployment configuration
6. Incorrect handling of downloadable documents such as CV files

This document should be used before committing, deploying, or publicly sharing the website.

## 2. Security Model

The initial website security model is:

```text
Static Astro site
    ↓
No backend server
    ↓
No database
    ↓
No user login
    ↓
No form submission backend
    ↓
Low runtime attack surface
```

The site should remain static-first unless a future requirement clearly justifies server-side functionality.

## 3. Security Goals

The website should:

* Be safe to share publicly
* Avoid exposing private personal information
* Avoid exposing confidential research or company-sensitive data
* Avoid leaking API keys or environment variables
* Avoid unnecessary third-party tracking or scripts
* Avoid unnecessary backend functionality
* Keep dependencies minimal and understandable
* Make public contact and CV information intentional, not accidental

## 4. Security Non-Goals

The initial version does not need:

* User authentication security
* Database access control
* Payment security
* Admin dashboard protection
* Server-side input validation
* User account management
* Password reset flows

These are out of scope because the site should not include these features initially.

## 5. Public Information Policy

Only intentionally public information should be added to the website.

Allowed public information may include:

* Public name
* Public email address
* Research areas
* Public project descriptions
* Public-safe CV
* Public GitHub link
* Public LinkedIn link
* Public Google Scholar or ORCID link
* Public presentations, publications, or manuscripts if sharing is allowed
* Selected hobbies and personal interests

Do not publish by default:

* Home address
* Private phone number
* Resident registration number or equivalent private ID
* Private family information
* Internal company information
* Confidential lab data
* Unpublished sensitive research figures
* Proprietary process conditions
* Raw experimental data not cleared for public release
* Private messages, emails, or documents

## 6. Personal Privacy Rules

### 6.1 Contact Information

Preferred public contact format:

```text
Email
GitHub
LinkedIn
Google Scholar
ORCID
CV PDF if reviewed
```

Do not include a private phone number unless the user explicitly wants it public.

Do not include a home address.

### 6.2 CV Privacy

Before uploading a CV to:

```text
public/documents/cv.pdf
```

Check that it does not include:

* Home address
* Private phone number unless intentionally public
* Sensitive personal information
* Confidential company/lab details
* Unpublished data that should not be public

Recommended CV public path:

```text
/documents/cv.pdf
```

If the CV is not reviewed, do not link it publicly.

### 6.3 Hobby Content Privacy

Hobby content should be intentionally public and low-risk.

Allowed examples:

* Music interests
* Singing
* Concert memories
* Favorite genres or artists
* Light personal reflections

Avoid:

* Overly private life details
* Sensitive personal information
* Private photos of other people without permission
* Location-specific personal routines

## 7. Research Content Safety

The homepage will introduce research and engineering work. This creates a risk of exposing information that should not be public.

### 7.1 Safe Research Content

Generally safe content:

* Published paper information
* Public manuscript title if allowed
* High-level research overview
* Publicly shown figures
* General methodology descriptions
* Tools used, such as DFT, MD, FEM, COMSOL, Python, GPR, Bayesian optimization
* Non-confidential project summaries

### 7.2 Sensitive Research Content

Review carefully before publishing:

* Unpublished manuscript figures
* Raw simulation results
* Raw experimental results
* Exact process recipes
* Detailed fabrication parameters
* Company-specific process data
* Lab-internal datasets
* Proprietary device layouts
* Confidential measurement results

### 7.3 Safe Abstraction Rule

If content may be sensitive, describe it at a higher level.

Example safe description:

```text
Built a small-data Bayesian optimization workflow for semiconductor dry etching process optimization.
```

Riskier description:

```text
Exact process condition table, tool recipe, and internal measurement data.
```

When uncertain, use the safer high-level version first.

## 8. Publication Status Safety

Publication and manuscript status must be accurate.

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

Rules:

* Do not label submitted work as published.
* Do not claim journal acceptance unless confirmed.
* Do not link PDF files if public sharing is not allowed.
* Do not upload copyrighted full-text PDFs unless sharing rights are clear.
* For manuscripts under review, use cautious wording.

Preferred wording for uncertain status:

```text
Manuscript in preparation
Submitted manuscript
Selected research output
```

## 9. Secrets Management

Never commit secrets to the repository.

Do not commit:

* `.env`
* `.env.local`
* API keys
* access tokens
* private SSH keys
* service account files
* deployment tokens
* analytics secrets
* credentials

The `.gitignore` should include:

```text
.env
.env.*
node_modules/
dist/
.astro/
.DS_Store
```

If a secret is accidentally committed:

1. Revoke or rotate the secret immediately.
2. Remove it from the repository.
3. Rewrite Git history only if necessary.
4. Confirm the exposed secret no longer works.

## 10. Environment Variables

The first version should not require environment variables.

If future features require environment variables, document:

* Variable name
* Purpose
* Whether it is public or private
* Where it is configured
* Whether it is required for build or runtime

Astro public environment variables should be treated carefully. Anything exposed to the browser is public.

## 11. Dependency Security

### 11.1 Minimal Dependency Rule

Keep dependencies minimal.

Initial dependencies should be limited to:

* Astro
* TypeScript if needed
* Small supporting packages only when justified

Avoid adding:

* Heavy UI frameworks without need
* Unmaintained packages
* Random animation libraries
* Packages that require unnecessary runtime scripts
* Packages that inject tracking

### 11.2 Dependency Review

Before adding a dependency, ask:

1. Is this required?
2. Can the feature be implemented with Astro and CSS?
3. Is the package maintained?
4. Does it increase client-side JavaScript significantly?
5. Does it introduce security or privacy risk?

### 11.3 Dependency Audit

Optional checks:

```powershell
npm audit
npm outdated
```

Do not blindly upgrade everything without checking compatibility.

## 12. Third-Party Script Policy

Avoid third-party scripts unless necessary.

Examples requiring review:

* Analytics scripts
* Chat widgets
* External embeds
* Social media widgets
* Tracking pixels
* CDN-hosted scripts
* Comment systems

If adding third-party scripts, document:

* What the script does
* What data it collects
* Why it is necessary
* Whether it affects privacy
* Whether it affects performance

For the first version, do not add analytics unless explicitly requested.

## 13. Contact Form Policy

Do not implement a contact form in the first version.

Use direct contact links instead:

```text
mailto:email@example.com
GitHub
LinkedIn
Google Scholar
ORCID
```

Reason:

A contact form requires additional security considerations:

* Spam protection
* Input validation
* Abuse handling
* Backend or serverless function
* Email delivery configuration
* Privacy notice

A static personal site does not need this initially.

## 14. Static Asset Security

Files under `public/` are publicly accessible.

This means any file placed under these folders can be downloaded by visitors:

```text
public/documents/
public/images/
```

Before placing files in `public/`, confirm they are safe for public access.

Do not place in `public/`:

* Private documents
* Internal reports
* Raw datasets
* Confidential images
* Non-public manuscripts unless sharing is allowed
* Personal ID scans
* Private photos

## 15. Image Security and Privacy

Before publishing images, check:

* Does the image contain private people who did not consent?
* Does it reveal confidential lab equipment settings?
* Does it reveal process conditions or internal data?
* Does it include location metadata or private information?
* Is the image safe to associate with the public portfolio?

Recommended image types:

* Profile image intentionally chosen for public use
* Public-safe schematic images
* Public-safe simulation visualizations
* Public-safe project thumbnails
* General hobby images

## 16. Git Security

### 16.1 Files That Should Not Be Committed

Do not commit:

```text
node_modules/
dist/
.astro/
.env
.env.*
private-documents/
raw-data/
confidential/
```

### 16.2 Commit Review

Before committing, run:

```powershell
git status
```

Check that only intended files are staged.

Recommended commit command:

```powershell
git add .
git status
git commit -m "Implement homepage foundation"
```

Do not use `git add .` blindly if private files were recently added to the project folder.

## 17. Deployment Security

Recommended platforms:

* Vercel
* Netlify
* GitHub Pages

Deployment settings should not expose secrets.

Checklist:

* [ ] Build command is `npm run build`.
* [ ] Output directory is `dist`.
* [ ] No secret environment variables are configured unless required.
* [ ] Production site does not expose unintended files.
* [ ] Custom domain, if used, points only to the intended deployment.

## 18. Domain and HTTPS Security

Use HTTPS for the public site.

Most platforms such as Vercel, Netlify, and GitHub Pages provide HTTPS automatically.

If using a custom domain:

* Confirm DNS records are correct.
* Confirm HTTPS certificate is active.
* Confirm both root and `www` behavior if configured.
* Avoid leaving old unused deployments publicly linked if they contain outdated content.

## 19. Content Review Before Public Release

Before public release, review:

```text
Homepage
Research page
Projects page
Publications page
Hobby page
Contact page
CV file
Images
External links
```

Checklist:

* [ ] No private address appears.
* [ ] No private phone number appears unless intentional.
* [ ] No confidential research data appears.
* [ ] No company-sensitive process information appears.
* [ ] No fake or exaggerated claims appear.
* [ ] Publication statuses are accurate.
* [ ] CV file is public-safe.
* [ ] Images are public-safe.
* [ ] Contact links are intentional.

## 20. Security Review for New Features

Before adding a new feature, classify it:

### Low Risk

Usually acceptable:

* Static page
* Static project card
* Static image
* Static CV link
* Static blog post

### Medium Risk

Requires review:

* External embeds
* Analytics
* External scripts
* Downloadable PDFs
* Public project figures
* Blog posts about unpublished work

### High Risk

Avoid unless necessary:

* Contact form
* Login system
* CMS
* Database
* User comments
* File uploads
* Serverless functions
* Payment or donation flows

## 21. Accessibility and Security Overlap

Some security/privacy decisions affect accessibility.

For example:

* Email obfuscation may reduce usability.
* External links should be clear and not misleading.
* Download links should identify file type.
* Contact paths should be understandable.

Prefer clear and honest links over confusing anti-scraping tricks.

## 22. Privacy-Conscious Analytics Policy

Analytics are not required for the first version.

If analytics are added later, prefer privacy-conscious options and document:

* Tool name
* Data collected
* Purpose
* Whether cookies are used
* Whether visitors can opt out

Do not add tracking scripts without user approval.

## 23. Security Checklist Before Commit

Before committing changes:

* [ ] `git status` reviewed.
* [ ] No `.env` or secrets staged.
* [ ] No private documents staged.
* [ ] No confidential images staged.
* [ ] No raw research data staged.
* [ ] No unnecessary build artifacts staged.
* [ ] New dependencies are justified.
* [ ] Public content is intentional.

## 24. Security Checklist Before Deployment

Before deployment:

* [ ] `npm run build` succeeds.
* [ ] Public pages reviewed.
* [ ] CV reviewed if linked.
* [ ] Images reviewed.
* [ ] Publication status checked.
* [ ] Contact information checked.
* [ ] No private files in `public/`.
* [ ] No secrets in repository.
* [ ] External links checked.

## 25. Security Checklist After Deployment

After deployment:

* [ ] Production URL loads over HTTPS.
* [ ] Public pages display intended content only.
* [ ] CV link works if present.
* [ ] Image files are intended for public viewing.
* [ ] No directory or unintended file exposure is visible.
* [ ] Contact links behave correctly.
* [ ] Old deployments do not expose outdated sensitive content.

## 26. Incident Response

If private or sensitive content is accidentally published:

1. Remove the content from the source files.
2. Commit and redeploy immediately.
3. If the file was public, assume it may have been downloaded.
4. If a secret was exposed, revoke or rotate it immediately.
5. Check deployment history and remove old deployments if possible.
6. Review Git history if the content was committed.
7. Add the file pattern to `.gitignore` if needed.

## 27. Security Definition of Done

A security review is complete when:

* The site contains no unintended private information.
* The site contains no unintended confidential research information.
* No secrets are committed.
* Public assets are reviewed.
* CV and documents are public-safe.
* External scripts are absent or justified.
* Dependencies are minimal.
* Deployment uses HTTPS.

## 28. Related Documents

* `AGENTS.md`
* `ARCHITECTURE.md`
* `PRODUCT_SENSE.md`
* `FRONTEND.md`
* `RELIABILITY.md`
* `QUALITY_SCORE.md`
* `docs/product-specs/portfolio-content-requirements.md`
* `docs/exec-plans/active/0001-homepage-foundation.md`

## 29. Next Recommended Document

After `SECURITY.md`, the next recommended document is:

```text
PLANS.md
```

That document should summarize the project roadmap, implementation phases, and next execution plans.