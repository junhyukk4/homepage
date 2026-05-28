# Information Architecture

## 1. Document Purpose

This document defines the information architecture for Kang JunHyuk’s personal research homepage.

Information architecture determines how the website organizes pages, sections, navigation, and content hierarchy so that visitors can quickly understand the user’s research identity, explore projects, review outputs, and optionally learn about personal interests.

The site should prioritize research and technical credibility while still allowing controlled personal content through hobby and blog sections.

## 2. Core Information Architecture Goal

The website should guide visitors through the following mental flow:

```text
Who is Kang JunHyuk?
    ↓
What research and technical domains does he work in?
    ↓
What projects and outputs prove this experience?
    ↓
What tools, methods, and skills does he use?
    ↓
What kind of person is he beyond research?
    ↓
How can I contact him or learn more?
```

The homepage should answer the first three questions quickly and then direct visitors to deeper pages.

## 3. Primary Visitor Journeys

### 3.1 Recruiter / HR Reviewer Journey

Goal:

Understand technical fit quickly.

Expected path:

```text
Home → Featured Projects → Skills → CV / Contact
```

What this visitor needs:

* Clear identity statement
* Relevant technical keywords
* Project evidence
* CV link
* Contact information

### 3.2 Technical Reviewer / R&D Engineer Journey

Goal:

Evaluate technical depth and actual contribution.

Expected path:

```text
Home → Projects → Project Detail → Publications / Outputs → Contact
```

What this visitor needs:

* Specific methods
* Tools and workflows
* Problem-method-result structure
* Evidence such as figures, manuscripts, code, or outputs

### 3.3 Research Collaborator Journey

Goal:

Find overlap between research interests.

Expected path:

```text
Home → Research → Publications → Projects → Contact
```

What this visitor needs:

* Research domains
* Current interests
* Technical approach
* Formal outputs
* Collaboration/contact path

### 3.4 General Visitor Journey

Goal:

Understand the person and browse casually.

Expected path:

```text
Home → About / Hobby → Blog → Contact
```

What this visitor needs:

* Simple explanation of research identity
* Personal section
* Readable, non-dense content

## 4. Site Map

### 4.1 Initial Site Map

The first version should use the following routes:

```text
/
/research
/projects
/publications
/blog
/hobby
/contact
```

### 4.2 Future Site Map

Future expansion may include:

```text
/projects/[slug]
/blog/[slug]
/hobby/[slug]
/notes
/notes/[slug]
/cv
/gallery
```

Do not implement future routes until the core homepage and main pages are stable.

## 5. Global Navigation

### 5.1 Primary Navigation Items

Recommended primary navigation:

```text
Home
Research
Projects
Publications
Blog
Hobby
Contact
```

### 5.2 Navigation Priority

Navigation priority should be:

1. Home
2. Research
3. Projects
4. Publications
5. Blog
6. Hobby
7. Contact

If the navigation becomes too crowded, use this simplified version:

```text
Home
Research
Projects
Publications
More
Contact
```

Where `More` may contain:

```text
Blog
Hobby
```

### 5.3 Navigation Principle

The navigation should make research content easier to access than personal content.

This does not mean hobby content is unimportant. It means the website’s main identity should remain research-centered.

## 6. Homepage Information Architecture

The homepage should work as a curated overview, not as a full archive.

Recommended homepage order:

```text
1. Hero
2. Research Focus
3. Featured Projects
4. Selected Publications / Outputs
5. Technical Skills
6. Personal Note / Hobby Preview
7. Contact CTA
```

## 7. Homepage Section Details

### 7.1 Hero Section

Purpose:

Immediately communicate identity and direction.

Content:

* Name
* Research identity statement
* Short description
* Primary CTA
* Secondary CTA
* Optional hero image

Primary CTA options:

```text
View Research
View Projects
```

Secondary CTA options:

```text
Download CV
Contact Me
```

The hero should answer:

```text
Who is this person?
What does he work on?
Why should I keep browsing?
```

### 7.2 Research Focus Section

Purpose:

Summarize core research domains.

Recommended cards:

1. Computational Materials & Multiscale Simulation
2. AI-Assisted Process Optimization
3. Semiconductor / Quantum Device Fabrication
4. Scientific Software & Automation

Each card should contain:

* Title
* Short summary
* Keywords

### 7.3 Featured Projects Section

Purpose:

Provide evidence of research and engineering capability.

Recommended initial projects:

1. AI-assisted multiscale optimization of dry electrode PTFE fibrillation
2. Quantum device layout and CPW resonator simulation
3. Semiconductor dry etching optimization using GPR and Bayesian optimization

Each project card should contain:

* Title
* Domain
* Short summary
* Methods/tools
* Result or insight
* Link to details if available

### 7.4 Selected Publications / Outputs Section

Purpose:

Provide formal credibility.

Content may include:

* Published papers
* Submitted manuscripts
* Manuscripts in preparation
* Conference presentations
* Posters
* Reports
* GitHub repositories

This section should be compact. It should link to `/publications` for the full list.

### 7.5 Technical Skills Section

Purpose:

Allow recruiters and technical reviewers to quickly identify relevant keywords.

Recommended categories:

* Simulation
* AI / Optimization
* Semiconductor / Quantum Device
* Software / Automation

This section should not become a long unstructured list.

### 7.6 Personal Note / Hobby Preview Section

Purpose:

Show personality and make the website warmer.

Placement:

After research, projects, outputs, and skills.

Reason:

Personal content should complement, not compete with, the research identity.

Possible content:

* Music
* Singing
* Band music
* Concerts
* Light personal notes

The homepage preview should be short and link to `/hobby`.

### 7.7 Contact CTA Section

Purpose:

Make the next action obvious.

Content:

* Short invitation sentence
* Email link
* CV link
* GitHub / LinkedIn / Google Scholar links if available

Example CTA direction:

```text
Interested in research collaboration or R&D opportunities?
```

## 8. Page-Level Information Architecture

## 8.1 Home Page `/`

Role:

The homepage is the main overview and first impression.

Primary audience:

* Everyone

Primary task:

Help visitors understand the user’s research identity quickly.

Content depth:

Low to medium. Use previews and links.

## 8.2 Research Page `/research`

Role:

Explain research direction and technical identity in more depth.

Primary audience:

* Research collaborators
* Professors
* R&D engineers
* Technical reviewers

Recommended sections:

```text
Research Overview
Current Research Direction
Research Areas
Methods and Tools
Research Timeline or Technical Trajectory
Related Projects
```

Content depth:

Medium to high.

## 8.3 Projects Page `/projects`

Role:

Show specific evidence of execution capability.

Primary audience:

* Technical reviewers
* Recruiters
* Collaborators

Recommended sections:

```text
Project Overview
Featured Projects
Project Categories
All Projects
```

Project categories:

```text
Materials Simulation
AI Optimization
Semiconductor Process
Quantum Device
Software / Automation
```

Content depth:

Medium. Detail pages can provide high-depth explanations later.

## 8.4 Publications Page `/publications`

Role:

List formal outputs and research credibility signals.

Primary audience:

* Professors
* Researchers
* Technical reviewers
* Recruiters

Recommended sections:

```text
Publications
Submitted Manuscripts
Manuscripts in Preparation
Presentations / Posters
Reports / Selected Outputs
```

Content depth:

Medium. Use clean lists.

## 8.5 Blog Page `/blog`

Role:

Optional space for research notes, technical explanations, and personal reflections.

Primary audience:

* Visitors who want deeper context
* Future collaborators
* People interested in the user’s thinking process

Recommended categories:

```text
Research Notes
Simulation Notes
AI / Optimization Notes
Quantum Device Notes
Personal Reflections
```

Content depth:

Variable.

The blog should not be required for the first website launch.

## 8.6 Hobby Page `/hobby`

Role:

Provide a controlled personal section.

Primary audience:

* General visitors
* Recruiters who want a more personal impression
* Friends or colleagues

Recommended sections:

```text
Personal Note
Music
Singing
Concerts
Small Essays or Memories
```

Content depth:

Low to medium.

Tone:

Warm, clean, and restrained.

## 8.7 Contact Page `/contact`

Role:

Provide clear contact paths.

Primary audience:

* Recruiters
* Collaborators
* Professors
* R&D engineers

Recommended sections:

```text
Contact Message
Email
External Links
CV Download
Collaboration / Opportunity Note
```

Content depth:

Low.

The contact page should be direct and easy to use.

## 9. Content Grouping Rules

### 9.1 Research Content

Research content should be grouped by domain and project.

Recommended domain groups:

```text
Computational Materials
AI-Assisted Optimization
Semiconductor Process
Quantum Device Fabrication
Scientific Software
```

### 9.2 Project Content

Project content should be grouped by evidence type.

Each project should include:

```text
Problem
Motivation
Method
Tools
Result
Contribution
Output
```

### 9.3 Publication Content

Publication content should be grouped by status.

Recommended status groups:

```text
Published
Submitted
Manuscript
In Preparation
Presentation / Poster
```

### 9.4 Hobby Content

Hobby content should be grouped by topic.

Recommended topic groups:

```text
Music
Singing
Concerts
Personal Notes
```

## 10. Content Priority Rules

### 10.1 Homepage Priority

On the homepage, show only the most important items.

Recommended limits:

```text
Research focus cards: 3–4
Featured projects: 3
Selected publications/outputs: 3–5
Skill groups: 4
Hobby preview: 1 compact section
Contact CTA: 1 section
```

### 10.2 Projects Page Priority

The projects page can show more items, but each item should remain structured.

Avoid listing projects without context.

### 10.3 Hobby Page Priority

The hobby page can be more relaxed, but it should not become disconnected from the overall visual identity.

## 11. Content Depth Model

Use a progressive disclosure structure:

```text
Homepage = summary
Main pages = structured detail
Detail pages = deep explanation
```

Example:

```text
Homepage project card
    ↓
Projects page project section
    ↓
Project detail page
```

This prevents the homepage from becoming too dense.

## 12. URL Naming Rules

Use simple lowercase English URLs.

Recommended:

```text
/research
/projects
/publications
/blog
/hobby
/contact
```

For future dynamic pages:

```text
/projects/dry-electrode-ptfe-fibrillation
/projects/quantum-device-layout
/projects/semiconductor-etching-optimization
/blog/understanding-gpr
/hobby/music-and-singing
```

Avoid:

```text
/ResearchPage
/my_project_01
/page?id=123
/korean-url-with-spaces
```

## 13. Internal Linking Strategy

Internal links should guide visitors naturally.

Recommended links:

* Hero → Research or Projects
* Research focus card → Research page section
* Featured project card → Project detail or Projects page
* Publications preview → Publications page
* Hobby preview → Hobby page
* Contact CTA → Contact page or email

Every major homepage section should provide a path to learn more.

## 14. Footer Information Architecture

Footer should be minimal.

Recommended footer content:

```text
Name
Short identity line
Email
GitHub / LinkedIn / Scholar links
Copyright
```

Do not overload the footer with every page link unless needed.

## 15. Search and Filtering

Search is not required for the first version.

Filtering may be useful later for:

* Projects by domain
* Blog posts by tag
* Publications by status

Do not implement filtering until the content volume justifies it.

## 16. Bilingual Information Architecture

The first version does not need full bilingual routing.

Recommended initial language strategy:

* English-first for research and professional readability
* Korean can be used selectively for personal notes or context

Future bilingual architecture may use:

```text
/en
/ko
```

Do not implement this until core content is stable.

## 17. Homepage Above-the-Fold Requirements

The first visible screen should include:

* Name
* Research identity statement
* Short description
* One primary action
* One secondary action
* Optional visual

The visitor should not need to scroll to understand the site’s core identity.

## 18. Balance Between Research and Hobby

Research should occupy approximately 80–90% of homepage attention.

Hobby/personal content should occupy approximately 10–20% of homepage attention.

On the separate hobby page, personal content can be expanded.

This ratio can change later, but the first version should remain research-centered.

## 19. Information Architecture Anti-Patterns

Avoid:

* Putting hobby content before research content on the homepage
* Making the homepage a long resume dump
* Hiding contact information too deeply
* Using vague page names such as `/works` or `/things`
* Mixing publications and hobby posts in one list
* Listing all skills without categories
* Creating too many pages before content exists
* Adding blog/detail routes before the main pages are stable

## 20. Information Architecture Success Criteria

The information architecture is successful if:

* The user’s research identity is clear within 10 seconds.
* The main navigation is understandable without explanation.
* Research, project, publication, and hobby content are clearly separated.
* Visitors can find contact/CV information quickly.
* The homepage provides a useful overview without becoming dense.
* The structure can expand later without a redesign.

## 21. Initial Implementation Recommendation

The first implementation should create:

```text
/
/research
/projects
/publications
/hobby
/contact
```

The `/blog` page can be included as a placeholder or added later depending on content readiness.

Recommended first build priority:

```text
Home
Research
Projects
Publications
Contact
Hobby
Blog
```

## 22. Next Document

After this document, the next recommended document is:

```text
docs/product-specs/portfolio-content-requirements.md
```

That document should define the exact content fields required for research areas, projects, publications, skills, hobby items, and contact links.