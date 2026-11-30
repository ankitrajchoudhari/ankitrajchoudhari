<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Ankit Raj Choudhari. Full-stack developer, IIT Madras student, founder of Spllit. A route map of projects: Spllit, Rollcheck, Honorarium, LogVeil, Sift, K-Merge and LogManthan." src="assets/banner-light.svg" width="100%">
</picture>

I study Data Science at IIT Madras and run [Spllit](https://spllit.app), a campus ride-sharing platform I build end to end. Most of what I make handles data people can't afford to leak or get wrong, so it runs where the data already is and explains every decision in plain words.

Open to software engineering internships.

### Now

- **Spllit**: Next.js 16 on Vercel, Express and Socket.IO on Cloud Run, MongoDB through Prisma, Firebase for sign-in only. Accepted into the Google Cloud startup program in October 2026.
- **LoRA merging research** with Prof. Divya Saxena at IIT Jodhpur: when averaging adapters on a device breaks, and whether letting tasks share a slot holds up better.
- **OT detection rules** for LogManthan at DeepTrustX AI: Suricata and Sigma rules for industrial networks, each proved against a Docker attack lab in CI.

### Selected work

| | What it does | Built with |
|---|---|---|
| **[Sift](https://github.com/ankitrajchoudhari/sift)**<br>[live](https://sift-relief.vercel.app) | Turns a flood-relief WhatsApp chat into one deduplicated rescue list, most urgent first. Reads English, Tamil and Tanglish. Nothing leaves the browser. | React, TypeScript, Vitest |
| **[LogVeil](https://github.com/ankitrajchoudhari/logveil)**<br>[live](https://logveil-nu.vercel.app) | Masks secrets on your machine, folds a 21,478-line log into a 3.9 KB summary, labels it with Gemini Nano on device, then asks Gemini in the cloud for the root cause. | TypeScript, Firebase AI Logic, Chrome extension |
| **[Honorarium](https://github.com/ankitrajchoudhari/honorarium)**<br>[live](https://honorarium-ruby.vercel.app) | Checks research-survey responses against exclusion rules locked before the data, then pays real participants through PayPal Payouts, with an append-only ledger. | Next.js, Postgres, Drizzle, PayPal Payouts |
| **[Rollcheck](https://github.com/ankitrajchoudhari/rollcheck)**<br>[live](https://rollcheck-six.vercel.app) | Sorts a student spreadsheet into eligible, not eligible and needs review, each with a one-line reason. 155 tests, Lighthouse accessibility 100. | TypeScript, SheetJS |
| **[K-Merge research](https://github.com/ankitrajchoudhari/kmerge-research-Divya-mam-)** | Grammar-correction LoRA adapters for English, German and French on Qwen2.5-0.5B, merged one after another to find where merging loses each task. | Python, Kaggle GPUs |
| **[LogManthan rules](https://github.com/ankitrajchoudhari/LogManthan_rules)** | Modbus and DNP3 attack detection with tests, a cyber-range exercise and a step-by-step lab guide for new team members. | Suricata, Sigma, Docker |

### How I build

- **Private by default.** Sift, Rollcheck and LogVeil do their work in the browser. If something must reach a server, the smallest possible version goes.
- **Rules a person can check.** Where a wrong answer costs someone, I use logic that shows its reasoning before reaching for a model.
- **Tested before shipped.** Rollcheck, Honorarium and LogManthan run their tests in CI on every push. Sift and LogVeil ship with test suites too.

### Toolbox

**Languages** TypeScript, JavaScript, Python, Dart<br>
**Front end** React, Next.js, Vite, Flutter<br>
**Back end** Node.js, Express, Socket.IO, Prisma, Drizzle, MongoDB, Postgres, Firebase<br>
**Infra** Google Cloud Run, Vercel, Cloudflare Workers, Docker, GitHub Actions<br>
**ML** LoRA fine-tuning and merging, Gemini through Firebase AI Logic

### Reach me

[spllit.app](https://spllit.app) is the fastest way to see what I'm building. For anything else, open an issue on one of the repos above.
