\# AGENTS.md



\## 1. Project Identity



This repository is a harness-engineered Astro website for Kang JunHyuk’s personal research homepage.



The website is not a generic personal blog, company website, or simple resume page. Its primary role is to present Kang JunHyuk’s current and past research activities in a clear, credible, and structured way. A secondary role is to show selected personal interests and hobbies so that the site feels human and personal without weakening its technical credibility.



\## 2. Primary Goal



Build a personal homepage that communicates:



1\. Who Kang JunHyuk is as a researcher and engineer.

2\. What research topics he has worked on or is currently working on.

3\. What methods, tools, and technical competencies he uses.

4\. What outputs support his credibility, such as manuscripts, projects, simulations, figures, code, presentations, or experimental work.

5\. What personal interests or hobbies help present him as a well-rounded individual.



The homepage should work as a research portfolio, personal profile, and lightweight personal archive.



\## 3. Target Audience



The website should be understandable and useful to the following audiences:



\* Research collaborators

\* Professors and academic reviewers

\* Company recruiters and HR reviewers

\* R\&D engineers and technical interviewers

\* Lab members or colleagues

\* Visitors who want to understand Kang JunHyuk’s research identity quickly



The site should reduce evaluation friction. A first-time visitor should understand the user’s technical direction within one minute.



\## 4. Product Direction



The website should combine two identities:



\### 4.1 Research Portfolio



This is the main identity of the site. The homepage should emphasize research topics, technical methods, and concrete outputs.



Representative research themes may include:



\* Computational materials science

\* DFT, MD, FEM, and multiscale simulation

\* AI-assisted process optimization

\* Bayesian optimization and Gaussian Process Regression

\* Battery dry electrode fabrication and PTFE fibrillation

\* Semiconductor process optimization

\* Quantum device fabrication

\* Qiskit Metal and COMSOL-based microwave/device simulation



\### 4.2 Personal Profile



This is the secondary identity of the site. Personal interests should be included carefully and should not dominate the homepage.



Potential personal sections may include:



\* Music or band-related hobbies

\* Singing

\* Favorite artists or concerts

\* Light personal notes

\* Selected blog posts or essays



Personal content should make the site warmer and more memorable, but research content must remain the central axis.



\## 5. Design Direction



The site should be inspired by the referenced personal-profile design layout: calm background, large whitespace, strong hero visual, simple navigation, and concise section blocks.



However, the final design must not copy the reference site directly. It should reinterpret the layout for a research-engineering portfolio.



Preferred visual direction:



\* Clean and modern

\* Research-oriented

\* Calm and professional

\* Minimal but not empty

\* Strong typography hierarchy

\* Technical credibility with a personal touch



Recommended color direction:



\* Background: soft blue-gray or neutral light tone

\* Surface: white or near-white

\* Text: dark navy/gray

\* Accent: restrained technical blue

\* Borders: light gray



Avoid:



\* Excessively decorative animations

\* Overly playful colors

\* Dense academic text on the first screen

\* Generic template-like portfolio sections

\* Unverified or exaggerated claims



\## 6. Technical Stack



The project should be built as a static-first Astro website.



Recommended stack:



\* Framework: Astro

\* Language: TypeScript where useful

\* Styling: CSS variables and component-scoped styles

\* Content: Markdown, MDX, or structured TypeScript data

\* Deployment: GitHub Pages, Vercel, or Netlify

\* Version control: GitHub



The site should remain static unless there is a strong reason to add backend functionality.



Do not introduce:



\* PHP-based CMS

\* Database dependency

\* Login system

\* Server-side comment system

\* Heavy JavaScript framework dependency without justification



\## 7. Repository Operating Principles



Every agent or developer working on this repository must follow these principles:



1\. Document the intent before implementing large changes.

2\. Keep architecture, design, product, and implementation documents aligned.

3\. Prefer small, reviewable changes.

4\. Preserve static-first deployability.

5\. Avoid unnecessary dependencies.

6\. Treat content quality as part of engineering quality.

7\. Optimize for clarity, maintainability, and credibility.

8\. Do not add placeholder claims that sound impressive but are not grounded in the user’s actual experience.

9\. Keep Korean and English content consistent if the site becomes bilingual.

10\. Prioritize the homepage experience because most visitors will judge the site from the first screen.



\## 8. Content Principles



All research content should follow a consistent evidence-based structure.



Recommended project structure:



1\. Problem

2\. Motivation

3\. Method

4\. Tools

5\. Result

6\. User contribution

7\. Output or evidence



Avoid project descriptions that only list technologies. Each project should explain what problem was solved and why the work matters.



Example project categories:



\* Research Project

\* Simulation Project

\* Process Optimization Project

\* Quantum Device Project

\* Software/Automation Project

\* Personal/Hobby Post



\## 9. Page Structure Guidance



Recommended initial routes:



```text

/

/research

/projects

/publications

/blog

/hobby

/contact

```



Optional future routes:



```text

/cv

/notes

/gallery

/projects/\\\[slug]

/blog/\\\[slug]

```



The homepage should not expose every detail. It should act as a high-quality overview and guide visitors to deeper pages.



\## 10. Recommended Homepage Sections



The homepage should initially contain:



1\. Hero section



&#x20;  \* Name

&#x20;  \* Research identity statement

&#x20;  \* Short one-line value proposition

&#x20;  \* Primary CTA: View Research or View Projects

&#x20;  \* Secondary CTA: Download CV or Contact



2\. Research focus section



&#x20;  \* 3 to 4 major research domains



3\. Featured projects section



&#x20;  \* 3 representative projects



4\. Publications or outputs section



&#x20;  \* Manuscripts, papers, presentations, or selected outputs



5\. Personal note or hobby section



&#x20;  \* Light personal section that does not disrupt the technical tone



6\. Contact section



&#x20;  \* Email, GitHub, LinkedIn, Google Scholar, or other links



\## 11. File and Folder Expectations



Recommended project structure:



```text

src/

├── components/

├── layouts/

├── pages/

├── content/

├── data/

└── styles/



public/

├── images/

├── documents/

└── favicon.svg



docs/

├── design-docs/

├── exec-plans/

├── generated/

├── product-specs/

└── references/

```



Use `src/data/` for structured portfolio data such as projects, publications, skills, and social links.



Use `src/content/` for long-form content such as blog posts, research notes, or project case studies.



Use `public/documents/` for downloadable files such as CV PDF.



Use `public/images/` for profile images, research figures, project thumbnails, and hobby images.



\## 12. Quality Bar



The website should satisfy the following standards:



\* The homepage explains Kang JunHyuk’s identity within 10 seconds.

\* The research direction is clear within the first screen.

\* The site looks credible on both desktop and mobile.

\* Project descriptions are specific and evidence-based.

\* Navigation is simple and predictable.

\* Build and deployment are reproducible.

\* The repository is understandable to a future agent or developer.



\## 13. Development Commands



Expected commands:



```bash

npm install

npm run dev

npm run build

npm run preview

```



Before deployment, the build command must complete successfully.



\## 14. Deployment Principle



Preferred deployment options:



1\. Vercel

2\. Netlify

3\. GitHub Pages



Deployment should be connected to GitHub so that updates can be managed through version control.



\## 15. Security and Privacy Rules



Do not commit private information.



Do not include:



\* Private phone number unless explicitly intended

\* Home address

\* Private lab/internal data

\* Unpublished confidential research data

\* Company-sensitive process conditions

\* API keys or secrets

\* `.env` files



If unpublished research is shown, describe it at a safe abstraction level unless the user explicitly provides publishable content.



\## 16. Agent Response Expectations



When assisting with this repository, future agents should:



1\. Explain why a document or code change is needed.

2\. Keep changes aligned with the homepage goal.

3\. Avoid overengineering.

4\. Prefer implementation plans before major code generation.

5\. When generating code, include complete file paths.

6\. When generating content, preserve the user’s research identity and avoid generic portfolio language.

7\. When uncertain, make the most reasonable assumption and clearly state it.



\## 17. Current Priority



The current priority is to establish the harness documentation foundation before implementing the final homepage design.



Recommended next documents:



1\. `PRODUCT\\\_SENSE.md`

2\. `ARCHITECTURE.md`

3\. `DESIGN.md`

4\. `FRONTEND.md`

5\. `docs/design-docs/information-architecture.md`

6\. `docs/product-specs/portfolio-content-requirements.md`

7\. `docs/exec-plans/active/0001-homepage-foundation.md`



\## 18. Definition of Success



This project succeeds when the website becomes a credible personal research homepage that can be shared with collaborators, recruiters, professors, and colleagues.



The final site should feel technically serious, visually calm, and personally authentic.

