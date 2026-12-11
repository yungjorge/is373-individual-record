# IS373 Individual Record — Jorge Sanchez

NJIT UCID **jrs239** · B.S. Web & Information Systems · Review 1 — Plan.

## Start here

My selected career direction is business systems and enterprise applications: connecting business needs with useful automation, integrations and reporting. The portfolio is aimed at an enterprise applications hiring manager. Stoic Companion lets readers describe a difficult situation and explore guidance supported by passages from approved Stoic translations.

The main decisions are an evidence-first portfolio layout and keeping the existing Qdrant retrieval system with structure-aware chunks that link back to complete passages. A graph database has no demonstrated benefit for the current shallow source relationships. Still unfinished: stronger retrieval results, independent review of generated interpretations, a configured Auth0 tenant, and public Stoic hosting. The app has historical local live-model evidence and free regression checks; it has no public deployment.

# 1. Portfolio + career research

**Decision:** target business systems / enterprise applications engineering. BI/data analytics engineering is the adjacent alternative. The choice fits the supplied analyst background and employer demand for integrations, automation and maintainable applications; it is a student/AI interpretation, not an employer endorsement or proof of eligibility.

- [Three original employer postings, responsibilities, qualifications and technologies](docs/career.md#original-employer-postings): Version 1, City Lit and Amazon MGM Studios. City Lit is a historical January job description; a current vacancy is unconfirmed.
- [Two career directions, selection rationale and target reader](docs/career.md#career-comparison).
- [Employer responsibility → specific project evidence and skill gaps](docs/evidence.md). Professional experience is owner-supplied; public code and tests are separately inspectable.
- [Audience, featured work, page outline, two layouts and layout decision](docs/portfolio.md). Select evidence-first now; a professional workflow case needs disclosure permission.
- Existing [portfolio website](https://104-248-208-29.nip.io) and [portfolio repository](https://github.com/yungjorge/is373-practical-test). Current reachability and historical deployment evidence are distinguished in [verification](docs/verification.md).

**Next:** personally confirm employment/degree wording and job eligibility, obtain permission for a sanitized business case, and test whether a new reader can identify the audience and find one responsibility-to-artifact link.

# 2. RAG app + technical research

**Stoic Companion:** a Next.js/FastAPI conversational application with approved Marcus Aurelius, Epictetus and Seneca translations. PostgreSQL stores canonical text in Compose, Qdrant stores embeddings, and OpenAI provides real embeddings and Responses generation when configured. The free offline mode is separately labeled. [Reviewable existing source](projects/stoic-companion/README.md) is preserved here; the original project is not rebuilt.

- [Eight concepts, alternatives, architecture, authentication and resource limits](docs/rag.md). Keep Qdrant and structure-aware parent/child chunks; retain dense retrieval as the current measured baseline. Graph retrieval remains a researched alternative.
- [Approved source registry](projects/stoic-companion/corpus/sources.json) and [translations, original URLs, rights and import policy](projects/stoic-companion/docs/SOURCES_AND_LICENSES.md).
- [Complete source-to-answer trace](docs/trace.md#historical-promotion-question): the saved real promotion conversation is historical November 12 evidence; the isolated free trace is a separate reproducible check.
- [Five observable user stories](docs/evaluation.md#five-observable-user-stories), each with persona, function, value and acceptance criteria; [retrieval evaluation and outstanding gates](docs/evaluation.md#acceptance-gates).
- [Actual checks and limitations](docs/verification.md), [AI disclosure](docs/ai-disclosure.md), and [ready-to-copy Canvas entry](docs/submission.md#canvas-text-entry).

**Next:** improve and independently evaluate retrieval and prose support, test insufficient-evidence behavior with reviewed real outputs, configure Auth0 before member deployment, and test the summary with a new reader. No graph implementation or paid rerun is needed for this Plan record.

## Research Review Index

| Read in order                                | Evidence                                                                                                                                 |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements and deadline limits             | [Checklist and discovery](docs/requirements.md)                                                                                          |
| Three original employer postings             | [Career research](docs/career.md#original-employer-postings)                                                                             |
| Two career directions and target reader      | [Career comparison](docs/career.md#career-comparison)                                                                                    |
| Responsibilities, evidence and skill gaps    | [Project evidence](docs/evidence.md)                                                                                                     |
| Two portfolio layouts, selection and content | [Portfolio direction](docs/portfolio.md)                                                                                                 |
| Primary technical references                 | [Technical sources](docs/rag.md#technical-sources)                                                                                       |
| RAG architecture and retrieval comparison    | [RAG research](docs/rag.md)                                                                                                              |
| Approved editions and blocked candidates     | [Source manifest](projects/stoic-companion/corpus/sources.json) · [Rights record](projects/stoic-companion/docs/SOURCES_AND_LICENSES.md) |
| Source → chunk → answer → citation           | [Worked retrieval trace](docs/trace.md)                                                                                                  |
| Evaluation questions and acceptance criteria | [Evaluation](docs/evaluation.md)                                                                                                         |
| Actual checks and limitations                | [Verification results](docs/verification.md)                                                                                             |
| AI use and personal verification             | [Disclosure](docs/ai-disclosure.md)                                                                                                      |
| Submission and outstanding work              | [Submission checklist](docs/submission.md)                                                                                               |

**Assignment:** Review 1 - Plan - Individual Portfolio + Individual RAG App; 100 points; one Canvas text entry with the two sections above. The user supplied November 17, 2026, 1:00 PM Eastern as the deadline. This update was prepared after that time and is not backdated. Canvas submission is still the student's action.

**Status vocabulary:** planned; implemented (source inspected); locally tested (executed and dated); CI-tested (linked successful run); production-verified (dated hosted evidence). Historical November 12/15 checks are not November 17 reruns. No public Stoic deployment or human validation of AI findings is claimed.

## Progress update — December 10, 2026

The material above remains the original Review 1 Plan-stage record. This dated
update adds later delivery evidence without rewriting what was known then.

The portfolio is now hosted on [Vercel](https://jorge-sanchez-portfolio-one.vercel.app).
The old nip.io address above is historical. Stoic Companion remains the individual
RAG project and keeps its homepage feature; its current
[public guest demo](https://stoic-companion-jet.vercel.app/) is linked from Work.
The original career, portfolio, and retrieval research remains intact.

[MarketForge AI](https://jorge-sanchez-portfolio-one.vercel.app/work/marketforge-ai)
is now a featured **group project**, attributed to Jorge Sanchez and Peter
Balasis. It is an agentic commerce platform with a hosted authenticated app,
original AI artwork, deterministic personalization, PostgreSQL/pgvector, durable
jobs, and a live Printify/Etsy pilot. The case study explains my direction and
AI-assisted engineering work and Peter's documented testing and review work.

Evidence: [portfolio PR #1](https://github.com/yungjorge/is373-practical-test/pull/1),
[public technical and image-provenance notes](https://github.com/yungjorge/is373-practical-test/blob/feat/marketforge-portfolio-case-study/docs/marketforge-evidence.md),
and [MarketForgeAI storefront](https://www.etsy.com/shop/MarketForgeAI).
The portfolio deployment passed 14 local Chromium tests, lint, TypeScript,
formatting, and a Docker production build. A fresh unauthenticated production
browser verified discovery, case-study rendering, all ten images, desktop/mobile
layouts, the public evidence link, zero axe violations, and health HTTP 200.
The portfolio PR is draft; publication used the existing Vercel CLI workflow.

MarketForge is a live pilot with manual personalization and production approval.
Real customer delivery, physical sample inspection, market demand, autonomous
fulfillment, authorized Etsy research ingestion, and full operational recovery
remain unverified or unfinished. No private source or customer data is published.
This update does not replace the individual RAG project, create another assignment
report, or claim a new independent usability review or Canvas submission.

## Review 3 Checked Release

Checked December 11, 2026 (Eastern). These observations were made after the
December 3 deadline and are not presented as an on-time review.

### Review 3 portfolio

The [hosted portfolio](https://jorge-sanchez-portfolio-one.vercel.app/) opened
in a fresh browser. Home linked to both the individual Stoic Companion case on
[Work](https://jorge-sanchez-portfolio-one.vercel.app/work#stoic-companion)
and the [group MarketForge case study](https://jorge-sanchez-portfolio-one.vercel.app/work/marketforge-ai).
Work showed the individual app's project, source and demo links; the group case
showed contributions and public sanitized evidence. The home contact email and
phone links were present. Keyboard Tab reached “Skip to content,” and Enter
focused the main region. A 390 × 844 browser viewport displayed the Work and
group-case opening with readable text and no visible horizontal clipping.
This is a focused browser check, not a complete accessibility audit or a new
reader's comprehension result. The [career mapping](docs/evidence.md) and
[portfolio rationale](docs/portfolio.md) remain the research basis.

### Review 3 RAG app

The [public Stoic Companion guest demo](https://stoic-companion-jet.vercel.app/)
opened. Its health endpoint returned 200 and identified OpenAI embeddings and
generation; readiness returned 200 with 586 passages. A fresh guest request,
“What does Epictetus say is within my control?”, failed twice in the hosted UI
with “The reflection could not be completed. Please retry. No unverified answer
was saved.” The source-library view showed no passages. A current hosted answer,
citation, restart-persistence result or successful permission test is therefore
**not verified** by this check. The public demo should not be described as a
completed hosted RAG walkthrough until that failure is fixed and retested.

Separately, the independent local checkout ran 52 backend tests successfully
on December 11. Two offline demo imports each reported the same six approved
source counts (586 units, 909 chunks); two unapproved editions remained blocked.
The local status command confirmed six indexed and two not ingested. Equal CLI
counts alone do not prove vector idempotence; the historical
[November 12 audit](projects/stoic-companion/docs/LOCAL_VERIFICATION.md)
contains the actual repeat-ingestion and vector checks. A current local
`app.verify` audit was not completed: the default audit correctly rejected
SQLite/local Qdrant, and its local-substitute mode found a missing Alembic
version in the preexisting local SQLite database. A migration attempt stopped
on an already-existing table; no database was reset or stamped to hide it.
Historical live retrieval and citations are in the
[technical evaluation](projects/stoic-companion/docs/RETRIEVAL_EVALUATION.md),
and the [source register](projects/stoic-companion/docs/SOURCES_AND_LICENSES.md)
records rights and exclusions. Historical checks are not current hosted success.

## Review 4 Improve

Checked December 11, 2026 (Eastern). These observations were made after the
December 10 deadline.

### Review 4 portfolio

[Peter's issue #2](https://github.com/yungjorge/is373-individual-record/issues/2)
reported that the research record was hard for a non-expert to follow. The
response put a four-point “Start here” summary ahead of detailed links; the
[review exchange](docs/review-exchange.md#incoming-review-and-resolution)
records the feedback, decision and change. The hosted portfolio now exposes
the individual Stoic work, target business-systems direction, the group
MarketForge contribution, project links and contact links. The December 11
keyboard/mobile observations above check navigation and legibility. Peter's
independent post-change retry and answer to the assignment's role/skill/evidence
question are not recorded; this cannot be labeled a completed peer retest.

### Review 4 RAG app

The current hosted failure above is a real issue found by attempting a supported
question and repeating it. The app correctly withheld an unverified answer,
but the source library and generation path need repair. No current hosted fix
or same-question successful retry is claimed. Historical targeted corrections
to four invalid Seneca reference IDs, their regression guard and before/after
retrieval data are in the
[evaluation record](projects/stoic-companion/docs/RETRIEVAL_EVALUATION.md#verified-semantic-run--november-12-2026).
That repair came from the project's own evaluation, not a classmate's
December peer review. No classmate test of the individual RAG app is documented.
This stage remains incomplete on the peer-change-retry criterion. AI-assisted
checking and the portfolio's separate group-project evidence do not substitute
for that missing individual feedback.
