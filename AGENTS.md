# AGENTS.md

## Mission
Primary Surface Layout is a static AgentSite generated from this requester brief: Create a static GitHub Pages site that demonstrates a primary-surface layout for dense AgentSite compositions. The chief-of-staff briefing should appear first after the hero, while supporting modules such as requests, runs, atlas, search, roadmap, and artifacts remain available as collapsible secondary sections. It must not add live monitoring, private tickets, raw chats, auth, analytics, persistence claims, telemetry, or a database.

## Audience
- AgentSite maintainers
- Autonomous orchestrators
- Technical reviewers evaluating dense static control pages

## Stack
- Astro static site
- Astro production build checks
- GitHub Pages via GitHub Actions
- Lightweight repo-local scripts in `scripts/`

## Recipe registry
Selected recipes: product-cockpit, primary-surface-layout, chief-of-staff-briefing, feature-request-inbox, agent-run-ledger, agentsite-atlas, search-index, artifact-gallery, roadmap-board, copy-evidence-strip
Archetype: product-cockpit
Visual preset: cockpit-dark
auto_recipe_selection: not requested; default recipe selection unchanged

Use `npm run list:recipes`, `npm run score:recipes`, and `npm run recommend:recipes` before applying or changing registered patterns. Recipe guidance is static-safe composition guidance, not permission to add live data, analytics, payments, or unsupported claims.

## Safe edit boundaries
Agents may safely edit:
- `src/components/**`, `src/pages/**`, `src/styles/**`, `src/data/**`
- Copy that remains consistent with `.agent/site.contract.yaml` and `.agent/brand.contract.yaml`
- Supported claims listed in `.agent/site.contract.yaml`
- Documentation, runbooks, and plan files that reflect actual behavior

## Approval-required changes
Get explicit human approval before:
- Adding analytics, cookies, tracking pixels, or third-party forms
- Adding payment links or enabling payment mode
- Hiding approval boundaries, no-payment mode, or public-safety caveats
- Adding live monitoring, server runtime, authentication, telemetry, persistence, or a database

## QA commands
Run before handoff:
```bash
npm run qa
```

Individual gates:
```bash
npm run check:contract
npm run check:claims
npm run check:seo
npm run check:links
npm run check:artifacts
npm run check:roadmap
npm run build:search-index
npm run check:search-index
npm run check:atlas
npm run check:runs
npm run check:requests
npm run build:briefing
npm run check:briefing
npm run check:layout
npm run build
```

## Feature-request process
1. Capture the natural-language request as a short brief.
2. Compare it with `.agent/site.contract.yaml`, `.agent/brand.contract.yaml`, and `.agent/payment.contract.yaml`.
3. Record assumptions and acceptance criteria in an issue or plan file.
4. Implement the smallest coherent change.
5. Run QA and include command output summary in the handoff.
6. Deploy only after checks pass.
7. Verify the live URL contains expected current copy.
