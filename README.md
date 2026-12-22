# Lovro Predovan

**Hands-on Engineering Leader** · AI coding agents · Mobile, Web, Backend & QA · Zagreb, Croatia

I lead mobile, web, backend and QA engineering, and I still write code.

At work I moved our native apps from monthly to weekly releases by making AI coding agents part of how the whole team ships, not a side experiment:

- **Shared rules.** One set of agent rules and conventions lives with the code, so every engineer's agent follows the same standards.
- **Same review bar.** Agent-written code goes through the same review as human-written code. Speed doesn't lower quality.
- **Safety net first.** Automated regression tests, CI/CD and a weekly release train make it safe to ship faster.

I've taken three products from zero to one: Superscore, Rentlio and Sportening.

## CourtCrew

[CourtCrew](https://courtcrew.co) is a mobile app for sports referees. It tracks matches, fees, travel and crews. Claude reads match assignments from photos, PDFs and federation emails, so referees don't have to type them in.

## How I build CourtCrew with AI

I build it on my own and manage AI agents like a team, not like autocomplete. I make the product and architecture decisions and review every change.

- **Roles, not one big chat.** A PM agent keeps the backlog and the decisions log, a launch agent drafts go-to-market material, and around 10 worker agents run in parallel, one feature or bug per branch.
- **Guardrails over trust.** Every change passes lint, type checks, 1,700+ tests and an automated PR review, then a staging deploy, before I merge it.
- **Mistakes become checks.** I replaced the "mistakes to avoid" doc that agents had to read with deterministic checks that fail CI.
- **Production feeds back.** Sentry crashes go to an agent that reproduces the crash, fixes it and opens a PR for my review.
- **Red-team reviews.** Before a big decision, agents with different briefs critique it, and I make the call.

**Tools:** Claude Code · Claude API · Flutter · TypeScript · Codemagic · Sentry

## Stack

Flutter · Go · Elixir · TypeScript · SQL · AWS · GCP · DigitalOcean

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/lovropredovan/)
