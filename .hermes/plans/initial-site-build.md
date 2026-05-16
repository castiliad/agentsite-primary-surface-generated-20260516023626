# Initial site build plan: Primary Surface Layout

## Request
Create a static GitHub Pages site that demonstrates a primary-surface layout for dense AgentSite compositions. The chief-of-staff briefing should appear first after the hero, while supporting modules such as requests, runs, atlas, search, roadmap, and artifacts remain available as collapsible secondary sections. It must not add live monitoring, private tickets, raw chats, auth, analytics, persistence claims, telemetry, or a database.

## Audience
- AgentSite maintainers
- Autonomous orchestrators
- Technical reviewers evaluating dense static control pages

## Site sections
- Primary modules should not be buried (primary-first)
- Supporting surfaces stay reachable (supporting-modules)
- Collapsing is layout, not data behavior (layout-boundaries)

## Proof/artifacts
- Layout recipe: .agent/recipes/primary-surface-layout documents primary-first composition rules.
- Layout check: scripts/check-layout.mjs validates primary module placement and secondary module wrappers.
- Primary briefing: src/components/ChiefOfStaffBriefing.astro renders first while secondary modules remain available.

## Assumptions
- The site remains static and deploys to GitHub Pages.
- No analytics, payments, fake customers, fake metrics, or unsupported claims are included.

## Scope
- Generate a safe first-pass landing page and repo guardrails.

## Non-goals
- Payment, analytics, custom domains, server runtime, and unsupported claims.

## Files expected to change
- `AGENTS.md`
- `.agent/**`
- `.github/workflows/deploy.yml`
- `package.json`
- `scripts/**`
- `src/**`

## Acceptance criteria
- Hero and core sections reflect the brief.
- Contracts exist and payment remains disabled/no-payment.
- `npm run qa` passes locally.
- GitHub Pages deploy succeeds and live URL contains `Primary Surface Layout`.

## QA commands
```bash
npm run qa
npm audit --audit-level=moderate
```

## Deploy/verify
```bash
LIVE_URL="https://castiliad.github.io/agentsite-primary-surface-generated-20260516023626/" EXPECT_TEXT="Primary Surface Layout" REPO="castiliad/agentsite-primary-surface-generated-20260516023626" npm run verify:deploy
```
