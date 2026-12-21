# Grant Engine

[![CI](https://github.com/dsvxmedia/grant-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/dsvxmedia/grant-engine/actions/workflows/ci.yml)

**[Try the live demo](https://grant-engine-snowy.vercel.app)** · [Report a bug](https://github.com/dsvxmedia/grant-engine/issues) · [Request a feature](https://github.com/dsvxmedia/grant-engine/issues)

## The question

Finding the right grant is a research problem before it is a writing problem.

Grant research is several separate jobs: deciding which opportunities qualify, comparing them to a profile, preparing a draft and reviewing it. Grant Engine connects those steps into one inspectable workflow. Drafts go to a human review queue. Nothing is submitted automatically.

**Status:** active-development open-source project. The public demo uses fictional organizations and applications; its grant listings are real public postings.

## What it does

- **Discovers** grants every morning from federal sources (Grants.gov, SBIR/STTR via SAM.gov, the Federal Register), state portals, corporate giving programs, private foundations and niche community sources.
- **Filters** each grant against hard eligibility rules (location, organization type, award size, deadline), then gives the survivors a fit score from 0 to 100.
- **Drafts** an application for strong matches through five passes: a first draft, a critique, a targeted revision, a pass that removes AI-sounding patterns, and a check that the draft isn't too close to your other active applications.
- **Checks** every draft against three scores (narrative, clarity, compliance), each with a pass line of 7.0. A draft that fails gets one more revision, then goes to a person.
- **Waits for you.** Every application and letter of inquiry needs your explicit approval before anything leaves the system.

## See it work

![The review gate: QA scores against a pass line, and nothing moves until a person approves, rejects or requests a revision](docs/screenshots/review-gate.png)

*The review gate in the public demo, with fictional applicant data. Captured 2026-12-18.*

With `DEMO_MODE=true` the app serves a fictional dataset from `lib/demo/fixtures` and never opens a database connection for page or API reads. The demo is read-only: write operations return 423. Scheduled jobs are the one exception: cron handlers run against the real database so a demo deployment keeps discovering grants.

## Under the hood

```
DISCOVER (daily cron, 06:00)
  federal · state · corporate · foundations · niche sources
        │
MATCH (07:30)
  hard eligibility filter: location, org type, award size, deadline
  fit score 0–100 (weighted keyword matching)
    mission alignment 35% · angle match 25% · award size 15%
    deadline urgency 10% · funder prestige 10% · win/loss 10% (V2)
  70+ auto-draft · 50–69 review list · under 50 deprioritized
        │
DRAFT (08:00), five passes
  1 first draft ............ Claude Sonnet 4.6
  2 critique ............... Claude Haiku 4.5
  3 targeted revision ...... Claude Sonnet 4.6
  4 humanizer .............. Claude Sonnet 4.6
  5 uniqueness check ....... Jaccard similarity vs. active applications
        │
QA GATE (each score must reach 7.0)
  narrative + funder alignment ... Claude Sonnet 4.6
  clarity + readability .......... Claude Haiku 4.5
  compliance ..................... Claude Haiku 4.5
  fail → one more revision → still failing → manual review
        │
REVIEW QUEUE: a person approves, rejects or requests a revision
```

| Layer | Technology |
|---|---|
| Framework | Next.js 16 App Router, TypeScript |
| Hosting | Vercel (Cron Jobs, Blob) |
| Database | Supabase (PostgreSQL, with a pgvector schema ready for semantic matching) |
| Auth | Clerk |
| AI | Anthropic Claude Sonnet 4.6 and Haiku 4.5 |
| Email | Resend |
| Scraping | Playwright, Cheerio |
| UI | shadcn/ui, Tailwind CSS |

<details>
<summary>Project structure</summary>

```
app/(dashboard)/     pipeline, review queue, explorer, profile, LOI queue
app/api/cron/        discover, match, draft, analyze, reminders, cleanup
lib/scrapers/        one file per grant source, grouped by category
lib/matching/        eligibility filter and fit score
lib/writing/passes/  draft, critique, revision, humanizer, uniqueness, qa-gate
lib/demo/            fictional fixtures for DEMO_MODE
__tests__/           Vitest, mirroring lib/ and app/api/
supabase/migrations/ schema migrations (always add, never edit)
```

</details>

## Design decisions

- **A person approves every submission.** The system drafts and scores, but it never submits. That's slower than full automation, and it's the point: a grant application speaks for an organization.
- **Eligibility is a hard filter, not a score.** A grant you can't apply for is removed before any AI runs, so nothing persuasive gets written for an opportunity you don't qualify for. A near miss is dropped rather than ranked low.
- **Keyword fit scoring now, semantic matching later.** Weighted keyword matching is cheap and easy to inspect, but it misses paraphrase. The pgvector schema is in place for the semantic version.
- **Different models for different jobs.** Sonnet writes and judges the narrative; Haiku critiques and checks clarity and compliance, which keeps the cost of each draft down.
- **Eligibility is never invented.** Every organization attribute used for matching must be a true fact you entered.

## Verification

- **519 unit tests** pass on a clean clone (re-run 2026-12-18 at commit `7648619`; unit tests only, no live API or database).
- **CI** runs a typecheck and the test suite on every push.
- **The review gate** shown above is the real demo screen, not a mockup.

## Limitations

- Fit scoring is keyword-based. Semantic matching is planned but not built.
- There are no end-to-end integration tests for the writing pipeline or the matching engine yet.
- Screens marked Beta (Relationships, Coalition, Video) and the V2/V3 roadmap items (win/loss learning, competitive intelligence, grant calendar, pitch video) are not finished. See [ROADMAP.md](ROADMAP.md).
- Some sources, including SAM.gov and SBIR.gov, restrict automated access. Check each source's terms before running scrapers at scale.
- Demo data is fictional, except the grant listings and the scheduled jobs described above.

## Credits

- **Donameche Jackson:** product direction, architecture and the rules the system follows.
- **Built with Claude Code:** 87 of the first 108 commits are co-authored by Claude (counted 2026-12-20).
- **At runtime:** Anthropic's Claude Sonnet 4.6 and Haiku 4.5.
- **Open source it stands on:** Next.js, Supabase, Clerk, Playwright, Cheerio, shadcn/ui, Tailwind CSS and Resend.
- **Grant listings:** public postings from the sources listed above.

## Get started

**Prerequisites:** Node.js 20+, Docker, and accounts at Supabase, Clerk and Anthropic.

```bash
git clone https://github.com/dsvxmedia/grant-engine.git
cd grant-engine
npm install
cp .env.example .env.local          # fill in every value
npx supabase start                  # requires Docker
npx supabase db reset               # apply migrations
npx supabase gen types typescript --local > lib/supabase/database.types.ts
npm run dev                         # http://localhost:3000
```

Or deploy your own copy: [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdsvxmedia%2Fgrant-engine&env=NEXT_PUBLIC_SUPABASE_URL,NEXT_PUBLIC_SUPABASE_ANON_KEY,SUPABASE_SERVICE_ROLE_KEY,NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY,CLERK_SECRET_KEY,ANTHROPIC_API_KEY,RESEND_API_KEY,RESEND_FROM_EMAIL,RESEND_ALERT_EMAIL,CRON_SECRET&envDescription=See%20.env.example%20for%20descriptions%20of%20each%20variable&envLink=https%3A%2F%2Fgithub.com%2Fdsvxmedia%2Fgrant-engine%2Fblob%2Fmain%2F.env.example&project-name=grant-engine&repository-name=grant-engine)

The most useful contributions are new scrapers (city and county portals, community foundations, international sources) and integration tests. See [CONTRIBUTING.md](CONTRIBUTING.md).

Grant Engine reads publicly available grant data. You are responsible for complying with each source's terms of service.

## License

[MIT](LICENSE). Free to use, fork, modify and self-host, including commercially.
