# Hi, I'm Primawan

I run a recruiting company and build the software it runs on.

By day I'm a founder: Satrio Consulting places talent across the Indonesia-Japan corridor and into EU companies, and KerjaBoard (apply.satriocs.com) is the job board and candidate pipeline I built to run it. It handles CV parsing, candidate scoring, and GDPR compliance for EU postings. All of it runs on Cloudflare Workers with no origin server. Its Evidence Brief uses retrieval-augmented generation over scrubbed CV passages to draft recruiter briefs whose every point must cite its passage, shipped behind an evaluation gate. In December 2026 I shipped an AI cost and concurrency optimisation for it: Anthropic prompt caching (`cache_control` on the stable instruction and per-job prefixes in fit assessment and CV extraction) and bounded parallelism (3 concurrent by default) in the cron fit sweep.

Newest build: Mensetsu, a Japanese interview coach for Indonesian engineers and professionals preparing for job interviews in Japan at N4 to N3 level. It is a SvelteKit web app wrapped with Capacitor for Android and iOS, with on-device mock scoring, browser speech with a typed fallback, an offline static native build, and 48 automated tests.

The unusual part of my path: I started as a software engineer, became a Product Manager at one of Indonesia's largest e-commerce companies, then spent years as a tech recruiter in Tokyo before founding my own firm. So when I build recruiting software, I'm building against problems I've personally had, not problems I imagine recruiters have.

What I care about in code: knowing which problems need a model and which need a regex. I wrote up my thinking in a few posts:

- [Measuring an AI fit assessment](https://preemz.github.io/blog-fit-evals.html): 302 frozen recruiter decisions, 99 I trust, an agreement number that equals always guessing the majority, and a cheaper model that failed on grounding
- [Searching candidate CVs by words and by meaning](https://preemz.github.io/blog-hybrid-retrieval.html): hybrid BM25 and embedding search, a scrub for stored text, and a benchmark gate the new search failed
- [How KerjaBoard recommends jobs and candidates](https://preemz.github.io/blog-kerjaboard-recommendations.html): two scoring passes writing one table, delivery rules that cap email, region and visa handling, and how the system fails quietly
- [Designing a CV reformatter](https://preemz.github.io/blog-cv-reformatter.html): any candidate CV into a client's exact Word template, five ways PDFs hide their text, and a review screen that shows gaps instead of guesses
- [Building a client CRM on Cloudflare Workers, one weekend](https://preemz.github.io/blog-crm-outbound.html): replacing two years of Google Sheets, and a reply classifier that passed nine tests and was wrong on three real sentences
- [Next.js and Postgres on Cloudflare Workers: building BayarKerja](https://preemz.github.io/blog-bayarkerja-stack.html): a pre-launch Indonesian payroll product, why the runtime chose the database driver, and payroll runs without transactions
- [Why half our matches said 100%](https://preemz.github.io/blog-scoring-engine.html): rebuilding the fit-scoring engine from pass/fail bars to a graded rubric, and turning the fairness guardrail into a CI test
- [An end-to-end AI recruiting pipeline in production](https://preemz.github.io/blog-ai-recruiting-pipeline.html): LLM resume parsing, explainable fit scoring, and why every score ships with its reasons
- [KerjaBoard is now GDPR-ready](https://preemz.github.io/blog-kerjaboard-gdpr.html): EU and Indonesian privacy regimes on one Worker and one database
- [Importing thousands of candidates without breaking a single record](https://preemz.github.io/blog-csv-candidate-import.html): CSV parsing, bilingual column mapping, and deduplication on email as the identity key
- [Observability on Cloudflare Workers](https://preemz.github.io/blog-workers-observability.html): what we did when there was no APM, and what upgrading actually unlocked

## Currently

- Building KerjaBoard's matching and recommendation layer, after making it GDPR-ready for EU postings in September 2026; shipped the eval-gated Evidence Brief (retrieval-augmented briefs over CV passages) in December 2026, plus Anthropic prompt caching and bounded parallelism (3 concurrent) in the fit sweep and CV extraction the same month
- Building Mensetsu, a Japanese interview coach (SvelteKit web and Capacitor), with on-device mock scoring and browser speech
- Writing about what the work actually teaches, at [preemz.github.io](https://preemz.github.io)
- Based in Uppsala, Sweden, working remotely with teams across Asia and Europe

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/primawan/) · [Portfolio](https://preemz.github.io) · [dev.to](https://dev.to/preemz) · [Medium](https://medium.com/@primawan.satrio)

I gave a TEDx talk in 2025 about Indonesian talent abroad: [Indonesia's Global Talent: Why Diaspora Matters](https://www.youtube.com/watch?v=Qd31Ie56oJc). It's in Indonesian, subtitles available.
