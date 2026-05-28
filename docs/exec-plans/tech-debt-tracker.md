# Tech Debt Tracker

## 1. Document Purpose

This document tracks technical debt, content debt, design debt, and operational debt for Kang JunHyuk’s Astro-based personal research homepage.

The purpose is to prevent postponed work from being forgotten while keeping the first version focused and lightweight.

Technical debt in this project does not only mean code problems. It also includes:

* Placeholder content
* Unverified publication status
* Missing images
* Incomplete CV link
* Design compromises
* Accessibility gaps
* Deployment polish
* Future features intentionally postponed

## 2. Project Context

This homepage is being built as a static-first Astro research portfolio.

The current goal is to first create a reliable homepage foundation, then refine content, design, subpages, deployment, and public release readiness in phases.

Relevant planning documents:

```text
AGENTS.md
PRODUCT_SENSE.md
ARCHITECTURE.md
DESIGN.md
FRONTEND.md
PLANS.md
QUALITY_SCORE.md
RELIABILITY.md
SECURITY.md
docs/design-docs/information-architecture.md
docs/product-specs/portfolio-content-requirements.md
docs/exec-plans/active/0001-homepage-foundation.md
```

## 3. Debt Categories

Use the following categories:

```text
CODE        Implementation or maintainability issue
CONTENT     Missing, placeholder, inaccurate, or unverified content
DESIGN      Visual, layout, typography, or interaction issue
ACCESS      Accessibility issue
SEO         Metadata, search visibility, or Open Graph issue
SECURITY    Privacy, confidential data, or public-safety issue
RELIABILITY Build, link, asset, or deployment stability issue
DOCS        Documentation gap or inconsistency
FUTURE      Intentionally postponed enhancement
```

## 4. Priority Levels

Use these priority levels:

```text
P0  Must fix before any internal review
P1  Must fix before public release
P2  Should fix after foundation is stable
P3  Nice-to-have future improvement
```

## 5. Status Labels

Use these status labels:

```text
Open
In Progress
Blocked
Deferred
Resolved
Won't Fix
```

## 6. Current Debt Register

| ID     | Category    | Priority | Status   | Item                                                                                              | Reason / Notes                                                                                                           | Target Phase      |
| ------ | ----------- | -------: | -------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| TD-001 | CONTENT     |       P1 | Open     | Replace placeholder hero copy with final public wording                                           | Current hero copy is directionally correct but may need refinement based on final personal branding.                     | Phase 2           |
| TD-002 | CONTENT     |       P1 | Open     | Verify publication and manuscript statuses                                                        | Publication status must be accurate before public release. Avoid labeling submitted or in-preparation work as published. | Phase 2           |
| TD-003 | CONTENT     |       P1 | Open     | Finalize 3 featured project descriptions                                                          | Featured projects need accurate problem-method-tool-result-contribution structure.                                       | Phase 2           |
| TD-004 | CONTENT     |       P1 | Open     | Review CV before adding public link                                                               | CV must not expose private address, private phone number, confidential project data, or outdated information.            | Phase 2 / Phase 5 |
| TD-005 | DESIGN      |       P2 | Open     | Refine hero visual direction                                                                      | Need final decision on whether to use profile photo, research image, simulation visual, or abstract technical visual.    | Phase 3           |
| TD-006 | DESIGN      |       P2 | Open     | Refine color palette after first implementation                                                   | Initial blue-gray palette may need adjustment after seeing real content and reference-inspired layout.                   | Phase 3           |
| TD-007 | DESIGN      |       P2 | Open     | Improve card hierarchy and spacing                                                                | First implementation may use simple card layout; polish after content is finalized.                                      | Phase 3           |
| TD-008 | ACCESS      |       P1 | Open     | Confirm alt text for all meaningful images                                                        | Required before public release, especially for profile, project, and research visuals.                                   | Phase 3 / Phase 6 |
| TD-009 | SEO         |       P2 | Open     | Add final SEO title and description per page                                                      | Initial metadata may be generic. Needs final page-specific metadata.                                                     | Phase 3 / Phase 5 |
| TD-010 | SEO         |       P3 | Deferred | Add Open Graph image                                                                              | Useful for sharing but not required for the first internal review.                                                       | Phase 5 / Phase 7 |
| TD-011 | RELIABILITY |       P1 | Open     | Run `npm run build` after homepage foundation implementation                                      | Build success is required before internal review and deployment.                                                         | Phase 1           |
| TD-012 | RELIABILITY |       P1 | Open     | Validate all internal navigation links                                                            | Navigation links must point to real pages and not 404.                                                                   | Phase 1 / Phase 5 |
| TD-013 | RELIABILITY |       P1 | Open     | Validate public image and document paths                                                          | Files under `public/` must be referenced with root-relative paths.                                                       | Phase 1 / Phase 5 |
| TD-014 | SECURITY    |       P1 | Open     | Review `public/` folder before deployment                                                         | Anything in `public/` is downloadable. Confirm no private files are included.                                            | Phase 5 / Phase 6 |
| TD-015 | SECURITY    |       P1 | Open     | Confirm no `.env` or secret files are committed                                                   | Static site should not require secrets in first version.                                                                 | Phase 5 / Phase 6 |
| TD-016 | DOCS        |       P2 | Open     | Replace “Next Recommended Document” sections with “Related Documents” if final cleanup is desired | Useful during document creation, but final docs may be cleaner with related-doc references.                              | Phase 6           |
| TD-017 | FUTURE      |       P3 | Deferred | Add project detail pages                                                                          | Useful once enough content exists for each project. Not required for foundation.                                         | Phase 4 / Phase 7 |
| TD-018 | FUTURE      |       P3 | Deferred | Add blog or research notes content collection                                                     | Blog is optional until real posts exist.                                                                                 | Phase 4 / Phase 7 |
| TD-019 | FUTURE      |       P3 | Deferred | Add bilingual Korean/English routing                                                              | Potentially useful but should wait until core content is stable.                                                         | Phase 7           |
| TD-020 | FUTURE      |       P3 | Deferred | Add privacy-conscious analytics                                                                   | Not required for first release. Add only if user explicitly wants visitor metrics.                                       | Phase 7           |

## 7. Immediate Debt to Resolve Before Internal Review

Before the first internal review, focus on:

```text
TD-011  Run npm run build
TD-012  Validate all internal navigation links
TD-013  Validate public image and document paths
TD-001  Replace or improve hero placeholder copy if needed
TD-003  Create credible first project descriptions
```

Internal review can proceed even if images, CV, Open Graph, and detailed project pages are not final, as long as placeholders are honest and the build works.

## 8. Debt to Resolve Before Public Release

Before public release, resolve or intentionally defer:

```text
TD-002  Verify publication and manuscript statuses
TD-004  Review CV before public link
TD-008  Confirm alt text for all meaningful images
TD-014  Review public folder before deployment
TD-015  Confirm no secret files are committed
TD-012  Validate all internal navigation links
TD-013  Validate public image and document paths
```

Public release should not happen if any P0 or unresolved P1 security/reliability issue remains.

## 9. Debt Creation Rules

Add a new debt item when:

* A placeholder is intentionally left in place.
* A feature is postponed.
* A design compromise is accepted temporarily.
* A known bug is not fixed immediately.
* A content item needs future verification.
* A security/reliability check is pending.
* A document becomes inconsistent with implementation.

Do not add vague items such as:

```text
Improve site
Fix design
Make better
Update later
```

Always describe what specifically needs to be improved.

## 10. Debt Resolution Rules

When resolving an item:

1. Change status to `Resolved`.
2. Add a short note describing the fix.
3. Reference the commit, file, or phase if available.
4. If the item is no longer relevant, use `Won't Fix` with a reason.

Example:

| ID     | Category    | Priority | Status   | Item                                                         | Reason / Notes                                            | Target Phase |
| ------ | ----------- | -------: | -------- | ------------------------------------------------------------ | --------------------------------------------------------- | ------------ |
| TD-011 | RELIABILITY |       P1 | Resolved | Run `npm run build` after homepage foundation implementation | Build succeeded after homepage foundation implementation. | Phase 1      |

## 11. Recurring Review Schedule

Review this tracker:

* After each execution plan is completed
* Before public deployment
* Before creating a release version
* After major content updates
* After adding new dependencies
* After adding public documents or images

## 12. Relationship to Quality Score

This tracker should inform `QUALITY_SCORE.md`.

If many P1 items remain open, the quality score should not be above 85.

If any P0 item remains open, the site should not be considered ready for internal review.

## 13. Relationship to Reliability

Reliability-related items should be checked against `RELIABILITY.md`.

Typical reliability debt:

* Build not tested
* Broken route
* Missing image
* Broken CV link
* Deployment not verified
* Mobile layout not checked

## 14. Relationship to Security

Security-related items should be checked against `SECURITY.md`.

Typical security debt:

* Unreviewed CV
* Private file in `public/`
* `.env` accidentally staged
* Unverified external script
* Sensitive research figure included without review

## 15. Relationship to Execution Plans

Each active execution plan should create, update, or resolve tech debt as needed.

When an execution plan is completed, review whether any temporary compromises were introduced. If yes, add them here.

## 16. Current Recommendation

The next implementation step should be:

```text
Implement docs/exec-plans/active/0001-homepage-foundation.md
```

After implementation, immediately update this tracker based on:

* Build result
* Missing content
* Placeholder pages
* Visual compromises
* Asset issues
* Any Codex implementation limitations

## 17. Related Documents

* `AGENTS.md`
* `PLANS.md`
* `QUALITY_SCORE.md`
* `RELIABILITY.md`
* `SECURITY.md`
* `docs/exec-plans/active/0001-homepage-foundation.md`
* `docs/product-specs/portfolio-content-requirements.md`

## 18. Next Recommended Document

After this tracker, the next useful document is:

```text
README.md
```

The README should explain how to install, run, build, preview, and deploy the Astro homepage project.