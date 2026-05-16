# Primary Surface Layout

A static AgentSite layout proof that keeps the primary functional module first and collapses secondary modules.

## Brief
Create a static GitHub Pages site that demonstrates a primary-surface layout for dense AgentSite compositions. The chief-of-staff briefing should appear first after the hero, while supporting modules such as requests, runs, atlas, search, roadmap, and artifacts remain available as collapsible secondary sections. It must not add live monitoring, private tickets, raw chats, auth, analytics, persistence claims, telemetry, or a database.

## Recipe registry
Selected recipes:
- product-cockpit
- primary-surface-layout
- chief-of-staff-briefing
- feature-request-inbox
- agent-run-ledger
- agentsite-atlas
- search-index
- artifact-gallery
- roadmap-board
- copy-evidence-strip

Visual preset: `cockpit-dark`

auto_recipe_selection: not requested; default recipe selection unchanged

Auto-selection signals:
- No auto-selection signals recorded

Registry commands:
```bash
npm run list:recipes
npm run score:recipes
npm run recommend:recipes -- --brief "Create a static GitHub Pages site that demonstrates a primary-surface layout for dense AgentSite compositions. The chief-of-staff briefing should appear first after the hero, while supporting modules such as requests, runs, atlas, search, roadmap, and artifacts remain available as collapsible secondary sections. It must not add live monitoring, private tickets, raw chats, auth, analytics, persistence claims, telemetry, or a database."
```

## Audience
- AgentSite maintainers
- Autonomous orchestrators
- Technical reviewers evaluating dense static control pages

## Live URL
https://castiliad.github.io/agentsite-primary-surface-generated-20260516023626/

## Repository
https://github.com/castiliad/agentsite-primary-surface-generated-20260516023626

## Local development
```bash
npm install
npm run dev
```

## QA
`npm run qa` is the fast local gate. Browser/mobile visual QA is explicit so normal edits stay quick.

## Recipe-enabled generation
Selecting `recipes: ["product-cockpit"]`, `visualPreset: "cockpit-dark"`, or `visualPreset: "product-cockpit"` renders the cockpit UI template instead of only recording metadata. The output remains static-safe: no analytics, payments, backend, authentication, live telemetry, fake metrics, customer logos, or quoted endorsements.

```bash
npm run qa
npm run test:visual
npm run qa:full
npm audit --audit-level=moderate
```

Visual QA builds and serves the static site, checks desktop and mobile layouts, fails on console/page errors, horizontal overflow, missing hero/nav/CTA visibility, broken hash anchors, and visible nav ellipses, then writes screenshots to `.agent/audits/screenshots/`. If Chromium is not installed yet, run `npx playwright install chromium` once.

## Deploy verification
```bash
LIVE_URL="https://castiliad.github.io/agentsite-primary-surface-generated-20260516023626/" \
EXPECT_TEXT="Primary Surface Layout" \
REPO="castiliad/agentsite-primary-surface-generated-20260516023626" \
npm run verify:deploy
```

## Agent maintenance notes
- Read `AGENTS.md` before editing.
- Keep visible copy aligned with `.agent/site.contract.yaml` and `.agent/brand.contract.yaml`.
- Payment mode is disabled in `.agent/payment.contract.yaml`; do not add payment links without explicit approval.
- Deployment is GitHub Pages via `.github/workflows/deploy.yml`.
