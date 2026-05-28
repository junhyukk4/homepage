# RELIABILITY.md

## 1. Document Purpose

This document defines the reliability strategy for Kang JunHyuk’s Astro-based personal research homepage.

The site is designed as a static-first personal research portfolio. Because it does not require a backend server, database, authentication system, or CMS in the first version, the main reliability risks are related to build stability, broken links, missing assets, deployment configuration, public content safety, and responsive rendering.

This document should be used before internal review, soft launch, and public release.

## 2. Reliability Goal

The website should be reliable enough to share with:

* Research collaborators
* Professors
* Recruiters
* Technical reviewers
* R&D engineers
* General visitors

A visitor should not encounter broken pages, missing images, dead links, incorrect CV links, layout failure, or unintentional exposure of private content.

## 3. Reliability Model

The reliability model is based on static-site principles:

```text
Source files
    ↓
Astro build
    ↓
Static output in dist/
    ↓
Deployment platform
    ↓
Public website
```

If the source files are valid and the build succeeds, the site should be stable because there is no runtime backend dependency.

## 4. Reliability Scope

This document covers:

1. Local development reliability
2. Build reliability
3. Route and navigation reliability
4. Asset reliability
5. Content reliability
6. Responsive layout reliability
7. Deployment reliability
8. Post-deployment validation
9. Recovery and rollback strategy

This document does not cover:

* Server uptime management for custom backend services
* Database backup
* User authentication reliability
* Payment or e-commerce reliability
* CMS uptime

These are out of scope because the initial website is static-first.

## 5. Expected Local Path

The project is expected to exist at:

```powershell
C:\Users\kanc\Desktop\homepage
```

All local validation commands should be run from this path.

## 6. Standard Validation Commands

Before considering any implementation complete, run:

```powershell
cd C:\Users\kanc\Desktop\homepage
npm install
npm run build
```

Optional preview commands:

```powershell
npm run dev
```

or

```powershell
npm run preview
```

Expected result:

* `npm install` completes without dependency errors.
* `npm run build` completes successfully.
* `npm run preview` serves the built site locally.
* No critical warnings remain unresolved.

## 7. Reliability Principles

### 7.1 Static-First Reliability

The site should remain statically generated unless a future requirement clearly justifies backend functionality.

Static-first benefits:

* Lower runtime failure risk
* No database dependency
* No authentication failure risk
* Lower security attack surface
* Easier deployment
* Easier rollback

### 7.2 Build Before Share

Never share a new version publicly before running:

```powershell
npm run build
```

A site that only works in development mode is not considered reliable.

### 7.3 Content Must Match Public Intent

The site may include research, project, publication, and hobby content. Before release, confirm that every public item is intentional and safe to publish.

### 7.4 Links Are Product Features

Links to CV, GitHub, email, publications, images, and project details must be treated as part of product quality. Broken links reduce trust.

## 8. Main Reliability Risks

| Risk                                | Impact                      | Mitigation                                              |
| ----------------------------------- | --------------------------- | ------------------------------------------------------- |
| Build failure                       | Site cannot be deployed     | Run `npm run build` after every major change            |
| Broken navigation                   | Visitor cannot browse site  | Check all internal links manually                       |
| Missing images                      | Page looks incomplete       | Validate `public/images/` paths                         |
| Broken CV link                      | Recruiters cannot access CV | Confirm `public/documents/cv.pdf` exists before linking |
| Fake or outdated publication status | Credibility damage          | Verify all publication statuses before release          |
| Mobile layout breakage              | Poor visitor experience     | Test responsive view in browser devtools                |
| Confidential content exposure       | Privacy or research risk    | Review public files and page text before deployment     |
| Deployment misconfiguration         | Site fails after Git push   | Verify deployment settings and production URL           |
| Overuse of dependencies             | Build instability           | Keep dependencies minimal                               |

## 9. Build Reliability

### 9.1 Required Build Command

Run:

```powershell
npm run build
```

Expected output:

* Astro completes static build.
* `dist/` directory is generated.
* No fatal TypeScript, Astro, import, or path errors occur.

### 9.2 Common Build Failure Causes

Possible causes:

1. Incorrect import path
2. Missing component file
3. Missing data file
4. Invalid TypeScript syntax
5. Incorrect Astro frontmatter syntax
6. Incorrect image path
7. Missing dependency
8. Case mismatch in file names

### 9.3 Build Failure Response

If the build fails:

1. Read the first error carefully.
2. Fix the root cause, not only the last visible symptom.
3. Re-run `npm run build`.
4. Do not deploy until the build succeeds.

## 10. Route Reliability

### 10.1 Required Routes

The first version should include:

```text
/
/research
/projects
/publications
/hobby
/contact
```

Optional route:

```text
/blog
```

### 10.2 Route Checklist

Before release, verify:

* [ ] `/` loads.
* [ ] `/research` loads.
* [ ] `/projects` loads.
* [ ] `/publications` loads.
* [ ] `/hobby` loads.
* [ ] `/contact` loads.
* [ ] `/blog` loads if included in navigation.
* [ ] No navigation link points to a missing route.

### 10.3 Placeholder Page Rule

If a page is not fully complete, it may exist as a meaningful placeholder.

Acceptable placeholder:

```text
Detailed project case studies will be added here as the portfolio content is finalized.
```

Unacceptable placeholder:

```text
Lorem ipsum
TBD
TODO
asdf
```

## 11. Navigation Reliability

Navigation should be generated from or aligned with:

```text
src/data/navigation.ts
```

Checklist:

* [ ] Navigation labels are short.
* [ ] Navigation links point to real routes.
* [ ] Research and Projects are prominent.
* [ ] Contact is easy to find.
* [ ] Hobby is available but not more prominent than research pages.
* [ ] Mobile navigation does not overflow awkwardly.

## 12. Asset Reliability

### 12.1 Public Asset Locations

Expected folders:

```text
public/documents/
public/images/profile/
public/images/research/
public/images/projects/
public/images/hobby/
```

### 12.2 Image Path Rule

Files under `public/` are served from the site root.

Example:

```text
public/images/projects/example.jpg
```

Should be referenced as:

```text
/images/projects/example.jpg
```

Not:

```text
/public/images/projects/example.jpg
```

### 12.3 Asset Checklist

Before release:

* [ ] Hero image loads if used.
* [ ] Project images load if used.
* [ ] Hobby images load if used.
* [ ] Favicon loads.
* [ ] CV/document link works if present.
* [ ] Images are not unnecessarily large.
* [ ] Alt text is provided for meaningful images.

## 13. CV and Document Reliability

CV files should be stored in:

```text
public/documents/
```

Recommended path:

```text
public/documents/cv.pdf
```

Public URL:

```text
/documents/cv.pdf
```

Checklist before linking CV:

* [ ] CV file exists.
* [ ] CV opens in browser.
* [ ] CV does not include private home address.
* [ ] CV does not include information that should not be public.
* [ ] CV version is current enough for sharing.
* [ ] File name is stable and simple.

If CV is not ready, do not add a public CV button. Use Contact instead.

## 14. Content Reliability

### 14.1 Research Content

Confirm:

* [ ] Research areas are accurate.
* [ ] Current research is not overstated.
* [ ] Methods and tools reflect real experience.
* [ ] Confidential details are not exposed.

### 14.2 Project Content

Confirm each featured project includes:

* [ ] Problem
* [ ] Method
* [ ] Tools
* [ ] Contribution
* [ ] Result or safe high-level insight

### 14.3 Publication Content

Confirm:

* [ ] Publication statuses are accurate.
* [ ] Submitted work is not labeled as published.
* [ ] Manuscripts in preparation are not overstated.
* [ ] PDF links are only included when sharing is allowed.

### 14.4 Hobby Content

Confirm:

* [ ] Hobby content is intentionally public.
* [ ] Hobby content does not reveal overly private details.
* [ ] Hobby section does not dominate the homepage.

## 15. Responsive Reliability

The website should be checked at the following approximate viewport widths:

```text
Desktop: 1440px
Laptop: 1280px
Tablet: 768px
Mobile: 390px
Small mobile: 360px
```

Checklist:

* [ ] Hero layout works on desktop.
* [ ] Hero stacks cleanly on mobile.
* [ ] Navigation does not overflow.
* [ ] Cards stack correctly.
* [ ] Text remains readable.
* [ ] CTA buttons are tappable.
* [ ] Images do not dominate or break layout.
* [ ] No horizontal scrolling occurs.

## 16. Browser Reliability

Check the site in at least:

* Chrome
* Edge

Optional:

* Safari if available
* Firefox if available

Checklist:

* [ ] Layout appears consistent.
* [ ] Fonts render acceptably.
* [ ] Buttons and links work.
* [ ] Images load.
* [ ] No browser-specific visual issue is obvious.

## 17. Accessibility Reliability

Accessibility basics should be verified before release.

Checklist:

* [ ] Heading order is logical.
* [ ] Links have descriptive text.
* [ ] Buttons are used only for actions.
* [ ] Images have alt text where needed.
* [ ] Decorative images are handled appropriately.
* [ ] Keyboard focus is visible.
* [ ] Color contrast is sufficient.
* [ ] Page can be navigated with keyboard.

## 18. SEO and Metadata Reliability

Each major page should include:

* Title
* Description
* Correct language attribute
* Favicon
* Open Graph metadata if available

Checklist:

* [ ] Homepage title is clear.
* [ ] Homepage description explains research identity.
* [ ] Subpage titles are unique.
* [ ] No page uses a generic title such as `Astro` or `Untitled`.
* [ ] Metadata does not include exaggerated claims.

## 19. Deployment Reliability

Recommended deployment platforms:

1. Vercel
2. Netlify
3. GitHub Pages

### 19.1 Deployment Workflow

Recommended flow:

```text
Local edit
    ↓
npm run build
    ↓
git add .
    ↓
git commit
    ↓
git push
    ↓
Deployment platform builds site
    ↓
Production URL check
```

### 19.2 Deployment Checklist

Before deployment:

* [ ] Git repository is initialized.
* [ ] `node_modules/` is not committed.
* [ ] `dist/` is not committed unless required by selected deployment method.
* [ ] `.env` files are not committed.
* [ ] `package.json` scripts are correct.
* [ ] Build command is set to `npm run build`.
* [ ] Output directory is set to `dist` if the platform asks.

After deployment:

* [ ] Production URL loads.
* [ ] Navigation works on production URL.
* [ ] Images load on production URL.
* [ ] CV/document links work on production URL.
* [ ] Mobile view works.
* [ ] Contact links work.

## 20. Git Reliability

Use Git as the source of truth.

Recommended commands:

```powershell
git status
git add .
git commit -m "Implement homepage foundation"
git push
```

Rules:

* Commit working states.
* Avoid committing broken builds unless intentionally using a work-in-progress branch.
* Use clear commit messages.
* Do not commit secrets, private documents, or large unnecessary files.

## 21. Rollback Strategy

If deployment breaks:

1. Identify the last working commit.
2. Revert the problematic commit or redeploy the previous successful deployment.
3. Confirm production URL works again.
4. Fix the issue locally.
5. Run `npm run build` before redeploying.

For Vercel or Netlify, previous deployments can usually be restored from the dashboard.

For GitHub Pages, rollback usually means reverting to a previous commit and pushing again.

## 22. Monitoring Strategy

For the first version, no complex monitoring is required.

Manual checks are sufficient:

* Check production site after deployment.
* Recheck after major content updates.
* Recheck after changing links, CV, images, or routes.

Optional future monitoring:

* Privacy-conscious analytics
* Broken link checker
* Lighthouse audit
* GitHub Actions build check

Do not add analytics until the user explicitly wants it.

## 23. Dependency Reliability

Initial dependency policy:

* Keep dependencies minimal.
* Use Astro as the main framework.
* Avoid heavy UI frameworks unless justified.
* Avoid animation libraries unless needed.

Checklist:

* [ ] `package.json` only includes needed dependencies.
* [ ] No unused UI libraries are installed.
* [ ] No duplicate framework stack is added.
* [ ] Lockfile is committed if generated.

## 24. Environment Reliability

Recommended environment:

* Node.js LTS version
* npm
* Git

Before debugging build issues, check:

```powershell
node -v
npm -v
git --version
```

If dependency errors occur, try:

```powershell
rm -r node_modules
rm package-lock.json
npm install
npm run build
```

On Windows PowerShell, use:

```powershell
Remove-Item -Recurse -Force node_modules
Remove-Item -Force package-lock.json
npm install
npm run build
```

Use this cleanup only when needed.

## 25. Release Reliability Gate

The site is ready for public release only if:

* [ ] `npm run build` succeeds.
* [ ] Production deployment succeeds.
* [ ] Main routes work.
* [ ] Navigation works.
* [ ] Images load.
* [ ] CV/document links work if present.
* [ ] Contact links work.
* [ ] Mobile layout is acceptable.
* [ ] No private or confidential content is exposed.
* [ ] Publication statuses are accurate.
* [ ] Quality score is at least 85 according to `QUALITY_SCORE.md`.

## 26. Internal Review Reliability Gate

The site can be shared for internal review if:

* [ ] `npm run build` succeeds.
* [ ] Homepage exists.
* [ ] Main navigation works.
* [ ] Placeholder content is honest and clearly temporary.
* [ ] No sensitive content is exposed.
* [ ] Quality score is at least 60 according to `QUALITY_SCORE.md`.

## 27. Common Reliability Problems and Fixes

### 27.1 Image Not Loading

Check:

* Is the image inside `public/images/`?
* Is the path written without `/public`?
* Does the filename match exactly, including capitalization?

### 27.2 CV Link Not Working

Check:

* Is the file inside `public/documents/`?
* Is the link `/documents/cv.pdf`?
* Does the file name match exactly?

### 27.3 Route 404

Check:

* Does the file exist under `src/pages/`?
* Is the navigation link correct?
* Is there a trailing slash or case issue?

### 27.4 Build Fails After Adding Data

Check:

* Are strings properly quoted?
* Are arrays closed correctly?
* Are imports correct?
* Are TypeScript object fields valid?

### 27.5 Mobile Layout Breaks

Check:

* Are grids converted to one column on small screens?
* Are long words or URLs overflowing?
* Is the hero image too large?
* Are buttons wrapping correctly?

## 28. Post-Deployment Manual Test Script

After deploying, manually check:

```text
1. Open production URL.
2. Confirm hero section appears correctly.
3. Click Research.
4. Click Projects.
5. Click Publications.
6. Click Hobby.
7. Click Contact.
8. Return Home.
9. Test email/contact link.
10. Test CV link if present.
11. Open site in mobile viewport.
12. Check for missing images.
13. Check for obvious typos or fake placeholder text.
```

## 29. Reliability Definition of Done

A reliability review is complete when:

* The build succeeds.
* All major routes load.
* All navigation links work.
* Public assets load.
* Contact links are correct.
* Sensitive content is not exposed.
* Mobile layout is acceptable.
* Quality score is updated.

## 30. Next Document

After `RELIABILITY.md`, the next recommended document is:

```text
SECURITY.md
```

That document should define privacy, public content safety, secret handling, dependency safety, and static-site security rules.