\# DESIGN.md



\## 1. Design Purpose



This document defines the visual and experience design direction for Kang JunHyuk’s personal research homepage.



The site should present research and technical capability as the primary identity, while also allowing selected personal interests and hobbies to appear naturally. The final design should feel like a research-oriented personal profile rather than a generic portfolio template.



\## 2. Design Goal



The design should communicate the following impression within the first few seconds:



> Kang JunHyuk is a research-oriented engineer who connects materials science, simulation, AI-based optimization, semiconductor processes, and quantum device fabrication.



The visual design should support three goals:



1\. Build technical credibility.

2\. Make research content easy to scan.

3\. Add a controlled personal touch through hobby/life content.



\## 3. Reference Direction



The homepage design will be inspired by a personal-profile style reference site.



The reference direction includes:



\* Calm background

\* Large whitespace

\* Strong hero section

\* Profile-centered composition

\* Minimal navigation

\* Simple section-based storytelling

\* Clean typography

\* Personal but polished atmosphere



However, the final design must not directly copy the reference site. It should reinterpret the mood and structure for a research-engineering portfolio.



\## 4. Design Positioning



The design should sit between the following two extremes:



```text

Too academic / dense / paper-like

&#x20;       ↓

Target: clean research portfolio with personal warmth

&#x20;       ↑

Too casual / decorative / lifestyle-blog-like

```



The site should be professional enough for recruiters, professors, and technical reviewers, while still personal enough to feel like an individual homepage.



\## 5. Visual Keywords



The design should feel:



\* Calm

\* Precise

\* Technical

\* Clean

\* Research-oriented

\* Modern

\* Personal

\* Trustworthy

\* Structured



The design should not feel:



\* Overdecorated

\* Trendy without substance

\* Corporate-template-like

\* Overly playful

\* Visually noisy

\* Too dark or heavy unless a dark theme is intentionally chosen later



\## 6. Color System



\### 6.1 Recommended Primary Palette



The recommended base palette is a blue-gray technical theme.



```css

:root {

&#x20; --color-bg: #f6f8fa;

&#x20; --color-surface: #ffffff;

&#x20; --color-surface-soft: #f1f5f9;

&#x20; --color-text: #111827;

&#x20; --color-text-soft: #374151;

&#x20; --color-muted: #6b7280;

&#x20; --color-border: #e5e7eb;

&#x20; --color-accent: #2563eb;

&#x20; --color-accent-deep: #1e3a8a;

&#x20; --color-accent-soft: #dbeafe;

}

```



\### 6.2 Color Intent



\* `--color-bg`: calm page background

\* `--color-surface`: cards and major content blocks

\* `--color-text`: primary text

\* `--color-muted`: secondary explanations and metadata

\* `--color-accent`: links, highlights, buttons, active navigation

\* `--color-border`: subtle structure without visual heaviness



\### 6.3 Alternative Future Palette



If a stronger quantum/semiconductor identity is desired later, a dark navy variant may be introduced.



```css

:root\[data-theme='dark'] {

&#x20; --color-bg: #0b1120;

&#x20; --color-surface: #111827;

&#x20; --color-text: #f9fafb;

&#x20; --color-muted: #9ca3af;

&#x20; --color-border: #1f2937;

&#x20; --color-accent: #38bdf8;

&#x20; --color-accent-soft: rgba(56, 189, 248, 0.15);

}

```



The first version should use the light blue-gray theme unless the user explicitly chooses a dark theme.



\## 7. Typography



\### 7.1 Font Direction



The site should support both Korean and English cleanly.



Recommended font stack:



```css

font-family:

&#x20; Inter,

&#x20; Pretendard,

&#x20; -apple-system,

&#x20; BlinkMacSystemFont,

&#x20; 'Segoe UI',

&#x20; 'Noto Sans KR',

&#x20; sans-serif;

```



\### 7.2 Typography Principles



\* Use large, confident hero typography.

\* Avoid long paragraphs on the homepage.

\* Use concise section titles.

\* Use smaller metadata text for tools, methods, and project tags.

\* Use readable line-height for technical explanations.



\### 7.3 Suggested Type Scale



```css

\--font-size-xs: 0.78rem;

\--font-size-sm: 0.9rem;

\--font-size-base: 1rem;

\--font-size-md: 1.125rem;

\--font-size-lg: 1.35rem;

\--font-size-xl: 1.75rem;

\--font-size-2xl: 2.4rem;

\--font-size-hero: clamp(2.8rem, 7vw, 5.6rem);

```



\## 8. Layout System



\### 8.1 Page Width



Recommended max width:



```css

\--max-width: 1120px;

\--max-width-wide: 1280px;

\--page-padding: 24px;

```



The homepage should use generous whitespace but should not feel empty.



\### 8.2 Section Spacing



Recommended spacing:



```css

\--section-y-sm: 48px;

\--section-y-md: 80px;

\--section-y-lg: 112px;

```



Homepage sections should feel distinct, with enough breathing room between them.



\### 8.3 Grid System



Use responsive grids:



\* 2-column hero on desktop

\* 1-column hero on mobile

\* 3-column research/project cards on desktop

\* 2-column cards on tablet

\* 1-column cards on mobile



Example:



```css

.card-grid {

&#x20; display: grid;

&#x20; grid-template-columns: repeat(3, minmax(0, 1fr));

&#x20; gap: 20px;

}



@media (max-width: 960px) {

&#x20; .card-grid {

&#x20;   grid-template-columns: repeat(2, minmax(0, 1fr));

&#x20; }

}



@media (max-width: 640px) {

&#x20; .card-grid {

&#x20;   grid-template-columns: 1fr;

&#x20; }

}

```



\## 9. Homepage Design Structure



The homepage should be designed as a guided story.



Recommended order:



```text

Hero

↓

Research Focus

↓

Featured Projects

↓

Selected Outputs / Publications

↓

Technical Skills

↓

Personal Note / Hobby Preview

↓

Contact CTA

```



The homepage should not attempt to show everything. It should provide enough information to create credibility and guide visitors to deeper pages.



\## 10. Hero Section Design



\### 10.1 Role



The hero section is the most important visual and communication area.



It should immediately answer:



\* Who is this person?

\* What does he work on?

\* Why should I continue browsing?



\### 10.2 Recommended Structure



Desktop layout:



```text

Left: Text identity

Right: Vertical profile/research visual

```



Left content:



\* Small eyebrow label

\* Name

\* Research identity headline

\* Short description

\* CTA buttons

\* Quick keywords



Right content:



\* Profile image, research image, or abstract technical visual

\* Vertical composition inspired by the reference site

\* Soft border or card frame



\### 10.3 Hero Tone



The hero should be calm and confident. It should not use exaggerated claims.



Example headline direction:



```text

Research portfolio connecting materials simulation, AI optimization, and device process engineering.

```



\## 11. Navigation Design



\### 11.1 Navigation Items



Initial navigation:



```text

Home

Research

Projects

Publications

Blog

Hobby

Contact

```



If the navigation feels too crowded, Blog and Hobby may be grouped or placed in a secondary area.



\### 11.2 Navigation Style



\* Minimal top navigation

\* Text-based links

\* Subtle active state

\* No heavy borders

\* Sticky navigation is optional, not required initially



\### 11.3 Mobile Navigation



For the first version, a simple wrapped navigation is acceptable.



If the navigation grows, add a mobile menu later.



\## 12. Research Focus Section



\### 12.1 Role



This section summarizes the main technical domains.



Recommended cards:



1\. Computational Materials \& Multiscale Simulation

2\. AI-Assisted Process Optimization

3\. Semiconductor / Quantum Device Fabrication

4\. Scientific Software \& Automation



\### 12.2 Design



Use clean cards with:



\* Short title

\* 2 to 3-line summary

\* Keyword tags

\* Optional small icon or visual marker



The cards should be visually balanced and easy to scan.



\## 13. Project Section Design



\### 13.1 Role



This section should provide evidence of technical capability.



Featured projects should be shown as high-quality cards, not simple bullet lists.



\### 13.2 Project Card Structure



Each project card should include:



\* Project title

\* One-line summary

\* Domain label

\* Method/tool tags

\* Short outcome or insight

\* Link to details if available



\### 13.3 Recommended Featured Projects



Initial featured projects may include:



1\. AI-assisted multiscale optimization of dry electrode PTFE fibrillation

2\. Quantum device layout and CPW resonator simulation

3\. Semiconductor dry etching optimization with Gaussian Process Regression and Bayesian Optimization



\## 14. Publications / Outputs Section Design



\### 14.1 Role



This section should provide formal credibility.



It may include:



\* Published papers

\* Submitted manuscripts

\* Manuscripts in preparation

\* Conference presentations

\* Posters

\* Selected reports

\* GitHub repositories if relevant



\### 14.2 Design



Use a compact list format rather than large cards.



Each item should show:



\* Title

\* Authors

\* Venue or status

\* Year

\* Link if available



\## 15. Technical Skills Section Design



\### 15.1 Role



This section should help recruiters and technical reviewers quickly identify relevant keywords.



\### 15.2 Categories



Recommended categories:



\* Simulation: DFT, MD, FEM, COMSOL, VASP, CHGNet

\* AI/Optimization: GPR, Bayesian Optimization, scikit-learn, Python

\* Quantum Device: Qiskit Metal, CPW resonator, transmon layout, EBL process

\* Software: Python, Git, desktop tooling, data processing



\### 15.3 Design



Use grouped tags or compact columns. Avoid long skill walls.



\## 16. Hobby / Personal Section Design



\### 16.1 Role



The hobby section should make the site personal and memorable.



It should appear after the research-oriented sections so that it does not dilute the primary identity.



\### 16.2 Content Direction



Potential topics:



\* Music

\* Singing

\* Band music

\* Concerts

\* Personal notes



\### 16.3 Design



The hobby section should be visually softer than the research sections.



Recommended style:



\* One horizontal card or small editorial section

\* Warm but restrained copy

\* Optional small image

\* Link to `/hobby`



Example framing:



```text

Outside research, I enjoy music and singing, especially band music. This space collects small notes on the things that keep me curious and energized.

```



\## 17. Contact Section Design



\### 17.1 Role



The contact section should make the next step obvious.



\### 17.2 Recommended Links



\* Email

\* GitHub

\* LinkedIn

\* Google Scholar

\* ORCID

\* CV PDF



\### 17.3 Design



Use a clear call-to-action block near the bottom of the homepage.



Example CTA:



```text

Interested in research collaboration or R\&D opportunities?

```



Buttons:



```text

Contact Me

Download CV

```



\## 18. Image Direction



\### 18.1 Hero Image



The hero image should be visually strong but professional.



Possible image types:



\* Profile photo

\* Lab/process photo

\* Simulation visualization

\* Research-themed abstract visual

\* Clean portrait-style image with technical background



\### 18.2 Project Images



Project images should be meaningful, not decorative.



Examples:



\* FEM simulation result

\* COMSOL field plot

\* Qiskit Metal layout screenshot

\* Bayesian optimization plot

\* Process schematic



\### 18.3 Hobby Images



Hobby images may be warmer and more personal, but should still match the site tone.



\## 19. Component Design Guidelines



\### 19.1 Cards



Cards should use:



```css

background: var(--color-surface);

border: 1px solid var(--color-border);

border-radius: 20px;

padding: 24px;

```



Cards should not have heavy shadows. Use subtle shadows only if needed.



\### 19.2 Buttons



Primary button:



\* Blue background

\* White text

\* Rounded pill or soft radius



Secondary button:



\* Transparent or white background

\* Border

\* Dark text



\### 19.3 Tags



Tags should be compact and readable.



Use tags for:



\* Tools

\* Methods

\* Research domains

\* Project categories



\### 19.4 Section Headers



Each section should have:



\* Small eyebrow label if needed

\* Clear title

\* 1 to 2-line explanation



\## 20. Motion and Interaction



The first version should use minimal motion.



Allowed:



\* Subtle hover state on cards

\* Link underline or color transition

\* Button hover transition



Avoid initially:



\* Heavy scroll animations

\* Complex page transitions

\* Parallax effects

\* Autoplay videos



Motion should support clarity, not distract from content.



\## 21. Responsive Design



The design must work well on:



\* Desktop

\* Laptop

\* Tablet

\* Mobile



Mobile priorities:



1\. Hero text should remain readable.

2\. Navigation should not overflow awkwardly.

3\. Cards should stack cleanly.

4\. CTA buttons should be easy to tap.

5\. Images should not dominate the screen excessively.



\## 22. Accessibility Design



Design rules:



1\. Maintain sufficient color contrast.

2\. Do not use color alone to communicate meaning.

3\. Provide alt text for meaningful images.

4\. Use semantic heading order.

5\. Keep clickable targets large enough.

6\. Ensure focus states are visible.



\## 23. Content Density Rules



The homepage should be concise.



Recommended text density:



\* Hero description: 1 to 2 sentences

\* Research card: 2 to 3 lines

\* Project card: 3 to 5 lines

\* Hobby preview: 2 to 4 lines

\* Contact CTA: 1 to 2 lines



Long explanations should move to detail pages.



\## 24. Design Anti-Patterns



Avoid the following:



\* Copying the reference website pixel-by-pixel

\* Adding too many sections to the homepage

\* Using generic stock icons everywhere

\* Listing every tool without context

\* Making the hobby section too large on the homepage

\* Using dark backgrounds for every section without a clear reason

\* Using academic-paper-style paragraphs in the hero area

\* Overusing gradients and glassmorphism



\## 25. Design Success Criteria



The design is successful if:



\* The homepage feels personal but technically credible.

\* The first screen communicates the user’s research identity.

\* The page visually resembles a polished personal profile, not a template dump.

\* Research projects are easy to scan.

\* Hobby content feels natural and controlled.

\* The site looks good on mobile.

\* The design can be implemented with simple Astro components and CSS.



\## 26. Current Design Decision



The first version will use:



\* Light blue-gray technical color system

\* Large hero section with text + vertical visual

\* Clean card-based research/project sections

\* Compact publication/output list

\* Tag-based skills section

\* Soft personal/hobby preview near the bottom

\* Minimal animation

\* Static-first responsive layout



This direction should remain the default unless the user explicitly chooses a different visual identity.

